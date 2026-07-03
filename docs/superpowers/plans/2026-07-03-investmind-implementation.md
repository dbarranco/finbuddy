# InvestMind Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a self-hosted personal investment research assistant that ingests financial news daily, answers questions via Telegram, and archives everything to an Obsidian vault synced to Google Drive.

**Architecture:** A Python monorepo on a VPS: cron jobs fetch news from Finnhub/yFinance/RSS, embed it locally with `sentence-transformers`, and store it in Postgres+pgvector. A Telegram bot handles interactive Q&A (RAG retrieval + `claude -p`) and trade logging. A daily digest cron writes to the Obsidian vault and pushes the same content to Telegram.

**Tech Stack:** Python 3.11+, Postgres 16 + pgvector, sentence-transformers (bge-small-en-v1.5), Claude Code CLI (`claude -p`), python-telegram-bot 20.x, SQLAlchemy 2.x, Docker Compose, rclone.

## Global Constraints

- Python >= 3.11 (uses `X | Y` union types, `match`)
- Never commit `.env` — use `.env.example` only
- All DB access goes through SQLAlchemy `Session` — no raw `psycopg2` calls directly
- `claude -p` is the only LLM call — no Anthropic API token anywhere
- Embedding model: `BAAI/bge-small-en-v1.5` — 384-dimension vectors, CPU-only
- Vault path read from `VAULT_PATH` env var (default `/opt/investmind/vault`)
- All cron scripts log to `/var/log/investmind/` on VPS
- Bot responds only to `TELEGRAM_MY_CHAT_ID` — reject all other senders silently
- TDD: write failing test first, then implement
- Frequent commits: one commit per task minimum

---

## File Map

```
investmind/
├── docker-compose.yml
├── .env.example
├── pyproject.toml
├── db/
│   └── migrations/
│       └── 001_initial.sql
├── investmind/
│   ├── __init__.py
│   ├── config.py
│   ├── db/
│   │   ├── __init__.py
│   │   └── models.py
│   ├── ingestion/
│   │   ├── __init__.py          ← run_ingestion() orchestrator
│   │   ├── embed.py             ← embed(text) → list[float]
│   │   ├── store.py             ← store_article(), get_active_tickers()
│   │   ├── fetch_finnhub.py     ← fetch_news(ticker) → list[dict]
│   │   ├── fetch_yfinance.py    ← fetch_price_summary(ticker) → dict|None
│   │   └── fetch_rss.py         ← fetch_rss() → list[dict]
│   ├── digest/
│   │   ├── __init__.py          ← run_digest(), run_weekly()
│   │   ├── retrieve.py          ← retrieve_recent_articles(), get_portfolio_context()
│   │   ├── generate.py          ← generate_digest(), generate_answer()
│   │   └── write_vault.py       ← write_article_note(), write_digest_note(), update_portfolio_note()
│   └── bot/
│       ├── __init__.py
│       ├── main.py              ← Application entry point
│       ├── handlers.py          ← handle_message()
│       └── portfolio.py         ← log_trade(), get_portfolio(), parse_log_command()
├── crons/
│   ├── ingest.sh
│   ├── digest.sh
│   ├── weekly.sh
│   └── sync.sh
├── deploy/
│   └── investmind-bot.service
└── tests/
    ├── conftest.py
    ├── test_embed.py
    ├── test_store.py
    ├── test_fetch_finnhub.py
    ├── test_fetch_yfinance.py
    ├── test_fetch_rss.py
    ├── test_write_vault.py
    ├── test_retrieve.py
    ├── test_generate.py
    └── test_portfolio.py
```

---

### Task 1: Project scaffolding — Docker, config, DB schema, models

**Files:**
- Create: `docker-compose.yml`
- Create: `.env.example`
- Create: `pyproject.toml`
- Create: `db/migrations/001_initial.sql`
- Create: `investmind/__init__.py`
- Create: `investmind/config.py`
- Create: `investmind/db/__init__.py`
- Create: `investmind/db/models.py`
- Create: `tests/conftest.py`
- Create: `vault/Portfolio.md`, `vault/Watchlist.md`, `vault/digests/.gitkeep`, `vault/articles/.gitkeep`
- Create: `.gitignore`

**Interfaces:**
- Produces:
  - `config.DATABASE_URL: str`
  - `config.FINNHUB_API_KEY: str`
  - `config.TELEGRAM_BOT_TOKEN: str`
  - `config.TELEGRAM_MY_CHAT_ID: int`
  - `config.VAULT_PATH: str`
  - `db.models.Article` — SQLAlchemy ORM model
  - `db.models.PortfolioLedger` — SQLAlchemy ORM model
  - `db.models.Watchlist` — SQLAlchemy ORM model
  - `db.models.Base` — DeclarativeBase
  - `tests/conftest.py` — `db_engine` and `db_session` fixtures

- [ ] **Step 1: Create `.gitignore`**

```
.env
__pycache__/
*.pyc
.pytest_cache/
vault/
*.egg-info/
dist/
.venv/
```

- [ ] **Step 2: Create `docker-compose.yml`**

```yaml
services:
  postgres:
    image: pgvector/pgvector:pg16
    environment:
      POSTGRES_USER: investmind
      POSTGRES_PASSWORD: password
      POSTGRES_DB: investmind
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

- [ ] **Step 3: Create `.env.example`**

```
DATABASE_URL=postgresql://investmind:password@localhost:5432/investmind
FINNHUB_API_KEY=your_finnhub_api_key_here
TELEGRAM_BOT_TOKEN=your_telegram_bot_token_here
TELEGRAM_MY_CHAT_ID=your_telegram_user_id_here
VAULT_PATH=/opt/investmind/vault
```

- [ ] **Step 4: Create `pyproject.toml`**

```toml
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.backends.legacy:build"

[project]
name = "investmind"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
    "finnhub-python>=2.4",
    "yfinance>=0.2",
    "feedparser>=6.0",
    "sentence-transformers>=3.0",
    "pgvector>=0.3",
    "psycopg2-binary>=2.9",
    "sqlalchemy>=2.0",
    "python-telegram-bot[job-queue]>=21.0",
    "python-dotenv>=1.0",
    "httpx>=0.27",
]

[project.optional-dependencies]
dev = ["pytest>=8.0", "pytest-asyncio>=0.23", "responses>=0.25"]

[project.scripts]
investmind-ingest = "investmind.ingestion:run_ingestion"
investmind-digest = "investmind.digest:run_digest"
investmind-weekly = "investmind.digest:run_weekly"
investmind-bot = "investmind.bot.main:main"

[tool.pytest.ini_options]
asyncio_mode = "auto"
```

- [ ] **Step 5: Create `db/migrations/001_initial.sql`**

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE IF NOT EXISTS articles (
    id           SERIAL PRIMARY KEY,
    ticker       TEXT,
    title        TEXT NOT NULL,
    content      TEXT NOT NULL,
    source       TEXT NOT NULL,
    url          TEXT UNIQUE,
    published_at TIMESTAMPTZ,
    ingested_at  TIMESTAMPTZ DEFAULT now(),
    embedding    VECTOR(384)
);

CREATE INDEX IF NOT EXISTS articles_embedding_idx
    ON articles USING ivfflat (embedding vector_cosine_ops) WITH (lists = 10);

CREATE TABLE IF NOT EXISTS portfolio_ledger (
    id          SERIAL PRIMARY KEY,
    ticker      TEXT NOT NULL,
    name        TEXT,
    direction   TEXT NOT NULL CHECK (direction IN ('buy', 'sell')),
    amount_eur  NUMERIC(10,2) NOT NULL,
    date        DATE NOT NULL DEFAULT CURRENT_DATE,
    notes       TEXT
);

CREATE TABLE IF NOT EXISTS watchlist (
    id     SERIAL PRIMARY KEY,
    ticker TEXT NOT NULL UNIQUE,
    name   TEXT,
    active BOOLEAN DEFAULT TRUE
);

-- Starter watchlist
INSERT INTO watchlist (ticker, name) VALUES
    ('IWDA', 'iShares MSCI World ETF'),
    ('VUSA', 'Vanguard S&P 500 EUR'),
    ('VEUR', 'Vanguard FTSE Developed Europe'),
    ('EQQQ', 'Invesco Nasdaq-100'),
    ('SPY',  'S&P 500 USD reference')
ON CONFLICT (ticker) DO NOTHING;
```

- [ ] **Step 6: Create `investmind/__init__.py`** (empty)

```python
```

- [ ] **Step 7: Create `investmind/config.py`**

```python
import os
from dotenv import load_dotenv

load_dotenv()

DATABASE_URL: str = os.environ["DATABASE_URL"]
FINNHUB_API_KEY: str = os.environ["FINNHUB_API_KEY"]
TELEGRAM_BOT_TOKEN: str = os.environ["TELEGRAM_BOT_TOKEN"]
TELEGRAM_MY_CHAT_ID: int = int(os.environ["TELEGRAM_MY_CHAT_ID"])
VAULT_PATH: str = os.environ.get("VAULT_PATH", "/opt/investmind/vault")
```

- [ ] **Step 8: Create `investmind/db/__init__.py`** (empty)

```python
```

- [ ] **Step 9: Create `investmind/db/models.py`**

