<div class="cover">
  <div>
    <div class="cover-eyebrow">Internal Strategy Brief</div>
    <h1 class="cover-title">Research &amp; Growth Engine</h1>
    <p class="cover-subtitle">
      Turning platform launches, tech-stack shifts, and market signals into
      client-ready actions — automatically.
    </p>
  </div>
  <div class="cover-meta">
    <div><strong>Prepared for:</strong> Growth &amp; Client Strategy Team</div>
    <div><strong>Worked example:</strong> Google Marketing Live (GML) — Commerce &amp; Ads AI Shifts</div>
    <div><strong>Date:</strong> June 2026</div>
  </div>
</div>

# 1. Vision

Big platforms (Google, Meta, OpenAI, Anthropic, Microsoft, Amazon) ship major
changes constantly. Most of it never reaches our growth team in a usable
form — and by the time it does, competitors have already acted on it. A lot
of the earliest signal doesn't come from official blogs at all — it shows up
first as a caption or description on an Instagram reel or YouTube video.

The **Research & Growth Engine** continuously watches the landscape and turns
raw signals into three outputs:

- **Research Engine** — *"Here's what just changed, and why it matters."*
- **Growth Engine** — *"Here's what our team and clients should do about it,
  by market, this week."*
- **Client Recommendations** — *"Here's what this specific client should add
  to their product/business, based on their stack and goals."*

<div class="callout">
<strong>Goal:</strong> every major platform shift becomes a one-page brief
with region-specific action items <em>and</em> per-client product
recommendations — before it's old news.
</div>

## How it flows

<div class="flow">
  <div class="flow-step">Discovery<br><span class="flow-sub">IG / YouTube captions, blogs, events, HN</span></div>
  <div class="flow-arrow">&rarr;</div>
  <div class="flow-step">Web Search Enrichment<br><span class="flow-sub">"what's this really about?"</span></div>
  <div class="flow-arrow">&rarr;</div>
  <div class="flow-step">Extraction (LLM)<br><span class="flow-sub">"what shift does this represent?"</span></div>
  <div class="flow-arrow">&rarr;</div>
  <div class="flow-step">Classification<br><span class="flow-sub">tech stack, industry, region</span></div>
</div>

<div class="flow">
  <div class="flow-step flow-accent">Action Generation<br><span class="flow-sub">Growth Engine</span></div>
  <div class="flow-arrow">&rarr;</div>
  <div class="flow-step flow-accent">Client Mapping<br><span class="flow-sub">Client Recommendations</span></div>
  <div class="flow-arrow">&rarr;</div>
  <div class="flow-step">Distribution<br><span class="flow-sub">dashboard / digest</span></div>
</div>

- **Discovery** — social/creator posts (Instagram, YouTube) are watched for
  early mentions of new tools, features, or platform changes — often before
  any official announcement.
- **Web Search Enrichment** — for each discovered mention, a web search pulls
  the full story (official docs, press coverage, changelog entry) so the
  Research Engine isn't working from a 280-character caption.
- **Research Engine** collects and understands "what's new" (the *shifts*).
- **Growth Engine** converts each shift into region/market action items,
  owners, and urgency.
- **Client Mapping** matches each action item against a client's project
  profile (tech stack, industry, goals) and produces a tailored
  recommendation: *"add this to your product"* / *"update your setup for
  this"*.

<div class="page-break"></div>

# 2. Worked Example: Google GML Announcements

**Source:** Google Marketing Live (GML), California — major platform
announcements not yet rolled out in India. This is the template for how
*one* event should flow through the system.

## Research Engine output — extracted shifts

| # | Shift | What Changed |
|---|-------|--------------|
| 1 | **Uniform Commerce Protocol (UCP)** | Gemini handles secure payments natively, mid-chat. The catalog becomes a checkout counter — zero website clicks. |
| 2 | **The Universal Cart** | One smart cart across YouTube, Gmail, and Search. Bundles multi-brand items and tracks price drops automatically. |
| 3 | **Ads in AI Mode** | Ads become answers. Gemini rewrites ad copy in real time to fit natively into chat responses — standard banners are declining. |
| 4 | **Ask Advisor** | A unified conversational AI across Ads, Analytics, and Merchant Center. Pull reports via plain-English prompts. |

## Growth Engine output — generated action items

