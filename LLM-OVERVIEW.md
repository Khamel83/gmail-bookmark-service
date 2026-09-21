# LLM-OVERVIEW — gmail-bookmark-service
> Current compressed briefing. Updated 2026-09-19. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
A Python-based asynchronous ingestion service (`gmail-bookmark-service` v1.0.0) that extracts URLs and attachments from incoming Gmail messages and persists them as bookmarks. Integrates with Google Cloud Pub/Sub for real-time Gmail push notification processing, managed under the Homelab contract schema (`homelab.project/v1`, lifecycle: development).

## Machine & Host Ownership
No multi-host information is available: `homelab.yaml` records runtime production `host: unknown`, `managed_by: unknown`, and service unit `gmail-bookmark-service`; the live status probe is disabled.

## What is actually built
- **Core Framework & Configuration**:
  - Application runtime built on FastAPI (`>=0.104.0`) and Uvicorn (`>=0.24.0`) targeting Python `>=3.9` with Hatchling build backend (`pyproject.toml`).
  - Configuration management via Pydantic Settings (`pydantic-settings>=2.0.0`) in `src/gmail_bookmark_service/settings.py` (`Settings`), managing OAuth credentials (`config/gmail_credentials.json`), token persistence (`data/gmail_token.json`), watch label filtering (`gmail_watch_label`), and GCP Pub/Sub configuration (`gcp_project_id`, `pubsub_topic`, `pubsub_subscription`).
  - Observability and logging using `structlog` (`>=23.2.0`), `RequestLogger`, and Prometheus/health metrics via `src/gmail_bookmark_service/utils/logging.py`.
- **API & Ingestion Subsystem**:
  - Main application lifespan (`src/gmail_bookmark_service/main.py`) orchestrates database initialization, logging setup, and background reliability worker lifecycles.
  - `webhook_router` (`src/gmail_bookmark_service/api`): Ingestion endpoint receiving push notification envelopes from GCP Pub/Sub.
  - `health_router` (`src/gmail_bookmark_service/api`): Probes for application health inspection and monitoring.
  - Gmail API client integration (`google-api-python-client`, `google-auth-httplib2`, `google-auth-oauthlib`, and `google-cloud-pubsub`) handling OAuth2 auto-refresh and history message pulls.
  - HTML parsing and extraction engine using `beautifulsoup4` (`>=4.12.0`) and `lxml` (`>=4.9.0`) to extract URLs and attachment payloads from message bodies.
- **Database & Persistence Layer (`src/gmail_bookmark_service/database/`)**:
  - Async SQLAlchemy 2.0 (`sqlalchemy>=2.0.0`) engine and session handlers over SQLite via `aiosqlite` (`>=0.19.0`) in `connection.py`.
  - Declarative schema models in `models.py`:
    - `Bookmark`: Extracted message records storing `id`, `gmail_message_id` (unique, indexed), `gmail_thread_id` (indexed), `subject`, `sender_email` (indexed), `sender_name`, `urls`, and attachment references.
    - `ProcessingState`: Tracks mailbox history sync checkpoints and Gmail watch expiration state.
    - `FailedMessage`: Dead-letter tracking and error reporting for failed ingestion attempts.
- **Reliability & Background Workers**:
  - `watch_manager` (`src/gmail_bookmark_service/utils/reliability.py`): Background service managing Gmail watch subscriptions and renewing 7-day expiration leases.
  - `failure_recovery_manager`: Circuit breakers, retry mechanisms for network/API transients, and periodic daily catch-up scan fallbacks for missed notifications.
- **Service & Deployment Metadata**:
  - `homelab.yaml`: Declares schema `homelab.project/v1`, service kind, `standby` monitoring state, event sink `homelab-api:/observations`, and unit `gmail-bookmark-service`.
  - `gmail-bookmark-service.service`: Systemd unit file definition for managing the background daemon.

## Canonical entry points
- **Development runner**: `python3 run.py` (sets `ENVIRONMENT=development`, `LOG_LEVEL=INFO`, `JSON_LOGS=false`, mounts `src/` to `sys.path`, and executes `asyncio.run(main())`).
- **Production ASGI server**: `uvicorn gmail_bookmark_service.main:app` or `python3 -m gmail_bookmark_service.main`.
- **Systemd daemon**: `systemctl start gmail-bookmark-service.service`.
- **Test suite**: `python3 -m pytest` (defined under `project.optional-dependencies.dev` in `pyproject.toml`).
