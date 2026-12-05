# Conduit

A self-hosted LLM gateway for teams: one API, any provider, full control.

**Companion project:** [conduit-cli](https://github.com/Spongy01/Conduit-cli) is a terminal client for this gateway. It lets you list the models your team key may use, chat interactively, or run one-shot prompts and pipes from scripts, all through the gateway and the models behind it.

---

## The Problem

When a team starts using LLMs, the usual path is: each developer gets their own API key, calls providers directly, and nobody knows what's being spent or on which models. As usage grows, this becomes a mess. Keys end up scattered across codebases, nothing enforces that a team only uses approved models, and the month ends with a billing surprise.

Conduit sits in front of your LLM providers and solves this. Teams get a single API key that routes through the gateway. An admin controls which models each team can access, sets rate limits, and enforces spending budgets, all without touching provider credentials.

---

## Architecture

A request flows through four layers:

```
Client Request
     │
     ▼
┌─────────────┐
│     Auth    │  Validates the Bearer API key against the teams table
│             │  (Redis-cached, Postgres-backed)
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Policy    │  Model access check, per-team rate limit (Redis token
│             │  bucket), and per-attempt budget reservation
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Router    │  Calls the requested model; on a retryable failure,
│             │  falls back to another provider (same tier, or a lower
│             │  tier if allowed) until one succeeds
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Provider   │  Translates the request and calls the upstream LLM API
└─────────────┘
```

**Stack:**
- **FastAPI**: async API server
- **PostgreSQL**: stores teams, models, and budget reservations (source of truth)
- **Redis**: team config caching and the per-team rate limiter's token bucket
- **asyncpg**: async PostgreSQL driver with connection pooling
- **httpx**: async HTTP client for provider calls
- **Prometheus + Grafana**: metrics scraping and three provisioned dashboards (operations, business, performance)
- **OpenTelemetry collector + Tempo**: distributed traces, tail-sampled in the collector and stored in Tempo

---

## Performance

Results from Locust load tests run separately against the gateway:

- **Throughput and overhead:** 100 RPS with under 2ms p95 gateway overhead.
- **Rate limiting:** the Redis Lua token bucket limiter was verified manually under concurrent load at 1000, 450 and 500 RPM, with zero over-limit requests getting through.

---

## Features

### Implemented
- **Multi-provider support**: OpenAI, Anthropic (Claude), Google Gemini, and Ollama (local models) via a common `BaseProvider` interface
- **Per-team API keys**: each team authenticates with a Bearer token; keys are managed via the Admin API
- **Model access control**: teams can only call models explicitly added to their `allowed_models` list
- **Streaming + non-streaming**: both modes are supported, and upstream errors surface as an HTTP error before any bytes are streamed, rather than mid-stream
- **Tiered fallback routing**: `allow_fallback` retries a request on another provider after a retryable failure (429/5xx or connection error); `allow_tier_downgrade` additionally allows dropping to a lower capability tier if no same-tier candidate is left. Non-retryable errors (400/401/403/422) are never retried
- **Rate limiting**: per-team requests-per-minute cap enforced with a Redis-backed token bucket (atomic via a Lua script); returns `429` with a `Retry-After` header
- **Budget enforcement**: cost is estimated and reserved against a team's `budget_limit` before every provider attempt, then reconciled against real token usage once the call completes; failed attempts release their reservation so fallback doesn't double-charge. (Automatic `budget_period` resets are not implemented yet, so `current_spend` only ever decreases via settlement/release.)
- **Redis-backed team config cache**: reads go through Redis (90s TTL) in front of Postgres; the gateway degrades to hitting Postgres directly if Redis is unavailable
- **Admin API**: full CRUD for teams and models; protected by a separate admin key
- **Cost & tier metadata**: models store `cost_per_input_token`/`cost_per_output_token` (for budget calculations) and a `tier` (for fallback ranking)
- **Observability**: the gateway exports 11 Prometheus metrics (6 counters, 2 gauges, 3 histograms) labelled by team, provider and model. They cover request outcomes and latency, provider attempts, fallbacks, rate-limit rejections, cache hits and misses, in-flight requests, time to first token and budget utilization. OpenTelemetry traces cover auth, model access, rate limiting, routing and each provider attempt, plus auto-instrumented FastAPI, Redis, Postgres and httpx calls, for about 22 spans across streaming and non-streaming requests. The collector tail-samples traces: it keeps every error, every request slower than 2s, and 5% of the rest. Three Grafana dashboards are provisioned. See [`docs/observability.md`](docs/observability.md)
- **Integration tests**: tests run against a real, running gateway instance backed by Postgres, Redis, and dummy provider servers (no mocks)

### Planned
- **Automatic budget period resets**: `budget_period` (daily/monthly) is stored per team but not yet enforced, so spend currently only resets via manual intervention
- **Redis response caching**: cache identical requests to reduce upstream API calls and cost
- **Usage logging & dashboard**: persist token counts and cost per request to Postgres for audit and per-team reporting

---

## Getting Started

### Prerequisites
- Docker and Docker Compose
- Python 3.11+
- Provider API keys for whichever providers you want to enable

### 1. Clone and configure

```bash
git clone https://github.com/Spongy01/Conduit.git
cd Conduit
```

Copy `.env.example` to `.env` and fill in real provider keys:

```bash
cp .env.example .env
```

`OPENAI_BASE_URL`, `ANTHROPIC_BASE_URL`, and `GEMINI_BASE_URL` are also read (defaulting to each provider's real API), which is mainly useful for pointing at the dummy provider servers under `tests/dummy_providers` during local development.

### 2. Start everything

```bash
docker compose -f infra/docker-compose.yaml up -d --build
# Gateway (:8000), Postgres, Redis, Prometheus, Grafana, otel-collector, Tempo
```

The `gateway` service builds from `infra/Dockerfile` and reads `.env` (via `env_file`); `DATABASE_URL`, `REDIS_HOST`, and `OTEL_EXPORTER_OTLP_ENDPOINT` are pinned in `infra/docker-compose.yaml` to the other compose services, so `.env` only needs to carry provider keys and `ADMIN_API_KEY`.

### 3. Run the server without Docker (optional)

For hot-reload during development, run the gateway directly against the Postgres/Redis containers instead (exposed on `localhost:5432`/`localhost:6379`):

```bash
pip install -r requirements.txt
set -a; source .env; set +a
uvicorn gateway.main:app --reload
```

### 4. Create a model and a team

```bash
# Register a model (tier ranks capability for fallback: higher = more capable)
curl -X POST http://localhost:8000/admin/v1/models \
  -H "X-Admin-Key: your-secret-admin-key" \
  -H "Content-Type: application/json" \
  -d '{"model_name": "gpt-4o", "provider": "openai", "cost_per_input_token": 0.0000025, "cost_per_output_token": 0.00001, "tier": 4}'

# Create a team
curl -X POST http://localhost:8000/admin/v1/teams \
  -H "X-Admin-Key: your-secret-admin-key" \
  -H "Content-Type: application/json" \
  -d '{"api_key": "team-key-abc", "team_id": "team-1", "team_name": "Backend Team", "allowed_models": ["gpt-4o"], "rate_limit": 100, "budget_limit": 50.0, "budget_period": "monthly"}'
```

#### Using local models (Ollama)

Run `ollama serve` with models pulled (`ollama list`), set `OLLAMA_BASE_URL` in `.env` (see `.env.example`), then register each local model with provider `ollama` and zero cost:

```bash
curl -X POST http://localhost:8000/admin/v1/models \
  -H "X-Admin-Key: your-secret-admin-key" \
  -H "Content-Type: application/json" \
  -d '{"model_name": "qwen3.5:4b", "provider": "ollama", "cost_per_input_token": 0.0, "cost_per_output_token": 0.0, "tier": 2}'
```

Then add the model name to a team's `allowed_models`. `max_tokens` is optional: omit it and local models run to completion. `tests/seed_db.py` seeds `qwen3.5:9b`, `qwen3.5:4b`, `gemma4:e4b` and a `team-delta` that can use them.

### 5. Make a request

```bash
curl -X POST http://localhost:8000/api/v1/chat/completion \
  -H "Authorization: Bearer team-key-abc" \
  -H "Content-Type: application/json" \
  -d '{"model": "gpt-4o", "messages": [{"role": "user", "content": "Hello!"}], "allow_fallback": true}'
```

To see which models a team key may use:

```bash
curl http://localhost:8000/api/v1/models -H "Authorization: Bearer team-key-abc"
# {"models": [{"name": "gpt-4o", "provider": "openai", "tier": 4}]}
```

---

## Deployment

Conduit runs on AWS EC2 as the same Docker Compose stack described above, with an nginx front door in front of the gateway. Local models are served from my Mac and reached over Tailscale. Only the two public API paths, `/api/v1/chat/completion` and `/api/v1/models`, are exposed, while admin and Grafana stay private. See [`infra/aws-runbook.md`](infra/aws-runbook.md).

---

## Admin API Reference

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/admin/v1/teams` | List all teams (full keys included; admin only) |
| `POST` | `/admin/v1/teams` | Create a team |
| `PATCH` | `/admin/v1/teams/{api_key}` | Update team config |
| `DELETE` | `/admin/v1/teams/{api_key}` | Revoke a team |
| `GET` | `/admin/v1/models` | List registered models with pricing |
| `POST` | `/admin/v1/models` | Register a model |
| `PATCH` | `/admin/v1/models/{model_name}` | Update model metadata |
| `DELETE` | `/admin/v1/models/{model_name}` | Remove a model |

All admin endpoints require the `X-Admin-Key` header.

### Admin page

`GET /admin/ui` serves a small web page for managing teams and models without `curl`: list/create teams (it generates a strong random API key and shows it in full once), tick which models a team may use, edit rate limit and budget, revoke a team, and add/edit/delete models (costs entered per 1M tokens; Ollama models are free).

Open `http://localhost:8000/admin/ui` and enter the admin key (kept in the page's memory only; reloading asks again). On a deployed gateway, reach it over an SSH tunnel or a private network such as a Tailscale tailnet, **never through the public URL**: the public front door should forward only `/api/v1/chat/completion` and `/api/v1/models`. The page loads no external scripts or fonts and is served with a strict Content-Security-Policy.

### Request limits

Oversized requests are rejected with HTTP `413` and a JSON `detail`, so a caller can't tie up the model backends with huge prompts. Configure via env vars (invalid or non-positive values fall back to the default with a warning):

| Variable | Default | Limit |
|----------|---------|-------|
| `MAX_REQUEST_BYTES` | `1000000` | HTTP request body size (POST/PUT/PATCH, checked before auth) |
| `MAX_PROMPT_CHARS` | `100000` | total characters of `content` across all chat messages |
| `MAX_MESSAGES` | `200` | number of messages in a chat request |
| `MAX_OUTPUT_TOKENS` | `4096` | ceiling on generated tokens: a larger `max_tokens` is clamped to it, and Ollama requests without `max_tokens` get it |

The prompt and message limits are checked after authentication and the model-access check, but before rate limiting and budget, so a rejected request costs nothing. `infra/docker-compose.prod.yaml` sets tighter values.

---

## Running Tests

The suite runs the gateway app in-process and spins up its own dummy provider servers, so the only thing it needs running is Postgres and Redis. It uses its **own database, `conduit_test`** (created automatically on first run), so it never touches the data in the `conduit` database your running gateway and demos use.

```bash
# 1. Postgres + Redis (the rest of the stack can stay up or down)
docker compose -f infra/docker-compose.yaml up -d postgres redis

# 2. Run the tests
ADMIN_API_KEY=test-admin-key OPENAI_API_KEY=dummy ANTHROPIC_API_KEY=dummy GEMINI_API_KEY=dummy pytest
```

`tests/conftest.py` builds the schema from `infra/init.sql` and truncates `teams`, `models`, and `reservations` around each test. It refuses to run if `TEST_DATABASE_URL` points at a database whose name doesn't end in `_test`. `tests/clear_db.py` empties the test database; `tests/seed_db.py` seeds the demo database (`conduit`), and `tests/loadtest/locustfile.py` load-tests against it.

---

## Compose Profiles

`infra/docker-compose.yaml` has three opt-in profiles on top of the base stack (gateway, Postgres, Redis, Prometheus, Grafana, otel-collector, Tempo), for when you want dummy providers, seed data, or load testing without running anything on the host.

```bash
# Dummy OpenAI/Anthropic/Ollama servers on :8001/:8002/:8003. The
# .env.example defaults already point the gateway at these, so
# `docker compose up` with the dummy profile works with no edits.
docker compose -f infra/docker-compose.yaml --profile dummy up -d

# One-shot job that seeds Postgres with the same models/teams as
# tests/seed_db.py. Waits for Postgres's healthcheck, then exits.
docker compose -f infra/docker-compose.yaml --profile seed up seed

# Locust web UI on :8089, pointed at the gateway service.
docker compose -f infra/docker-compose.yaml --profile locust up -d locust
```

Profiles combine with each other and with the base stack, e.g. `--profile dummy --profile seed --profile locust up -d` brings up everything at once for an end-to-end load test against dummy providers.

---

## Roadmap

- [ ] **Automatic budget period resets**: daily/monthly rollover of `current_spend` based on each team's `budget_period`
- [ ] **Redis response caching**: cache identical requests to cut upstream calls and cost
- [ ] **Usage dashboard**: per-team spend and request volume reporting, backed by persisted per-request usage logs
