# Siftly — How It Works & Local Desktop Deployment Guide

## How Siftly Works

Siftly is a **self-hosted Twitter/X bookmark manager** that uses Claude AI to automatically organize, tag, and search your saved tweets. Here's the flow from start to finish:

### Architecture Overview

```
Browser (Next.js UI)
        │
        ▼
Next.js App Router (API routes + pages)
        │
        ├─── Prisma ORM ──► SQLite (prisma/dev.db)
        │                        └── FTS5 virtual table (full-text search)
        │
        └─── Anthropic SDK ──► Claude API
                                    ├── Vision (image tagging)
                                    ├── Enrichment (entities, sentiment)
                                    ├── Categorization (topic assignment)
                                    └── Semantic Search (natural language)
```

### Step-by-Step Data Flow

#### 1. Import
You export your Twitter bookmarks as JSON and upload them at `/import`. The parser (`lib/parser.ts`) handles multiple Twitter JSON formats, deduplicates by tweet ID, and stores raw JSON alongside extracted fields.

#### 2. Entity Extraction (Zero-Cost)
Immediately after import, `lib/rawjson-extractor.ts` parses the raw tweet JSON to extract:
- Hashtags, @mentions, URLs
- Known tools/products (mapped from 80+ domains)
- Tweet type: thread, reply, quote, or original

This step runs locally with no API calls.

#### 3. AI Pipeline (4 Stages)
Triggered from `/categorize` or via `POST /api/categorize`:

| Stage | What Happens |
|-------|--------------|
| **Vision** | Images downloaded and analyzed by Claude Vision — generates 30–40 semantic tags per image (objects, text, mood, people) |
| **Entities** | Claude extracts companies, people, topics, sentiment from tweet text in batches of 20 |
| **Enrichment** | Tags are merged, normalized, and stored as `semanticTags` JSON |
| **Categorize** | Each bookmark is scored (0–1 confidence) against 9 default categories using Claude |

Progress is streamed live to the browser via **Server-Sent Events (SSE)**.

#### 4. Search
Two search modes at `/ai-search`:
- **FTS5 full-text search** — instant SQLite keyword search with Porter stemming
- **Claude semantic search** — Claude reads your query intent and filters by meaning, category, and context (5-minute result caching)

#### 5. Visualization
The `/mindmap` page renders a force-directed graph (`@xyflow/react`) connecting bookmarks to categories and authors.

### Authentication for Claude AI

Siftly supports three ways to provide Claude API access (checked in this order):

1. **Claude CLI OAuth** — If you're signed into Claude Code CLI, Siftly reads your session token automatically. No API key needed.
2. **`ANTHROPIC_API_KEY` env var** — Standard pay-as-you-go API key.
3. **Database-stored key** — Set via the `/settings` UI.

---

## Local Desktop Deployment Plan

### Prerequisites

| Requirement | Version | Check Command |
|-------------|---------|---------------|
| Node.js | 18+ (22 recommended) | `node --version` |
| npm | 9+ | `npm --version` |
| Git | any | `git --version` |
| Claude account | (optional) | Sign into Claude CLI |

You do **not** need Docker, PostgreSQL, Redis, or any external services. Siftly is fully self-contained with SQLite.

---

### Option A — One-Command Start (Recommended)

```bash
# 1. Clone the repository
git clone <your-repo-url> Siftly
cd Siftly

# 2. Run the launcher (handles everything automatically)
./start.sh
```

`start.sh` will:
- Create a default `.env` file with `DATABASE_URL`
- Run `npm install` if dependencies are missing
- Generate the Prisma client
- Create the SQLite database
- Open your browser at http://localhost:3000
- Start the Next.js dev server

---

### Option B — Manual Step-by-Step

```bash
# 1. Clone
git clone <your-repo-url> Siftly
cd Siftly

# 2. Configure environment
cp .env.example .env
# Edit .env — the defaults work for local use (no changes needed to start)

# 3. Install dependencies
npm install

# 4. Set up the database
npx prisma generate   # Generates TypeScript Prisma client
npx prisma db push    # Creates prisma/dev.db with the schema

# 5. Start the dev server
npx next dev

# App is now running at http://localhost:3000
```

---

### Environment Configuration (`.env`)

Only `DATABASE_URL` is required. The defaults work without any changes:

