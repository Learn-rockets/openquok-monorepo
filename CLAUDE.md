# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

OpenQuok is an agent-native social media scheduling workspace (draft → review/approve → publish across Facebook, Threads, Instagram, LinkedIn, X, YouTube, TikTok, Bluesky, Dev.to, Skool). pnpm workspace monorepo; Node 24+, pnpm via Corepack (`corepack enable`). Root `preinstall` enforces pnpm.

Detailed, path-scoped conventions live in `.cursor/rules/*.mdc` (each has `globs` in its frontmatter). **Before editing an area, read the matching rule(s)** — they are the authoritative project conventions and are much more detailed than this file.

## Packages

| Path | Package name | What it is |
|---|---|---|
| `backend/` | `backend` | Express API (Supabase DB/Auth, Redis, R2, Stripe, Resend), MCP server (`backend/mcp/`), social provider integrations (`backend/integrations/providers/<network>/`) |
| `orchestrator/` | `openquok-orchestrator` | Flowcraft graphs executed by BullMQ workers (integration token refresh, notification email, scheduled social post) |
| `web/` | `web` | SvelteKit (Svelte 5) app: dashboard, public marketing/pSEO pages, docs (`web/src/content/docs`, mdsvex) |
| `common/` | `openquok-common` | Shared TS types/constants used by backend, web, extension |
| `agent/` | `@openquok/auto-cli` | `openquok` CLI (yargs) + agent skills in `agent/skills/` (MIT-licensed; rest of repo is AGPL) |
| `agent/server/` | `@openquok/cli-auth-server` | CLI device-flow auth server |
| `sdk/` | `@openquok/node-sdk` | Typed Node client for the public API |
| `extension/` | — | Browser extension (Vite), used e.g. for Skool connection |
| `infra/` | — | Docker Compose self-host stack (`infra/self-host`), Coolify |

`backend` and `orchestrator` depend on each other (a known, accepted pnpm cyclic-workspace warning). Backend services import `openquok-orchestrator` to enqueue work; the orchestrator imports backend config/services/repositories.

## Commands

Run from repo root unless noted.

```bash
pnpm common:build                 # required before backend/web consume common changes
pnpm build:deps                   # common → backend → orchestrator → sdk
pnpm backend:dev                  # predev builds common+backend+orchestrator, then tsx watch app.ts
pnpm web:dev                      # vite dev (also regenerates icons + docs MCP index)
pnpm web:check                    # svelte-kit sync + svelte-check (type check)
pnpm backend:lint                 # eslint (web: pnpm --filter ./web lint)
pnpm orchestrator:dev:worker:scheduled-social-post-bullmq   # also :integration-refresh-, :notification-email-

# Tests
pnpm backend:test:unit            # all backend *.unit.test.ts (Jest)
pnpm --filter ./backend test:unit services/PostsService.unit.test.ts   # single backend unit file / name fragment
pnpm --filter ./backend exec jest tests/e2e/user.e2e.test.ts --runInBand   # single e2e/integration file (NODE_ENV=development)
pnpm backend:test:integration     # needs local Supabase + env
pnpm backend:test:e2e
pnpm orchestrator:test:unit
pnpm agent:test:unit              # Vitest
pnpm --filter ./web test:unit -- --run path/to/file.test.ts

# Database (Supabase)
pnpm backend:db:aggregate-migrations-all   # regenerate backend/supabase/migrations from backend/supabase/db
pnpm backend:db:typegen                    # regenerate backend/types/table-types.ts from local Supabase

# Troubleshooting
pnpm backend:rebuild:all          # delete stale *.js shadowing *.ts in backend/, then rebuild
```

`backend/package.json` and `orchestrator/package.json` contain many focused `test:unit:*`, `test:integration:*`, `test:e2e:*` scripts — check there before composing a Jest command. Backend Jest logs suppress info/debug; set `BACKEND_TEST_VERBOSE_LOGS=true` to see them.

## Backend architecture

Request flow: `routes/` → `data/schemas` (Zod `validateXxxRequest` middleware) → `controllers/` → `services/` → `repositories/` (Supabase). Wire each layer in its `index.ts` (dependency injection via constructors). Key rules (see `backend-api-layers.mdc`):

