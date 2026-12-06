# Observability

Conduit exposes two kinds of telemetry:

- **Prometheus metrics**, scraped from `GET /metrics` in text exposition format.
- **OpenTelemetry traces**, exported over OTLP/gRPC to whatever collector `OTEL_EXPORTER_OTLP_ENDPOINT` points at (default `http://localhost:4317`).

Both are configured in `gateway/main.py`'s `lifespan` handler. Metric objects live in `gateway/core/metrics.py`; the shared tracer lives in `gateway/core/tracer.py`. Everything else in this doc is call sites in the request path that use those two modules.

## 1. Metrics reference

All metric names below are exact Prometheus names — the string you'd type into a PromQL query. Every metric is defined once, as a module-level singleton, in `gateway/core/metrics.py`.

### `requests_total` (Counter)

- **Labels:** `team_id`, `provider`, `model`, `status`
- **`status` values:** `success`, `http_<code>` (e.g. `http_429`, `http_402`, `http_403`, `http_503`, `http_500`), `error` (unhandled exception)
- **What it measures:** One increment per chat completion request, at the point the gateway has finished responding to the client (including the full streamed body for streaming requests — see the trace/timing note in `gateway/api/chat.py`'s `_stream_with_metrics`). `provider`/`model` reflect the model the client *originally requested*, not whatever a fallback ended up serving — labels are fixed at request start because `inflight_requests`' `inc()`/`dec()` pair (below) needs a stable label set before routing has resolved anything.
- **Why it matters operationally:** This is the top-level "is the gateway healthy for this team" signal. `sum by (status) (rate(requests_total[5m]))` tells you the overall error mix; `sum by (team_id) (rate(requests_total{status!="success"}[5m]))` tells you which teams are actually seeing failures right now (as opposed to `ratelimit_rejections_total`, which tells you *why* — see below).
- **Instrumented in:** `gateway/api/chat.py` — the `finally` block in `chat_completion` (line 224) for non-streaming requests and every request that fails before a `StreamingResponse` is constructed; `_stream_with_metrics`'s `finally` block (line 110) for requests that make it to a streamed response.

### `provider_requests_total` (Counter)

- **Labels:** `provider`, `model`, `status`
- **`status` values:** `success`, `retryable_error`, `non_retryable_error`, `budget_blocked`
- **What it measures:** One increment per *attempt* against a specific upstream provider — every candidate the router tries, including budget-skipped ones and any that get retried via fallback. Unlike `requests_total`, this is keyed by the actual provider/model attempted, so a single client request that falls back twice produces up to three increments here.
- **Why it matters operationally:** This is the metric for "is a specific upstream provider degraded." `sum by (provider, status) (rate(provider_requests_total[5m]))` isolates a single flaky provider from the rest of the fleet — useful before it gets bad enough to show up as user-facing latency or errors in `requests_total`.
- **Instrumented in:** `gateway/router/router.py`, inside the per-candidate loop in `route_request` — one increment per outcome branch: unregistered-provider (line 159), budget-reservation failure (line 172), successful attempt (line 189), HTTP failure (line 208), connection error (line 232), unexpected exception (line 251).

### `fallback_events_total` (Counter)

- **Labels:** `from_provider`, `to_provider`, `model`
- **What it measures:** One increment every time routing moves from one candidate to the next (i.e. every candidate attempted after the first). `model` is the *originally requested* model, so this answers "how often does a request for model X end up leaving provider A for provider B."
- **Why it matters operationally:** A rising rate on a specific `from_provider` is an early warning that provider is unreliable, independent of whether the fallback itself succeeded. `sum by (from_provider, to_provider) (rate(fallback_events_total[15m]))` is the fastest way to see fallback traffic patterns — e.g. "we're constantly routing openai → anthropic," which is worth investigating even if end users never see an error.
- **Instrumented in:** `gateway/router/router.py`, top of the per-candidate loop in `route_request` (line 143), right before attempting any candidate past the first.

### `ratelimit_rejections_total` (Counter)

- **Labels:** `team_id`, `model`
- **What it measures:** One increment every time the token-bucket rate limiter's Lua script returns "no token available" for a request.
- **Why it matters operationally:** Distinguishes "this team is being rate-limited" from "this team's requests are failing for some other reason" — both show up as non-success in `requests_total`, but only this metric tells you it's a capacity/quota issue, not a bug. `topk(10, sum by (team_id) (rate(ratelimit_rejections_total[5m])))` surfaces which teams are actually hitting their limits and how often, which is the signal you'd use to decide whether to raise a specific team's `rate_limit` or investigate a runaway client.
- **Instrumented in:** `gateway/policy/rate_limiter.py`, inside `check_rate_limit` (line 66), only on the rejection path.

### `cache_hits_total` / `cache_misses_total` (Counters)

- **Labels:** `cache_type` (currently only ever `"team_config"`)
- **What they measure:** Every call to `cache.get_team_config` (the Redis-backed cache in front of Postgres for team config) increments exactly one of these — a hit when the Redis hash exists, a miss when it doesn't. A Redis connection error is neither (see the note in `gateway/core/cache.py` — it falls through to a plain warning log, not a miss increment, since it's an infrastructure failure rather than a genuine cache-lookup outcome).
- **Why it matters operationally:** `sum(rate(cache_hits_total[5m])) / (sum(rate(cache_hits_total[5m])) + sum(rate(cache_misses_total[5m])))` is your cache hit ratio. A sudden drop means either the 90-second TTL is too short for your traffic pattern, or (as documented in the codebase) team dicts carrying a Postgres `Decimal` `current_spend` are silently failing to write into Redis — a pre-existing bug this instrumentation makes directly visible in a way it wasn't before.
- **Instrumented in:** `gateway/core/cache.py`, inside `get_team_config` — hit (line 20), miss (line 26).