```env
# Required (already set by default)
DATABASE_URL="file:./prisma/dev.db"

# Optional — only needed if you want AI features without Claude CLI
ANTHROPIC_API_KEY=sk-ant-...

# Optional — password-protect the app (useful if exposing publicly)
SIFTLY_USERNAME=admin
SIFTLY_PASSWORD=yourpassword

# Optional — local AI proxy (e.g., LM Studio, Ollama gateway)
# ANTHROPIC_BASE_URL=http://localhost:8080
```

**If you use Claude CLI (`claude` command is signed in):** No API key needed. Siftly detects and uses your session automatically.

---

### Connecting Claude AI

#### Path 1 — Claude CLI (Zero Config)
If you have Claude Code CLI installed and are signed in:
```bash
claude --version   # Verify CLI is installed
```
Siftly will automatically use your subscription. Verify with:
```bash
curl http://localhost:3000/api/settings/cli-status
# Expected: {"available": true, "subscriptionType": "max", "expired": false}
```

#### Path 2 — API Key
1. Get a key from https://console.anthropic.com
2. Add to `.env`: `ANTHROPIC_API_KEY=sk-ant-...`
3. Restart the dev server
4. Test: `POST http://localhost:3000/api/settings/test`

---

### Importing Your Bookmarks

1. Export bookmarks from Twitter/X:
   - Use the official data export from X.com (Settings → Your Account → Download an archive)
   - Or use a browser extension to export bookmark JSON

2. Open http://localhost:3000/import

3. Upload your JSON file — Siftly handles deduplication automatically

4. Go to http://localhost:3000/categorize and click **Start Pipeline** to run AI analysis

---

### Useful Commands

```bash
# Start dev server
npx next dev

# Type check (catch errors without running)
npx tsc --noEmit

# Open database GUI in browser
npx prisma studio

# Apply schema changes after editing prisma/schema.prisma
npx prisma db push

# CLI access (no server needed)
npx tsx cli/siftly.ts stats
npx tsx cli/siftly.ts categories
npx tsx cli/siftly.ts search "machine learning"
npx tsx cli/siftly.ts list --limit 10

# Production build (optional — dev server is fine for local use)
npm run build && npx next start
```

---

### Option C — Docker (Alternative)

If you prefer containers:

```bash
cd docker
cp ../.env.example .env

# Edit .env — set ANTHROPIC_API_KEY or ANTHROPIC_CLI_KEY
# Change DATABASE_URL to: file:/data/dev.db

docker compose up --build   # First run (builds image, starts app)
docker compose up           # Subsequent runs

# App runs at http://localhost:3000
# Database persists in Docker volume: siftly_data
```

**Docker notes:**
- SQLite data survives `docker compose down` (stored in named volume)
- Data is lost only with `docker compose down -v`
- Backup: `docker run --rm -v siftly_docker_siftly_data:/data -v $(pwd):/backup alpine cp /data/dev.db /backup/siftly-backup.db`

---

### Troubleshooting

| Problem | Solution |
|---------|----------|
| `Cannot find module '@prisma/client'` | Run `npx prisma generate` |
| `Database file not found` | Run `npx prisma db push` |
| `Port 3000 already in use` | Kill the process: `lsof -ti:3000 | xargs kill` |
| AI features not working | Check `/api/settings/cli-status` or set `ANTHROPIC_API_KEY` in `.env` |
| `better-sqlite3` build error | Run `npm rebuild better-sqlite3` |
| Import fails with JSON error | Ensure the file is valid Twitter export format |

---

### Data Storage

All data is stored locally in a single SQLite file:

```
prisma/dev.db
```

To reset everything and start fresh:
```bash
rm prisma/dev.db
npx prisma db push
```

To back up your library:
```bash
cp prisma/dev.db prisma/dev.db.backup
```

---

### What's Running at Each URL

| URL | Description |
|-----|-------------|
| http://localhost:3000 | Dashboard — stats and recent bookmarks |
| http://localhost:3000/import | Upload bookmark JSON files |
| http://localhost:3000/bookmarks | Browse and filter all bookmarks |
| http://localhost:3000/categorize | Run and monitor the AI pipeline |
| http://localhost:3000/ai-search | Natural language search |
| http://localhost:3000/mindmap | Interactive knowledge graph |
| http://localhost:3000/settings | API key and model configuration |