```python
from datetime import date, datetime
from sqlalchemy import Boolean, CheckConstraint, Date, DateTime, Integer, Numeric, String, Text
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column
from pgvector.sqlalchemy import Vector


class Base(DeclarativeBase):
    pass


class Article(Base):
    __tablename__ = "articles"

    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    ticker: Mapped[str | None] = mapped_column(String)
    title: Mapped[str] = mapped_column(Text, nullable=False)
    content: Mapped[str] = mapped_column(Text, nullable=False)
    source: Mapped[str] = mapped_column(Text, nullable=False)
    url: Mapped[str | None] = mapped_column(Text, unique=True)
    published_at: Mapped[datetime | None] = mapped_column(DateTime(timezone=True))
    ingested_at: Mapped[datetime | None] = mapped_column(DateTime(timezone=True))
    embedding: Mapped[list[float] | None] = mapped_column(Vector(384))


class PortfolioLedger(Base):
    __tablename__ = "portfolio_ledger"
    __table_args__ = (CheckConstraint("direction IN ('buy', 'sell')", name="direction_check"),)

    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    ticker: Mapped[str] = mapped_column(String, nullable=False)
    name: Mapped[str | None] = mapped_column(String)
    direction: Mapped[str] = mapped_column(String, nullable=False)
    amount_eur: Mapped[float] = mapped_column(Numeric(10, 2), nullable=False)
    date: Mapped[date] = mapped_column(Date, nullable=False)
    notes: Mapped[str | None] = mapped_column(Text)


class Watchlist(Base):
    __tablename__ = "watchlist"

    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    ticker: Mapped[str] = mapped_column(String, nullable=False, unique=True)
    name: Mapped[str | None] = mapped_column(String)
    active: Mapped[bool] = mapped_column(Boolean, default=True)
```

- [ ] **Step 10: Create `tests/conftest.py`**

```python
import os
import pytest
from sqlalchemy import create_engine, text
from sqlalchemy.orm import Session
from investmind.db.models import Base

TEST_DB_URL = os.environ.get(
    "TEST_DATABASE_URL",
    "postgresql://investmind:password@localhost:5432/investmind_test",
)


@pytest.fixture(scope="session")
def db_engine():
    engine = create_engine(TEST_DB_URL)
    with engine.connect() as conn:
        conn.execute(text("CREATE EXTENSION IF NOT EXISTS vector"))
        conn.commit()
    Base.metadata.create_all(engine)
    yield engine
    Base.metadata.drop_all(engine)
    engine.dispose()


@pytest.fixture
def db_session(db_engine):
    with Session(db_engine) as session:
        yield session
        session.rollback()
```

- [ ] **Step 11: Create vault skeleton**

```bash
mkdir -p vault/digests vault/articles
echo "# Portfolio\n\nNo holdings recorded yet." > vault/Portfolio.md
echo "# Watchlist\n\nNo tickers added yet." > vault/Watchlist.md
touch vault/digests/.gitkeep vault/articles/.gitkeep
```

- [ ] **Step 12: Start Postgres and apply migration**

```bash
docker compose up -d
# wait 5s for postgres to be ready
sleep 5
psql postgresql://investmind:password@localhost:5432/investmind -f db/migrations/001_initial.sql
```

Expected: migration applies without errors, tables created.

- [ ] **Step 13: Create test database**

```bash
psql postgresql://investmind:password@localhost:5432/postgres \
  -c "CREATE DATABASE investmind_test;"
psql postgresql://investmind:password@localhost:5432/investmind_test \
  -f db/migrations/001_initial.sql
```

- [ ] **Step 14: Install package in dev mode**

```bash
pip install -e ".[dev]"
```

- [ ] **Step 15: Verify conftest works**

```bash
pytest tests/conftest.py --collect-only
```

Expected: no errors, 0 tests collected (fixtures only).

- [ ] **Step 16: Commit**

```bash
git add docker-compose.yml .env.example pyproject.toml .gitignore \
        db/ investmind/__init__.py investmind/config.py \
        investmind/db/ tests/conftest.py vault/
git commit -m "feat: project scaffolding, DB schema, SQLAlchemy models"
```

---

### Task 2: Embedding module

**Files:**
- Create: `investmind/ingestion/__init__.py`
- Create: `investmind/ingestion/embed.py`
- Create: `tests/test_embed.py`

**Interfaces:**
- Consumes: nothing
- Produces:
  - `embed(text: str) -> list[float]` — returns 384-dim normalized embedding

- [ ] **Step 1: Write the failing test**

```python
# tests/test_embed.py
import math
from investmind.ingestion.embed import embed


def test_embed_returns_correct_dimension():
    result = embed("TSMC reported strong Q2 earnings.")
    assert isinstance(result, list)
    assert len(result) == 384


def test_embed_returns_floats():
    result = embed("test")
    assert all(isinstance(x, float) for x in result)


def test_embed_is_normalized():
    result = embed("normalized vector test")
    magnitude = math.sqrt(sum(x ** 2 for x in result))
    assert abs(magnitude - 1.0) < 0.01
```

- [ ] **Step 2: Run test to verify it fails**

```bash
pytest tests/test_embed.py -v
```

Expected: `ImportError: cannot import name 'embed'`

- [ ] **Step 3: Create `investmind/ingestion/__init__.py`** (empty for now)

```python
```

- [ ] **Step 4: Create `investmind/ingestion/embed.py`**

```python
from sentence_transformers import SentenceTransformer

_model: SentenceTransformer | None = None


def _get_model() -> SentenceTransformer:
    global _model
    if _model is None:
        _model = SentenceTransformer("BAAI/bge-small-en-v1.5")
    return _model


def embed(text: str) -> list[float]:
    """Return a 384-dim L2-normalized embedding for text."""
    model = _get_model()
    vector = model.encode(text, normalize_embeddings=True)
    return vector.tolist()
```

- [ ] **Step 5: Run tests to verify they pass**

```bash
pytest tests/test_embed.py -v
```

Expected: 3 tests PASS. (First run downloads the model ~130MB — normal.)

- [ ] **Step 6: Commit**

```bash
git add investmind/ingestion/ tests/test_embed.py
git commit -m "feat: local embedding module (bge-small-en-v1.5)"
```

---

### Task 3: DB store layer

**Files:**
- Create: `investmind/ingestion/store.py`
- Create: `tests/test_store.py`

**Interfaces:**
- Consumes:
  - `embed(text: str) -> list[float]` from `investmind.ingestion.embed`
  - `Article`, `Watchlist` from `investmind.db.models`
  - `DATABASE_URL` from `investmind.config`
- Produces:
  - `store_article(ticker, title, content, source, url, published_at, engine) -> bool`
  - `get_active_tickers(engine) -> list[str]`
  - `get_engine() -> Engine`

- [ ] **Step 1: Write the failing tests**

```python
# tests/test_store.py
import pytest
from datetime import datetime, timezone
from investmind.db.models import Watchlist
from investmind.ingestion.store import store_article, get_active_tickers


def test_store_new_article_returns_true(db_engine):
    stored = store_article(
        ticker="IWDA",
        title="MSCI World hits record",
        content="The MSCI World ETF hit a record high on Friday.",
        source="Reuters",
        url="https://reuters.com/msci-world-record-unique",
        published_at=datetime.now(timezone.utc),
        engine=db_engine,
    )
    assert stored is True


def test_store_duplicate_returns_false(db_engine):
    url = "https://example.com/duplicate-article-xyz"
    store_article(ticker=None, title="Dup", content="Content", source="test",
                  url=url, engine=db_engine)
    result = store_article(ticker=None, title="Dup", content="Content", source="test",
                           url=url, engine=db_engine)
    assert result is False


def test_store_article_without_url_always_stores(db_engine):
    stored = store_article(
        ticker="VUSA",
        title="VUSA price summary",
        content="VUSA closed at 90.00, up 0.5%.",
        source="yfinance",
        url=None,
        engine=db_engine,
    )
    assert stored is True


def test_get_active_tickers_filters_inactive(db_engine, db_session):
    db_session.add(Watchlist(ticker="TESTACT", name="Active", active=True))
    db_session.add(Watchlist(ticker="TESTINACT", name="Inactive", active=False))
    db_session.commit()
    tickers = get_active_tickers(engine=db_engine)
    assert "TESTACT" in tickers
    assert "TESTINACT" not in tickers
```

- [ ] **Step 2: Run to verify failure**

```bash
pytest tests/test_store.py -v
```

Expected: `ImportError: cannot import name 'store_article'`

- [ ] **Step 3: Create `investmind/ingestion/store.py`**