- Services return persistence-aligned `*Like` types (defined in `utils/dtos/`, snake_case); **controllers** map to camelCase API DTOs right before `res.json`. Don't add parallel `*Row` types in repositories.
- Controllers: single `try/catch`, `next(error)` (never throw). Domain errors extend `AppError` (`errors/`); `ErrorController` handles them by `statusCode`.
- Global auth in `middlewares/core.ts` applies to everything under `/api/v1` except `publicPaths`; anonymous routes must be added there, while protected methods on the same prefix keep route-level auth.
- **Config**: read env only through `config` from `backend/config/GlobalConfig.ts`; never `process.env`/`getEnv` in connections/services/controllers/repositories/providers/middlewares. New env vars → update `.env*.example` files (including `orchestrator/.env.production.example`) and the web configuration docs.
- Service caching: `CacheService.getOrSet` with domain `CACHE_KEYS`, explicit invalidation after writes (`backend-service-cache.mdc`).
- Public API routes (`routes/publicApi/`) must stay in sync with Swagger JSDoc, `sdk/`, `apis-*` docs, and the CLI when exposed (`public-api-surface-sync.mdc`).
- Adding a social network: follow `add-social-provider-integration.mdc` (touches backend, web, docs, catalog, SEO in one PR).

### Supabase SQL

Author SQL only in `backend/supabase/db/<module>/`; `backend/supabase/migrations/` is **generated** by the aggregate scripts — don't hand-edit it. File name `<NNN>_<YYYYMMDD>_<scope>.sql` with the real current date; scopes `tables`, `indexes`, `rlsgrants`, `functions`, `seed`, `cron` kept in separate files. New modules must be added to `MODULE_ORDER` in `backend/scripts/aggregate_migrations_all.mjs`. New tables also need cleanup in `backend/tests/helpers/userTestHelper.ts`.

## Orchestrator architecture

Flows are either `in_process` or `bullmq` per `backend/config/orchestratorFlows.ts`; with BullMQ the API enqueues and worker processes (`orchestrator/worker/run*BullMqWorker.ts`) execute. Layout: `blueprints/` (graph + `*FlowTypes.ts`), `nodes/` (use injected `dependencies` only, no env reads), `adapters/flowcraft-bullmq/<domain>/` (adapter, enqueue, context seed), `flows/` (public `run*Orchestration` surface; `*Execution.ts` for worker-only glue to avoid import cycles), `stores/` (shared Redis keys). Export the stable API from `orchestrator/index.ts`. Bump blueprint `metadata.version` when graph/context changes. Validate env files with `pnpm --filter openquok-orchestrator script:check-env:file`.

## Web architecture

Layered repository/presenter pattern (`web-repository-presenter-architecture.mdc`, `web-page-presenter-conventions.mdc`):

- Gateway (`$lib/core`, DTOs) → Repository (`*.repository.svelte.ts`, DTO→PM, returns `*ProgrammerModel`) → `Get*.presenter.svelte.ts` (stateless PM→VM) / feature presenters (`$lib/<feature>/*.presenter.svelte.ts`) → page presenters (`$lib/area-*/…Page.presenter.svelte.ts`) → `.svelte` routes.
- Routes/components never call gateways or repositories directly. Presenters are composed in `$lib/area-*/index.ts`.
- Naming: exported types end in `*ViewModel` (never `*Vm`); fields/locals holding them end in `*Vm`; repository results `*Pm`; DTOs `*Dto`.
- Route groups: `(public)` SSR marketing/pSEO, `(protected)` app (`export const ssr = false`), `(auth)`, `(docs)`. Never use `authenticationRepository` or mutate shared singletons in `+page.server.ts`/`+layout.server.ts`; SEO meta/JSON-LD is built in `+page.server.ts`.
- Use DaisyUI semantic color classes, not hardcoded colors or `dark:` variants. Use `$lib` imports and the `ExternalLink` component for outbound links.
- Many SEO/landing/pSEO/docs rules exist (`web-seo-*.mdc`, `web-landing*.mdc`, `docs-conventions.mdc`, `add-agent.mdc`, `add-competitors.mdc`) — read the relevant one before touching `web/src/lib/content/constants/**`, public routes, or docs.

## Security

Never use the Supabase service client or `SUPABASE_SECRET_KEY` in browser/client code; rely on RLS. Rate limits are configured in `backend/middlewares/rateLimit.ts` + `GlobalConfig`.

## Repo-wide conventions

- **Source-project neutrality** (always applies): never name external codebases/projects, cite their file paths, or `@see` other repos in code, comments, SQL, docs, or rules. Describe behavior in first-party terms.
- Test `describe`/`it` names in backend e2e/integration tests are feature/scenario-driven, not endpoint-driven.

## Deployment (for context)

Backend, web, and CLI auth server deploy to Vercel (`scripts/vercel*.mjs`); orchestrator workers deploy to Railway (`orchestrator/railpack.*.json`); self-host via `docker compose -f infra/self-host/docker-compose.yml up --build` (UI :4007, API :3000). These root scripts act on production — don't run `vercel:*`, `railway:*`, `prod-backup:*`, `redis:clear:prod`, or `publish:*` unless asked.
