# LLM-OVERVIEW — gmail-bookmark-service
> Current compressed briefing. Updated 2026-10-04. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is

Python 3.9+ FastAPI service for ingesting Gmail notifications, extracting message URLs and attachments, and persisting bookmarks. Gmail Push Notifications are designed to feed a GCP Pub/Sub topic and subscription; the application exposes webhook and health routers, initializes a SQLAlchemy database, and manages long-running reliability tasks.

Repository metadata classifies the project as `kind: service`, `lifecycle: development`, owner `homelab`, and monitoring state `standby`. This conflicts with the README/package description “production-ready” or `Development Status :: 5 - Production/Stable`; no live status probe or deployment-host evidence was available, so operational production status is not established.

## Machine & Host Ownership

No concrete machine, VM, or multi-host deployment ownership is evidenced; `homelab.yaml` explicitly records production host and manager as `unknown`.

The only host contract is systemd unit name `gmail-bookmark-service`; `gmail-bookmark-service.service` is present, but its contents and deployment installation state were not supplied. The README mentions an OCI VM only as an example hosting prerequisite.

## What is actually built

### Runtime and application lifecycle

- `run.py` is the development launcher. It prepends `src/` to `sys.path`, supplies development defaults (`ENVIRONMENT=development`, `LOG_LEVEL=INFO`, `JSON_LOGS=false`), and executes `gmail_bookmark_service.main.main()` through `asyncio.run`.
- `src/gmail_bookmark_service/main.py` creates the FastAPI application and async lifespan context.
- Startup configures structured logging, initializes the database, and manages service lifecycle. Imports show the active components are:
  - `api.webhook_router`
  - `api.health_router`
  - reliability managers `watch_manager` and `failure_recovery_manager`
  - shared `metrics` and `RequestLogger`
  - CORS middleware
  - uvicorn
- The application uses `timedelta`, signal handling, and JSON responses. The supplied source excerpt truncates the remaining startup, background-task, shutdown, and direct uvicorn execution logic, so exact task scheduling and route paths must be verified in the full files before changes.

### Configuration

`src/gmail_bookmark_service/settings.py` defines Pydantic Settings configuration with these observed defaults:

- OAuth credentials: `config/gmail_credentials.json`
- Persisted OAuth token: `data/gmail_token.json`
- Watched Gmail label: unset, meaning the entire inbox according to the field description
- Pub/Sub topic: `gmail-notifications`
- Pub/Sub subscription: prefix `gmail-push-subscripti…` in the supplied truncation
- `gcp_project_id`: required, with no default

`run.py` and settings naming imply environment-variable configuration through Pydantic Settings, with field names normally exposed as environment keys. Exact environment-variable aliases and all remaining settings are not visible in the excerpt.

### Gmail and Pub/Sub ingestion

The documented flow is:

`Gmail → Pub/Sub → FastAPI webhook → message processing → database`

- Gmail push notifications provide the primary event source.
- `google-api-python-client`, `google-auth-httplib2`, and `google-auth-oauthlib` support Gmail API access and OAuth2 token handling.
- `google-cloud-pubsub` provides Pub/Sub integration.
- The imported `watch_manager` corresponds to Gmail watch lifecycle management; README states watches must be renewed because Gmail watch registrations expire after seven days.
- A `failure_recovery_manager` is created or accessed from the application module and is intended to recover failed work.
- README also describes daily catch-up scanning, but the supplied application excerpt does not expose the scheduler implementation; treat daily scanning as documented architecture, not independently verified behavior in the shown source.
- Message-hash-based duplicate detection is documented. The database model evidence separately establishes a unique Gmail message ID, but the complete hash/deduplication implementation is not supplied.

### URL and attachment extraction

Runtime dependencies establish the intended extraction stack:

- `beautifulsoup4` and `lxml` for HTML URL extraction
- `cryptography` for encrypted or protected attachment/content handling
- `httpx` for outbound HTTP
- Gmail API libraries for message and attachment retrieval

The README states that all URLs are extracted and attachments downloaded. Exact processor module paths, MIME traversal behavior, storage format, attachment limits, URL normalization, and security filtering are not present in the supplied source evidence and must not be assumed.

### Persistence

The project uses SQLAlchemy 2.x with `aiosqlite`, indicating asynchronous access to SQLite. `database.init_database()`, `get_db()`, and `get_db_session()` are the database package’s exported interfaces. Application startup invokes `init_database()`.

Declared tables and observed fields:

- `bookmarks`
  - `id`: integer primary key with autoincrement
  - `gmail_message_id`: required, indexed, unique string
  - `gmail_thread_id`: required, indexed string
  - `subject`: optional text
  - `sender_email`: required, indexed string
  - `sender_name`: optional string
  - additional URL and attachment fields exist beyond the supplied excerpt
- `processing_state`
  - declared as a SQLAlchemy model; full fields and state transitions are not supplied
- `failed_messages`
  - declared as a SQLAlchemy model; intended to support failure recovery, but full fields and retry behavior are not supplied

The unique, indexed `gmail_message_id` provides database-level duplicate rejection for repeated Gmail messages. The database URL and schema migration policy are not visible; do not infer Alembic support.

### HTTP API and health

Observed routers:

- `webhook_router`: receives and handles Gmail/Pub/Sub push processing
- `health_router`: health reporting

Exact route paths, payload models, authentication, response schemas, and Pub/Sub push verification behavior are absent from the supplied code. The README claims comprehensive health checks and metrics, and source imports a `metrics` utility plus `RequestLogger`; CORS and JSON error/response handling are configured in `main.py`. Do not claim particular endpoint paths or metric formats without reading `api.py` or route modules.