```python
import logging
from datetime import datetime, timezone
from sqlalchemy import Engine, create_engine, select
from sqlalchemy.orm import Session
from investmind import config
from investmind.db.models import Article, Watchlist
from investmind.ingestion.embed import embed

logger = logging.getLogger(__name__)

_engine: Engine | None = None


def get_engine() -> Engine:
    global _engine
    if _engine is None:
        _engine = create_engine(config.DATABASE_URL)
    return _engine


def store_article(
    ticker: str | None,
    title: str,
    content: str,
    source: str,
    url: str | None = None,
    published_at: datetime | None = None,
    engine: Engine | None = None,
) -> bool:
    """Store article with embedding. Returns True if stored, False if duplicate."""
    eng = engine or get_engine()
    with Session(eng) as session:
        if url:
            existing = session.execute(
                select(Article).where(Article.url == url)
            ).first()
            if existing:
                logger.debug("Skipping duplicate: %s", url)
                return False
        vector = embed(f"{title}\n\n{content}")
        article = Article(
            ticker=ticker,
            title=title,
            content=content,
            source=source,
            url=url,
            published_at=published_at,
            ingested_at=datetime.now(timezone.utc),
            embedding=vector,
        )
        session.add(article)
        session.commit()
        return True


def get_active_tickers(engine: Engine | None = None) -> list[str]:
    """Return ticker symbols from watchlist where active=True."""
    eng = engine or get_engine()
    with Session(eng) as session:
        rows = session.execute(
            select(Watchlist.ticker).where(Watchlist.active.is_(True))
        ).all()
        return [r[0] for r in rows]
```

- [ ] **Step 4: Run tests to verify they pass**

```bash
pytest tests/test_store.py -v
```

Expected: 4 tests PASS.

- [ ] **Step 5: Commit**

```bash
git add investmind/ingestion/store.py tests/test_store.py
git commit -m "feat: article store layer with dedup and pgvector embedding"
```

---

### Task 4: Finnhub fetcher

**Files:**
- Create: `investmind/ingestion/fetch_finnhub.py`
- Create: `tests/test_fetch_finnhub.py`

**Interfaces:**
- Consumes: `FINNHUB_API_KEY` from `investmind.config`
- Produces:
  - `fetch_news(ticker: str, days_back: int = 1) -> list[dict]`
  - Each dict: `{ticker, title, content, source, url, published_at}`

- [ ] **Step 1: Write the failing tests**

```python
# tests/test_fetch_finnhub.py
from datetime import datetime, timezone
from unittest.mock import MagicMock, patch
from investmind.ingestion.fetch_finnhub import fetch_news

MOCK_NEWS = [
    {
        "headline": "TSMC Reports Record Q2 Earnings",
        "summary": "TSMC reported record Q2 earnings beating estimates.",
        "source": "Reuters",
        "url": "https://reuters.com/tsmc-q2-2026",
        "datetime": int(datetime(2026, 7, 3, 8, 0, 0, tzinfo=timezone.utc).timestamp()),
    }
]


def test_fetch_news_returns_formatted_articles():
    with patch("finnhub.Client") as MockClient:
        MockClient.return_value.company_news.return_value = MOCK_NEWS
        results = fetch_news("TSM")
    assert len(results) == 1
    r = results[0]
    assert r["ticker"] == "TSM"
    assert r["title"] == "TSMC Reports Record Q2 Earnings"
    assert r["content"] == "TSMC reported record Q2 earnings beating estimates."
    assert r["url"] == "https://reuters.com/tsmc-q2-2026"
    assert isinstance(r["published_at"], datetime)


def test_fetch_news_returns_empty_on_api_error():
    with patch("finnhub.Client") as MockClient:
        MockClient.return_value.company_news.side_effect = Exception("rate limit")
        results = fetch_news("TSM")
    assert results == []


def test_fetch_news_skips_entries_without_url():
    news_no_url = [{"headline": "Test", "summary": "Summary", "source": "s",
                    "url": "", "datetime": 1000}]
    with patch("finnhub.Client") as MockClient:
        MockClient.return_value.company_news.return_value = news_no_url
        results = fetch_news("TSM")
    assert results == []
```

- [ ] **Step 2: Run to verify failure**

```bash
pytest tests/test_fetch_finnhub.py -v
```

Expected: `ImportError: cannot import name 'fetch_news'`

- [ ] **Step 3: Create `investmind/ingestion/fetch_finnhub.py`**

```python
import logging
import time
from datetime import datetime, timedelta, timezone
import finnhub
from investmind import config

logger = logging.getLogger(__name__)
_BACKOFF = [1, 2, 4]


def fetch_news(ticker: str, days_back: int = 1) -> list[dict]:
    """Fetch Finnhub news for ticker. Returns [] on failure — never raises."""
    client = finnhub.Client(api_key=config.FINNHUB_API_KEY)
    now = datetime.now(timezone.utc)
    from_str = (now - timedelta(days=days_back)).strftime("%Y-%m-%d")
    to_str = now.strftime("%Y-%m-%d")

    for attempt, wait in enumerate([0] + _BACKOFF):
        if wait:
            time.sleep(wait)
        try:
            news = client.company_news(ticker, _from=from_str, to=to_str)
            return [
                {
                    "ticker": ticker,
                    "title": n["headline"],
                    "content": n.get("summary") or n["headline"],
                    "source": n.get("source", "finnhub"),
                    "url": n["url"],
                    "published_at": datetime.fromtimestamp(n["datetime"], tz=timezone.utc),
                }
                for n in news
                if n.get("url") and n.get("headline")
            ]
        except Exception as exc:
            if attempt == len(_BACKOFF):
                logger.error("Finnhub failed for %s after retries: %s", ticker, exc)
                return []
            logger.warning("Finnhub attempt %d for %s: %s", attempt + 1, ticker, exc)
    return []
```

- [ ] **Step 4: Run tests to verify they pass**

```bash
pytest tests/test_fetch_finnhub.py -v
```

Expected: 3 tests PASS.

- [ ] **Step 5: Commit**

```bash
git add investmind/ingestion/fetch_finnhub.py tests/test_fetch_finnhub.py
git commit -m "feat: Finnhub news fetcher with retry backoff"
```

---

### Task 5: yFinance fetcher

**Files:**
- Create: `investmind/ingestion/fetch_yfinance.py`
- Create: `tests/test_fetch_yfinance.py`

**Interfaces:**
- Consumes: nothing from project
- Produces:
  - `fetch_price_summary(ticker: str) -> dict | None`
  - Dict: `{ticker, title, content, source, url, published_at}`

- [ ] **Step 1: Write the failing tests**

```python
# tests/test_fetch_yfinance.py
from unittest.mock import MagicMock, patch
import pandas as pd
from investmind.ingestion.fetch_yfinance import fetch_price_summary


def _mock_ticker(last_price: float, prev_close: float) -> MagicMock:
    mock = MagicMock()
    mock.history.return_value = pd.DataFrame(
        {"Close": [prev_close, last_price]},
        index=pd.date_range("2026-07-02", periods=2, freq="D"),
    )
    mock.fast_info.last_price = last_price
    return mock


def test_fetch_price_summary_returns_dict():
    with patch("yfinance.Ticker", return_value=_mock_ticker(102.0, 100.0)):
        result = fetch_price_summary("IWDA")
    assert result is not None
    assert result["ticker"] == "IWDA"
    assert result["source"] == "yfinance"
    assert "2.00%" in result["content"]
    assert "up" in result["content"]


def test_fetch_price_summary_down_day():
    with patch("yfinance.Ticker", return_value=_mock_ticker(98.0, 100.0)):
        result = fetch_price_summary("IWDA")
    assert result is not None
    assert "down" in result["content"]
    assert "2.00%" in result["content"]


def test_fetch_price_summary_returns_none_on_error():
    with patch("yfinance.Ticker", side_effect=Exception("network error")):
        result = fetch_price_summary("IWDA")
    assert result is None


def test_fetch_price_summary_returns_none_on_empty_history():
    mock = MagicMock()
    mock.history.return_value = pd.DataFrame()
    with patch("yfinance.Ticker", return_value=mock):
        result = fetch_price_summary("IWDA")
    assert result is None
```

- [ ] **Step 2: Run to verify failure**

```bash
pytest tests/test_fetch_yfinance.py -v
```

Expected: `ImportError: cannot import name 'fetch_price_summary'`

- [ ] **Step 3: Create `investmind/ingestion/fetch_yfinance.py`**

```python
import logging
from datetime import datetime, timezone
import yfinance as yf

logger = logging.getLogger(__name__)


def fetch_price_summary(ticker: str) -> dict | None:
    """Return a price summary dict for ticker, or None on failure."""
    try:
        t = yf.Ticker(ticker)
        hist = t.history(period="2d")
        if hist.empty or len(hist) < 2:
            return None
        last_price: float = t.fast_info.last_price
        prev_close: float = float(hist["Close"].iloc[-2])
        change_pct = ((last_price - prev_close) / prev_close) * 100
        direction = "up" if change_pct >= 0 else "down"
        content = (
            f"{ticker} closed at {last_price:.2f}, "
            f"{direction} {abs(change_pct):.2f}% "
            f"from the previous close of {prev_close:.2f}."
        )
        return {
            "ticker": ticker,
            "title": f"{ticker} daily price summary",
            "content": content,
            "source": "yfinance",
            "url": f"https://finance.yahoo.com/quote/{ticker}",
            "published_at": datetime.now(timezone.utc),
        }
    except Exception as exc:
        logger.error("yFinance failed for %s: %s", ticker, exc)
        return None
```

- [ ] **Step 4: Run tests to verify they pass**

```bash
pytest tests/test_fetch_yfinance.py -v
```

Expected: 4 tests PASS.

- [ ] **Step 5: Commit**

```bash
git add investmind/ingestion/fetch_yfinance.py tests/test_fetch_yfinance.py
git commit -m "feat: yFinance daily price summary fetcher"
```

---

### Task 6: RSS fetcher

