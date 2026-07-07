# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A prototype web application that uses GPT-4o to detect feedback (positive/critical) from meeting transcripts — specifically interior design critique sessions — and organizes it into an actionable checklist. Users record or upload meetings, the audio is transcribed and speaker-diarized, feedback is auto-detected via OpenAI structured outputs, and a RAG-backed chatbot answers questions grounded in the transcript and interior design textbooks.

## Architecture

Two-part app: a monolithic Flask backend and a Svelte 3 frontend that Flask serves as static files.

- **`server.py`** — the entire backend. All ~40 routes live here. It serves `client/public/` at `/` (so the client must be built before the server is useful) and exposes JSON endpoints for auth, transcription, feedback detection, chatbot, document management, and per-user persistence (recordings, feedback lists, notes, chat messages).
- **`client/`** — Svelte 3 app bundled with Rollup into `client/public/build/bundle.js`. Entry is `src/main.js` → `App.svelte`. Key components: `Capture.svelte` (screen/mic recording), `FeedbackList.svelte` / `FeedbackDetails.svelte` / `FeedbackSelector.svelte`, `Chatbot.svelte`. `src/savers.js` holds fetch calls that persist state to the backend; `src/stores.js` holds Svelte stores (`username`, `userID`). All fetches use relative URLs, so the client is meant to be served through Flask, not sirv, when talking to the backend.
- **`llms/chatgpt.py`** — all OpenAI chat logic: the shared `query()` helper (with token counting/history trimming via tiktoken), `detect_feedback()` (structured outputs via `client.beta.chat.completions.parse` with the `FeedbackList` pydantic model), `positivise_feedback()`, `generate_task_from_feedback()`, and the interior-designer system prompt.
- **`transcribe.py`** — transcription + speaker diarization pipeline (faster-whisper → whisperx alignment → NVIDIA NeMo diarization → punctuation restoration), adapted from the whisper-diarization repo. Heavy GPU-oriented dependencies. Output is SRT with speaker labels.
- **`embedding.py`** — SRT parsing/simplification/chunking utilities plus OpenAI embeddings (`text-embedding-3-small`) and cosine-similarity retrieval (`strings_ranked_by_relatedness`). This is the retrieval path actually used by the chatbot.
- **`rag.py`** — LangChain-based script to build `finetuning/document_db.pickle` from interior design textbook PDFs (pandas DataFrame of text chunks + embeddings). Run as a script, not imported for retrieval (server imports it only for the Chroma-based `/embed_transcript2` variant).
- **`finetuning/`** — scripts for generating a fine-tuning dataset from the textbooks, splitting train/val, estimating cost, and launching/using fine-tuned models. Also home to `document_db.pickle`, which **`server.py` reads at user-setup time** — the server will fail creating users without it.
- **`create_audio.py`** — generates synthetic meeting audio from a scripted conversation using OpenAI TTS (for testing/demo data).

### State and persistence

- **Redis (localhost:6379) is required.** It backs Flask-Session and the user registry (`usernames` hash → user_id, `user:{id}` hashes → paths). The server won't start without it.
- Identity is cookie-based: the client sets `username`/`user_id` cookies; routes read `request.cookies.get('user_id')` and look up paths in Redis.
- Per-user data lives on disk under `data/{username}_{user_id}/` (message history, transcript embeddings pickle, per-user document DB pickle, recordings, action logs). `data_history/` holds archived sessions. Commented-out blocks at the top of `server.py` control wiping vs. keeping `data/` and Redis between runs.

### Data flow (main loop)

Record/upload in `Capture.svelte` → `/download_mic` + `/transcribe_mic` (whisper+NeMo) → `/simplify_transcript` (merge consecutive same-speaker lines) → `/autodetect_feedback` (GPT-4o structured outputs) → feedback items rendered in `FeedbackList`, each supporting `/positively_paraphrase_feedback` and `/generate_task`. In parallel, `/embed_transcript` chunks and embeds the transcript so `/message_chatbot` can retrieve from both the transcript DB and the textbook document DB before querying GPT-4o.

## Development Commands

### Backend

```bash
pip install -r requirements.txt   # or: conda env create -f environment.yml  (env name: project2)
export OPENAI_API_KEY=...         # required by llms/, embedding.py, rag.py, finetuning/
redis-server &                    # must be running on localhost:6379
python server.py                  # Flask dev server on 0.0.0.0:8000 (debug=True)
```

Production serving is intended via gunicorn (pinned in requirements.txt).

Caveats:
- `environment.yml` was exported on Windows (win-64 builds, UTF-16 encoded) and will likely not resolve on Linux/macOS; prefer `requirements.txt`.
- `rag.py` and `finetuning/generate_dataset.py` import LangChain packages (`langchain_community`, `langchain_openai`, `langchain_chroma`, ...) that are **not** in `requirements.txt`; install them separately if working on those scripts.

### Frontend

```bash
cd client
npm install
npm run dev     # rollup watch + livereload, serves via sirv on :8080 (API calls won't reach Flask this way)
npm run build   # production bundle into client/public/build/ — required before running through Flask
```

There are no tests or linters configured in this repository.

## Conventions

- The backend is deliberately monolithic: new endpoints go in `server.py`, new LLM prompts/calls in `llms/chatgpt.py`. Prompts are inline triple-quoted strings with few-shot examples.
- Endpoints follow a repeated pattern: read `user_id` from cookies, validate it exists in Redis (`return jsonify({"error": "No user ID found"}), 400` otherwise), resolve the user's directory/paths from the `user:{user_id}` Redis hash, then read/write pickled DataFrames or JSON files there.
- Transcripts are passed around as SRT strings (or lists of `{id, start_timestamp, end_timestamp, speaker, dialogue}` dicts); conversion helpers live in `embedding.py`.
- Feedback items are dicts with keys `type` ("positive"/"critical"), `quote`, `dialogue_id`, `speaker`, `done`, `task`, `show_paraphrased`.
- OpenAI model names are hardcoded per call site (`gpt-4o` default in `llms/chatgpt.py`, `gpt-4o-2024-08-06` for structured outputs, `text-embedding-3-small` for embeddings).
