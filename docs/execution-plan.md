<div class="cover">
  <div>
    <div class="cover-eyebrow">Internal Execution Plan</div>
    <h1 class="cover-title">Research &amp; Growth Engine<br><span style="font-size:0.55em;font-weight:600;color:#4ecca3;">Phase-by-Phase Build Plan</span></h1>
    <p class="cover-subtitle">
      Step-by-step execution guide — team, tools, APIs, costs, and timelines
      for building the full Research &amp; Growth Engine.
    </p>
  </div>
  <div class="cover-meta">
    <div><strong>Companion to:</strong> Research &amp; Growth Engine Strategy Brief</div>
    <div><strong>Audience:</strong> Engineering &amp; Product Team</div>
    <div><strong>Date:</strong> June 2026</div>
  </div>
</div>

# Overview

This document is the engineering and product execution plan for the Research &
Growth Engine. It covers **what to build, when, with what tools, and who does
what** — phase by phase.

Read the *Strategy Brief* for the "why." This document answers the "how."

**Total timeline:** 12 weeks (~3 months) to full Phase 5.  
**MVP go-live:** Week 5 (Research + Growth Engine with dashboard).

<div class="callout">
<strong>Key constraint to know upfront:</strong> Instagram's official API
(Graph API) only works for Business/Creator accounts that explicitly authorize
your app — you cannot read third-party public posts. The Instagram Basic Display
API (for personal accounts) was shut down December 2024. Social listening for
Instagram requires a third-party data provider or a manual save/flag workflow.
YouTube video <em>descriptions</em> are fully accessible via the public Data
API v3 (no auth required for public videos).
</div>

<div class="page-break"></div>

# Phase 0 — Foundation & Setup
## Week 1

### Goals
Get the dev environment, infrastructure, and schema ready so every subsequent
phase can build on a solid base.

### Tasks

| # | Task | Owner | Notes |
|---|------|-------|-------|
| 0.1 | Create GitHub repo, set up CI/CD with Vercel | Dev | Connect to Vercel on push |
| 0.2 | Bootstrap Next.js 14+ app (App Router) | Dev | Use TypeScript throughout |
| 0.3 | Provision Supabase project (Postgres + Auth) | Dev | Enable Row Level Security from day one |
| 0.4 | Design and migrate DB schema (v1) | Dev | See schema below |
| 0.5 | Set up environment variables in Vercel | Dev | API keys: Anthropic, Supabase, Tavily |
| 0.6 | Create admin-only route (`/admin`) with basic auth | Dev | Blocks public access to ingestion controls |
| 0.7 | Define LLM prompt templates (v1) for Shift extraction | AI Lead | Extraction, classification, action generation prompts |

### DB Schema (v1)

```sql
-- Raw signal from any source
CREATE TABLE signals (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  source text NOT NULL,          -- 'google-ads-blog', 'hn', 'youtube', 'instagram'
  discovered_via text,           -- 'direct', 'social', 'event'
  title text,
  raw_content text,
  url text UNIQUE,
  published_at timestamptz,
  event_name text,               -- e.g. 'Google Marketing Live 2026'
  processed boolean DEFAULT false,
  created_at timestamptz DEFAULT now()
);

-- Extracted "what changed" from a signal
CREATE TABLE shifts (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  signal_id uuid REFERENCES signals(id),
  title text NOT NULL,
  description text,
  category text,                 -- 'commerce', 'ads', 'analytics', 'ai-tools', 'platform'
  rollout_status text,           -- 'global', 'us-only', 'india-pending', 'beta'
  tech_tags text[],
  created_at timestamptz DEFAULT now()
);

-- Growth Engine output
CREATE TABLE action_items (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  shift_id uuid REFERENCES shifts(id),
  region text NOT NULL,          -- 'india', 'global', 'us'
  action_text text NOT NULL,
  urgency text,                  -- 'immediate', 'high', 'medium', 'low'
  assigned_team text,
  status text DEFAULT 'pending', -- 'pending', 'in-review', 'done'
  created_at timestamptz DEFAULT now()
);
```