**Files:**
- Create: `investmind/ingestion/fetch_rss.py`
- Create: `tests/test_fetch_rss.py`

**Interfaces:**
- Consumes: nothing from project
- Produces:
  - `fetch_rss(max_per_feed: int = 10) -> list[dict]`
  - Each dict: `{ticker: None, title, content, source, url, published_at}`

- [ ] **Step 1: Write the failing tests**

```python
# tests/test_fetch_rss.py
from unittest.mock import MagicMock, patch
from investmind.ingestion.fetch_rss import fetch_rss


def _make_entry(title: str, summary: str, link: str, published: str) -> MagicMock:
    entry = MagicMock()
    entry.title = title
    entry.get = lambda k, default=None: {
        "summary": summary, "title": title, "link": link
    }.get(k, default)
    entry.link = link
    entry.published = published
    return entry


def _make_feed(entries: list) -> MagicMock:
    feed = MagicMock()
    feed.entries = entries
    return feed


def test_fetch_rss_returns_articles():
    entry = _make_entry(
        title="ECB holds rates",
        summary="The ECB held rates steady.",
        link="https://ecb.europa.eu/rate-hold",
        published="Thu, 03 Jul 2026 08:00:00 +0000",
    )
    with patch("feedparser.parse", return_value=_make_feed([entry])):
        results = fetch_rss()
    assert len(results) >= 1
    assert results[0]["title"] == "ECB holds rates"
    assert results[0]["ticker"] is None
    assert results[0]["url"] == "https://ecb.europa.eu/rate-hold"


def test_fetch_rss_skips_entries_without_link():
    entry = _make_entry("Title", "Summary", "", "Thu, 03 Jul 2026 08:00:00 +0000")
    with patch("feedparser.parse", return_value=_make_feed([entry])):
        results = fetch_rss()
    assert all(r["url"] != "" for r in results)


def test_fetch_rss_continues_on_feed_error():
    def side_effect(url):
        if "reuters" in url:
            raise Exception("network error")
        return _make_feed([])
    with patch("feedparser.parse", side_effect=side_effect):
        results = fetch_rss()
    assert isinstance(results, list)
```

- [ ] **Step 2: Run to verify failure**

```bash
pytest tests/test_fetch_rss.py -v
```

Expected: `ImportError: cannot import name 'fetch_rss'`

- [ ] **Step 3: Create `investmind/ingestion/fetch_rss.py`**

```python
import logging
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
import feedparser

logger = logging.getLogger(__name__)

RSS_FEEDS: list[tuple[str, str]] = [
    ("Reuters Business", "https://feeds.reuters.com/reuters/businessNews"),
    ("FT Markets", "https://www.ft.com/rss/home/uk"),
    ("ECB Press", "https://www.ecb.europa.eu/rss/press.html"),
]


def _parse_date(entry) -> datetime:
    if hasattr(entry, "published") and entry.published:
        try:
            return parsedate_to_datetime(entry.published).astimezone(timezone.utc)
        except Exception:
            pass
    return datetime.now(timezone.utc)


def fetch_rss(max_per_feed: int = 10) -> list[dict]:
    """Fetch articles from all curated RSS feeds. Never raises."""
    articles: list[dict] = []
    for name, url in RSS_FEEDS:
        try:
            feed = feedparser.parse(url)
            for entry in feed.entries[:max_per_feed]:
                link = entry.get("link", "")
                if not link:
                    continue
                articles.append({
                    "ticker": None,
                    "title": entry.get("title", ""),
                    "content": entry.get("summary", entry.get("title", "")),
                    "source": name,
                    "url": link,
                    "published_at": _parse_date(entry),
                })
        except Exception as exc:
            logger.error("RSS failed for %s: %s", name, exc)
    return articles
```

- [ ] **Step 4: Run tests to verify they pass**

```bash
pytest tests/test_fetch_rss.py -v
```

Expected: 3 tests PASS.

- [ ] **Step 5: Commit**

```bash
git add investmind/ingestion/fetch_rss.py tests/test_fetch_rss.py
git commit -m "feat: RSS feed fetcher (Reuters, FT, ECB)"
```

---

### Task 7: Vault writer

**Files:**
- Create: `investmind/digest/__init__.py`
- Create: `investmind/digest/write_vault.py`
- Create: `tests/test_write_vault.py`

**Interfaces:**
- Consumes: `VAULT_PATH` from `investmind.config`
- Produces:
  - `write_article_note(article: dict) -> Path`
  - `write_digest_note(date_str: str, content: str) -> Path`
  - `write_weekly_note(date_str: str, content: str) -> Path`
  - `update_portfolio_note(portfolio: list[dict]) -> Path`

- [ ] **Step 1: Write the failing tests**

```python
# tests/test_write_vault.py
import pytest
from datetime import datetime, timezone
from pathlib import Path
import investmind.digest.write_vault as wv


@pytest.fixture(autouse=True)
def patch_vault(tmp_path, monkeypatch):
    monkeypatch.setattr(wv, "VAULT_PATH", str(tmp_path))


def test_write_article_note_creates_file():
    article = {
        "ticker": "IWDA",
        "title": "IWDA hits all-time high",
        "content": "Strong US market drives MSCI World to record.",
        "source": "Reuters",
        "url": "https://reuters.com/iwda-high",
        "published_at": datetime(2026, 7, 3, 9, 0, tzinfo=timezone.utc),
    }
    path = wv.write_article_note(article)
    assert path.exists()
    text = path.read_text()
    assert "IWDA hits all-time high" in text
    assert "Reuters" in text
    assert path.name.startswith("2026-07-03")


def test_write_article_note_slug_is_url_safe():
    article = {
        "ticker": None,
        "title": "ECB: Rates on Hold — What's Next?",
        "content": "The ECB held rates.",
        "source": "ECB",
        "url": "https://ecb.europa.eu/rates",
        "published_at": datetime(2026, 7, 3, tzinfo=timezone.utc),
    }
    path = wv.write_article_note(article)
    assert " " not in path.name
    assert ":" not in path.name


def test_write_digest_note_creates_file():
    path = wv.write_digest_note("2026-07-03", "## Market Overview\n- Markets rose 1%")
    assert path.exists()
    assert path.name == "2026-07-03-digest.md"
    assert "Market Overview" in path.read_text()


def test_write_weekly_note_creates_file():
    path = wv.write_weekly_note("2026-07-06", "## Weekly Summary\n- Good week")
    assert path.exists()
    assert path.name == "2026-07-06-weekly.md"


def test_update_portfolio_note_with_holdings():
    portfolio = [
        {"ticker": "IWDA", "direction": "buy", "amount_eur": 200.0,
         "date": "2026-07-01", "notes": None},
    ]
    path = wv.update_portfolio_note(portfolio)
    assert path.exists()
    text = path.read_text()
    assert "IWDA" in text
    assert "200.00" in text


def test_update_portfolio_note_empty():
    path = wv.update_portfolio_note([])
    assert "No holdings" in path.read_text()
```

- [ ] **Step 2: Run to verify failure**

```bash
pytest tests/test_write_vault.py -v
```

Expected: `ImportError`

- [ ] **Step 3: Create `investmind/digest/__init__.py`** (empty for now)

```python
```

- [ ] **Step 4: Create `investmind/digest/write_vault.py`**

```python
import logging
import re
from datetime import datetime, timezone
from pathlib import Path
from investmind import config

logger = logging.getLogger(__name__)

VAULT_PATH: str = config.VAULT_PATH


def _slug(title: str) -> str:
    return re.sub(r"[^a-z0-9]+", "-", title.lower()).strip("-")[:60]


def _resolve_date(published_at) -> datetime:
    if isinstance(published_at, datetime):
        return published_at
    if isinstance(published_at, str) and published_at:
        try:
            return datetime.fromisoformat(published_at)
        except ValueError:
            pass
    return datetime.now(timezone.utc)


def write_article_note(article: dict) -> Path:
    """Write article as markdown note. Returns the path created."""
    dt = _resolve_date(article.get("published_at"))
    date_str = dt.strftime("%Y-%m-%d")
    slug = _slug(article["title"])
    path = Path(VAULT_PATH) / "articles" / f"{date_str}-{slug}.md"
    path.parent.mkdir(parents=True, exist_ok=True)
    ticker_line = f"**Ticker:** {article['ticker']}\n" if article.get("ticker") else ""
    path.write_text(
        f"# {article['title']}\n\n"
        f"{ticker_line}"
        f"**Source:** {article['source']}\n"
        f"**URL:** {article.get('url', '')}\n"
        f"**Published:** {dt.strftime('%Y-%m-%d %H:%M UTC')}\n\n"
        f"---\n\n"
        f"{article['content']}\n",
        encoding="utf-8",
    )
    return path


def write_digest_note(date_str: str, content: str) -> Path:
    path = Path(VAULT_PATH) / "digests" / f"{date_str}-digest.md"
    path.parent.mkdir(parents=True, exist_ok=True)
    path.write_text(f"# Daily Digest — {date_str}\n\n{content}\n", encoding="utf-8")
    return path


def write_weekly_note(date_str: str, content: str) -> Path:
    path = Path(VAULT_PATH) / "digests" / f"{date_str}-weekly.md"
    path.parent.mkdir(parents=True, exist_ok=True)
    path.write_text(f"# Weekly Summary — {date_str}\n\n{content}\n", encoding="utf-8")
    return path


def update_portfolio_note(portfolio: list[dict]) -> Path:
    path = Path(VAULT_PATH) / "Portfolio.md"
    path.parent.mkdir(parents=True, exist_ok=True)
    updated = datetime.now(timezone.utc).strftime("%Y-%m-%d %H:%M UTC")
    lines = [f"# Portfolio\n\n*Updated: {updated}*\n\n"]
    if not portfolio:
        lines.append("No holdings recorded yet.\n")
    else:
        lines.append("| Ticker | Direction | Amount (€) | Date | Notes |\n")
        lines.append("|---|---|---|---|---|\n")
        for r in portfolio:
            notes = r.get("notes") or ""
            lines.append(
                f"| {r['ticker']} | {r['direction']} | "
                f"{float(r['amount_eur']):.2f} | {r['date']} | {notes} |\n"
            )
    path.write_text("".join(lines), encoding="utf-8")
    return path
```

