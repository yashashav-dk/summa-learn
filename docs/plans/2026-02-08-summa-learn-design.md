# Summa Learn — Design Document

## Overview

Summa Learn is a personal learning tool that transforms YouTube videos into structured, interactive learning experiences. You paste a link, and the system becomes your patient, clear-spoken tutor.

**Core flow:**
1. Paste a YouTube URL in the web UI
2. Backend extracts subtitles (English preferred, auto-translates if foreign)
3. Claude processes the transcript through a teaching pipeline
4. You receive: a simplified summary, an interactive Q&A tutor, and spaced-repetition flashcards

**Tech stack:**
- **Frontend:** React (Vite) with TypeScript
- **Backend:** FastAPI (Python)
- **AI Engine:** Claude Code headless as a subprocess with `--output-format stream-json` for real-time streamed teaching responses
- **Subtitle extraction:** `youtube-transcript-api` first, `yt-dlp` as fallback
- **Translation:** YouTube's English captions first, Claude as fallback for foreign languages
- **Database:** SQLite via SQLAlchemy
- **Single user, runs locally** — no auth needed

---

## Subtitle Extraction Pipeline

**Step 1: Parse the YouTube URL**
Extract the video ID from the link. Support standard URLs (`youtube.com/watch?v=`), short URLs (`youtu.be/`), and mobile URLs.

**Step 2: Try `youtube-transcript-api` first**
- Request English manual captions (`en`)
- If not available, request English auto-generated captions (`en-auto`)
- If neither exists, fetch whatever language is available — the library returns a language code with it

**Step 3: Fall back to `yt-dlp` if Step 2 fails**
- Use `yt-dlp --write-sub --write-auto-sub --sub-lang en --skip-download` to grab subtitles
- If English isn't available, grab the best available language
- Parse the downloaded `.vtt` or `.srt` file into clean text

**Step 4: Language detection and translation**
- If subtitles came back in English, proceed directly to the teaching pipeline
- If non-English, send the transcript to Claude with a prompt: "Translate this to clear, simple English while preserving the original meaning and structure"
- Attach timestamps so the teaching layer can reference specific parts of the video

**Step 5: Fetch video metadata**
- Title, channel name, duration, thumbnail URL (via `yt-dlp --dump-json` or the transcript API)
- Store alongside the transcript in SQLite for the learning history

The output of this pipeline is a clean, timestamped English transcript ready for Claude to teach from.

---

## Teaching Pipeline

Claude receives the transcript and the learner profile, then generates three outputs — each as a separate Claude subprocess call.

**Learner profile (baked into every prompt):**
A 26-year-old from India who learns best with simple language, real-world analogies, and step-by-step breakdowns. No jargon without explanation. Use relatable examples (cricket, daily life, Bollywood — whatever fits the topic). Be patient, repeat key ideas in different ways.

**Output 1: Simplified Summary**
- Claude gets the full transcript and produces a structured summary
- Sections: "What this video is about" (2-3 sentences), "Key ideas" (bullet points in plain language), "Why this matters" (real-world relevance), "One-line takeaway"
- Streamed to the UI in real-time

**Output 2: Interactive Q&A Tutor**
- A chat interface where Claude has the full transcript as context
- You can ask "explain this part again", "give me an analogy", "what did he mean by X"
- Claude responds like a tutor sitting next to you — simple, encouraging, never condescending
- Each message streams in real-time via the subprocess streaming

**Output 3: Flashcard Generation**
- Claude generates 10-20 flashcards from the transcript
- Format: question on front, simple answer on back
- Mix of factual recall ("What is X?") and understanding ("Why does X happen?")
- Stored in SQLite with spaced repetition metadata

---

## Spaced Repetition System

Based on the SM-2 algorithm (same one Anki uses).

**Each flashcard tracks:**
- `ease_factor` — starts at 2.5, adjusts based on responses
- `interval` — days until next review (starts at 1)
- `repetitions` — how many times successfully recalled
- `next_review` — the date this card is due

**Review ratings:**
- **Again (0)** — Didn't remember. Resets interval to 1 day, ease drops.
- **Hard (1)** — Struggled but got it. Small interval increase, ease drops slightly.
- **Good (2)** — Remembered with some effort. Normal interval increase.
- **Easy (3)** — Knew it instantly. Bigger interval jump, ease increases.

**Daily review flow:**
- Dashboard shows how many cards are due today across all videos
- Review all due cards in one session, or filter by video/topic
- After each session, show stats: cards reviewed, accuracy, streak
- Cards that are consistently easy get shown less (up to months apart)
- Cards you keep failing stay in tight rotation

---

## Frontend Architecture

**Pages:**

- **Home / Dashboard** — Paste a YouTube URL at the top. Below: cards due for review today (count + "Review Now" button), and a list of past videos with learning progress.

- **Video Learning Page** — Three tabs:
  - *Summary* — Structured summary streams in as Claude generates it
  - *Tutor* — Chat interface for asking questions about the video. Messages stream in real-time.
  - *Flashcards* — Browse generated cards, edit/delete, add your own