### Reliability and observability

Observed reliability components:

- `watch_manager` for Gmail watch renewal
- `failure_recovery_manager` for failed-message recovery
- Background-service architecture documented in the README
- Retry logic and circuit breakers claimed by the README; implementation modules are not included in the evidence
- Structured logging through `structlog`; `run.py` defaults to non-JSON development logs
- Request logging and shared metrics imported from `utils.logging`
- CORS middleware and JSON responses at the FastAPI layer

`homelab.yaml` declares:

- health source: `homelab-api`
- no explicit health checks
- observation sink: `homelab-api:/observations`
- evidence policy: `sanitized`
- broker consumer secret name: `gmail-bookmark-service`, with no secret references
- no required or optional declared project dependencies in the Homelab contract
- no operations repair IDs
- documentation index: `README.md`
- documented operations path: `docs/OPERATIONS.md`, although that file was not included in the supplied tree

These declarations describe integration intent; they do not prove a live deployment or that the Homelab API is connected.

### Packaging and deployment

- Package: `gmail-bookmark-service` version `1.0.0`
- Build backend: Hatchling
- Python support declared: 3.9–3.12
- Framework/runtime: FastAPI with `uvicorn[standard]`
- Source layout: `src/gmail_bookmark_service`
- License: MIT
- Web framework classifier: FastAPI
- Systemd unit file: repository root
- Operational documentation: `README.md`, `DEPLOYMENT.md`, `CONTEXT.md`, `CONTRIBUTING.md`, `CHANGELOG.md`
- `homelab.yaml` uses schema `homelab.project/v1`

Declared runtime dependencies are FastAPI, Uvicorn, Google Gmail/Auth/Pub/Sub clients, HTTPX, Pydantic and Pydantic Settings, SQLAlchemy, aiosqlite, BeautifulSoup, lxml, multipart support, cryptography, and structlog. Development dependencies begin with pytest; the remainder of the optional dependency list is truncated.

## Canonical entry points

- Service process: `python3 run.py` → `gmail_bookmark_service.main.main()`
- Async entry point: `src/gmail_bookmark_service/main.py`
- FastAPI composition and lifespan: `gmail_bookmark_service.main`
- HTTP routers: `gmail_bookmark_service.api.webhook_router` and `gmail_bookmark_service.api.health_router`
- Configuration: `gmail_bookmark_service.settings.Settings` and module-level `settings`
- Database bootstrap/session interfaces: `gmail_bookmark_service.database.init_database`, `get_db`, `get_db_session`
- Persistence models: `gmail_bookmark_service.database.models.Bookmark`, `ProcessingState`, `FailedMessage`
- Reliability interfaces: `gmail_bookmark_service.utils.reliability.watch_manager`, `failure_recovery_manager`
- Packaging definition: `pyproject.toml`
- Deployment contract: `homelab.yaml` and `gmail-bookmark-service.service`
- Primary user documentation: `README.md`
- Deployment documentation: `DEPLOYMENT.md`
- Derived operational index: `LLM-OVERVIEW.md`; not authoritative when it conflicts with source, configuration, or `AGENTS.md`

No `AGENTS.md` is present in the supplied repository evidence.

<!-- janitor:brief-provenance
{"body_sha256": "b907a442e4b451ca10daaad7261c91818bcfbf875e17251dbae43a7b986698e2", "default_branch": "main", "generated_at": "2026-10-04T12:41:20+00:00", "input_dirty": false, "input_hashes": {"LLM-OVERVIEW.md": "280c95f1d9c999cef0f3483618aa688d1c6396d7047ab0f0ccde0d85e1aea59f", "README.md": "463b46dd9f18dfa3f0d2bfd9c4b41a5d5d05fd609a96e094995fea20eca35543", "homelab.yaml": "69cff3f5de74aafb70dc83cc6a423ec9bfa9a49d3825df8171bbba27d3b5424b", "pyproject.toml": "10a641ad12ac5f094b112ea97d0877be8fc55f63d0653e9fbdf0fce019f8e760", "run.py": "391e0a9d9f40838581abe9082fa1735b541b99b3a05ca0eb066dfa0439a481e4", "src/gmail_bookmark_service/__init__.py": "e30be77fd8eed88ca843d8211cbfacf90f057987afb4f93f570c283ac53e2c00", "src/gmail_bookmark_service/database/__init__.py": "6c5765ab09524be95085770bdee736b015c8326dc2acab021f36a93ab1302a3c", "src/gmail_bookmark_service/database/models.py": "08d4319d69f13ef8ade7cf725490aca9e3fcd92a2e8f92dafe6f1493d9049af0", "src/gmail_bookmark_service/main.py": "f5aac0b6dee843423b36123c04f36af8a500c54a505fe77e176a60f7c9b502b4", "src/gmail_bookmark_service/settings.py": "bd105efb03d3e85afd046f62a4b54cd6dda5b10e6c2859f207629694ee2133d6"}, "lifecycle": "archived", "observed_default_branch_sha": "38e1c5335da77ca44d5b2a9976a112ef1c8c7fa1", "origin_repository": "Khamel83/gmail-bookmark-service", "prompt_sha256": "efb7f5ba56bd8aa5f9dc7b6188545b53fbb839b40f146431c2af047233c5dcad", "repository": "Khamel83/gmail-bookmark-service", "repository_id": "R_kgDOQByPTw", "schema": "janitor.brief/v1", "source_observed_at": "2026-10-04T12:39:06+00:00", "source_sha": "22786ce5fd1aac1421aeeafb2ae1facb85b5ea85", "source_status": "local_commit", "visibility": "public"}
-->