- [ ] **Step 5: Run tests to verify they pass**

```bash
pytest tests/test_write_vault.py -v
```

Expected: 6 tests PASS.

- [ ] **Step 6: Commit**

```bash
git add investmind/digest/__init__.py investmind/digest/write_vault.py tests/test_write_vault.py
git commit -m "feat: vault markdown writer (articles, digests, portfolio note)"
```

---

### Task 8: RAG retrieval

**Files:**
- Create: `investmind/digest/retrieve.py`
- Create: `tests/test_retrieve.py`

**Interfaces:**
- Consumes:
  - `embed(text) -> list[float]` from `investmind.ingestion.embed`
  - `Article`, `PortfolioLedger` from `investmind.db.models`
  - `DATABASE_URL` from `investmind.config`
- Produces:
  - `retrieve_recent_articles(query: str, days: int = 7, top_k: int = 10, engine=None) -> list[dict]`
  - `get_portfolio_context(engine=None) -> list[dict]`

- [ ] **Step 1: Write the failing tests**

```python
# tests/test_retrieve.py
import pytest
from datetime import datetime, date, timezone
from investmind.db.models import Article, PortfolioLedger
from investmind.ingestion.embed import embed
from investmind.digest.retrieve import retrieve_recent_articles, get_portfolio_context


def test_retrieve_recent_articles_returns_relevant(db_engine, db_session):
    article = Article(
        ticker="IWDA",
        title="MSCI World ETF reaches record high",
        content="The MSCI World ETF hit an all-time high driven by US tech gains.",
        source="Reuters",
        url="https://reuters.com/msci-record-retrieve-test",
        published_at=datetime.now(timezone.utc),
        ingested_at=datetime.now(timezone.utc),
        embedding=embed("MSCI World ETF reaches record high"),
    )
    db_session.add(article)
    db_session.commit()

    results = retrieve_recent_articles(
        "IWDA MSCI World ETF performance", engine=db_engine
    )
    assert len(results) >= 1
    titles = [r["title"] for r in results]
    assert any("MSCI" in t or "IWDA" in t for t in titles)


def test_retrieve_returns_list_of_dicts(db_engine):
    results = retrieve_recent_articles("general market news", engine=db_engine)
    assert isinstance(results, list)
    for r in results:
        assert "title" in r
        assert "content" in r
        assert "source" in r


def test_get_portfolio_context_returns_ledger_rows(db_engine, db_session):
    db_session.add(PortfolioLedger(
        ticker="VUSA", direction="buy", amount_eur=300.0, date=date.today()
    ))
    db_session.commit()
    result = get_portfolio_context(engine=db_engine)
    assert isinstance(result, list)
    assert any(r["ticker"] == "VUSA" for r in result)


def test_get_portfolio_context_empty(db_engine):
    result = get_portfolio_context(engine=db_engine)
    assert isinstance(result, list)
```

- [ ] **Step 2: Run to verify failure**

```bash
pytest tests/test_retrieve.py -v
```

Expected: `ImportError`

- [ ] **Step 3: Create `investmind/digest/retrieve.py`**

```python
import logging
from datetime import datetime, timedelta, timezone
from sqlalchemy import Engine, select, text
from sqlalchemy.orm import Session
from investmind import config
from investmind.db.models import Article, PortfolioLedger
from investmind.ingestion.embed import embed
from investmind.ingestion.store import get_engine

logger = logging.getLogger(__name__)


def retrieve_recent_articles(
    query: str,
    days: int = 7,
    top_k: int = 10,
    engine: Engine | None = None,
) -> list[dict]:
    """Return top-K articles most similar to query, from the last `days` days."""
    eng = engine or get_engine()
    query_vec = embed(query)
    since = datetime.now(timezone.utc) - timedelta(days=days)

    with Session(eng) as session:
        rows = session.execute(
            text("""
                SELECT title, content, source, url, published_at, ticker,
                       1 - (embedding <=> CAST(:vec AS vector)) AS similarity
                FROM articles
                WHERE ingested_at >= :since
                  AND embedding IS NOT NULL
                ORDER BY embedding <=> CAST(:vec AS vector)
                LIMIT :k
            """),
            {"vec": str(query_vec), "since": since, "k": top_k},
        ).mappings().all()
        return [dict(r) for r in rows]


def get_portfolio_context(engine: Engine | None = None) -> list[dict]:
    """Return all portfolio ledger rows as plain dicts."""
    eng = engine or get_engine()
    with Session(eng) as session:
        rows = session.execute(
            select(PortfolioLedger).order_by(PortfolioLedger.date)
        ).scalars().all()
        return [
            {
                "ticker": r.ticker,
                "name": r.name,
                "direction": r.direction,
                "amount_eur": float(r.amount_eur),
                "date": r.date.isoformat(),
                "notes": r.notes,
            }
            for r in rows
        ]
```

- [ ] **Step 4: Run tests to verify they pass**

```bash
pytest tests/test_retrieve.py -v
```

Expected: 4 tests PASS.

- [ ] **Step 5: Commit**

```bash
git add investmind/digest/retrieve.py tests/test_retrieve.py
git commit -m "feat: pgvector RAG retrieval with portfolio context"
```

---

### Task 9: Claude CLI generation

**Files:**
- Create: `investmind/digest/generate.py`
- Create: `tests/test_generate.py`

**Interfaces:**
- Consumes: nothing from project
- Produces:
  - `generate_digest(portfolio: list[dict], articles: list[dict]) -> str`
  - `generate_answer(question: str, portfolio: list[dict], articles: list[dict]) -> str`

- [ ] **Step 1: Write the failing tests**

```python
# tests/test_generate.py
import pytest
from unittest.mock import patch, MagicMock
from investmind.digest.generate import generate_digest, generate_answer

PORTFOLIO = [
    {"ticker": "IWDA", "direction": "buy", "amount_eur": 200.0,
     "date": "2026-07-01", "name": None, "notes": None}
]
ARTICLES = [
    {"title": "Markets rise on Fed pause", "content": "Markets rose 1% on the Fed decision.",
     "source": "Reuters", "url": "https://reuters.com/1", "published_at": "2026-07-03",
     "ticker": None}
]


def _mock_run(stdout: str, returncode: int = 0):
    m = MagicMock()
    m.returncode = returncode
    m.stdout = stdout
    m.stderr = ""
    return m


def test_generate_digest_returns_claude_output():
    with patch("subprocess.run", return_value=_mock_run("## Market Overview\n- Markets rose")):
        result = generate_digest(PORTFOLIO, ARTICLES)
    assert "Market Overview" in result


def test_generate_digest_passes_prompt_to_claude():
    with patch("subprocess.run", return_value=_mock_run("ok")) as mock_run:
        generate_digest(PORTFOLIO, ARTICLES)
    args = mock_run.call_args[0][0]
    assert args == ["claude", "-p", mock_run.call_args[0][0][2]]
    assert "IWDA" in args[2]
    assert "Markets rise" in args[2]


def test_generate_answer_returns_claude_output():
    with patch("subprocess.run", return_value=_mock_run("IWDA is performing well.")):
        result = generate_answer("How is IWDA doing?", PORTFOLIO, ARTICLES)
    assert "IWDA" in result


def test_generate_digest_retries_once_on_failure():
    responses = [_mock_run("", returncode=1), _mock_run("recovered ok")]
    with patch("subprocess.run", side_effect=responses) as mock_run:
        with patch("time.sleep"):
            result = generate_digest(PORTFOLIO, ARTICLES)
    assert result == "recovered ok"
    assert mock_run.call_count == 2


def test_generate_digest_raises_after_two_failures():
    with patch("subprocess.run", return_value=_mock_run("", returncode=1)):
        with patch("time.sleep"):
            with pytest.raises(RuntimeError):
                generate_digest(PORTFOLIO, ARTICLES)
```

- [ ] **Step 2: Run to verify failure**

```bash
pytest tests/test_generate.py -v
```

Expected: `ImportError`

- [ ] **Step 3: Create `investmind/digest/generate.py`**