### `inflight_requests` (Gauge)

- **Labels:** `team_id`, `provider`, `model`
- **What it measures:** Requests currently being processed, incremented at the very start of `chat_completion` and decremented once the response is fully complete (including, for streaming, once the last chunk has been sent — see the design note in `gateway/api/chat.py`). Labels are fixed at the originally-requested model/provider for the same reason as `requests_total`.
- **Why it matters operationally:** This is your real-time concurrency/load gauge — useful both for capacity planning (`sum(inflight_requests)` across the fleet) and for catching stuck requests (a value that never returns to zero for a given `team_id`/`provider`/`model` combination after traffic stops is a leak — either a hung upstream call or a bug in the instrumentation itself).
- **Instrumented in:** `gateway/api/chat.py` — incremented once per request (line 127); decremented either in `chat_completion`'s own `finally` (line 222, non-streaming and pre-stream failures) or in `_stream_with_metrics`'s `finally` (line 108, once a stream is fully drained).

### `budget_utilization` (Gauge)

- **Labels:** `team_id`
- **What it measures:** `current_spend / budget_limit` for a team, read fresh from Postgres immediately after a budget settlement succeeds. **Not clamped to 1.0** — `settle_budget` can push `current_spend` slightly above `budget_limit` when actual token usage exceeds the pre-call estimate, and a gauge that silently clamped at 1.0 would hide genuine overspend from anyone watching it.
- **Why it matters operationally:** This is the metric to alert on for "team is about to get budget-blocked." `budget_utilization > 0.8` is a reasonable warning threshold; `budget_utilization > 1.0` means a team is already over budget (new requests will start getting `budget_blocked` provider attempts and, if every candidate is blocked, a 402 to the client) and should page whoever owns that team's budget.
- **Instrumented in:** `gateway/api/chat.py`, inside `_settle_quietly` (line 54) — the single function every settlement path (streaming and non-streaming) funnels through, so this covers every settlement with no duplicated call sites.

### `request_duration_seconds` (Histogram)

- **Labels:** `team_id`, `provider`, `model`, `status`
- **Buckets:** `0.1, 0.25, 0.5, 1.0, 2.5, 5.0, 10.0, 30.0` seconds
- **What it measures:** End-to-end request duration, from the moment `chat_completion` starts to the moment the response (or full stream) is complete. Same finalization timing and label semantics as `requests_total` and `inflight_requests` — recorded in the exact same `finally` blocks.
- **Why it matters operationally:** The metric for SLA/latency-percentile tracking. `histogram_quantile(0.95, sum by (le) (rate(request_duration_seconds_bucket[5m])))` gives fleet-wide p95; slicing by `team_id` or `provider` isolates whether a latency regression is global or scoped to one team/provider.
- **Instrumented in:** `gateway/api/chat.py`, same two `finally` blocks as `requests_total` (lines 108-110 and 222-224).

### `provider_latency_seconds` (Histogram)

