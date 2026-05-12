# Parent Progress Summary

A web app that transforms raw student grade data and teacher notes into warm, jargon-free progress summaries that parents can actually understand — powered by Claude and the Anthropic API.

![Python](https://img.shields.io/badge/Python-3.10+-blue) ![FastAPI](https://img.shields.io/badge/FastAPI-0.115-green) ![Anthropic](https://img.shields.io/badge/Claude-Opus%204.7-purple)

## What it does

Teachers fill out a form with a student's grades, attendance, and observations. The app sends that data to Claude, which rewrites it as a personalized letter — translating educator jargon ("below grade-level proficiency", "executive functioning deficits") into clear, encouraging language a parent can read and act on.

## Features

- **Real-time streaming** — summary text appears word-by-word as Claude generates it
- **Prompt caching** — the large system prompt is cached after the first call, cutting input token costs by ~90% on repeat requests
- **Three tones** — Warm, Formal, or Encouraging, depending on the situation
- **Dynamic subject rows** — add or remove any number of subjects
- **Cache stats panel** — shows live token usage and confirms when a cache hit occurs
- **Copy & print** — one-click copy to clipboard or print-ready layout

## Tech stack

| Layer | Technology |
|---|---|
| LLM | Claude Opus 4.7 via Anthropic API |
| Backend | Python + FastAPI |
| Streaming | Server-Sent Events (SSE) |
| Frontend | Vanilla HTML/CSS/JS (no build step) |

## How prompt caching works here

Every request has two parts:

1. **System prompt** (~4,500 tokens) — the stable instructions that define tone, grade interpretation, jargon translation rules, and summary structure. This never changes between requests.
2. **User message** (~100–200 tokens) — the actual student data, which changes every time.

By marking the system prompt with `cache_control: {"type": "ephemeral"}`, the Anthropic API stores it server-side after the first call. Subsequent requests skip reprocessing those tokens entirely, reading from cache at roughly 10% of the normal cost.

```
First call:   cache WRITE  → full price for system prompt
Second call:  cache READ ✓ → ~90% cheaper
```

The cache stats panel in the app makes this visible in real time.

## Setup

**1. Clone the repo**
```bash
git clone https://github.com/your-username/parent-progress-summary.git
cd parent-progress-summary
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

**3. Add your API key**
```bash
cp .env.example .env
# Open .env and replace the placeholder with your key from console.anthropic.com
```

**4. Run the server**
```bash
uvicorn app:app --reload
```

**5. Open the app**

Navigate to [http://localhost:8000](http://localhost:8000)

> **Note:** If port 8000 is in use, try `--port 8080`

## Project structure

```
parent-progress-summary/
├── app.py               # FastAPI backend — API endpoint, streaming, prompt caching
├── templates/
│   └── index.html       # Single-page frontend — form, SSE client, cache stats UI
├── requirements.txt
├── .env.example
└── .env                 # Not committed — add your own API key
```

## API

`POST /api/generate`

Accepts a JSON body and returns a streaming SSE response.

```json
{
  "student_name": "Jordan Chen",
  "grade_level": "7th Grade",
  "subjects": [
    { "subject": "Mathematics", "grade": "B+", "comments": "Strong problem-solving" }
  ],
  "attendance": "3 absences, all excused",
  "teacher_highlights": "Won the science fair",
  "areas_for_growth": "Could participate more in discussions",
  "behavioral_notes": "Works well in groups",
  "tone": "warm"
}
```

The stream emits `data:` lines containing `{"text": "..."}` chunks, closing with a `{"done": true, "usage": {...}}` event that includes token counts and cache stats.

## Cost estimate

A typical summary with `claude-opus-4-7`:

| Call | Input tokens | Cache read | Approx. cost |
|---|---|---|---|
| First (cache write) | ~4,700 | 0 | ~$0.07 |
| Subsequent (cache hit) | ~200 | ~4,500 | ~$0.01 |
