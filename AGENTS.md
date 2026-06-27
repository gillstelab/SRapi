# AGENTS.md

Operating rules for AI agents and contributors working in SRapi. For a build/test
command reference and a deeper architecture tour see [`CLAUDE.md`](CLAUDE.md) and
[`ARCHITECTURE.md`](ARCHITECTURE.md).

## Prime Directive
Write maintainable, simple, boring code. Prefer clarity over cleverness.
Do not introduce unnecessary abstraction, global state, hidden side effects, or large rewrites.
Read the actual source before editing; match the patterns already in the file you touch.

## What this repo is
A self-hosted AI gateway. One OpenAI-compatible HTTP surface routes requests through
provider adapters / a fingerprinted reverse proxy to upstream AI services, with
scheduling, rate limiting, billing, and a full admin console.

```
apps/api/         Go backend, single binary (cmd/srapi). The bulk of the system.
apps/web/         Next.js (App Router) admin + user console (TypeScript).
packages/openapi/ Source OpenAPI spec — the contract, source of truth.
packages/sdk/     Generated TypeScript SDK (do not hand-edit generated files).
specs/, docs/     Design specs, requirements, and the STATUS.md progress ledger.
```

## Repository Rules
- Before editing, inspect the existing architecture and follow existing patterns.
- Do not create a new framework/layer/helper unless at least 2 existing call sites need it.
- Prefer small, local changes over broad rewrites. Keep each change focused on one goal.
- Do not mix feature work, refactor, formatting, and dependency upgrades in the same change.
- Do not introduce new dependencies without explaining why existing tools are insufficient.

## Go backend (`apps/api/`)
- **Module layering.** Domain logic lives in `internal/modules/<name>/`, split into
  `contract/` (interfaces + DTOs), `service/` (business logic), and `store/`
  (persistence). The HTTP layer in `internal/httpserver/` wires modules together via
  `runtimeState`; modules do not import each other's `service/` directly — depend on
  the other module's `contract/` package. Shared infrastructure (crypto, db, redis,
  ratelimit, circuitbreaker, taskqueue, otel, …) lives in `internal/platform/`.
- **Dependency direction.** `httpserver → modules → platform`. Never the reverse.
  `internal/architecture` enforces this via `make architecture-check` — keep it green.
- **Stores have a memory implementation.** Every store ships a `store/memory/`
  in-memory variant alongside the Ent/Redis one, used by tests and
  `STORAGE_BACKEND=memory`. Add new store methods to every implementation.
- **OpenAPI-first.** `packages/openapi/openapi.yaml` is the contract. After changing it,
  run `make openapi-codegen` (Go types) and `make openapi-ts-codegen` (TS SDK) and keep
  both in sync — `make openapi-codegen-check` / `openapi-ts-codegen-check` gate drift.
  Do not hand-edit `internal/openapi/openapi.gen.go` or `packages/sdk/`.
- **Ent ORM.** Entity schemas are in `ent/schema/`. After editing a schema run
  `make ent-generate`; generated code under `ent/` is not edited by hand. Schema changes
  need a paired migration under `migrations/postgres/up,down/` (`make migration-diff` /
  `migration-hash`); `make migration-check` gates it.
- **Background work** belongs in `internal/workers/`; each worker implements
  `Start(ctx)` + `Shutdown(ctx)`.

## Frontend (`apps/web/`)
- All user-visible strings go through i18n: `t("section.key")` via `useLanguage()`, with
  identical key sets in `src/i18n/messages/{en,zh}.ts`. Do not hardcode UI copy.
- Use the design tokens (`text-srapi-*`, `bg-srapi-*`, `border-srapi-*`), never raw
  Tailwind palette colors — the tokens carry light/dark theming.
- Call the API through the generated SDK and the React Query hooks in `src/hooks/`; do
  not invent ad-hoc fetch wrappers. `make web-admin-sdk-route-check` checks admin routes
  resolve against the SDK.

## Code Quality Rules
- Functions small and single-purpose; avoid deep nesting, prefer early returns.
- Production Go files stay under 2180 lines and functions under 210 lines; the
  `make code-quality-check` gate (gofmt + vet + size caps) enforces this. Split before
  you hit the cap rather than after.
- Explicit names; avoid vague `data`, `result`, `manager`, `helper` unless domain-specific.
- No duplicated business logic — extract only when duplication is real, not speculative.
- Exported Go symbols and OpenAPI operations must be documented.
- Error handling is explicit and actionable; do not swallow errors. Wrap with context
  (`fmt.Errorf("...: %w", err)`).
- No dead code, unused parameters, unused files, or speculative TODOs.

## Security Constraints
- Provider credentials, payment config, proxy URLs, and secret settings are stored
  encrypted (`*_ciphertext` columns via `platform/crypto`). Never log, export, or return
  plaintext secrets, API keys, OAuth/refresh tokens, cookies, or Authorization headers.
- API keys are stored HMAC-hashed, never reversibly. Console auth uses session cookies
  with CSRF protection.
- Outbound dials pass the SSRF egress guard; do not bypass it for new upstream calls.
- Call out any security-sensitive change explicitly in your summary.
- `make secret-scan` must stay clean — no secrets in the tree.

## Architecture Constraints
- Preserve existing public API (OpenAPI contract + SDK) and backward compatibility unless
  the task explicitly requires changing them.
- Do not change database/schema/protocol behavior without paired migrations and tests.
- The gateway hot path (request → admission → scheduler → adapter/proxy → upstream →
  usage/billing) is latency-sensitive; keep changes there minimal and measured.

## Testing and Verification
Before saying a task is complete:
- Add or update tests for changed behavior. Go tests are table-driven and live next to
  the code (`*_test.go`); the gateway uses golden tests (`golden_conversion_test.go`,
  etc.) for canonical/wire-format conversions — regenerate goldens only when the change
  is intended. Frontend tests use Vitest (`apps/web` → `npm test`).
- Run the smallest relevant suite, e.g.
  `cd apps/api && go test ./internal/modules/<name>/...` or
  `go test ./internal/... -run TestName`.
- Run the relevant gates: `make architecture-check`, `make code-quality-check`, and the
  codegen/migration/lint checks for what you touched (`openapi-lint`,
  `openapi-codegen-check`, `ent-generate-check`, `migration-check`, `sdk-ts-typecheck`).
  `make check` runs the aggregate.
- Frontend: `cd apps/web && npm run typecheck`.
- Review the diff for unrelated or accidental changes before finishing.

## Keep docs honest
This repo's docs are meant to describe what exists, not what is aspired to. If your change
alters module boundaries, schema, the data flow, or a documented gate, update the relevant
doc (`ARCHITECTURE.md`, `docs/requirements/*`, `specs/plans/STATUS.md`) in the same change.

## Done Means
- The requested behavior works and is covered by tests.
- Tests and the relevant gates pass, or failures are explained.
- The diff is minimal, focused, and easy to review; no unrelated files changed.
- No new code smells, no leaked secrets, no codegen/migration drift.

## When Unsure
Ask before making architectural changes. If a change grows larger than expected, stop and
propose a smaller plan first.
