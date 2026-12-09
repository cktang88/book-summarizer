# Book Summarizer

An interactive web application that generates AI-powered summaries of books with expandable sections for varying levels of detail.

## Features

- Upload PDF/epub/mobi books
- AI-powered summary generation via OpenRouter (default model: `anthropic/claude-haiku-5.5`, configurable)
- Interactive, expandable summary interface with multiple depth levels (1–4)
- Pregenerate summaries for an entire book in parallel
- Resummarize individual chapters on demand
- Prompt caching to reduce token costs on repeated calls
- Caching system for processed books and summaries on local filesystem

## Tech Stack

### Frontend

- React + TypeScript + Vite
- Tailwind CSS + Shadcn/ui
- Native fetch for HTTP requests

### Backend

- Python + FastAPI
- PyPDF2/pandoc for document processing
- OpenRouter (OpenAI-compatible API) for LLM calls; default model `anthropic/claude-haiku-5.5`, set `SUMMARY_MODEL` to change it (see [Model](#model))
- Local filesystem storage

### Model

Default: `anthropic/claude-haiku-5.5` ($0.10/$0.50 per M tokens in/out). Override with `SUMMARY_MODEL` in `backend/.env`. To try Meta's free model, set `SUMMARY_MODEL=meta/muse-ember-1.1:free`. For any `meta/` model the code also sends `provider: {order: ["meta"], allow_fallbacks: true}` (Meta's own endpoint was faster). No reasoning effort or `max_tokens` is set for either model, so provider defaults apply.

Eval, 2026-12-09, through `summarize_chapter` with only the model swapped. n=8: 6 Project Gutenberg chapters at depths 1-3 (the repo ships no book text) plus 2 non-story inputs that must return `N/A`. The hard check was looser than the prompt: 2-4 sentences / 5-10 sentences / 3-5 paragraphs, while the prompt asks for 2-3 sentences / 6-8 sentences / 3-4 paragraphs.

| Check (n=8, default effort) | muse-ember-1.1:free (Meta provider) | claude-haiku-5.5 |
|---|---|---|
| non-empty, exact `N/A` for non-story, length in bounds | 7/8 (8/8 after manual override, see below) | 8/8 |
| time median / p90 (nearest rank) | 6.9s / 16.1s | 2.6s / 6.2s |
| output tokens median (reasoning) | 2774 (2303) | 395 (247) |
| cost for 8 calls | $0 | $0.006 |
| depth 4, n=2: all 7 headings present / time | 2/2, 20-27s | 2/2, 19s |

Review findings: muse's one miss is a false negative: the sentence splitter counted "Oh dear! I shall be late!" in its alice_ch1 summary as extra sentences. muse is wordier at depth 1 (110, 97 and 194 words vs Haiku's 70-95), so a depth-1 word cap would fail 1-2 of 3 muse summaries and none of Haiku's. Haiku is the default because it is about 2.5x faster at similar quality. Pregenerating a book takes about chapters x 4 calls, and the app has no 429 retry, so muse's free tier (20 req/min, 1000 req/day) would rate-limit it. That free tier ends Dec 15 2026.

## Development Setup

### Prerequisites

- Node.js
- Python 3.11+
- OpenRouter API key (https://openrouter.ai/)
- Make (for running development commands)
- pnpm (for frontend package management)

### Quick Start

```bash
# Install all dependencies
make install

# Run both frontend and backend in development mode
make dev
```

### Manual Setup

#### Frontend Setup

```bash
cd frontend
pnpm install
pnpm dev
```

#### Backend Setup

```bash
cd backend
# Install uv package manager if not already installed
curl -LsSf https://astral.sh/uv/install.sh | sh
uv pip install -r requirements.txt
# Set up your .env file with your OpenRouter API key
uvicorn app.main:app --reload
```

### Available Make Commands

- `make install` - Install all dependencies
- `make install-frontend` - Install frontend dependencies only
- `make install-backend` - Install backend dependencies only
- `make dev` - Run both frontend and backend in development mode
- `make dev-frontend` - Run frontend only
- `make dev-backend` - Run backend only
- `make clean` - Clean up generated files and dependencies
- `make test-summarizer CHAPTER_FILE=...` - Run the summarizer at all depth levels for a single chapter

### Pregenerating Summaries

Pregenerate summaries at every depth (1–4) for every chapter of a book:

```bash
cd backend
. .venv/bin/activate
python -m scripts.pregenerate_summaries "books/<book-folder>" --workers 4
# Optional flags: --override (regenerate existing), --depths 1 2 (subset)
```

### Environment Variables

Frontend (.env):

```
VITE_API_URL=http://localhost:8000
```

Backend (.env):

```
OPENROUTER_API_KEY=your-api-key-here
BOOKS_DIR=./books
```

## Project Structure

```
/frontend
  /src
    /components      # Reusable UI components
    /features       # Feature-based code organization
    /lib           # Utilities and helpers
    App.tsx
    main.tsx

/backend
  /app
    /api            # FastAPI route handlers
    /services       # Business logic
    /utils          # Shared helpers
    main.py         # FastAPI application
    processor.py    # PDF/epub processing
    summarizer.py   # OpenRouter LLM integration
  /scripts
    pregenerate_summaries.py  # Bulk pregeneration script
  /books            # Book storage (chapters, summaries, metadata)
  requirements.txt
```

## Development

The frontend runs on http://localhost:5173 and the backend API on http://localhost:8000.

## License

MIT
