# InvestMind — Design Specification

**Date:** 2026-07-03  
**Status:** Draft  
**Author:** david.barranco

---

## 1. Purpose

A self-hosted personal investment research assistant that:

- Ingests curated financial news and fundamentals daily from free APIs
- Stores everything in a searchable knowledge base (Postgres + pgvector)
- Pushes a morning digest to Telegram every day
- Answers on-demand investment questions via Telegram chat
- Tracks your portfolio ledger (buys/sells, amounts, dates)
- Mirrors all content as markdown into an Obsidian vault synced to Google Drive

This is a personal tool, not a product. Scope is intentionally minimal.

---

## 2. Goals

| Goal | Description |
|---|---|
| Daily awareness | Receive a morning digest on Telegram — no manual action required |
| On-demand research | Ask questions in Telegram and get cited, context-aware answers |
| Portfolio tracking | Log buys/sells via Telegram; track performance over time |
| Readable archive | All digests and articles browsable in Obsidian (desktop/mobile) |
| Low maintenance | Docker Compose on a VPS, cron jobs, no custom web servers |
| Zero extra API cost | Use Claude Code CLI subscription (no Anthropic API token); free-tier data sources |

---

## 3. Non-Goals

- Real-time price alerts or live market data streaming
- Automated trading or order execution
- Multi-user support
- A custom web UI or mobile app
- Financial advice (outputs are for personal research only)

---

## 4. Architecture

```
  Data Sources                 VPS (Docker Compose)                  User
  ────────────                 ────────────────────                  ────
  Finnhub API    ──┐
  yFinance       ──┤  Ingestion cron (6am)
  RSS feeds      ──┘       │
                           │ articles + metadata
                           ▼
                  ┌─────────────────────┐
                  │ Postgres + pgvector │◄── portfolio_ledger
                  │  · articles         │◄── watchlist
                  │  · embeddings       │
                  └────────┬────────────┘
                           │
              ┌────────────┴────────────┐
              │                         │
    LlamaIndex retrieval        Markdown mirror
    + claude -p (7am cron)           │
              │                   Obsidian vault
              │                   (folder on VPS)
              │                        │
              │                   rclone (hourly)
              │                        │
              │                   Google Drive ──► Obsidian app
              │
    Telegram Bot (always-on)
    · 7am push digest
    · on-demand Q&A
    · trade logging
              │
              ▼
         Your phone
```

---

## 5. Components

### 5.1 Ingestion (cron, 6am daily)

Fetches yesterday's news and price data for all tickers in the watchlist.

**Data sources (all free-tier):**

| Source | SDK | What it provides |
|---|---|---|
| Finnhub | `finnhub-python` | News headlines per ticker, company profiles |
| yFinance | `yfinance` | Daily price history, basic fundamentals |
| RSS feeds | `feedparser` | FT, Reuters, ECB, sector-specific feeds |

**Behaviour:**
- Fetches each source in order; logs and skips on failure — never crashes
- Deduplicates by URL/headline hash before storing
- Generates embeddings with a local `sentence-transformers` model (`BAAI/bge-small-en-v1.5`) — CPU-runnable, no GPU needed, no external API cost
- Writes each article to Postgres (`articles` table) with its embedding
- Mirrors each article as a markdown file to `vault/articles/YYYY-MM-DD-<slug>.md`

### 5.2 Vector Store (Postgres + pgvector)

Single Postgres instance with the `pgvector` extension. Runs in Docker.

**Tables:**

```sql
-- Financial news articles
CREATE TABLE articles (
    id          SERIAL PRIMARY KEY,
    ticker      TEXT,                    -- may be NULL for macro news
    title       TEXT NOT NULL,
    content     TEXT NOT NULL,
    source      TEXT NOT NULL,
    url         TEXT UNIQUE,
    published_at TIMESTAMPTZ,
    ingested_at  TIMESTAMPTZ DEFAULT now(),
    embedding   VECTOR(384)              -- bge-small-en-v1.5 dimension
);
CREATE INDEX ON articles USING ivfflat (embedding vector_cosine_ops) WITH (lists = 10);
-- ivfflat requires ~1000 rows to be useful; before that, a full scan is fine and fast

-- Your investment decisions
CREATE TABLE portfolio_ledger (
    id          SERIAL PRIMARY KEY,
    ticker      TEXT NOT NULL,
    name        TEXT,
    direction   TEXT NOT NULL CHECK (direction IN ('buy', 'sell')),
    amount_eur  NUMERIC(10,2) NOT NULL,
    date        DATE NOT NULL DEFAULT CURRENT_DATE,
    notes       TEXT
);

-- Tickers to watch during ingestion
CREATE TABLE watchlist (
    id      SERIAL PRIMARY KEY,
    ticker  TEXT NOT NULL UNIQUE,
    name    TEXT,
    active  BOOLEAN DEFAULT TRUE
);
```

