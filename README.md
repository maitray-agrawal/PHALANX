# PHALANX

[![CI](https://github.com/maitray-agrawal/PHALANX/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/maitray-agrawal/PHALANX/actions/workflows/ci.yml)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

PHALANX is an open-source authorization and governance layer that sits between autonomous AI agents and payment rails. It is built for developers and teams who want AI agents to draft or request payments without giving an LLM unrestricted authority to move money.

When an agent parses supplier invoices or triggers payouts directly, prompt injection, wrong payee details, runaway retry loops, and missing audit trails can lead to unauthorized charges. PHALANX separates untrusted language-model extraction from payment execution: signed spending mandates set hard limits, a pure deterministic policy engine evaluates every request as `ALLOW`, `STEP_UP`, or `DENY`, human approvers review exceptions bound to a canonical request digest, and every decision is appended to a SHA-256 hash-chained ledger.

- **Hosted Sandbox Demo:** [https://phalanx-nrxk.onrender.com/](https://phalanx-nrxk.onrender.com/) *(Render free tier; cold starts take roughly a minute)*
- **Source & Docs:** [Architecture](docs/architecture.md) · [API & MCP](docs/api.md) · [Security](docs/security.md) · [Deployment Guide](docs/DEPLOY_GUIDE.md)

## Status

PHALANX is **early-stage** software and runs **only against the PayPal Developer Sandbox**. No real money is transferred, and it is not affiliated with PayPal or certified for production financial use.

## How It Works

> AI proposes. Policy decides. Humans oversee. The ledger remembers.

```mermaid
flowchart TD
    subgraph Ingestion ["1. Intent Ingestion"]
        Agent["AI Agent / MCP Client"] -->|"Propose payment"| API["FastAPI API / MCP Server"]
        Invoice["Supplier Invoice Text"] -->|"Delimited untrusted input"| Gemini["Gemini 2.5 Flash\n(REST via httpx; no auth power)"]
        Gemini -->|"Structured fields"| API
    end

    subgraph Boundary ["2. Validation & Auth"]
        API --> Parser["Strict Pydantic DTOs\n(extra=forbid, integer minor units)"]
        Parser --> RBAC["HMAC-SHA256 Role Tokens\n(agent, approver, principal, auditor)"]
    end

    subgraph Policy ["3. Deterministic Core (app/domain)"]
        RBAC --> Mandate["Ed25519 Mandate Seal Check"]
        Mandate --> Engine["Pure Policy Engine\n(no I/O, injected UTC clock)"]
        Engine -->|"within instant threshold"| Allow["ALLOW"]
        Engine -->|"above instant threshold"| StepUp["STEP_UP"]
        Engine -->|"limit, payee, or policy violation"| Deny["DENY"]
    end

    subgraph Review ["4. Human Exception Review"]
        StepUp --> Queue["Approvals Console\n(POST /v1/approvals/{request_id})"]
        Queue --> Digest{"RFC 8785 digest\nmatches?"}
        Digest -->|"yes (approver / principal)"| Allow
        Digest -->|"no (tampered)"| Deny
    end

    subgraph Rail ["5. Sandbox Execution & Reconciliation"]
        Allow --> Reserve["Atomic Budget Reservation"]
        Reserve --> PayPal["PayPal Sandbox Adapter\n(Payouts v1 -> Orders v2 fallback)"]
        PayPal --> Reconcile["Lookup / Capture / Reconciler"]
    end

    subgraph Audit ["6. Tamper-Evident Ledger"]
        Deny --> Chain["SHA-256 Hash Chain"]
        Reconcile --> Chain
        Chain --> PG[("PostgreSQL\ntrigger: trg_deny_ledger_mutation")]
    end
```

## Screenshots

Captured with Playwright against a local instance (see [docs/gallery/README.md](docs/gallery/README.md) for all 15 desktop and mobile captures):

| Dashboard | Approvals Queue |
| :---: | :---: |
| ![Operations dashboard](docs/gallery/01-overview-desktop-local.png) | ![Human approval queue](docs/gallery/06-approvals-queue-desktop-local.png) |
| **Invoice Agent** | **Attack Lab** |
| ![Invoice Agent](docs/gallery/02-invoice-agent-sample-a-desktop-local.png) | ![Attack Lab](docs/gallery/08-attack-lab-desktop-local.png) |
| **Mandates** | **Activity Ledger** |
| ![Mandates](docs/gallery/10-mandates-desktop-local.png) | ![Activity ledger](docs/gallery/09-activity-ledger-desktop-local.png) |

**PayPal checkout state (local simulated-rail capture showing a mock transaction ID; see [docs/gallery/README.md](docs/gallery/README.md)):**

![Local simulated-rail payment state](docs/gallery/11-paypal-sandbox-awaiting-desktop-local.png)

## Security Properties

- **Pure policy core:** `app/domain` has no I/O, network calls, randomness, or system clock reads, enforced by `tests/unit/test_domain_purity.py`.
- **Signed mandates:** Mandates are serialized with RFC 8785 canonical JSON (`rfc8785`) and sealed with Ed25519 (`cryptography`). This is an automated integrity seal, not human legal non-repudiation (see `app/infrastructure/crypto.py`).
- **Digest-bound approvals:** `STEP_UP` requests bind human approval to a SHA-256 digest of six canonical fields (`agent_id`, `amount_minor`, `currency`, `idempotency_key`, `purpose`, `recipient_id`). Agents cannot approve their own requests.
- **Tamper-evident ledger:** Events are chained with `prev_hash` and `event_hash` and verified via `GET /v1/ledger/verify`. On boot, `scripts/boot.py` installs the PostgreSQL trigger `trg_deny_ledger_mutation` (`app/infrastructure/db_schema.py`) to block `UPDATE` and `DELETE` on `ledger_events`.
- **Integer money & idempotency:** Payment requests require non-negative integer minor units (`strict=True`) and an `idempotency_key`. Replaying a key with identical intent fields returns the stored decision (`IDEMPOTENCY_REPLAY`) or HTTP `409` while in flight; replaying with altered fields returns `DENY` with `IDEMPOTENCY_MISMATCH`.
- **Fail-closed auth & RBAC:** Short-lived HMAC-SHA256 role tokens (`principal`, `agent`, `approver`, `auditor`) are validated with object-level authorization checks. Missing secrets or unconfigured webhooks fail closed.

See [docs/security.md](docs/security.md) for the threat model and [docs/SECURITY_BASELINE.md](docs/SECURITY_BASELINE.md) for dependency advisories and baseline findings.

## PayPal Sandbox, Gemini & MCP

- **PayPal Developer Sandbox (`app/infrastructure/paypal.py`):** Targets `https://api-m.sandbox.paypal.com` using OAuth2 client credentials and deterministic `PayPal-Request-Id` headers. It attempts Payouts v1 (`POST /v1/payments/payouts`) first and falls back to Orders v2 (`POST /v2/checkout/orders`, `intent: CAPTURE`) on HTTP 403. Order creation does not settle funds; buyer approval and explicit capture (`POST /v1/orders/{order_id}/capture`) are required. Timeouts and ambiguous lookups stay held in `RECONCILE` / `NEEDS_REVIEW` rather than auto-releasing.
- **Webhooks (`POST /v1/webhooks/paypal`):** Verifies signatures through PayPal's `/v1/notifications/verify-webhook-signature` API, fails closed (`503`) when `PAYPAL_WEBHOOK_ID` or PayPal credentials are unset, and triggers provider lookup before settling or releasing.
- **Gemini 2.5 Flash (`app/infrastructure/gemini.py`):** Optional invoice extraction over the Gemini REST API via `httpx` (temperature `0.0`, JSON output mode, 10s timeout, daily quota tracked in `daily_quotas`). Untrusted invoice text is wrapped in `<<<UNTRUSTED_USER_INPUT` delimiters (`app/application/intent_extractor.py`). When `GEMINI_API_KEY` is unset or a call fails, it returns a labelled `RECORDED RUN` baseline.
- **MCP server (`app/mcp/server.py`):** Exposes `request_payment` and `get_mandate_status` over stdio (`mcp run app/mcp/server.py`), routed through the same authorization service as HTTP. See [docs/api.md](docs/api.md).

## Quick Start

### Prerequisites

- Python `3.12` (`>=3.12, <3.13`) — [`uv`](https://docs.astral.sh/uv/) recommended
- Node.js `>=22.12.0` and npm
- Docker with Compose (for local PostgreSQL 16)

### 1. Clone and configure

```bash
git clone https://github.com/maitray-agrawal/PHALANX.git
cd PHALANX
cp .env.example .env   # PowerShell: Copy-Item .env.example .env
```

Generate local secrets (printed to stdout only; never written to disk):

```bash
python scripts/gen_keys.py
```

In `.env`, set at least `POSTGRES_PASSWORD`, `PHALANX_APP_DB_PASSWORD`, `DATABASE_URL` (matching `PHALANX_APP_DB_PASSWORD` on `localhost:5433/phalanx_db`), and `SECRET_KEY` (>= 32 bytes). `MANDATE_SIGNING_KEY_HEX` can be left blank to derive the Ed25519 key from `SECRET_KEY` via HKDF. Leave `PAYPAL_*` and `GEMINI_API_KEY` blank to start without external credentials (PayPal dispatches fail closed with `503`; the Invoice Agent uses its labelled recorded baseline). Set `ADMIN_TOKEN` (>= 24 chars) if you need `/v1/admin/reset`. See `.env.example` and [docs/DEPLOY_GUIDE.md](docs/DEPLOY_GUIDE.md) for every variable.

### 2. Install, boot database, and run

```bash
# Install backend dependencies (including dev/test tools)
uv sync --extra dev
# Or with pip:
# python -m venv .venv && pip install -e ".[dev]"

# Start PostgreSQL 16 (host port 5433)
docker compose up -d db

# Run Alembic migrations (head: 004_daily_quotas), verify schema,
# install trg_deny_ledger_mutation, and seed the demo mandate/budget
uv run python scripts/boot.py

# Build the React frontend served by FastAPI from web/dist
cd web
npm ci
npm run build
cd ..

# Start the API and web console at http://127.0.0.1:8000
uv run uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

For full containerized startup (`db` + `api`), configure `.env` and run `docker compose up --build`. Liveness and readiness probes are at `GET /healthz` and `GET /readyz`.

### 3. Run tests and checks

```bash
# Backend checks
uv run ruff check .
uv run ruff format --check .
uv run mypy app
uv run bandit -r app
uv run pytest -q -rs
uv run pytest -q -m redteam
uv run pytest -q tests/unit/test_mcp_server.py tests/integration/test_mcp_vs_http.py

# Frontend checks (run inside web/)
cd web
npm test -- --run
npx tsc --noEmit
npm run lint
npm run build
```

PostgreSQL concurrency and migration tests require `TEST_DATABASE_URL` pointing to an isolated test database (see `.github/workflows/ci.yml`); load tests in `tests/load/` are skipped unless an API server is running at `http://localhost:8000`.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Backend | Python 3.12, FastAPI `0.115.8`, Pydantic `2.10.6`, Uvicorn `0.34.0`, `httpx` `0.28.1` |
| Data & migrations | PostgreSQL 16, SQLAlchemy `2.0.38`, Alembic `1.14.1` (4 revisions), `psycopg[binary]` `3.2.4` |
| Cryptography & agent API | `cryptography` `44.0.1` (Ed25519, HKDF), `rfc8785` `0.1.4`, `mcp` `1.3.0` |
| External services | PayPal Developer Sandbox (Payouts v1 / Orders v2), Gemini 2.5 Flash REST API (optional) |
| Frontend | React 19, TypeScript `~5.7.3`, Vite 6, custom CSS tokens (`web/src/styles/tokens.css`), `lucide-react` |
| Deployment & CI | Docker (multi-stage non-root build), Render (`render.yaml`), Neon PostgreSQL, GitHub Actions (`ci.yml`, `scheduled.yml`) |
| Quality & security | Pytest, Hypothesis, Vitest, Playwright, Ruff, Mypy, Bandit, `pip-audit`, Gitleaks, Trivy |

## Known Limitations

- **Sandbox only:** PayPal execution uses the Developer Sandbox. Completing Orders v2 capture requires a sandbox buyer login; live webhook delivery has not been exercised end to end (signature verification is unit-tested against forged headers).
- **Process-local state:** Webhook event deduplication (`processed_webhook_events`), request rate limiting, and reconciler backoff tracking live in memory per process.
- **Database role on hosted free tier:** On Neon's free tier, the app uses a single owner role; `trg_deny_ledger_mutation` guards against accidental `UPDATE`/`DELETE`, not a privileged user dropping the trigger.
- **Demo mode:** When `DEMO_MODE=true` (used on the hosted demo), `/v1/auth/demo-token` issues signed role tokens to visitors for persona switching, and tamper/restore endpoints operate on shared demo state.
- **Dependency advisories & git history:** Upstream advisories exist in pinned Python dependencies (ignored explicitly in `.github/workflows/ci.yml`'s `pip-audit` job) and frontend dev tooling (discarded before the runtime Docker stage). An old rotated credential exists in early git history. See [docs/SECURITY_BASELINE.md](docs/SECURITY_BASELINE.md).
- **Stub benchmark:** The 25-case invoice evaluation in `docs/evidence/invoice_agent_eval.md` uses an adversarial stub LLM to exercise the deterministic policy guardrail, not live Gemini accuracy.
- **Cold starts:** The hosted Render free-tier service sleeps when idle and takes roughly a minute to wake.

## Documentation

- [docs/architecture.md](docs/architecture.md) — hexagonal layers and database schema
- [docs/api.md](docs/api.md) — REST endpoints and MCP tools
- [docs/security.md](docs/security.md) — threat model and red-team catalog
- [docs/SECURITY_BASELINE.md](docs/SECURITY_BASELINE.md) — security baseline and dependency advisories
- [docs/DEPLOY_GUIDE.md](docs/DEPLOY_GUIDE.md) — Render and Neon deployment guide
- [docs/paypal-sandbox.md](docs/paypal-sandbox.md) — PayPal sandbox notes and evidence register
- [docs/testing.md](docs/testing.md) — testing strategy
- [docs/evidence/metrics.md](docs/evidence/metrics.md) — historical metrics snapshot

## Contributing, Security & License

- [CONTRIBUTING.md](CONTRIBUTING.md) — architecture invariants, setup, checks, and commit style
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) — community standards
- [SECURITY.md](SECURITY.md) — vulnerability reporting policy
- [LICENSE](LICENSE) — Apache License, Version 2.0 (`Copyright 2026 Maitray Agrawal / PHALANX`)

## Background

PHALANX began as an entry for the PayPal AI Hackathon 2026 and is not affiliated with PayPal. Built with Google Antigravity and Gemini models.
