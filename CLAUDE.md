# AnonimoApp

Coffee shop management app (inventory, recipes/costing, sales + Square reconciliation, finance, docs, dashboards). Runs on the shop's local network, EN + ES.

**`docs/PLAN.md` is the source of truth.** Read it before any non-trivial work. Architecture, data model (§5), business rules (§6), permissions (§7), and build phases (§13) live there, not here. If code and plan disagree, stop and ask; don't silently pick one. When a decision changes, update the plan and add a row to its §15 decision log in the same PR.

## Stack (details in PLAN §3)
FastAPI + Pydantic v2, SQLAlchemy 2 + Alembic, PostgreSQL 16, vanilla HTML/JS (ES modules) + Chart.js with no build step, Caddy, Docker Compose.

## Rules that are easy to get wrong
- **Layering:** routers thin → `services/` for business logic → `repositories/` for SQL. Costing and unit conversion live in exactly one place.
- **Backend checks permissions, never role names.**
- **Money is `NUMERIC(12,4)`, never float.** Quantities `NUMERIC(14,4)`. Times stored in UTC, shown in `America/Denver`. Business day ends 4 am local.
- **UUID primary keys.** `location_id` on every table whose data differs per shop.
- **Every schema change is an Alembic migration.** Never edit a merged migration.
- **Stock is the sum of append-only `stock_movements`.** Never update or delete a movement; add a `reversal`.
- **Cloud-portable:** host-specific values come from env vars; files go through the storage interface; the app container is stateless.
- **User-facing text goes through i18n** (`locales/en.json` + `es.json`). No hardcoded strings in the frontend.
- **Pin every Docker image version.** The server is a 2011 Intel Mac mini (x86-64-v2, no AVX2).
- Secrets are never committed. Only `.env.example` is tracked.

## Environments
- **Dev:** Apple Silicon Mac (arm64), Docker via OrbStack. Run everything through Compose; don't install Postgres or Python deps on the host.
- **Prod:** Mac mini, Ubuntu, **amd64**. Never copy an arm64-built image there. The server builds its own image, or CI builds `linux/amd64`.
- Commands (fill in as they come to exist): `docker compose -f deploy/docker-compose.yml up -d`, tests via the pytest-in-container target.

## Workflow
- **One phase per session** (PLAN §13). Stop at the phase boundary and write a handoff note at the top of PLAN.md.
- **One pull request per slice.** A slice is a thin, vertically complete piece (migration + model + service + endpoint + test) that merges on its own and leaves `main` working.
- Branch from fresh `main`: `phase<N>/<slice-name>`. Squash-merge. Never push to `main` directly.
- Keep PRs small. Each includes tests for its logic, and the PR description says what the slice does and how to verify it.
- **Never commit or push unless explicitly asked.** This includes finishing a slice: leave changes uncommitted in the working tree and say they're ready. Never open or merge a PR without being asked either. The owner commits.
- Deploy = merge to `main`, then pull on the Mac mini and `docker compose up -d --build`. No hot edits on the server.

## Testing
pytest against a throwaway Postgres container. Priority: costing, unit conversion, Square import, permissions.
