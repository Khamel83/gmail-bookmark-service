# LLM-OVERVIEW — gmail-bookmark-service
> Current compressed briefing. Updated 2026-09-13. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
A Python-based service (`gmail-bookmark-service`, v1.0.0) that ingests Gmail notifications via GCP Pub/Sub webhooks, extracts URLs and attachments from emails, deduplicates messages, and persists bookmarks using FastAPI and SQLAlchemy (aiosqlite).

## Machine & Host Ownership
Host configuration defaults to an unknown production environment (`unit: gmail-bookmark-service`), run via systemd unit file (`gmail-bookmark-service.service`) on Python 3.9+ environments; no specific multi-host target details are present in source configs.

## What is actually built
- **Core Framework & Entry Point**: FastAPI application managed via lifespan handlers (`src/gmail_bookmark_service/main.py`), executable directly via `run.py` (FastAPI with Uvicorn server).
- **Configuration & Settings**: Pydantic BaseSettings in `src/gmail_bookmark_service/settings.py` covering Gmail OAuth credentials, token paths, watch labels, GCP project ID, Pub/Sub topics/subscriptions.
- **Database & Data Models**: SQLAlchemy models (`src/gmail_bookmark_service/database/models.py`) backed by SQLite via `aiosqlite`. Key models: `Bookmark` (stores `gmail_message_id`, `gmail_thread_id`, subject, sender info, extracted URLs), `ProcessingState`, and `FailedMessage`.
- **API & Routers**: Webhook router receiving GCP Pub/Sub push notifications and health monitoring endpoints (`src/gmail_bookmark_service/api`).
- **Reliability & Maintenance Subsystems**: Background service managers (`src/gmail_bookmark_service/utils/reliability`) handling Gmail push watch renewal (7-day GCP watch expiration), failure recovery retries, and daily catch-up scanning.
- **Contract & Metadata**: `homelab.yaml` defining project schema (`homelab.project/v1`), lifecycle state (`development`), and observability/event sink targets (`homelab-api:/observations`).

## Canonical entry points
- `run.py`: Local development runner, setting default environment variables (`ENVIRONMENT=development`, `LOG_LEVEL=INFO`) and calling `gmail_bookmark_service.main.main()`.
- `src/gmail_bookmark_service/main.py`: Main application lifecycle manager and FastAPI application initialization.
- `gmail-bookmark-service.service`: Systemd service descriptor for production deployments.
