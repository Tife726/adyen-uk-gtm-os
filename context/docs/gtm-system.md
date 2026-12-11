# Adyen outbound GTM system: Unified Commerce, UK & Ireland

Miro board: https://miro.com/app/board/uXjVEE-qShg=/

The whole outbound machine, designed before touching a tool. Inputs: `context/icp/icp.md`, `personas.md`, `signal-matrix.md`.
Tools: Claude Code + GitHub (Context OS), Clay (signals, enrichment, routing, people, emails), treg (paid lookups when Clay lacks a source), HubSpot (CRM), PlusVibe (email sending), HeyReach (LinkedIn steps; to confirm in Week 2), n8n (glue: replies, alerts, weekly report).

## The steps

| # | Step | What happens | Tool | Decisions → what each answer leads to |
|---|---|---|---|---|
| 1 | Context OS | ICP, personas, signals and approved facts live in this repo. Every campaign reads from it | Claude Code, GitHub | Is the fact in `context/`? Yes → copy may use it. No → it becomes a `{{placeholder}}` and goes to research |
| 2 | Buying signals | Weekly runs for S1 replatform, S2 payments hire, S4 expansion; monthly for S3 new CFO | Clay (Find Jobs, Find People); n8n schedules the runs | Signal found in the last 60 / 100 days? Yes → step 3. No → wait for the next run |
| 3 | Find companies | Turn each signal hit into a company row (domain, name, HQ) | Clay | Domain resolved? Yes → step 4. No → drop the row and log it in `knowledge-base/learnings/` |
| 4 | Enrich | Location count, industry, HQ country, ecommerce platform, payment gateway on site, LinkedIn headcount | Clay (Enrich Company, BuiltWith), Companies House API via Clay HTTP; treg only if a field is missing (check price first) | Core fields filled? Yes → step 5. No → one fallback provider, then drop |
| 5 | ICP fit check | Apply the icp.md box: UK/IE HQ, 10 to 1,000 locations, ecommerce live, in segment A, B or C | Clay formula column (true/false) | Fit? Yes → step 6. No → drop. Fits except size → park in a "watch" list for re-check next quarter |
| 6 | Already known? | Check against existing customers, open deals and the suppression list | HubSpot lookup from Clay | Existing customer or open deal → exclude (or alert the account owner if it's an existing customer showing a new signal). Contacted in the last 90 days → wait. New → step 7 |
| 7 | Route by segment | Segment A (fashion/specialty), B (home/garden/DIY), C (F&B) | Clay formula (industry + keyword map) | A → fashion angles. B → retail + hospitality angles. C → speed and uptime angles. No segment → drop |
| 8 | Find people | Pick the persona the workflow targets: champion first, then CTO, then CFO | Clay (Find People at Company) | Champion found? Yes → contact them. No → CTO or IT Director. Neither → CFO. Nobody → LinkedIn company page follow-up task for a rep in HubSpot |
| 9 | Find and verify email | Waterfall across providers, then verify | Clay email waterfall (template in `tools/rex/templates/waterfall-work-email.json`) | Valid email? Yes → step 10 (email + LinkedIn). Catch-all or none → LinkedIn-only track |
| 10 | Sequence | 3 emails over about 10 days, plus 2 LinkedIn touches; copy chosen by route | PlusVibe (email), HeyReach (LinkedIn) | Reply? → step 11. Bounce → mark invalid in HubSpot, try the next contact. No reply after last step → suppress 90 days |
| 11 | Reply handling | Classify each reply | n8n + AI classifier with fixed labels | Interested → create deal, alert the AE in HubSpot. "Talk after our replatform / renewal" → task dated to that month. Wrong person → ask for the right one, add them at step 8. Not interested → suppress 180 days. Unsubscribe → suppress forever in HubSpot and PlusVibe |
| 12 | CRM | Every company, contact, touch and reply is logged | HubSpot | Meeting booked → deal stage "Discovery". No show → re-book task |
| 13 | Weekly feedback loop | Reply, meeting and bounce rates by signal, segment and angle. What worked goes back into the Context OS | n8n pulls HubSpot + PlusVibe stats; Claude Code writes the summary into `knowledge-base/learnings/` and this week's work log | Signal below 1% reply after 200 sends → pause or change the angle. Angle wins → note it in `context/messaging/`. Signal with no volume for 4 weeks → kill it in signal-matrix.md |

## Four pillars check

| Pillar | Where it lives |
|---|---|
| Clean data | Step 4 fallback rules, step 5 fit check, step 6 dedupe against HubSpot, step 9 verification |
| Always-on signals | Step 2 runs on a schedule (weekly / monthly), not as one-off lists |
| Composable workflows | Steps 3 to 12 are the same for every signal. A new signal only changes step 2 and the angle |
| Tight feedback loops | Step 13 writes results back into the Context OS every week |

## Clay to n8n to Sheet (Week 4)

Clay (New Leaders table) > n8n (webhook clay-leads, routes hot / other / review) > Google Sheet "Adyen Week 4 n8n" (Leads tab, plus a Runs tab). Hot rows and Sheet errors also post to Slack #replies.
The rule and what happens on each route are in `output/campaigns/new-leader-uk/workflow-spec.md`, section 10. The workflow JSON is in `n8n/`.

| From | To | How |
|---|---|---|
| Clay New Leaders | n8n | HTTP API column, POST JSON, one row at a time, run by hand |
| n8n | Google Sheet | Google Sheets node, append to Leads and Runs |
| n8n | Slack #replies | Incoming webhook (URL only lives in n8n) |

## Flowchart

GitHub draws this automatically. The Miro version is on the board "Adyen UK GTM System": https://miro.com/app/board/uXjVEE-qShg=/ (built from `diagrams/adyen-uk-gtm-system.json`).

```mermaid
flowchart TD
    A[1. Context OS<br/>GitHub + Claude Code] --> B[2. Buying signals<br/>Clay, weekly via n8n]
    B -->|signal in window| C[3. Find companies<br/>Clay]
    B -->|none| B
    C -->|domain resolved| D[4. Enrich<br/>Clay, BuiltWith, Companies House]
    C -->|no domain| X1[Drop + log]
    D --> E{5. ICP fit?}
    E -->|no| X2[Drop]
    E -->|size only| W[Watch list, re-check quarterly]
    E -->|yes| F{6. In HubSpot?}
    F -->|customer or open deal| X3[Exclude / alert owner]
    F -->|contacted < 90 days| B
    F -->|new| G{7. Segment?}
    G -->|A Fashion| H[8. Find people<br/>Clay]
    G -->|B Home & garden| H
    G -->|C F&B| H
    H --> I{9. Valid email?}
    I -->|yes| J[10. Email via PlusVibe<br/>+ LinkedIn via HeyReach]
    I -->|no| K[LinkedIn-only track]
    J --> L{11. Reply type<br/>n8n classifier}
    K --> L
    L -->|interested| M[12. HubSpot deal + AE alert]
    L -->|later| N[Dated task]
    L -->|wrong person| H
    L -->|unsubscribe| X4[Suppress everywhere]
    M --> R[13. Weekly review<br/>n8n + Claude Code]
    N --> R
    X4 --> R
    R -->|learnings| A
```