```python
import logging
import subprocess
import time

logger = logging.getLogger(__name__)

_DIGEST_TEMPLATE = """\
You are a personal investment research assistant. Based on the financial news and portfolio data below, write a concise morning digest.

## Portfolio Holdings
{portfolio}

## Recent News
{articles}

## Required format (keep under 400 words, be factual, cite sources):
**Market Overview** — 2-3 bullet points on what happened in markets
**Your Holdings** — one sentence per holding on relevant news or price movement
**Monthly Allocation Tip** — one actionable tip for the investor's next €500 monthly investment
**Worth Reading** — 3 article titles with Obsidian wikilink format [[YYYY-MM-DD-slug]]

Do not give financial advice — this is personal research only.
"""

_QUERY_TEMPLATE = """\
You are a personal investment research assistant. Answer the question using the context provided.

## Portfolio Holdings
{portfolio}

## Relevant News
{articles}

## Question
{question}

Answer in 2-4 paragraphs. Be factual, cite specific articles. Do not give financial advice — this is personal research only.
"""


def _format_portfolio(portfolio: list[dict]) -> str:
    if not portfolio:
        return "No holdings recorded yet."
    rows = ["| Ticker | Direction | Amount (€) | Date |", "|---|---|---|---|"]
    for r in portfolio:
        rows.append(f"| {r['ticker']} | {r['direction']} | {float(r['amount_eur']):.2f} | {r['date']} |")
    return "\n".join(rows)


def _format_articles(articles: list[dict]) -> str:
    if not articles:
        return "No recent articles available."
    parts = []
    for a in articles:
        parts.append(
            f"**{a['title']}** ({a.get('source', '')}, {a.get('published_at', '')})\n"
            f"{a['content']}\nURL: {a.get('url', '')}"
        )
    return "\n\n---\n\n".join(parts)


def _call_claude(prompt: str) -> str:
    """Call claude -p. Retries once on failure. Raises RuntimeError after two failures."""
    for attempt in range(2):
        result = subprocess.run(
            ["claude", "-p", prompt],
            capture_output=True,
            text=True,
            timeout=120,
        )
        if result.returncode == 0:
            return result.stdout.strip()
        if attempt == 0:
            logger.warning("claude -p failed (attempt 1): %s — retrying in 5s", result.stderr.strip())
            time.sleep(5)
        else:
            raise RuntimeError(f"claude -p failed after retry: {result.stderr.strip()}")
    raise RuntimeError("unreachable")


def generate_digest(portfolio: list[dict], articles: list[dict]) -> str:
    prompt = _DIGEST_TEMPLATE.format(
        portfolio=_format_portfolio(portfolio),
        articles=_format_articles(articles),
    )
    return _call_claude(prompt)


def generate_answer(question: str, portfolio: list[dict], articles: list[dict]) -> str:
    prompt = _QUERY_TEMPLATE.format(
        portfolio=_format_portfolio(portfolio),
        articles=_format_articles(articles),
        question=question,
    )
    return _call_claude(prompt)
```

- [ ] **Step 4: Run tests to verify they pass**

```bash
pytest tests/test_generate.py -v
```

Expected: 5 tests PASS.

- [ ] **Step 5: Commit**

```bash
git add investmind/digest/generate.py tests/test_generate.py
git commit -m "feat: claude -p generation with retry (digest + Q&A)"
```

---

### Task 10: Digest orchestrator + cron scripts

**Files:**
- Modify: `investmind/digest/__init__.py`
- Create: `crons/ingest.sh`
- Create: `crons/digest.sh`
- Create: `crons/weekly.sh`
- Create: `crons/sync.sh`

**Interfaces:**
- Consumes:
  - `retrieve_recent_articles(query, days, engine) -> list[dict]`
  - `get_portfolio_context(engine) -> list[dict]`
  - `generate_digest(portfolio, articles) -> str`
  - `write_digest_note(date_str, content) -> Path`
  - `write_weekly_note(date_str, content) -> Path`
  - `update_portfolio_note(portfolio) -> Path`
- Produces:
  - `run_digest() -> str` — generates daily digest, writes to vault, returns text
  - `run_weekly() -> str` — generates weekly digest, writes to vault, returns text

- [ ] **Step 1: Write `investmind/digest/__init__.py`**

```python
import logging
from datetime import datetime, timezone
from investmind.digest.retrieve import retrieve_recent_articles, get_portfolio_context
from investmind.digest.generate import generate_digest as _generate_digest
from investmind.digest.write_vault import write_digest_note, write_weekly_note, update_portfolio_note

logger = logging.getLogger(__name__)

_QUERY = "market news ETF investing macro economy central bank interest rates"


def run_digest() -> str:
    """Generate daily digest, write to vault, return text."""
    today = datetime.now(timezone.utc).strftime("%Y-%m-%d")
    articles = retrieve_recent_articles(_QUERY, days=1)
    portfolio = get_portfolio_context()
    update_portfolio_note(portfolio)
    try:
        text = _generate_digest(portfolio, articles)
    except Exception as exc:
        logger.error("Digest generation failed: %s", exc)
        text = "Digest unavailable today — check logs on VPS."
    write_digest_note(today, text)
    return text


def run_weekly() -> str:
    """Generate weekly digest, write to vault, return text."""
    today = datetime.now(timezone.utc).strftime("%Y-%m-%d")
    articles = retrieve_recent_articles(_QUERY, days=7)
    portfolio = get_portfolio_context()
    update_portfolio_note(portfolio)
    try:
        text = _generate_digest(portfolio, articles)
    except Exception as exc:
        logger.error("Weekly digest generation failed: %s", exc)
        text = "Weekly summary unavailable — check logs on VPS."
    write_weekly_note(today, text)
    return text
```

- [ ] **Step 2: Create `crons/ingest.sh`**

```bash
#!/usr/bin/env bash
set -euo pipefail
cd /opt/investmind
source /opt/investmind/.env
export DATABASE_URL FINNHUB_API_KEY TELEGRAM_BOT_TOKEN TELEGRAM_MY_CHAT_ID VAULT_PATH
/opt/investmind/.venv/bin/investmind-ingest
```

- [ ] **Step 3: Create `crons/digest.sh`**

```bash
#!/usr/bin/env bash
set -euo pipefail
cd /opt/investmind
source /opt/investmind/.env
export DATABASE_URL FINNHUB_API_KEY TELEGRAM_BOT_TOKEN TELEGRAM_MY_CHAT_ID VAULT_PATH
/opt/investmind/.venv/bin/investmind-digest
```

- [ ] **Step 4: Create `crons/weekly.sh`**

```bash
#!/usr/bin/env bash
set -euo pipefail
cd /opt/investmind
source /opt/investmind/.env
export DATABASE_URL FINNHUB_API_KEY TELEGRAM_BOT_TOKEN TELEGRAM_MY_CHAT_ID VAULT_PATH
/opt/investmind/.venv/bin/investmind-weekly
```

- [ ] **Step 5: Create `crons/sync.sh`**

```bash
#!/usr/bin/env bash
set -euo pipefail
VAULT_PATH="${VAULT_PATH:-/opt/investmind/vault}"
rclone sync "$VAULT_PATH" "gdrive:InvestMind/vault" \
  --log-level INFO \
  --log-file /var/log/investmind/sync.log
```

- [ ] **Step 6: Make cron scripts executable**

```bash
chmod +x crons/*.sh
```

- [ ] **Step 7: Run the digest locally (integration smoke test)**

```bash
# Requires: .env set, Postgres running, claude CLI logged in
source .env && python -c "
from investmind.digest import run_digest
text = run_digest()
print(text[:500])
"
```

Expected: digest text printed (or fallback message if claude -p not logged in yet).

- [ ] **Step 8: Commit**

```bash
git add investmind/digest/__init__.py crons/
git commit -m "feat: digest orchestrator and cron scripts"
```

---

### Task 11: Portfolio commands

**Files:**
- Create: `investmind/bot/__init__.py`
- Create: `investmind/bot/portfolio.py`
- Create: `tests/test_portfolio.py`

**Interfaces:**
- Consumes:
  - `PortfolioLedger`, `Watchlist` from `investmind.db.models`
  - `update_portfolio_note(portfolio) -> Path` from `investmind.digest.write_vault`
- Produces:
  - `parse_log_command(text: str) -> tuple[str, str, float] | None`
  - `log_trade(ticker, direction, amount_eur, engine) -> str`
  - `get_portfolio(engine) -> list[dict]`
  - `format_portfolio_message(portfolio) -> str`
  - `add_to_watchlist(ticker, engine) -> str`
  - `list_watchlist(engine) -> str`

- [ ] **Step 1: Write the failing tests**

