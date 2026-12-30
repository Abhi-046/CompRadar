# CompRadar

A dashboard for following competitor pricing. CompRadar schedules price checks for Apify and Firecrawl, records changes and exposes alerts and collector health events through an Express API.

**React · Vite · TypeScript · Bun · Express · Prisma · PostgreSQL · Bright Data**

[Dashboard](packages/frontend/src/pages/Dashboard.jsx) · [Scheduler](packages/backend/src/lib/scheduler.ts) · [Database schema](packages/backend/prisma/schema.prisma) · [Upstream project](https://github.com/SuprathikJoshua/CompRadar)

## Follow a pricing change

```mermaid
flowchart TD
    A[Scheduled check] --> B[Apify pricing]
    A --> C[Firecrawl pricing]
    B --> D[Price observations]
    C --> D
    D --> E[(PostgreSQL)]
    E --> F[Express API]
    F --> G[Dashboard and alerts]
```

| Question | Where to look |
| --- | --- |
| Which prices are checked? | [Apify service](packages/backend/src/services/scrapeApifyPrice.ts) and [Firecrawl service](packages/backend/src/services/scrapeFirecrawlPrice.ts) |
| What changed? | [Changes API](packages/backend/src/routes/changes.routes.ts) and [statistics](packages/backend/src/services/statsQuery.service.ts) |
| Which changes need attention? | [Alerts page](packages/frontend/src/pages/Alerts.jsx) and [alerts query](packages/backend/src/services/alertsQuery.service.ts) |
| What happened to a collector? | [Recovery logic](packages/backend/src/lib/brightDataHeal.ts) and [event history](packages/backend/src/routes/healEvents.routes.ts) |

## Local development

The [backend](packages/backend) uses Bun and PostgreSQL. The [frontend](packages/frontend) uses Node.js and Vite. Start with the web client to explore the interface.

```bash
git clone https://github.com/Abhi-046/CompRadar.git
cd CompRadar/packages/frontend
npm install
npm run dev
```

Check the [client API configuration](packages/frontend/src/services/api.js) before connecting it to a local API.

### Backend configuration

The server starts its scheduler on startup. Running it with live credentials can consume paid collector usage. For local testing, use a development database and your own test configuration.

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection for Prisma |
| `BRIGHT_DATA_API_TOKEN` | Bright Data API access |
| `BD_APIFY_PRICE_COLLECTOR_ID` | Apify pricing collector |
| `BD_FIRECRAWL_PRICE_COLLECTOR_ID` | Firecrawl pricing collector |

With the environment configured and a development database matching the schema, run from the repository root:

```bash
cd packages/backend
bun install
bunx prisma generate
bun run dev
```

The [API entry point](packages/backend/src/index.ts) registers routes under `/api/changes`, `/api/alerts`, `/api/stats`, `/api/heal-events` and `/api/scheduler`.

## Project history

This repository is a fork of [SuprathikJoshua/CompRadar](https://github.com/SuprathikJoshua/CompRadar). The links above point to this fork’s implementation.
