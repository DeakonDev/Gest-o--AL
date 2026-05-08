# Gestão AL

Sistema de gestão de Alojamento Local (short-term rental) para proprietários portugueses.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)
- `pnpm --filter @workspace/gestao-al run dev` — run the frontend (port 3000)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL`, `CLERK_SECRET_KEY`, `CLERK_PUBLISHABLE_KEY`, `VITE_CLERK_PUBLISHABLE_KEY`

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5 + Clerk auth (`@clerk/express`)
- DB: PostgreSQL + Drizzle ORM
- Frontend: React + Vite + Tailwind CSS v4 + shadcn/ui
- Auth: Clerk (`@clerk/react`, `@clerk/themes`)
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `lib/db/src/schema/` — Drizzle ORM schema (source of truth for DB)
- `lib/api-spec/openapi.yaml` — OpenAPI spec (source of truth for API contract)
- `lib/api-zod/src/generated/api.ts` — Generated Zod schemas (do not edit)
- `lib/api-client-react/src/generated/` — Generated React Query hooks (do not edit)
- `artifacts/api-server/src/` — Express API server
- `artifacts/gestao-al/src/` — React frontend

## Architecture decisions

- Contract-first API: OpenAPI spec drives Zod validation and React Query codegen via Orval
- `lib/api-zod/src/index.ts` must be `export * from "./generated/api"` (single export, no `api.schemas`)
- Clerk proxy middleware at `/api/__clerk` only active in production; dev uses direct Clerk
- `VITE_CLERK_PUBLISHABLE_KEY` injected via vite.config.ts `define` (not from `.env` files)
- All API routes (except `/api/healthz`) protected with `requireAuth` middleware

## Product

- Dashboard with occupancy rate, revenue, and stats
- Propriedades: CRUD for rental properties with up to 3 configurable price tiers (e.g. Época Baixa/Alta/Fim de Semana)
- Reservas: Reservation management with nights counter and price tier auto-calculation
- Hóspedes: Guest management
- Calendário: Visual calendar of reservations

## User preferences

- UI in Portuguese (Portugal), no emojis in UI
- Dark navy primary theme (`hsl(222, 47%, 11%)`)
- `vite dev` (no flags) for frontend dev script
- Frontend port: 3000 (not 5000 or 19365)
- After API server code changes: `pnpm --filter @workspace/api-server run build` then restart workflow
- After schema changes: `db push` then `codegen` then fix `lib/api-zod/src/index.ts`

## Gotchas

- `lib/api-zod/src/index.ts` must ONLY export from `./generated/api` — codegen does NOT produce `api.schemas`
- After OpenAPI codegen, always run `pnpm run typecheck:libs` to verify
- `pnpm run dev` at workspace root does not exist — use workflows or `--filter`
- Vite does NOT auto-expose system `VITE_*` env vars to `import.meta.env`; use `define` in vite.config.ts
- `@clerk/themes/shadcn.css` must be imported AFTER the Tailwind `@layer` declaration in index.css

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