- **Labels:** `provider`, `model`, `status`
- **Buckets:** same as `request_duration_seconds` — `0.1, 0.25, 0.5, 1.0, 2.5, 5.0, 10.0, 30.0` seconds
- **What it measures:** Wall-clock time of a single provider attempt (`_start_attempt` in `router.py`) — i.e. how long the actual upstream call took, not including budget reservation or any prior failed attempts in the same request. Only observed around real provider calls; budget-blocked skips never reach a provider and don't record here.
- **Why it matters operationally:** This is what actually drives `request_duration_seconds` when a request is slow — use it to tell "our gateway is slow" apart from "OpenAI is slow today." `histogram_quantile(0.95, sum by (le, provider) (rate(provider_latency_seconds_bucket[5m])))` compared across providers is the fastest way to spot one provider quietly degrading before it starts causing fallbacks or timeouts.
- **Instrumented in:** `gateway/router/router.py`, immediately around `_start_attempt` inside `route_request` — success (line 192), HTTP failure (line 211), connection error (line 235).

### `time_to_first_token_seconds` (Histogram)

- **Labels:** `provider`, `model`
- **Buckets:** `0.05, 0.1, 0.25, 0.5, 1.0, 2.5, 5.0` seconds
- **What it measures:** Time from request start to the first chunk yielded to the client on a streaming request. Only recorded once per request, on the first chunk.
- **Why it matters operationally:** For streaming clients, this is the metric that tracks *perceived* responsiveness — a user watching a chat UI cares about time-to-first-token far more than total request duration. A regression here (independent of `request_duration_seconds`) usually means something is buffering upstream — worth checking before assuming the whole request got slower.
- **Instrumented in:** `gateway/api/chat.py`, inside `_stream_with_metrics` (line 99), on the first iteration of the wrapped generator only.

## 2. Traces reference