| Shift | Region | Action | Urgency |
|-------|--------|--------|---------|
| UCP | 🇮🇳 India | Update Merchant Center with the new `conversational_attributes` fields | High — prep ahead of rollout |
| Universal Cart | 🇮🇳 India | Clean product variants and activate the Promotions dashboard | High |
| Ads in AI Mode | 🇮🇳 India | Shift budget to AI Max; rewrite ad copy as direct answers to user questions | Medium |
| Ask Advisor | 🇮🇳 India | Live now — open the console and start prompting for Ads/Analytics/Merchant Center reports | Immediate |

<div class="callout">
This <strong>Shift &rarr; Region &rarr; Action &rarr; Urgency</strong> table
is the shape every ingested signal should eventually be reduced to, regardless
of source.
</div>

<div class="page-break"></div>

# 3. Sources to Monitor

- **Social & creator content** — Instagram and YouTube posts, where
  descriptions/captions often mention a new tool, feature, or platform change
  *before* an official blog post exists. Used as a **discovery trigger**,
  then verified and expanded via web search.
- **Big tech announcements** — Google (Search/Ads/Merchant Center/Gemini
  blogs), Meta, Microsoft, Amazon, Anthropic, OpenAI release notes & changelogs
- **Events** — Google Marketing Live, Google I/O, OpenAI DevDay, Meta Connect,
  Microsoft Build, AWS re:Invent
- **Dev & AI trend sources** — Hacker News, GitHub Trending, Product Hunt,
  arXiv / Papers with Code, r/marketing, r/PPC
- **Marketing/ads platform changelogs** — Google Ads release notes, Meta
  Business updates, Merchant Center announcements
- **Region tagging** — every signal is tagged with rollout status (e.g. *"US
  live, India pending"*) so the growth team knows what to prep vs. act on now

# 4. Pipeline & Data Model

1. **Discovery** — watch Instagram/YouTube posts (and other channels) for
   early mentions of new tools or platform changes
2. **Enrichment** — run a web search on each discovered mention to gather the
   full story (official docs, press coverage, changelog entry)
3. **Ingestion** — scheduled fetchers (RSS/API/scrape) per source, deduped by URL/hash
4. **Extraction** — LLM reads enriched content, outputs structured **Shift** objects
5. **Classification** — tag by tech stack, industry vertical, region, urgency
6. **Action Generation** — LLM converts each Shift + region context into
   **Action Items** (Growth Engine)
7. **Client Mapping** — match Action Items against each **Client Project**'s
   stack/goals to produce **Recommendations** — "add this to your product"
8. **Distribution** — dashboard, digest (email/Slack), optional Linear tickets

| Entity | Key Fields |
|--------|-----------|
| **Signal** | source, title, raw content, url, published date, event name, discovered via (social/direct) |
| **Shift** | signal id, title, description, category, rollout status |
| **Action Item** | shift id, region, action text, urgency, assigned team, status |
| **Client Project** | client id, name, tech stack, industry, region, goals |
| **Recommendation** | action item id, client project id, suggestion text, priority, status |

<div class="page-break"></div>

# 5. MVP Scope & Next Steps

## Proposed MVP

- Next.js app + Postgres (Supabase) for storage
- 3–5 sources to start: Google Ads/Merchant Center blog, OpenAI/Anthropic
  changelogs, Hacker News front page
- Daily cron job: ingest &rarr; extract shifts &rarr; generate India-region
  action items
- Simple dashboard: shifts with their action items, filterable by
  region/category/status
- Manual "regenerate actions" button before full automation

## Phase 2

- Add Instagram/YouTube discovery (caption & description scraping) as a
  signal source, feeding into the web-search enrichment step
- Build the **Client Project** profile (tech stack, industry, goals) for each
  client we work with
- Add **Client Mapping** so each Action Item generates per-client
  Recommendations ("add this to your product/business")

## Open Questions

- Which clients/regions do we prioritize beyond India?
- Who triages and approves auto-generated action items before they reach the
  growth team?
- Do action items / recommendations get pushed into Linear/Slack, or stay in
  the dashboard initially?
- How do we guard against false positives / hallucinated "shifts" — is a
  human review gate required before distribution?
- What's the right way to access Instagram/YouTube caption data — official
  APIs vs. manual review of saved/flagged posts?