```python
# tests/test_portfolio.py
import pytest
from datetime import date
from unittest.mock import patch
from investmind.db.models import Watchlist
from investmind.bot.portfolio import (
    parse_log_command, log_trade, get_portfolio,
    format_portfolio_message, add_to_watchlist, list_watchlist,
)


def test_parse_log_buy():
    assert parse_log_command("log buy IWDA 200") == ("buy", "IWDA", 200.0)


def test_parse_log_sell():
    assert parse_log_command("log sell VUSA 100.50") == ("sell", "VUSA", 100.5)


def test_parse_log_case_insensitive():
    assert parse_log_command("LOG BUY iwda 300") == ("buy", "IWDA", 300.0)


def test_parse_log_invalid_returns_none():
    assert parse_log_command("buy IWDA 200") is None
    assert parse_log_command("log IWDA 200") is None
    assert parse_log_command("log buy") is None


def test_log_trade_returns_confirmation(db_engine):
    with patch("investmind.bot.portfolio.update_portfolio_note"):
        msg = log_trade("EQQQ", "buy", 150.0, engine=db_engine)
    assert "EQQQ" in msg
    assert "150" in msg
    assert "✅" in msg


def test_log_trade_persists_to_db(db_engine):
    with patch("investmind.bot.portfolio.update_portfolio_note"):
        log_trade("SPY", "buy", 200.0, engine=db_engine)
    portfolio = get_portfolio(engine=db_engine)
    assert any(r["ticker"] == "SPY" for r in portfolio)


def test_format_portfolio_message_empty():
    msg = format_portfolio_message([])
    assert "No holdings" in msg


def test_format_portfolio_message_shows_entries():
    portfolio = [{"ticker": "IWDA", "direction": "buy", "amount_eur": 200.0,
                  "date": "2026-07-01", "notes": None}]
    msg = format_portfolio_message(portfolio)
    assert "IWDA" in msg
    assert "200" in msg


def test_add_to_watchlist_new_ticker(db_engine):
    msg = add_to_watchlist("AAPL", engine=db_engine)
    assert "AAPL" in msg
    assert "✅" in msg


def test_add_to_watchlist_reactivates_inactive(db_engine, db_session):
    db_session.add(Watchlist(ticker="MSFT", name=None, active=False))
    db_session.commit()
    add_to_watchlist("MSFT", engine=db_engine)
    tickers = list_watchlist(engine=db_engine)
    assert "MSFT" in tickers


def test_list_watchlist_returns_active(db_engine):
    result = list_watchlist(engine=db_engine)
    assert isinstance(result, str)
```

- [ ] **Step 2: Run to verify failure**

```bash
pytest tests/test_portfolio.py -v
```

Expected: `ImportError`

- [ ] **Step 3: Create `investmind/bot/__init__.py`** (empty)

```python
```

- [ ] **Step 4: Create `investmind/bot/portfolio.py`**

```python
import logging
import re
from datetime import date
from sqlalchemy import Engine, select
from sqlalchemy.orm import Session
from investmind.db.models import PortfolioLedger, Watchlist
from investmind.digest.write_vault import update_portfolio_note
from investmind.ingestion.store import get_engine

logger = logging.getLogger(__name__)


def parse_log_command(text: str) -> tuple[str, str, float] | None:
    """Parse 'log buy|sell TICKER AMOUNT'. Returns (direction, ticker, amount) or None."""
    m = re.match(
        r"log\s+(buy|sell)\s+([A-Za-z0-9]+)\s+([\d.]+)",
        text.strip(),
        re.IGNORECASE,
    )
    if not m:
        return None
    return m.group(1).lower(), m.group(2).upper(), float(m.group(3))


def log_trade(
    ticker: str,
    direction: str,
    amount_eur: float,
    notes: str | None = None,
    engine: Engine | None = None,
) -> str:
    """Insert trade into portfolio_ledger, refresh Portfolio.md. Returns confirmation."""
    eng = engine or get_engine()
    with Session(eng) as session:
        session.add(PortfolioLedger(
            ticker=ticker.upper(),
            direction=direction,
            amount_eur=amount_eur,
            date=date.today(),
            notes=notes,
        ))
        session.commit()
    portfolio = get_portfolio(engine=eng)
    update_portfolio_note(portfolio)
    return f"✅ Logged {direction.upper()} {ticker.upper()} €{amount_eur:.2f}"


def get_portfolio(engine: Engine | None = None) -> list[dict]:
    eng = engine or get_engine()
    with Session(eng) as session:
        rows = session.execute(
            select(PortfolioLedger).order_by(PortfolioLedger.date)
        ).scalars().all()
        return [
            {
                "ticker": r.ticker,
                "direction": r.direction,
                "amount_eur": float(r.amount_eur),
                "date": r.date.isoformat(),
                "notes": r.notes,
            }
            for r in rows
        ]


def format_portfolio_message(portfolio: list[dict]) -> str:
    if not portfolio:
        return "No holdings recorded yet. Use `log buy TICKER AMOUNT` to log a trade."
    lines = ["📊 *Portfolio*\n"]
    for r in portfolio:
        lines.append(f"• {r['direction'].upper()} {r['ticker']} €{r['amount_eur']:.2f} on {r['date']}")
    return "\n".join(lines)


def add_to_watchlist(ticker: str, engine: Engine | None = None) -> str:
    eng = engine or get_engine()
    with Session(eng) as session:
        existing = session.execute(
            select(Watchlist).where(Watchlist.ticker == ticker.upper())
        ).scalar_one_or_none()
        if existing:
            existing.active = True
        else:
            session.add(Watchlist(ticker=ticker.upper(), active=True))
        session.commit()
    return f"✅ Added {ticker.upper()} to watchlist. Included in next ingestion run."


def list_watchlist(engine: Engine | None = None) -> str:
    eng = engine or get_engine()
    with Session(eng) as session:
        rows = session.execute(
            select(Watchlist).where(Watchlist.active.is_(True)).order_by(Watchlist.ticker)
        ).scalars().all()
        if not rows:
            return "Watchlist is empty. Use `watchlist add TICKER` to add one."
        items = "\n".join(
            f"• {r.ticker}" + (f" ({r.name})" if r.name else "") for r in rows
        )
        return f"👀 *Watchlist*\n\n{items}"
```

- [ ] **Step 5: Run tests to verify they pass**

```bash
pytest tests/test_portfolio.py -v
```

Expected: 11 tests PASS.

- [ ] **Step 6: Commit**

```bash
git add investmind/bot/__init__.py investmind/bot/portfolio.py tests/test_portfolio.py
git commit -m "feat: portfolio commands (log trade, watchlist, format)"
```

---

### Task 12: Ingestion orchestrator

**Files:**
- Modify: `investmind/ingestion/__init__.py`

**Interfaces:**
- Consumes:
  - `fetch_news(ticker) -> list[dict]` from `fetch_finnhub`
  - `fetch_price_summary(ticker) -> dict|None` from `fetch_yfinance`
  - `fetch_rss() -> list[dict]` from `fetch_rss`
  - `store_article(...) -> bool` from `store`
  - `get_active_tickers() -> list[str]` from `store`
  - `write_article_note(article) -> Path` from `write_vault`
- Produces:
  - `run_ingestion() -> int` — returns count of new articles stored

- [ ] **Step 1: Write `investmind/ingestion/__init__.py`**

```python
import logging
from investmind.ingestion.fetch_finnhub import fetch_news
from investmind.ingestion.fetch_yfinance import fetch_price_summary
from investmind.ingestion.fetch_rss import fetch_rss
from investmind.ingestion.store import store_article, get_active_tickers
from investmind.digest.write_vault import write_article_note

logger = logging.getLogger(__name__)


def run_ingestion() -> int:
    """Run full ingestion cycle. Returns count of new articles stored."""
    tickers = get_active_tickers()
    logger.info("Ingesting for %d tickers: %s", len(tickers), tickers)
    stored = 0

    for ticker in tickers:
        for article in fetch_news(ticker):
            if store_article(**article):
                write_article_note(article)
                stored += 1

    for ticker in tickers:
        summary = fetch_price_summary(ticker)
        if summary and store_article(**summary):
            write_article_note(summary)
            stored += 1

    for article in fetch_rss():
        if store_article(**article):
            write_article_note(article)
            stored += 1

    logger.info("Ingestion complete: %d new articles stored", stored)
    return stored
```

- [ ] **Step 2: Smoke-test the orchestrator**

```bash
source .env && python -c "
from investmind.ingestion import run_ingestion
n = run_ingestion()
print(f'Stored {n} articles')
"
```

Expected: prints count (may be 0 on first run if Finnhub free tier is slow; RSS should give some articles).

- [ ] **Step 3: Commit**

```bash
git add investmind/ingestion/__init__.py
git commit -m "feat: ingestion orchestrator (Finnhub + yFinance + RSS → store + vault)"
```

---

### Task 13: Telegram bot

**Files:**
- Create: `investmind/bot/handlers.py`
- Create: `investmind/bot/main.py`

**Interfaces:**
- Consumes:
  - `TELEGRAM_BOT_TOKEN`, `TELEGRAM_MY_CHAT_ID` from `investmind.config`
  - All bot/portfolio.py functions
  - `retrieve_recent_articles(query, engine) -> list[dict]` from `digest.retrieve`
  - `get_portfolio_context(engine) -> list[dict]` from `digest.retrieve`
  - `generate_answer(question, portfolio, articles) -> str` from `digest.generate`
  - `run_digest() -> str` from `investmind.digest`
  - `run_weekly() -> str` from `investmind.digest`
- Produces: runnable bot process

- [ ] **Step 1: Create `investmind/bot/handlers.py`**

