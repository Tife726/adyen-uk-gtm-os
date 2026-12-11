# CLAUDE.md: Adyen UK & Ireland GTM Context OS (adyen-uk-gtm-os)

## Company
Adyen (adyen.com, AMS: ADYEN): one platform for payments online, in-store and in apps, plus risk, loyalty, billing and financial products. This OS covers one motion: Unified Commerce for UK & Ireland multi-location retail and F&B. Educational project from public sources, not affiliated with Adyen.

## How this folder works
- `CLAUDE.md`: this map. Read first, every session. `README.md`: what this repo is.
- `.claude/skills/`: skills from the GTM Starter Kit. Use when a task matches one (list below).
- `.claude/settings.json`: enables the Miro plugin for this project only. `.claude/settings.local.json` (gitignored, never commit) points treg at its login with TREG_CONFIG.
- `context/docs/research/`: raw facts with a source URL and date on every line. Read before writing any context doc.
  - `company.md` (products, pricing, financials, leadership), `customers.md` (named customers, quotes), `competitors.md`, `market.md` (UK card-fee regulation, agentic commerce), `signals.md` (triggers seen in public wins), `voice.md` (Adyen's own words), `firmographics.md` (treg check of the 15 Matrix 1 companies), `treg-signal-volume.md` (measured S1 replatform volume, counts only).
- `context/icp/`: read before any campaign work.
  - `icp.md`: five layers, not a fit, open questions, challenge log.
  - `personas.md`: champion (Head of Payments / Ecommerce), economic buyer (CFO), influencer (CTO).
  - `signal-matrix.md`: segments x personas, 9 scored signals, 4 priorities, workflow tracker.
- `context/docs/crm-rules.md`: HubSpot rules, lifecycle stages, lead status, pipeline, fields. Read before touching HubSpot.
- `context/docs/gtm-system.md`: the outbound system, 13 steps, tools, decisions, feedback loop, Mermaid chart. Read before designing any workflow.
- `context/positioning/`, `context/messaging/`, `context/brand-kit/`: empty for now (stretch step 10). `/campaign-copy` creates `context/messaging/facts.md`.
- `case-study/`: Week 5 case study page (index.html + img/), deployed on Vercel.
- `diagrams/`: `adyen-uk-gtm-system.json` (flowchart spec for the miro-gtm-flowchart skill), `.svg` (laid out for Miro), `.png` (rough preview). I fixed a few things on the board by hand that the SVG doesn't have, so rebuilding and re-sending would undo them. `adyen-uk-gtm-system-built.*` is the system as I actually built it (Weeks 1 to 4), on the same board to the right of the first one.
- `knowledge-base/playbooks/`: method docs the skills read (signal matrix, workflow anatomy, copy rules, Clay).
- `knowledge-base/learnings/`: what worked and what didn't. Write here after every weekly review.
- `meetings/`: call notes, one file per meeting.
- `output/campaigns/pos-replatform-uk/workflow-spec.md`: workflow W1 (POS or ecommerce replatform). Parked, 0 real replatforms in 30 days.
- `output/campaigns/new-leader-uk/workflow-spec.md`: workflow W6 (new payments, digital, finance or technology leader, first 6 months), the Week 2 Clay build. Signals, angles and Emails 1-3 done. `clay-build/` has the build guide, flow diagram and README with the workbook link, funnel and spend. `audience-workflow/` is Week 2B (audience segment + ICP check workflow).
- `output/campaigns/inbound-demo-uk/README.md`: Week 3, demo request to MQL to deal, tests and links.
- `n8n/`: n8n workflows. Read n8n/CLAUDE.md before building or changing a workflow.
- `.mcp.json`: the n8n-mcp server for this project (docs and validation only, no n8n API key). The n8n skills sit in `.claude/skills/n8n-*`.
- `tools/`: `claude-code-prompts.md` (the steps that run on this laptop: GitHub, treg, Miro; the Notion prompt is dropped), rex (Clay SDK), crawl4ai, agent-browser, markitdown. Each tool has a README.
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
- Claude Code + GitHub: where the Context OS lives; GitHub is the source of truth: https://github.com/Tife726/adyen-uk-gtm-os (public).
- Clay: signals, enrichment, ICP check, people, email waterfall. Workspace "Tife's Workspace"; Week 2 workbook linked in `output/campaigns/new-leader-uk/clay-build/README.md`. Leads stay in Clay, never in this repo.
- treg (CLI): paid data lookups. Check the price before every call.
- HubSpot: CRM, connected to Clay. Rules in `context/docs/crm-rules.md`.
- n8n (Cloud trial, from 11 Dec): Clay New Leaders to a Google Sheet, routed hot / other / review. Later: scheduling, reply handling, weekly report.
- PlusVibe: email sequences. HeyReach: LinkedIn steps (to confirm).
- Token savers: crawl4ai (sites to Markdown), markitdown (PDFs to Markdown), agent-browser (real browser), rex (Clay from the terminal).
- Miro (plugin miro@miro-ai, project scope): GTM system diagram, board "Adyen UK GTM System": https://miro.com/app/board/uXjVEE-qShg=/
- GitHub is the only published copy of the docs (skipped Notion).

## Skills
`signal-matrix`, `campaign-strategy`, `build-workflow-spec`, `campaign-copy`, `miro-gtm-flowchart`, `build-clay`, `clay-build-plan`, `prompt-builder`, `campaign-contract`, `design-clay-table-json`, `import-clay-table`, `save-clay-schema`, `calculate-costs`, `workspace-cost-audit`, `export-tables`, `campaign-qa`, `crawl4ai`, `agent-browser`, `inbox-placement-test`.