**Starter watchlist (editable via Telegram or SQL):**

| Ticker | Name |
|---|---|
| IWDA | iShares MSCI World ETF |
| VUSA | Vanguard S&P 500 EUR |
| VEUR | Vanguard FTSE Developed Europe |
| EQQQ | Invesco Nasdaq-100 |
| SPY | S&P 500 (USD reference) |

### 5.3 Retrieval & Generation (LlamaIndex + Claude CLI)

LlamaIndex connects to Postgres/pgvector as a vector store. For each query (digest or bot message):

1. Embed the query with the same local `bge-small` model
2. Retrieve top-K relevant articles (cosine similarity, last 7 days weighted higher)
3. Also fetch portfolio ledger rows for context
4. Assemble a structured prompt
5. Call `claude -p "<prompt>"` — headless Claude Code CLI, your existing subscription
6. Return the text output

**No Anthropic API token required.** `claude -p` uses the logged-in CLI session.

### 5.4 Daily Digest (cron, 7am daily)

Generates a morning briefing:

1. Retrieve news from the last 24h relevant to watchlist tickers + macro keywords
2. Fetch current portfolio state (ledger + live prices from yFinance)
3. Call Claude via `claude -p` to write:
   - What happened in markets yesterday (2-3 bullets)
   - What's relevant to your holdings (per-position)
   - One tip for your monthly €500 allocation
   - 3 articles worth reading (with links to vault notes)
4. Write to `vault/digests/YYYY-MM-DD-digest.md`
5. Send the same content as a Telegram message to your chat ID

**Weekly Sunday extra (8am):** same flow but looks back 7 days and includes a portfolio performance table.

### 5.5 Telegram Bot (always-on process)

A `python-telegram-bot` bot that handles two modes:

**Scheduled push:**
- 7am daily: digest message (see 5.4)
- 8am Sunday: weekly summary

**Interactive commands:**

| Input | Action |
|---|---|
| Any free-form question | RAG retrieval + `claude -p` → cited answer |
| `log buy TICKER AMOUNT` | Insert into `portfolio_ledger` (direction=buy) |
| `log sell TICKER AMOUNT` | Insert into `portfolio_ledger` (direction=sell) |
| `portfolio` | Show current holdings table + total return |
| `watchlist add TICKER` | Add ticker to watchlist, active immediately next cron |
| `watchlist list` | Show current watchlist |
| `help` | Show available commands |

The bot only responds to your Telegram user ID (hardcoded in `.env`) — not publicly accessible.

### 5.6 Obsidian Vault

A plain markdown folder on the VPS at `/opt/investmind/vault/`.

**Structure:**
```
vault/
├── Portfolio.md          # auto-updated daily: current holdings + performance
├── Watchlist.md          # auto-updated: current watchlist tickers
├── digests/
│   ├── 2026-07-03-digest.md
│   ├── 2026-07-06-weekly.md
│   └── ...
└── articles/
    ├── 2026-07-03-fed-rate-pause.md
    ├── 2026-07-03-tsmc-supply.md
    └── ...
```

Digest notes link to article notes with `[[wikilinks]]` — Obsidian renders these as clickable graph connections.

### 5.7 Sync (rclone → Google Drive)

`rclone sync /opt/investmind/vault/ gdrive:InvestMind/vault/` runs hourly via cron.

