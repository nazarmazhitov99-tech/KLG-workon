# KLG WorkOn

Warehouse task management SaaS app for KLG company — assigns, tracks, and notifies about warehouse tasks in real-time via Telegram.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080, proxied to /api)
- `pnpm --filter @workspace/klg-workon run dev` — run the frontend (port 24435, proxied to /)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string
- Required env: `TELEGRAM_BOT_TOKEN` — Telegram Bot API token
- Required env: `SESSION_SECRET` — Session secret

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React 19 + Vite 7 + Tailwind CSS v4 + shadcn/ui
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod, drizzle-zod
- API codegen: Orval (from OpenAPI spec → React Query hooks)
- Build: esbuild (CJS bundle)
- Fonts: Syne (headings), Onest (body), JetBrains Mono (numbers)

## Where things live

- `lib/api-spec/openapi.yaml` — OpenAPI spec (source of truth for all endpoints)
- `lib/api-client-react/src/generated/api.ts` — auto-generated React Query hooks
- `lib/api-zod/src/generated/api.ts` — auto-generated Zod schemas
- `lib/db/src/schema/` — Drizzle ORM table definitions (employees, tasks, notifications)
- `artifacts/api-server/src/routes/` — Express route handlers
- `artifacts/klg-workon/src/` — React frontend (App.tsx, pages/, components/)

## Architecture decisions

- Contract-first API: OpenAPI spec → codegen → typed hooks used by frontend
- Dark-first design: `:root` CSS vars set to dark KLG theme (#060610 bg, #6475FF primary)
- Auth is hardcoded director login (Serik / DirectorBoss001) stored in localStorage
- Telegram notifications sent via Bot API from backend using employee's telegramChatId
- Duplicate React issue solved by removing nested `lib/api-client-react/node_modules` and adding `@tanstack/react-query` to Vite dedupe

## Product

- Login screen with director credentials
- Tasks tab: create/edit/complete/archive/restore tasks with priority, deadline, assignee
- Employees tab: manage warehouse staff with Telegram integration
- Analytics tab: KPI per employee, weekly activity bar chart, live stats
- Notifications tab: real-time log of all task events with unread badges

## User preferences

- App language: Russian
- Director name: Бакытжанов Серик
- Login: Serik / DirectorBoss001
- Design: dark space theme, blue-violet accents (#6475FF / #9B5CF6)
- Mobile-first, bottom navigation

## Gotchas

- Always run `pnpm --filter @workspace/api-spec run codegen` after changing openapi.yaml BEFORE modifying frontend code
- Use `zod` (not `zod/v4`) in server-side code — esbuild can't resolve the /v4 subpath
- `lib/api-client-react` must NOT have its own `node_modules/@tanstack` — delete it if it appears (causes duplicate React)
- Do NOT add leaf workspace packages to root tsconfig.json references
- DB schema zod types use plain `zod` import, not `zod/v4`

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
