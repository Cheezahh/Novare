# Novare

Karrot-style **marketplace for vintage & second-hand clothing** — public app, internal admin dashboard, and analytics, built on a shared API Gateway and backend services. Production-oriented portfolio project.

## Surfaces

| App | Audience | Purpose |
|-----|----------|---------|
| **Marketplace Web** | Buyers & sellers | Browse, list, buy, sell |
| **Admin Dashboard** | Internal ops | Moderation, user/listing management |
| **Analytics Dashboard** | Internal | Business metrics, funnel, revenue |

## Architecture (high-level)

- **API Gateway** — routing, auth, rate limiting, logging. Single entry point for all clients.
- **Auth Service** — identity, JWT + refresh tokens, roles (`user`, `admin`).
- **Marketplace Core** — listings, orders, user profiles.
- **Analytics** — events and aggregates for the analytics dashboard.

See `docs/ARCHITECTURE.md` and `docs/PROJECT_PLAN.md` for full design and phased plan.

## Repo layout

```
novare/
├── apps/           # Marketplace, Admin, Analytics frontends
├── services/       # Gateway, Auth, Marketplace, Analytics backends
├── packages/       # shared-types, shared-config
└── docs/          # Architecture & project plan
```

## Tech stack

- **Gateway & services:** Node.js, TypeScript
- **Frontends:** TBD (React/Next.js)
- **Database:** PostgreSQL (primary)
- **Monorepo:** npm workspaces

## Getting started

```bash
# From repo root
npm install

# Build shared types (required once after install)
npm run build -w @novare/shared-types

# Terminal 1: run marketplace service
npm run dev:marketplace

# Terminal 2: run API Gateway
npm run dev:gateway
```

Or run both with: `npm run dev`

Then: `curl http://localhost:3000/api/health` — gateway proxies to marketplace and returns `{ "status": "ok" }`.

## License

MIT