### Deliverable
Dev environment running locally, Supabase schema migrated, Vercel preview
URL live.

<div class="page-break"></div>

# Phase 1 — Research Engine Core
## Weeks 2–3

### Goals
Build the ingestion + LLM extraction pipeline for 3–5 initial sources. By end
of Week 3, the system can ingest raw content, run it through Claude, and store
structured Shift objects in the DB.

### Tasks

| # | Task | Owner | Notes |
|---|------|-------|-------|
| 1.1 | Build generic `Ingestor` base class | Dev | Shared fetch + dedup logic |
| 1.2 | Ingestor: Google Ads / Merchant Center blog (RSS) | Dev | Feed: `ads.google.com/rss` |
| 1.3 | Ingestor: OpenAI changelog (RSS / web scrape) | Dev | `openai.com/blog` RSS or crawl |
| 1.4 | Ingestor: Anthropic changelog | Dev | `anthropic.com/news` RSS |
| 1.5 | Ingestor: Hacker News front page (HN API) | Dev | Filter by score > 200 |
| 1.6 | Ingestor: Google Merchant Center announcements | Dev | RSS or changelogs page |
| 1.7 | LLM extraction pipeline (Claude `claude-sonnet-4-6`) | AI Lead | Prompt: extract Shift objects from raw content |
| 1.8 | LLM classification (category + region + tech tags) | AI Lead | Second Claude call after extraction |
| 1.9 | Store signals + shifts in Supabase | Dev | Idempotent upsert by URL |
| 1.10 | Manual "run ingestion" button in `/admin` | Dev | For testing before cron |

### LLM Extraction Prompt (v1 template)

```
You are an intelligence analyst for a tech agency growth team.

Given the following content from [SOURCE], extract all "shifts" — 
meaningful changes in a platform, tool, or market that a growth or 
engineering team should know about.

For each shift output JSON:
{
  "title": "short name for the shift",
  "description": "2-3 sentences on what changed",
  "category": "commerce|ads|analytics|ai-tools|platform|other",
  "rollout_status": "global|us-only|india-pending|beta|unknown",
  "tech_tags": ["google-ads", "merchant-center", ...]
}

If no meaningful shifts exist, return [].

Content:
---
{content}
---
```

### Deliverable
5 sources auto-ingesting, Claude extracting Shift objects, data visible in
Supabase table viewer.

<div class="page-break"></div>

# Phase 2 — Growth Engine
## Week 4

### Goals
Turn Shift objects into region-specific Action Items automatically. Build the
first version of the Growth Engine prompt and validate output quality against
the Google GML example.

### Tasks

| # | Task | Owner | Notes |
|---|------|-------|-------|
| 2.1 | Action generation prompt (Claude) | AI Lead | Shift + region → Action Items |
| 2.2 | Run action generation after each extraction batch | Dev | Chained pipeline |
| 2.3 | Action Items stored to DB with urgency + region | Dev | Start with India region |
| 2.4 | Approval gate: status = `pending` until reviewed | Dev | Manual approve button in admin |
| 2.5 | Validate output quality on 10 real signals | AI Lead + Growth | Tune prompt based on results |

### Action Generation Prompt (v1)

```
You are a growth strategist for a digital agency with clients in India.

Given the following platform shift, generate 1-3 concrete action items 
for an India-based growth or marketing team.

For each action item output JSON:
{
  "region": "india",
  "action_text": "specific thing to do right now",
  "urgency": "immediate|high|medium|low",
  "rationale": "why this matters and why now"
}

Shift:
{shift_description}

Rollout status: {rollout_status}
```

### Deliverable
Pipeline runs end-to-end: source → Shift → Action Items stored. 10 real
Action Items reviewed and quality-approved by growth team.

# Phase 3 — Dashboard & Internal Beta
## Week 5

### Goals
Ship the internal dashboard. Get the full team using it daily. Set up the
automated daily cron job.

### Tasks