- **Review Page** — One flashcard at a time. Flip to reveal answer. Rate yourself (Again / Hard / Good / Easy). Progress bar for remaining cards.

- **History Page** — All past videos, searchable. Each entry shows: thumbnail, title, date learned, flashcard stats (mastered / learning / new).

**Key UX details:**
- Progress indicator during video processing showing the current step
- Summary tab auto-opens first when processing completes
- Tutor chat preserves history per video — come back days later and continue
- Mobile-friendly layout for reviewing flashcards on phone

---

## Backend API Design

**Endpoints:**

```
POST /api/videos          — Submit a YouTube URL, kicks off processing
GET  /api/videos          — List all processed videos
GET  /api/videos/{id}     — Get video details + summary
DELETE /api/videos/{id}   — Remove a video and its flashcards

GET  /api/videos/{id}/flashcards  — Get all flashcards for a video
POST /api/videos/{id}/flashcards  — Manually add a flashcard
PUT  /api/flashcards/{id}         — Edit a flashcard
DELETE /api/flashcards/{id}       — Delete a flashcard

GET  /api/review/due              — Get all cards due for review today
POST /api/review/{card_id}        — Submit a review rating, updates SM-2 state

POST /api/tutor/{video_id}/chat   — Send a message to the tutor (streams response)
GET  /api/tutor/{video_id}/history — Get chat history for a video
```

**Processing flow for `POST /api/videos`:**
1. Validate URL, extract video ID
2. Fetch metadata + subtitles (async background task)
3. Detect language, translate if needed
4. Generate summary via Claude subprocess (streamed to client via SSE)
5. Generate flashcards via Claude subprocess
6. Store everything in SQLite
7. Client receives server-sent events (SSE) for real-time progress updates

**Streaming approach:**
Tutor chat and summary generation use SSE (Server-Sent Events). FastAPI spawns `claude -p --output-format stream-json` as a subprocess, reads chunks, and forwards them to the React frontend via an `EventSource` connection.

---

## Database Schema

**`videos`**
- `id` (primary key), `youtube_id`, `title`, `channel`, `duration`, `thumbnail_url`
- `original_language`, `transcript` (full text), `summary` (Claude's output)
- `created_at`

**`flashcards`**
- `id` (primary key), `video_id` (foreign key)
- `question`, `answer`
- `ease_factor` (default 2.5), `interval` (default 0), `repetitions` (default 0)
- `next_review` (default: creation date), `created_at`

**`review_logs`**
- `id`, `flashcard_id` (foreign key)
- `rating` (0-3), `reviewed_at`
- Full history for tracking progress over time

**`chat_messages`**
- `id`, `video_id` (foreign key)
- `role` ("user" or "assistant"), `content`
- `created_at`

**`processing_jobs`**
- `id`, `video_id` (foreign key)
- `status` ("extracting", "translating", "summarizing", "generating_flashcards", "complete", "failed")
- `error_message` (nullable), `created_at`, `updated_at`
- Tracks the pipeline so the frontend can show progress

---

## Project Structure

```
summa_learn/
├── backend/
│   ├── main.py                  # FastAPI app entry point
│   ├── config.py                # Settings (DB path, Claude path, etc.)
│   ├── database.py              # SQLite setup + session management
│   ├── models.py                # SQLAlchemy models (5 tables)
│   ├── routers/
│   │   ├── videos.py            # Video submission + listing endpoints
│   │   ├── flashcards.py        # Flashcard CRUD endpoints
│   │   ├── review.py            # Spaced repetition review endpoints
│   │   └── tutor.py             # Chat + streaming endpoints
│   ├── services/
│   │   ├── extractor.py         # YouTube subtitle extraction (fallback chain)
│   │   ├── translator.py        # Language detection + translation
│   │   ├── claude_runner.py     # Claude subprocess management + streaming
│   │   ├── teaching.py          # Prompt construction for summary/flashcards/tutor
│   │   └── spaced_repetition.py # SM-2 algorithm implementation
│   ├── prompts/
│   │   ├── summary.txt          # System prompt for summary generation
│   │   ├── flashcards.txt       # System prompt for flashcard generation
│   │   └── tutor.txt            # System prompt for interactive tutor
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Dashboard.tsx
│   │   │   ├── VideoLearn.tsx
│   │   │   ├── Review.tsx
│   │   │   └── History.tsx
│   │   ├── components/
│   │   │   ├── URLInput.tsx
│   │   │   ├── Summary.tsx
│   │   │   ├── ChatTutor.tsx
│   │   │   ├── FlashcardDeck.tsx
│   │   │   ├── FlashcardCard.tsx
│   │   │   └── ReviewCard.tsx
│   │   ├── hooks/
│   │   │   └── useSSE.ts        # Hook for Server-Sent Events streaming
│   │   ├── App.tsx
│   │   └── main.tsx
│   ├── package.json
│   └── vite.config.ts
└── summa_learn.db               # SQLite database (auto-created)
```
