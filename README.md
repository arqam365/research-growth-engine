# Research & Growth Engine

Automatically turns platform launches, social media signals, and market shifts
into region-specific action items and per-client product recommendations.

## Docs

- [`docs/research-growth-engine.md`](docs/research-growth-engine.md) — Strategy brief (shareable)
- [`docs/execution-plan.md`](docs/execution-plan.md) — Phase-by-phase build plan (internal)

## Stack

- **Frontend + API**: Next.js 14+ (App Router, TypeScript)
- **Database**: Supabase (Postgres)
- **AI**: Anthropic Claude (`claude-sonnet-4-6`)
- **Search enrichment**: Tavily API
- **Cron + Deploy**: Vercel
- **Email**: Resend

## Build phases

| Phase | Weeks | Milestone |
|-------|-------|-----------|
| 0 — Foundation | 1 | Repo, schema, infra |
| 1 — Research Engine | 2–3 | Ingestion + Claude extraction |
| 2 — Growth Engine | 4 | Action Items per region |
| 3 — MVP Dashboard | 5 | Internal dashboard + daily cron |
| 4 — Social Discovery | 6–8 | YouTube + IG + Tavily enrichment |
| 5 — Client Mapping | 9–12 | Per-client recommendations |

## Getting started

```bash
npm install
cp .env.example .env.local
npm run dev
```