| # | Task | Owner | Notes |
|---|------|-------|-------|
| 3.1 | Dashboard: list of Shifts with Action Items | Dev | Table + expandable rows |
| 3.2 | Filters: by region, category, urgency, status | Dev | Client-side filter state |
| 3.3 | "Approve / Reject" action on each Action Item | Dev | Updates status in DB |
| 3.4 | "Regenerate" button — reruns action generation for a Shift | Dev | Useful for tuning |
| 3.5 | Vercel Cron Job: daily run at 7am IST | Dev | `vercel.json` cron config |
| 3.6 | Email digest (Resend): daily summary of new Action Items | Dev | Markdown email, send to growth team |
| 3.7 | Internal beta: team uses dashboard for 1 week | All | Collect feedback, fix UX issues |

### Deliverable
MVP live. Growth team getting daily digests. Feedback loop established.

<div class="page-break"></div>

# Phase 4 — Social Discovery & Web Enrichment
## Weeks 6–8

### Goals
Add Instagram and YouTube as discovery sources. Enrich all discovered
mentions with a web search to get full context before extraction.

### Important API Constraints

**YouTube** — Video descriptions (and auto-captions) for public videos are
accessible via the YouTube Data API v3 at no cost. Use the `search.list`
endpoint to find recent videos mentioning keywords (e.g. "Google Merchant Center
2026"), then `videos.list` to pull the full description.

**Instagram** — The official Instagram Graph API only works for accounts that
explicitly grant your app access (Business/Creator only). For monitoring public
creator posts (which is the real use case here), options are:
1. **Manual flag workflow** — team members save posts into a dedicated folder/
   spreadsheet; system polls that regularly. No API cost, human curation.
2. **Third-party provider** — [Phyllo](https://www.getphyllo.com) or
   [Socialcrawl.dev](https://www.socialcrawl.dev) provide structured social
   content APIs. Cost: ~$99–$299/mo.
3. **Zapier/Make automation** — creators you follow can trigger a zap that
   saves new posts to Supabase via webhook.

**Recommendation:** Start with the manual flag workflow (Week 6), add a
third-party provider in Week 8 if volume warrants it.

### Tasks

| # | Task | Owner | Notes |
|---|------|-------|-------|
| 4.1 | YouTube ingestor: keyword search for recent tech announcements | Dev | API: `search.list` + `videos.list` |
| 4.2 | YouTube: extract video description as raw content for Research Engine | Dev | Feeds into Phase 1 extraction pipeline |
| 4.3 | Instagram: build manual flag interface (team pastes URL / text) | Dev | Simple admin form → creates Signal record |
| 4.4 | Enrichment layer: Tavily web search on each new signal | Dev | Pull full story before LLM extraction |
| 4.5 | Enrichment prompt: LLM decides if signal is worth extracting | AI Lead | Filter out noise before full pipeline run |
| 4.6 | Mark signals with `discovered_via: 'social'` for tracking | Dev | Measure how many shifts originate from social |
| 4.7 | (Optional) Phyllo/Socialcrawl integration for IG automation | Dev | Only if manual volume gets unmanageable |

### Web Search Enrichment Flow

```
1. Signal detected (YouTube description / Instagram paste)
2. Tavily search: "[signal headline] official announcement"
3. Tavily returns: top 3 results with clean page content
4. LLM triage: "Is this a real platform shift? yes/no"
5. If yes → feed enriched content into Extraction pipeline
6. If no → mark signal as noise, skip
```

### Deliverable
YouTube discovery live. Manual IG flag workflow in place. Enrichment running
before every extraction. Social-originated shifts visible in dashboard.

<div class="page-break"></div>

# Phase 5 — Client Mapping & Recommendations
## Weeks 9–12

### Goals
Connect Growth Engine output to each client's project profile. The system
suggests what each client should add to their product/business based on their
specific tech stack, industry, and goals.

### DB Schema additions (v2)

```sql
-- One row per client we work with
CREATE TABLE client_projects (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  name text NOT NULL,
  industry text,                  -- 'ecommerce', 'saas', 'education', etc.
  region text,                    -- 'india', 'global'
  tech_stack text[],              -- ['next.js', 'shopify', 'google-ads']
  business_goals text[],          -- ['increase GMV', 'reduce CAC', 'expand to Tier 2']
  active boolean DEFAULT true,
  created_at timestamptz DEFAULT now()
);

-- Per-client recommendation derived from an action item
CREATE TABLE recommendations (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  action_item_id uuid REFERENCES action_items(id),
  client_project_id uuid REFERENCES client_projects(id),
  suggestion_text text NOT NULL,
  priority text,                  -- 'high', 'medium', 'low'
  relevance_score float,          -- 0-1, LLM confidence
  status text DEFAULT 'new',      -- 'new', 'shared-with-client', 'implemented', 'ignored'
  created_at timestamptz DEFAULT now()
);
```

### Tasks

| # | Task | Owner | Notes |
|---|------|-------|-------|
| 5.1 | Build Client Project CRUD in admin | Dev | Add/edit client profiles |
| 5.2 | Data-entry: fill in profiles for all current clients | Growth team | Stack, goals, region, industry |
| 5.3 | Client Mapping prompt (Claude) | AI Lead | Action Item + Client Profile → Recommendation |
| 5.4 | Auto-run mapping after Action Items approved | Dev | Runs against all active client profiles |
| 5.5 | Per-client recommendations dashboard view | Dev | Filter by client, priority, status |
| 5.6 | "Share with client" flow — one-click email via Resend | Dev | Formatted recommendation email |
| 5.7 | Pilot with 3 clients: collect feedback | Growth team | Tune relevance_score threshold |
| 5.8 | Relevance filtering: only show if score > 0.6 | AI Lead | Avoid noisy low-relevance suggestions |

### Client Mapping Prompt

```
You are a product consultant for a digital agency.

A new market shift has been identified, and an action item has been 
generated for it. Your job is to assess whether this action item is 
relevant to the following client and — if yes — generate a specific 
recommendation tailored to their product and goals.

Shift: {shift_title} — {shift_description}
Action Item: {action_text}

Client: {client_name}
Industry: {industry}
Tech Stack: {tech_stack}
Business Goals: {business_goals}

Output JSON:
{
  "relevant": true/false,
  "relevance_score": 0.0-1.0,
  "suggestion": "specific thing this client should do / add to their product",
  "why": "why this is specifically valuable for them"
}
```

### Deliverable
Client Mapping running for all active clients. Per-client recommendation
views live. First recommendations shared with 3 pilot clients.

<div class="page-break"></div>

# Resources

## Tech Stack

| Layer | Tool | Why |
|-------|------|-----|
| Frontend + API | Next.js 14+ (App Router) | Full-stack, Vercel-native, TypeScript |
| Database | Supabase (Postgres) | Managed Postgres, Auth, Realtime, Storage |
| AI / LLM | Anthropic Claude (`claude-sonnet-4-6`) | Best at extraction, structured JSON output, instruction-following |
| Search Enrichment | Tavily Search API | AI-native, returns clean page content not just URLs — purpose-built for agent pipelines |
| Deployment + Cron | Vercel | Serverless functions + built-in Cron Jobs |
| Email Digest | Resend | Simple transactional email, markdown-friendly |
| Notifications | Slack Webhooks | Push daily digest to team channel |
| Project Tracking | Linear | Track tasks, bugs, client actions |
| Version Control | GitHub | Standard |

## APIs & Services

| API / Service | Purpose | Access | Cost (est.) |
|---------------|---------|--------|-------------|
| Anthropic Claude | Extraction, classification, action generation, client mapping | API key | $50–200/mo |
| Tavily Search | Web enrichment for discovered signals | API key | $30–60/mo |
| YouTube Data API v3 | Video descriptions for public videos | Google Cloud project (free tier: 10K units/day) | Free |
| Instagram Graph API | Only for accounts your app is authorized for | Meta App Review required | Free (limited) |
| Phyllo or Socialcrawl | Third-party social data (IG public posts) | Subscription | $99–299/mo |
| Google Ads RSS / blog | Direct ingestion (no auth needed) | Public RSS | Free |
| OpenAI / Anthropic blog RSS | Direct ingestion | Public RSS | Free |
| Hacker News API | Public API, no key needed | Public | Free |
| Supabase | Database + auth | Project API keys | $25/mo (Pro) |
| Vercel | Hosting + cron | Team plan | $20/mo |
| Resend | Email digests | API key | $20/mo |
| GitHub Actions / CI | Automated tests | Included | Free |

## API Limitations to Know

- **Instagram**: Cannot read public posts from accounts that haven't authorized
  your app. Start with manual flag workflow; add Phyllo/Socialcrawl if needed.
- **YouTube**: Descriptions are free for public videos. Transcripts/captions
  via official API are only for your own videos — use `youtube-transcript` npm
  package for public auto-captions (unofficial but widely used).
- **Tavily**: Acquired by Nebius (Feb 2026) — monitor pricing and uptime.
  Keep [Exa.ai](https://exa.ai) as a backup.
- **Claude rate limits**: Batching large extractions will hit TPM limits on
  lower-tier plans. Use queuing (e.g. Supabase Queue or simple DB-backed job
  queue) to throttle.

## Team Roles

| Role | Responsibility | Estimated time |
|------|---------------|----------------|
| Full-stack Developer | Next.js app, ingestors, DB schema, cron, dashboard | Full-time, all phases |
| AI / Prompt Engineer | LLM prompts, extraction quality, relevance scoring | 50% time, Phases 1–5 |
| Growth / Product Lead | Define action templates, review output quality, client profiles, pilot feedback | 25% time throughout |
| (Optional) QA Analyst | Review auto-generated shifts and action items for accuracy | Part-time, Phase 3 onward |

## Cost Estimate (Monthly, steady state after MVP)

| Item | Monthly Cost |
|------|-------------|
| Anthropic Claude API | $100–200 |
| Tavily Search API | $30–60 |
| Supabase Pro | $25 |
| Vercel Pro | $20 |
| Resend | $20 |
| Phyllo / Socialcrawl (if adopted) | $99–299 |
| YouTube Data API | $0 (free tier) |
| **Total (without social provider)** | **~$175–305/mo** |
| **Total (with social provider)** | **~$274–604/mo** |

<div class="page-break"></div>

# Timeline Summary

| Phase | Weeks | Deliverable |
|-------|-------|-------------|
| 0 — Foundation | 1 | Repo, DB schema, Vercel + Supabase provisioned |
| 1 — Research Engine | 2–3 | 5 sources ingesting, Shifts extracting via Claude |
| 2 — Growth Engine | 4 | Action Items generating per region |
| 3 — MVP Dashboard | 5 | Internal dashboard live, daily cron, email digest |
| 4 — Social Discovery | 6–8 | YouTube + manual IG live, Tavily enrichment running |
| 5 — Client Mapping | 9–12 | Per-client recommendations, 3 pilot clients onboarded |

# Milestones & Success Metrics

| Milestone | Target | Metric |
|-----------|--------|--------|
| First auto-extracted Shift | Week 2 | 1 real Shift in DB |
| MVP go-live | Week 5 | Growth team using dashboard daily |
| Signal-to-Action time | Week 5 | < 24 hrs from source publish to Action Item |
| Social discovery live | Week 7 | ≥ 5 signals/week from YouTube/IG sources |
| Client mapping pilot | Week 11 | ≥ 3 clients receiving recommendations |
| Recommendation quality | Week 12 | ≥ 70% of recs rated "useful" by growth team |

# Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| LLM extraction quality is poor | Medium | High | Manual review gate in Phase 3; iterate prompts weekly |
| Instagram API access blocked | High | Medium | Start with manual flag workflow; never rely on API alone |
| Tavily pricing / availability changes | Low | Medium | Maintain Exa.ai as backup; abstract search provider |
| Claude API costs spike with volume | Medium | Medium | Rate-limit ingestion; batch processing; cache extractions |
| Growth team doesn't adopt dashboard | Medium | High | Involve them in Phase 2 output review; keep UX dead simple |
| Client profiles become stale | High | Medium | Prompt growth team to update profiles quarterly |
