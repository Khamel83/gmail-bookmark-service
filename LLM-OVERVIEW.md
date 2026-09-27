<!-- janitor:begin:overview -->
<!-- janitor:fingerprint:overview sha256=b2bf8c25593599f25977af6efe1c0aff8aa9c3303846cbf9a5b4b7b715a3c5ad managed=b7eacec398b2556819c69164fee337ede5cbec3e3aa8b326ecdd3260f1f64f84 -->
# LLM-OVERVIEW — gmail-bookmark-service
> Current compressed briefing. Updated 2026-09-25. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
`gmail-bookmark-service` is an automated ingestion service that captures Gmail messages via Gmail Push Notifications (GCP Pub/Sub), extracts embedded URLs and file attachments, and stores the processed bookmark records and state in a local SQLite database.

## Machine & Host Ownership
- **Homelab Contract (`homelab.yaml`)**:
  - Owner: `homelab`
  - Lifecycle: `development`
  - Monitoring state: `standby`
  - Production runtime host: `unknown` (managed by `unknown`, designated systemd unit `gmail-bookmark-service`)
  - Status: Development stage; no live production deployment is active in repository evidence. Deployment documentation targets an OCI VM with systemd, an Nginx reverse proxy, and Let's Encrypt certificates.

## What is actually built
- **Core Application (`src/gmail_bookmark_service/`)**:
  - `main.py`: Application lifespan management using FastAPI and Uvicorn. Initializes database schema, structured logging, background reliability managers, SSL context (with development self-signed certificate generation), and root/metrics routes.
  - `settings.py`: Pydantic-based configuration management (`Settings`) loading `.env` properties for Gmail API paths, GCP Pub/Sub topics/subscriptions, webhook binding, SQLite database URLs, secrets, and processing thresholds (max attachment size 25MB, worker concurrency).
  - `api/`:
    - `webhook.py`: Webhook endpoints (`/api/v1/webhook/pubsub`, `/api/v1/webhook/test`, `/api/v1/webhook/health`) to accept Pub/Sub push payloads, verify basic signature headers, and queue asynchronous processing tasks.
    - `health.py`: Health endpoints (`/api/v1/health`, `/api/v1/health/simple`) checking database queries, Gmail API authentication, Gmail watch expiration, and Pub/Sub topic/subscription paths.
  - `auth/gmail_auth.py`: `GmailAuthManager` for handling OAuth2 token validation, local server authentication flows, token refresh, and building Google API client resources (`gmail/v1`).
  - `processing/`:
    - `pubsub_manager.py`: `PubSubManager` providing Pub/Sub topic and push subscription setup, Gmail watch initiation (`users.watch`) and termination (`users.stop`), webhook payload decoding, and watch renewal logic.
    - `message_processor.py`: `MessageProcessor` inspecting Gmail history changes, fetching message details, extracting text and HTML URLs (via BeautifulSoup and regex), downloading binary attachments to disk, calculating SHA-256 hashes for deduplication, and committing `Bookmark` entities.
  - `database/`:
    - `connection.py`: Async SQLAlchemy engine (`sqlite+aiosqlite:///`) and session dependency generation.
    - `models.py`: Declarative ORM models: `Bookmark` (message metadata, extracted URLs, attachment info, SHA-256 deduplication hash), `ProcessingState` (key-value state tracking watch and history IDs), and `FailedMessage` (failed attempt logging and error tracking).
  - `utils/`:
    - `logging.py`: Structured logging via `structlog` (JSON output support in production) with file rotation, `RequestLogger` ASGI middleware, and in-memory `MetricsCollector`.
    - `reliability.py`: Reliability patterns including `RetryManager` (exponential backoff), `WatchManager`, and `FailureRecoveryManager`.
- **Packaging & Tooling**:
  - Built using Hatchling (`pyproject.toml`) targeting Python 3.9+.
  - Formatted with Black, linted with Ruff, type-checked with MyPy, and tested with Pytest (`pytest-asyncio`, `pytest-cov`).

## Canonical entry points
- **Application Startup**:
  - CLI script: `gmail-bookmark-service` (calls `gmail_bookmark_service.main:main`)
  - Module entry point: `python -m gmail_bookmark_service.main`
  - Development runner: `python run.py`
- **Database Initialization**: `python -m gmail_bookmark_service.database.connection` (or via app startup `init_database`)
- **HTTP / Webhook Endpoints**:
  - Webhooks: `POST /api/v1/webhook/pubsub`, `POST /api/v1/webhook/test`, `GET /api/v1/webhook/health`
  - Health & Metrics: `GET /api/v1/health`, `GET /api/v1/health/simple`, `GET /metrics`, `GET /stats`, `GET /`
- **Quality & Testing**:
  - Test suite: `pytest`
  - Code quality: `black src/ tests/`, `ruff check src/ tests/`, `mypy src/`
<!-- janitor:end:overview -->
