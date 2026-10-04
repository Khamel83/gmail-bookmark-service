# LLM-OVERVIEW — gmail-bookmark-service
> Current compressed briefing. Updated 2026-09-27. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
FastAPI-based ingestion service (`gmail-bookmark-service` v1.0.0) that receives real-time Gmail push notifications via GCP Pub/Sub webhooks, parses messages to extract URLs and download attachments, and records bookmarks in an asynchronous SQLite database. Managed under the Homelab project contract (`homelab.yaml`) with lifecycle set to `development` and monitoring state in `standby`.

## Machine & Host Ownership
No multi-host or target host deployment information is available (status probe is disabled, `AGENTS.md` is absent, and `homelab.yaml` records `runtime.production.host: unknown`, `managed_by: unknown`, with systemd unit `gmail-bookmark-service`).

## What is actually built
- **Application & Lifespan (`src/gmail_bookmark_service/main.py`, `run.py`)**:
  - FastAPI application configured with lifespan management (`lifespan`) initializing logging and the database on startup.
  - Middlewares: `CORSMiddleware` and `RequestLogger`.
  - Development entry runner (`run.py`) executing `asyncio.run(main())` with default environment flags (`ENVIRONMENT=development`, `LOG_LEVEL=INFO`, `JSON_LOGS=false`).
- **API Routers (`src/gmail_bookmark_service/api/`)**:
  - `webhook_router`: Ingests and processes push notification webhooks dispatched from GCP Pub/Sub.
  - `health_router`: Exposes health checks and runtime operational status.
- **Database & Persistence (`src/gmail_bookmark_service/database/`)**:
  - SQLAlchemy 2.0 with asynchronous SQLite (`aiosqlite`). Connection lifecycle managed via `init_database`, `get_db`, and `get_db_session` (`connection.py`).
  - Declarative models (`models.py`):
    - `Bookmark`: Persists extracted message records (`id`, `gmail_message_id`, `gmail_thread_id`, `subject`, `sender_email`, `sender_name`, `urls`).
    - `ProcessingState`: Tracks ingestion sync states and watch markers.
    - `FailedMessage`: Captures failed delivery payloads for circuit breaker retries and recovery.
- **Background Services & Reliability (`src/gmail_bookmark_service/utils/reliability/`)**:
  - `watch_manager`: Manages Gmail API push notification watches and auto-renews subscriptions prior to the 7-day expiration.
  - `failure_recovery_manager`: Provides message retry mechanisms, circuit breaker handling, and recovery scans for failed messages.
- **Observability & Logging (`src/gmail_bookmark_service/utils/logging/`)**:
  - Structured logging via `structlog` (`setup_logging`), runtime metric tracking (`metrics`), and event sink integration routing to `homelab-api:/observations` under a sanitized evidence policy (`homelab.yaml`).
- **Configuration & Secrets (`src/gmail_bookmark_service/settings.py`)**:
  - Pydantic Settings (`Settings` based on `BaseSettings`) configuring Gmail OAuth paths (`config/gmail_credentials.json`, `data/gmail_token.json`), watch label filters (`gmail_watch_label`), and GCP Pub/Sub settings (`gcp_project_id`, `pubsub_topic`, `pubsub_subscription`).
  - Secret broker consumer declared as `gmail-bookmark-service` in `homelab.yaml`.
- **Packaging & Deployment**:
  - `pyproject.toml` packaging using `hatchling` (Python >=3.9) declaring core dependencies (`fastapi`, `uvicorn`, `google-api-python-client`, `google-auth-httplib2`, `google-auth-oauthlib`, `google-cloud-pubsub`, `httpx`, `sqlalchemy`, `aiosqlite`, `beautifulsoup4`, `lxml`, `cryptography`, `structlog`) and dev dependency `pytest`.
  - Systemd service definition file: `gmail-bookmark-service.service`.

## Canonical entry points
- **Development Server**: `python3 run.py` (runs `src/gmail_bookmark_service/main.py:main` with local development environment defaults).
- **Application Module**: `uvicorn gmail_bookmark_service.main:app` or `python3 -m gmail_bookmark_service.main`.
- **Test Suite**: `python3 -m pytest` (configured via optional dev dependencies in `pyproject.toml`).
- **Package Installation**: `pip install -e .` (or `pip install -e ".[dev]"`).
- **System Service**: `systemctl {start|stop|status} gmail-bookmark-service` (`gmail-bookmark-service.service`).
- **Configuration**: `homelab.yaml` (Homelab schema `homelab.project/v1`), `src/gmail_bookmark_service/settings.py` (runtime Pydantic settings).