Every manual span uses the tracer defined once in `gateway/core/tracer.py` (`tracer = trace.get_tracer("conduit.gateway")`) and is created via `tracer.start_as_current_span(...)`. Auto-instrumentation (configured in `gateway/main.py`'s `lifespan`) covers the FastAPI ASGI layer, asyncpg queries, Redis commands, and httpx outbound calls — none of that is duplicated by manual spans; the manual spans exist specifically for the logical steps auto-instrumentation can't see (rate limiting, model access checks, routing/fallback decisions).

### `conduit.auth`

- **Wraps:** `authenticate()` — the FastAPI dependency that validates the API key and resolves the team config.
- **Attributes:** `team_id` (string) — set once the team is resolved (not present on the span if authentication fails before that point, e.g. a malformed header).
- **File:** `gateway/auth/authenticate.py`, line 15.
- **Auto-instrumentation alongside it:** `get_team_config` underneath this span either hits Redis (a `redis` auto-instrumented `HGETALL` span) or, on a cache miss, falls through to Postgres (an `asyncpg` auto-instrumented query span) followed by a Redis `HSET` to populate the cache. Both appear as child spans of `conduit.auth`.

### `conduit.rate_limit`

- **Wraps:** `check_rate_limit()` — the entire token-bucket check, not just the Redis call.
- **Attributes:** `team_id` (string), `allowed` (bool) — the Lua script's outcome.
- **File:** `gateway/policy/rate_limiter.py`, line 42.
- **Auto-instrumentation alongside it:** The `redis` auto-instrumentor produces a child span for the `EVAL` call that runs the Lua script.

### `conduit.model_access`

- **Wraps:** `raise_if_model_not_allowed()`.
- **Attributes:** `model_requested` (string), `allowed` (bool).
- **File:** `gateway/policy/model_access.py`, line 9.
- **Auto-instrumentation alongside it:** None — this is a pure in-memory list check against the team's already-resolved `allowed_models`, no I/O happens under this span.

### `conduit.route_request`

- **Wraps:** `route_request()` — the entire routing/fallback function, from resolving the requested model through to returning a winning generator (or raising).
- **Attributes:** none directly on this span (it's a grouping span; the interesting detail is on its `conduit.provider.attempt` children).
- **File:** `gateway/router/router.py`, line 123.
- **Auto-instrumentation alongside it:** None directly on this span, but its children (`conduit.provider.attempt`, below) have plenty.

### `conduit.provider.attempt`

- **Wraps:** One iteration of the per-candidate loop inside `route_request` — a child span of `conduit.route_request`, one per candidate (the originally requested model plus every fallback candidate actually attempted, including budget-skipped ones).
- **Attributes:**
  - `provider` (string) — the candidate's provider.
  - `model` (string) — the candidate's model name (differs from the originally requested model for fallback attempts).
  - `attempt_number` (int) — 1-indexed; 1 is always the originally requested model.
  - `is_fallback` (bool) — `attempt_number > 1`.
  - `outcome` (string) — `success`, `retryable_error`, `non_retryable_error`, or `budget_blocked`. Same vocabulary as `provider_requests_total`'s `status` label.
- **File:** `gateway/router/router.py`, line 148.
- **Auto-instrumentation alongside it:** An `asyncpg` span for the budget reservation `INSERT`/`UPDATE` (and, on failure, another for the release). For attempts that get past budget reservation, an `httpx` span for the actual outbound call to the provider — this is where you'll see the real request/response to OpenAI/Anthropic/Gemini/Ollama.

### Sampling

The gateway itself does not sample: `gateway/main.py` installs a `BatchSpanProcessor` with the default sampler, so every span is exported over OTLP to the collector. Sampling is decided downstream, in the collector (`infra/otel-collector-config.yml`), using the `tail_sampling` processor. It buffers each trace for `decision_wait: 10s`, then keeps the whole trace if any of these policies match:

| Policy | Keeps |
|--------|-------|
| `slow-requests` | traces slower than 2000 ms |
| `errors` | traces with an `ERROR` status |
| `probabilistic` | 5% of all other traces |

Kept traces go to Tempo, and the rest are dropped. Because the decision is made after the trace completes, every error and slow request is retained, while about 95% of fast, successful requests are not stored. Metrics are not sampled, so counters and histograms reflect all traffic.

## 3. Sample request trace

A single non-streaming request that passes through the rate limiter (allowed) and succeeds on the first provider attempt (no fallback). Timings are illustrative, not measured — real numbers depend entirely on the upstream provider's latency.

```
POST /api/v1/chat/completion                                    (auto: FastAPI root span)   0ms ──────────────────────► 182ms
│
├─ conduit.auth                                                                              0ms ──► 12ms
│  └─ redis: HGETALL team:sk-...:config                          (auto)                      1ms ──► 3ms      [cache hit]
│
├─ conduit.model_access                                                                      12ms ─► 12.1ms
│
├─ conduit.rate_limit                                                                         12ms ─► 17ms
│  └─ redis: EVAL <lua-sha>                                       (auto)                     13ms ─► 16ms     [allowed=true]
│
├─ conduit.route_request                                                                      17ms ─► 175ms
│  └─ conduit.provider.attempt  {provider=openai, model=gpt-4o,
│                                 attempt_number=1, is_fallback=false,
│                                 outcome=success}                                            18ms ─► 174ms
│     ├─ asyncpg: INSERT INTO reservations ...                    (auto, reserve_budget)      19ms ─► 22ms
│     └─ httpx: POST https://api.openai.com/v1/chat/completions   (auto)                      23ms ─► 172ms
│
└─ asyncpg: UPDATE teams SET current_spend = ...                  (auto, settle_budget,        175ms ─► 180ms
             via _settle_quietly — not under any conduit.* span,
             since settlement happens after route_request returns)
```

Notes on reading this:

- `conduit.auth`, `conduit.model_access`, `conduit.rate_limit`, and `conduit.route_request` are all siblings directly under the FastAPI root span, in the order `chat_completion` calls them.
- The settlement call (`_settle_quietly` → `settle_budget` → an `asyncpg` UPDATE) happens *after* `route_request` returns, so it's not nested under `conduit.route_request` — it's a direct child of the FastAPI root span, same as the `conduit.*` spans. There's no manual span around settlement itself; only the auto-instrumented Postgres query span marks it.
- If this had been a **streaming** request, the shape above would be identical up through `conduit.route_request` returning a generator — but the settlement span (and the rest of the response) would occur much later in wall-clock time, since `chat_completion` returns a `StreamingResponse` immediately and Starlette drains the generator (and eventually calls `_settle_quietly`) afterward, still within the same FastAPI root span's lifetime.
- If the rate limiter had rejected the request (`allowed=false`), the trace would end after `conduit.rate_limit` with a 429 — no `conduit.route_request` span would exist at all.
- If the first provider attempt had failed with a retryable error and fallback succeeded, you'd see a second `conduit.provider.attempt` sibling span (`attempt_number=2, is_fallback=true, outcome=success`) under `conduit.route_request`, and a `fallback_events_total{from_provider="openai", to_provider="..."}` increment alongside it.

## 4. Dashboard suggestions

Three dashboards, each with a distinct audience: **Operations** (on-call, "is it broken"), **Business** (product/account management, "who's using what and are they near their limits"), **Performance** (engineering, "where is time going").

### Operations dashboard

| Panel | Metric(s) | PromQL |
|---|---|---|
| Overall success rate | `requests_total` | `sum(rate(requests_total{status="success"}[5m])) / sum(rate(requests_total[5m]))` |
| Error breakdown by status | `requests_total` | `sum by (status) (rate(requests_total{status!="success"}[5m]))` |
| Provider health | `provider_requests_total` | `sum by (provider, status) (rate(provider_requests_total[5m]))` |
| Fallback rate | `fallback_events_total` | `sum by (from_provider, to_provider) (rate(fallback_events_total[15m]))` |
| Rate-limited teams (top 10) | `ratelimit_rejections_total` | `topk(10, sum by (team_id) (rate(ratelimit_rejections_total[5m])))` |
| Cache hit ratio | `cache_hits_total`, `cache_misses_total` | `sum(rate(cache_hits_total[5m])) / (sum(rate(cache_hits_total[5m])) + sum(rate(cache_misses_total[5m])))` |
| Current load (in-flight) | `inflight_requests` | `sum(inflight_requests)` (and `sum by (provider) (inflight_requests)` as a secondary panel) |
| No-provider-available rate | `requests_total` | `sum(rate(requests_total{status="http_503"}[5m]))` |

Alerting candidates: success rate panel below ~99%, any single provider's `non_retryable_error`/`retryable_error` rate spiking, `inflight_requests` for any single label combination staying nonzero long after traffic should have stopped (a leak).

### Business dashboard

| Panel | Metric(s) | PromQL |
|---|---|---|
| Requests per team | `requests_total` | `sum by (team_id) (rate(requests_total[1h]))` |
| Budget utilization by team (table, sorted descending) | `budget_utilization` | `budget_utilization` |
| Teams near/over budget | `budget_utilization` | `budget_utilization > 0.8` |
| Model popularity | `requests_total` | `sum by (model) (rate(requests_total[1h]))` |
| Provider mix (attempt share) | `provider_requests_total` | `sum by (provider) (rate(provider_requests_total[1h]))` |
| Fallback destination share (where spend shifts to) | `fallback_events_total` | `sum by (to_provider) (rate(fallback_events_total[1h]))` |
| Team growth trend | `requests_total` | `sum by (team_id) (increase(requests_total[7d]))` |

This dashboard intentionally has no latency panels — that's Performance's job — and no raw error-code breakdowns — that's Operations'. It answers "who is using Conduit, how much, and who's approaching a budget wall."

### Performance dashboard

| Panel | Metric(s) | PromQL |
|---|---|---|
| End-to-end latency (p50/p95/p99) | `request_duration_seconds` | `histogram_quantile(0.95, sum by (le) (rate(request_duration_seconds_bucket[5m])))` (repeat for 0.5/0.99) |
| Latency by provider | `provider_latency_seconds` | `histogram_quantile(0.95, sum by (le, provider) (rate(provider_latency_seconds_bucket[5m])))` |
| Latency by team (outlier detection) | `request_duration_seconds` | `histogram_quantile(0.95, sum by (le, team_id) (rate(request_duration_seconds_bucket[5m])))` |
| Time to first token (streaming UX) | `time_to_first_token_seconds` | `histogram_quantile(0.95, sum by (le, provider) (rate(time_to_first_token_seconds_bucket[5m])))` |
| Slow-request rate (>2.5s) | `request_duration_seconds` | `1 - (sum(rate(request_duration_seconds_bucket{le="2.5"}[5m])) / sum(rate(request_duration_seconds_count[5m])))` |
| Provider latency vs. gateway overhead | `provider_latency_seconds`, `request_duration_seconds` | Two lines on one panel: `histogram_quantile(0.95, sum(rate(provider_latency_seconds_bucket[5m])) by (le))` vs. the equivalent for `request_duration_seconds` — the gap between them is gateway-side overhead (auth, rate limiting, routing logic, budget bookkeeping). |

The last panel is the most useful one for catching a regression in Conduit's own code (as opposed to an upstream provider getting slower) — if `request_duration_seconds` p95 rises but `provider_latency_seconds` p95 doesn't, the gateway itself got slower.
