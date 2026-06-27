# SRapi Architecture

SRapi is a self-hosted AI gateway: a single OpenAI-compatible HTTP surface that routes
requests through provider adapters (or a fingerprinted reverse proxy) to upstream AI
providers, with scheduling, rate limiting, billing, and a full admin console. The backend
is Go, the console is Next.js, and the contract is a single OpenAPI spec.

This file is the stable entry point at the repository root. The canonical, detailed
architecture documents live under `docs/requirements/`:

- Backend module boundaries and dependency direction: [`docs/requirements/ARCHITECTURE.md`](docs/requirements/ARCHITECTURE.md)
- Executable architecture requirements and gate mapping: [`docs/requirements/ARCHITECTURE_REQUIREMENTS.md`](docs/requirements/ARCHITECTURE_REQUIREMENTS.md)
- Module interface contracts: [`docs/requirements/MODULE_INTERFACE_CONTRACTS.md`](docs/requirements/MODULE_INTERFACE_CONTRACTS.md)
- Data model: [`docs/requirements/DATA_MODEL.md`](docs/requirements/DATA_MODEL.md)
- Security model: [`docs/requirements/SECURITY_MODEL.md`](docs/requirements/SECURITY_MODEL.md)

## Repository layout

```
apps/api/                 Go backend, single binary
  cmd/srapi/              Process entrypoint
  ent/schema/             Ent entity schemas (78), the DB models
  migrations/postgres/    Numbered Atlas migrations (up/down)
  internal/
    app/                  Startup, shutdown, worker orchestration
    config/               Env-var configuration (+ optional YAML override)
    httpserver/           HTTP layer: routing, middleware, gateway runtime
    modules/              Domain modules (46), each contract/ service/ store/
    platform/             Shared infra: crypto, db, redis, ratelimit,
                          circuitbreaker, taskqueue, otel, …
    persistence/          entstore/ (Ent) and redisstore/ implementations
    workers/              Background workers (24): token refresh, health probe,
                          billing, reminders, …
    openapi/              Generated Go types from the OpenAPI spec
apps/web/                 Next.js (App Router) admin + user console (TypeScript)
packages/openapi/         Source OpenAPI spec (multi-file) — the contract
packages/sdk/             Generated TypeScript SDK (types + client)
deploy/                   Docker Compose, observability config
specs/, docs/             Design specs, requirements, STATUS.md ledger
```

## Module layering

Each module under `internal/modules/<name>/` is split into:

- `contract/` — interfaces and DTOs other modules depend on.
- `service/` — business logic.
- `store/` — persistence, with an in-memory `store/memory/` variant alongside the
  Ent/Redis implementation (used by tests and `STORAGE_BACKEND=memory`).

Dependency direction is one-way: `httpserver → modules → platform`. Modules reach other
modules only through their `contract/` package, never their `service/`. The HTTP layer
composes everything via `runtimeState`. `make architecture-check` enforces this.

## Request data flow (gateway hot path)

A client request to the OpenAI-compatible surface flows:

```
client request
   │
   ▼
httpserver/server.go ............ middleware chain: recover, CORS, security headers,
   │                             request ID, tracing, concurrency, maintenance gate, RBAC
   ▼
runtime_gateway_handlers.go ..... parse into the canonical request; run admission
runtime_gateway_admission.go      (auth, rate limits / quota, balance reservation)
   │
   ▼
modules/scheduler ............... rank candidate accounts on health, quota, latency,
   │                             cost, quality; select one (records selection rationale)
   ▼
modules/provider_adapters ....... convert canonical → provider wire format and dispatch
   OR modules/reverse_proxy ...... TLS/HTTP-fingerprinted proxy for CLI / web-session accounts
   │
   ▼
upstream AI provider ............ OpenAI / Anthropic / Gemini / Vertex / Bedrock / …
   │
   ▼
runtime_gateway_streaming.go .... SSE / WebSocket passthrough with usage accumulation
runtime_gateway_failover.go ..... retry transient errors, fail over to next candidate,
   │                             classify permanent errors and cool down the account
   ▼
runtime_gateway_usage.go ........ record usage log, compute cost, debit balance, emit events
```

Non-chat surfaces (embeddings, images, audio, moderations, rerank, realtime, token
counting, native Gemini/Anthropic routes) reuse the same admission → scheduler →
adapter/proxy → usage pipeline.

## Contract and codegen

The OpenAPI spec at `packages/openapi/openapi.yaml` is the source of truth. Go types
(`internal/openapi/`) and the TypeScript SDK (`packages/sdk/`) are generated from it and
must stay in sync (`make openapi-codegen` / `openapi-ts-codegen`, with `-check` gates for
drift). Ent schemas drive the DB; schema changes require paired migrations.
