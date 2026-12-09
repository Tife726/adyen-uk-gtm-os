# CLAUDE.md: Adyen UK & Ireland GTM Context OS (adyen-uk-gtm-os)

## Company
Adyen (adyen.com, AMS: ADYEN): one platform for payments online, in-store and in apps, plus risk, loyalty, billing and financial products. This OS covers one motion: Unified Commerce for UK & Ireland multi-location retail and F&B. Educational project from public sources, not affiliated with Adyen.

## How this folder works
- `CLAUDE.md`: this map. Read first, every session.
- `.claude/skills/`: skills from the GTM Starter Kit. Use when a task matches one (list below).
- `context/docs/research/`: raw facts with sources (company, customers, competitors, market, signals, voice). Read before writing any context doc.
- `context/icp/`: `icp.md` (five layers + not a fit), `personas.md` (three buyers), `signal-matrix.md` (segments, signals, priorities). Read before any campaign work.
- `context/positioning/`: positioning, value prop, competitors. Empty for now (stretch step 10).
- `context/messaging/`: messaging and `facts.md`. Empty for now; `/campaign-copy` creates `facts.md`.
- `context/brand-kit/`: tone of voice. Empty for now; see `context/docs/research/voice.md`.
- `context/docs/gtm-system.md`: the outbound system end to end. Read before designing any workflow.
- `knowledge-base/playbooks/`: method docs the skills read (signal matrix, workflow anatomy, copy rules, Clay).
- `knowledge-base/learnings/`: what worked and what didn't. Write here after every weekly review.
- `meetings/`: call notes, one file per meeting.
- `output/campaigns/`: one folder per workflow, each with `workflow-spec.md`.
- `tools/`: rex (Clay SDK), crawl4ai, agent-browser, markitdown. Each has a README.
- `weekly-priorities/`: one file per ISO week, linked to the work log of the same name.
- `work-log/`: one file per ISO week; every change gets a timestamped entry.

## Rules
- Cite a source for every company fact. Mark your own reading as INFERRED. Write "Not found" instead of guessing.
- Never invent numbers, customer names or claims.
- No em dashes in any copy.
- Ask before sending, publishing or spending money on anything.
- Log every change in this week's work log.
- Never commit `.env`, API keys, lead lists or personal data.

## Tools
- Claude Code + GitHub: where the Context OS lives; GitHub is the source of truth.
- Clay: signals, enrichment, ICP check, people, email waterfall.
- treg (CLI): paid data lookups. Check the price before every call.
- HubSpot: CRM. n8n: scheduling, reply handling, weekly report.
- PlusVibe: email sequences. HeyReach: LinkedIn steps (to confirm).
- Token savers: crawl4ai (sites to Markdown), markitdown (PDFs to Markdown), agent-browser (real browser), rex (Clay from the terminal).
- Miro: GTM system diagram (link in gtm-system.md once drawn). Notion: published copy of the docs (link here once published).

## Skills
`signal-matrix`, `campaign-strategy`, `build-workflow-spec`, `campaign-copy`, `miro-gtm-flowchart`, `build-clay`, `clay-build-plan`, `prompt-builder`, `campaign-contract`, `design-clay-table-json`, `import-clay-table`, `save-clay-schema`, `calculate-costs`, `workspace-cost-audit`, `export-tables`, `campaign-qa`, `crawl4ai`, `agent-browser`, `inbox-placement-test`.