Obsidian on your desktop and mobile is configured to use **Google Drive** as its remote vault location. No Obsidian plugin or server needed — just the standard Obsidian Google Drive sync (or the free rclone-backed approach with Obsidian's folder pointing to the local Drive-synced folder).

---

## 6. Deployment

**VPS requirements:** any cloud VM with 1 vCPU, 2GB RAM, 20GB disk is sufficient (Hetzner CX11 ~€4/month, DigitalOcean Basic $6/month). The embedding model runs on CPU and takes ~2s per article during ingestion — fine for a daily batch.

**`docker-compose.yml` services:**
- `postgres` — Postgres 16 with pgvector extension
- (All Python processes run on the host as cron jobs and a systemd service for the bot)

**Environment variables (`.env`, never committed):**
```
DATABASE_URL=postgresql://investmind:password@localhost:5432/investmind
FINNHUB_API_KEY=...
TELEGRAM_BOT_TOKEN=...
TELEGRAM_MY_CHAT_ID=...
VAULT_PATH=/opt/investmind/vault
```

**Cron entries:**
```cron
0 6 * * *   /opt/investmind/crons/ingest.sh   >> /var/log/investmind/ingest.log 2>&1
0 7 * * *   /opt/investmind/crons/digest.sh   >> /var/log/investmind/digest.log 2>&1
0 8 * * 0   /opt/investmind/crons/weekly.sh   >> /var/log/investmind/weekly.log 2>&1
0 * * * *   /opt/investmind/crons/sync.sh     >> /var/log/investmind/sync.log 2>&1
```

**Telegram bot:** runs as a `systemd` service (`investmind-bot.service`) — auto-restarts on crash.

---

## 7. Error Handling

| Failure | Behaviour |
|---|---|
| Finnhub/yFinance API error | Log, skip that source for today, continue with others |
| Rate limit hit | Exponential backoff (1s, 2s, 4s), max 3 retries |
| Duplicate article | Skip (URL hash dedup before insert) |
| `claude -p` fails | Retry once after 5s; if still failing, send fallback Telegram message: "Digest unavailable today — check logs" |
| Postgres connection lost | Retry with backoff; alert via Telegram if unrecoverable |
| rclone sync fails | Log error; retry next hourly run automatically |
| Telegram bot crash | systemd restarts it within 5s |

---

## 8. Project Structure

```
investmind/
├── docker-compose.yml
├── .env.example
├── pyproject.toml
├── README.md
├── db/
│   └── migrations/
│       └── 001_initial.sql
├── investmind/
│   ├── __init__.py
│   ├── config.py               # env var loading
│   ├── ingestion/
│   │   ├── fetch_finnhub.py
│   │   ├── fetch_yfinance.py
│   │   ├── fetch_rss.py
│   │   ├── embed.py
│   │   └── store.py
│   ├── digest/
│   │   ├── retrieve.py         # LlamaIndex retrieval
│   │   ├── generate.py         # claude -p invocation
│   │   └── write_vault.py      # markdown writer
│   ├── bot/
│   │   ├── main.py
│   │   ├── handlers.py
│   │   └── portfolio.py
│   └── db/
│       └── models.py           # SQLAlchemy models
├── crons/
│   ├── ingest.sh
│   ├── digest.sh
│   ├── weekly.sh
│   └── sync.sh
└── vault/                      # Obsidian vault root (gitignored)
    ├── Portfolio.md
    ├── Watchlist.md
    ├── digests/
    └── articles/
```

---

## 9. Testing

| Layer | Approach |
|---|---|
| Fetchers | Unit tests with mocked API responses (pytest + responses library) |
| Embedding | Smoke test: embed a sentence, assert vector dimension = 384 |
| Portfolio CRUD | Unit tests against a test Postgres database |
| Retrieval | Integration test: ingest 3 articles, query, assert relevant results returned |
| Digest generation | Integration test with a mock `claude -p` wrapper returning fixed text |
| Telegram bot | Manual test of each command against a test bot token |

---

## 10. Dependencies

```toml
[project]
name = "investmind"
requires-python = ">=3.11"
dependencies = [
    "finnhub-python",
    "yfinance",
    "feedparser",
    "sentence-transformers",
    "llama-index",
    "llama-index-vector-stores-postgres",
    "psycopg2-binary",
    "sqlalchemy",
    "python-telegram-bot[job-queue]",
    "python-dotenv",
    "httpx",
]

[project.optional-dependencies]
dev = ["pytest", "pytest-asyncio", "responses"]
```

---

## 11. Open Questions / Future Enhancements

- Add **FMP (Financial Modeling Prep)** free tier for income statements and DCF data once the ingestion pipeline is stable
- Consider a **weekly portfolio performance chart** image sent via Telegram (matplotlib → PNG)
- Obsidian **Graph View** of article–ticker relationships becomes useful as the vault grows
- If `claude -p` headless mode has limitations, fallback is Anthropic API with `claude-haiku-4-5` (cheapest tier, pennies/month at this volume)