```python
import logging
from telegram import Update
from telegram.ext import ContextTypes
from investmind import config
from investmind.bot.portfolio import (
    parse_log_command, log_trade, get_portfolio,
    format_portfolio_message, add_to_watchlist, list_watchlist,
)
from investmind.digest.retrieve import retrieve_recent_articles, get_portfolio_context
from investmind.digest.generate import generate_answer

logger = logging.getLogger(__name__)

HELP_TEXT = """\
*InvestMind* 🤖

*Commands:*
• `log buy TICKER AMOUNT` — log a purchase (e.g. `log buy IWDA 200`)
• `log sell TICKER AMOUNT` — log a sale
• `portfolio` — show your current holdings
• `watchlist add TICKER` — add a ticker to track
• `watchlist list` — show current watchlist
• `help` — show this message

*Or ask any question* — I'll search recent news and answer with context.
"""


def _authorized(update: Update) -> bool:
    return update.effective_user is not None and update.effective_user.id == config.TELEGRAM_MY_CHAT_ID


async def handle_message(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    if not _authorized(update):
        return

    text = (update.message.text or "").strip()
    lower = text.lower()

    if lower == "help":
        await update.message.reply_text(HELP_TEXT, parse_mode="Markdown")
        return

    if lower == "portfolio":
        portfolio = get_portfolio()
        await update.message.reply_text(format_portfolio_message(portfolio), parse_mode="Markdown")
        return

    if lower.startswith("log "):
        parsed = parse_log_command(text)
        if parsed:
            direction, ticker, amount = parsed
            msg = log_trade(ticker, direction, amount)
        else:
            msg = "Usage: `log buy TICKER AMOUNT` or `log sell TICKER AMOUNT`"
        await update.message.reply_text(msg, parse_mode="Markdown")
        return

    if lower.startswith("watchlist add "):
        parts = text.split()
        if len(parts) >= 3:
            msg = add_to_watchlist(parts[2])
        else:
            msg = "Usage: `watchlist add TICKER`"
        await update.message.reply_text(msg, parse_mode="Markdown")
        return

    if lower == "watchlist list":
        await update.message.reply_text(list_watchlist(), parse_mode="Markdown")
        return

    # Free-form question — RAG + Claude
    await update.message.reply_text("🔍 Searching recent news…")
    try:
        articles = retrieve_recent_articles(text)
        portfolio = get_portfolio_context()
        answer = generate_answer(text, portfolio, articles)
        await update.message.reply_text(answer)
    except Exception as exc:
        logger.error("Failed to answer question: %s", exc)
        await update.message.reply_text("❌ Couldn't process that right now. Check VPS logs.")
```

- [ ] **Step 2: Create `investmind/bot/main.py`**

```python
import logging
from datetime import time as dtime
import pytz
from telegram.ext import Application, MessageHandler, filters
from investmind import config
from investmind.bot.handlers import handle_message
from investmind.digest import run_digest, run_weekly

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s %(message)s",
)

_TZ = pytz.timezone("Europe/Madrid")


async def _send_digest(context) -> None:
    text = run_digest()
    await context.bot.send_message(chat_id=config.TELEGRAM_MY_CHAT_ID, text=text)


async def _send_weekly(context) -> None:
    text = run_weekly()
    await context.bot.send_message(chat_id=config.TELEGRAM_MY_CHAT_ID, text=text)


def main() -> None:
    app = Application.builder().token(config.TELEGRAM_BOT_TOKEN).build()

    app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, handle_message))

    job_queue = app.job_queue
    job_queue.run_daily(_send_digest, time=dtime(7, 0, tzinfo=_TZ), name="daily_digest")
    job_queue.run_daily(
        _send_weekly,
        time=dtime(8, 0, tzinfo=_TZ),
        days=(6,),  # Sunday
        name="weekly_digest",
    )

    app.run_polling(drop_pending_updates=True)


if __name__ == "__main__":
    main()
```

> **Note:** `pytz` is needed for timezone-aware job scheduling. Add it to `pyproject.toml` dependencies: `"pytz>=2024.1"`. Run `pip install pytz` before testing.

- [ ] **Step 3: Add pytz to pyproject.toml**

Open `pyproject.toml` and add `"pytz>=2024.1"` to the `dependencies` list.

- [ ] **Step 4: Manual test — start bot locally**

```bash
source .env && python -m investmind.bot.main
```

Open Telegram, send the bot `help`. Expected: HELP_TEXT reply.

Send `portfolio`. Expected: "No holdings recorded yet" or your actual holdings.

Send `log buy IWDA 200`. Expected: "✅ Logged BUY IWDA €200.00"

Send `How is the market doing?`. Expected: answer with cited news (requires Postgres + some ingested articles).

Stop with Ctrl+C.

- [ ] **Step 5: Commit**

```bash
git add investmind/bot/handlers.py investmind/bot/main.py pyproject.toml
git commit -m "feat: Telegram bot with daily digest push and interactive Q&A"
```

---

### Task 14: Systemd service + deployment guide

**Files:**
- Create: `deploy/investmind-bot.service`
- Create: `deploy/DEPLOY.md`

- [ ] **Step 1: Create `deploy/investmind-bot.service`**

```ini
[Unit]
Description=InvestMind Telegram Bot
After=network.target docker.service
Requires=docker.service

[Service]
Type=simple
User=investmind
WorkingDirectory=/opt/investmind
EnvironmentFile=/opt/investmind/.env
ExecStart=/opt/investmind/.venv/bin/investmind-bot
Restart=always
RestartSec=5
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

- [ ] **Step 2: Create `deploy/DEPLOY.md`**

```markdown
# Deployment Guide

## Prerequisites
- Ubuntu 22.04+ VPS (1 vCPU, 2GB RAM, 20GB disk)
- Docker + Docker Compose installed
- `rclone` installed and configured for Google Drive (`rclone config`)
- `claude` CLI installed and logged in (`claude auth login`)

## Steps

### 1. Clone repo and set up environment
```bash
git clone https://github.com/dbarranco/finbuddy /opt/investmind
cd /opt/investmind
cp .env.example .env
# Edit .env with real values
nano .env
```

### 2. Start Postgres
```bash
docker compose up -d
sleep 5
psql "$DATABASE_URL" -f db/migrations/001_initial.sql
```

### 3. Create test DB (for running tests on VPS)
```bash
psql postgresql://investmind:password@localhost:5432/postgres \
  -c "CREATE DATABASE investmind_test;"
psql postgresql://investmind:password@localhost:5432/investmind_test \
  -f db/migrations/001_initial.sql
```

### 4. Install Python package
```bash
python3 -m venv .venv
.venv/bin/pip install -e .
```

### 5. Run tests
```bash
.venv/bin/pytest tests/ -v
```

### 6. Create vault directory and log directory
```bash
mkdir -p /opt/investmind/vault/digests /opt/investmind/vault/articles
mkdir -p /var/log/investmind
```

### 7. Install and start systemd service
```bash
cp deploy/investmind-bot.service /etc/systemd/system/
systemctl daemon-reload
systemctl enable investmind-bot
systemctl start investmind-bot
systemctl status investmind-bot
```

### 8. Install cron jobs
```bash
crontab -e
```
Add:
```
0 6 * * *   /opt/investmind/crons/ingest.sh  >> /var/log/investmind/ingest.log 2>&1
0 7 * * *   /opt/investmind/crons/digest.sh  >> /var/log/investmind/digest.log 2>&1
0 8 * * 0   /opt/investmind/crons/weekly.sh  >> /var/log/investmind/weekly.log 2>&1
0 * * * *   /opt/investmind/crons/sync.sh    >> /var/log/investmind/sync.log  2>&1
```

### 9. Configure Obsidian
- Install Obsidian on desktop/mobile
- Open vault pointing to your Google Drive `InvestMind/vault` folder
- The vault syncs hourly from the VPS via rclone

### 10. Verify end-to-end
```bash
# Run ingestion manually
/opt/investmind/crons/ingest.sh

# Run digest manually
/opt/investmind/crons/digest.sh

# Check vault
ls /opt/investmind/vault/digests/
```
```

- [ ] **Step 3: Commit**

```bash
git add deploy/
git commit -m "feat: systemd service and deployment guide"
```

---

### Task 15: Full test suite and push

- [ ] **Step 1: Run full test suite**

```bash
pytest tests/ -v --tb=short
```

Expected: all tests PASS.

- [ ] **Step 2: Run ingestion + digest end-to-end**

```bash
source .env
python -c "from investmind.ingestion import run_ingestion; print(run_ingestion())"
python -c "from investmind.digest import run_digest; print(run_digest()[:300])"
```

Expected: articles stored, digest text printed.

- [ ] **Step 3: Push to GitHub**

```bash
git push origin main
```

---

## Self-Review

**Spec coverage check:**

| Spec section | Covered by task |
|---|---|
| 5.1 Ingestion (Finnhub, yFinance, RSS, embed, dedup, vault mirror) | Tasks 2, 3, 4, 5, 6, 12 |
| 5.2 Postgres + pgvector schema | Task 1 |
| 5.3 Retrieval + claude -p | Tasks 8, 9 |
| 5.4 Daily digest cron + Telegram push | Tasks 10, 13 |
| 5.5 Telegram bot (commands, Q&A, auth) | Tasks 11, 13 |
| 5.6 Obsidian vault structure | Tasks 1, 7 |
| 5.7 rclone sync | Task 10 (sync.sh) |
| §6 Deployment + cron entries | Task 14 |
| §7 Error handling (retry, skip, fallback message) | Tasks 4, 9, 10 |
| §9 Testing (all layers) | Tasks 2–11 |

All spec requirements have a corresponding task. No gaps found.
