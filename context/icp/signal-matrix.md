# Signal matrix: Adyen Unified Commerce, UK & Ireland

Built with the `signal-matrix` skill method (`knowledge-base/playbooks/signal-matrix-framework.md`, `workflow-anatomy.md`).
Inputs: `context/icp/icp.md`, `context/icp/personas.md`, `context/docs/research/`. This is work in progress, to be checked against live data in Clay in Week 2.

## Company summary (Phase 0)

- **Sells:** one platform for payments online, in-store and in apps, plus risk, loyalty (Talon.One), billing (Orb) and financial products (company.md).
- **Pain solved:** fragmented providers across channels, which means extra cost, complex reconciliation and no single view of the customer (customers.md).
- **Sells to today:** enterprise and mid-market merchants. Recent UK wins are multi-location retail and F&B (customers.md).
- **Market for this matrix:** UK & Ireland.
- **Competitors:** Worldpay/Global Payments, Checkout.com, Stripe; UK in-store competitors not yet verified (competitors.md).
- **Products:** multi-product, but this matrix leads with Unified Commerce. Upsell hypotheses: Talon.One loyalty, RevenueProtect.

## Matrix 1: Segments × personas

**Grouping axis:** industry vertical, because it is observable (SIC code / LinkedIn industry in Clay), each vertical has a different story, and each has hundreds of UK companies (INFERRED; confirm the count in Clay).

| Segment | Target definition (filterable) | Example companies (fit checked with treg on 2026-12-09, see firmographics.md; current payment provider not verified) | Champion angle (Head of Payments / Ecommerce) | CFO angle | CTO / IT angle | Priority |
|---|---|---|---|---|---|---|
| **A. Fashion and specialty retail** | UK/IE HQ, 10 to 1,000 stores, ecommerce site live, industry = retail apparel / specialty retail | FatFace, White Stuff, Seasalt Cornwall, Oliver Bonas, Hobbycraft (all UK HQ, 1K-5K reported employees) | One customer view across stores and site; local methods for international shoppers | One acquirer instead of several; Interchange++ visibility | Integrates with their POS (Cegid, Aptos, Teamwork are partners) | **High.** END. Clothing is a UK proof point; strong international expansion signal |
| **B. Home, garden and DIY** | UK/IE HQ, 10 to 1,000 stores, ecommerce live, industry = home/garden retail | Blue Diamond (treg: UK HQ, Newent; earlier note said Guernsey head office, so still to confirm), Notcutts, Squire's, Hillier, Wickes (all 501 to 10K reported employees) | Retail + café + events on one platform | Fewer vendors to reconcile across retail and hospitality | Store refurbishments are the moment to change terminals | **High.** Dobbies is a direct UK proof point with this exact mixed model |
| **C. Multi-site food & beverage** | UK/IE HQ, 10 to 1,000 sites, app or online ordering, industry = restaurants / food & beverage | LEON, itsu, Wasabi, Tortilla, GAIL's (all UK HQ, 1K-5K reported employees) | Fast in-store checkout; app and store on one platform | Lower cost per transaction at high volume, low ticket | Uptime and offline payments (Store and Forward) | **Medium.** Starbucks UK and Joe & The Juice are proof, but small tickets make the fixed fee matter more (INFERRED) |
| D. Vertical SaaS platforms (Adyen for Platforms) | UK SaaS selling to SMB merchants with payments in-product | Not researched for this matrix | n/a | n/a | n/a | Low for now. Separate motion; proof exists (yetipay, Epos Now, Access Group) |
| E. Online-only (Digital) | Ecommerce only | Not researched | n/a | n/a | n/a | Out of scope (icp.md "Not a fit") |

### Phase 2 assessment

| Segment | Signal density | Product fit | Penetrability (UK data) | Pursue |
|---|---|---|---|---|
| A. Fashion and specialty | High (hiring, expansion, replatforming are common) | High | High: LinkedIn, job boards and BuiltWith all work in the UK | Yes |
| B. Home, garden, DIY | Medium | High | High | Yes |
| C. Multi-site F&B | Medium | Medium | High | Yes, second wave |

## Matrix 2: Buying signals

Scores on the four tests: **3 = strong, 2 = medium, 1 = weak.** Max 12.
Data sources still need a live check in Clay (Week 2). Volume figures are INFERRED estimates until then.

| # | Signal | Type | Mother intent (catalog) | Data source | Tool that detects it | Key filters | Buying reason | Volume | Data you can get | Natural story | Total | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| S1 | **POS or ecommerce replatform** in progress | Universal | Companies using specific software / hiring specific roles | LinkedIn Jobs, Indeed UK | Clay "Find Jobs at Company" or Apify LinkedIn Jobs scraper | Job text regex: ("LS Retail" OR "Oracle Retail" OR "Dynamics 365 Commerce" OR Cegid OR Aptos OR "Salesforce Commerce Cloud" OR "Teamwork Commerce" OR NewStore OR PredictSpring OR "Adobe Commerce") AND (implementation OR migration OR replatform OR rollout); OR title contains (EPOS OR POS OR "point of sale" OR "retail systems") with a project word; OR an SI or recruiter post naming a UK/IE retail client; posted in last 60 days. Platform list matches the spec (Shopify Plus removed 2026-12-09: no verified Adyen partnership) | 3 | 1 | 3 | 3 | **10** | VERIFIED. Volume MEASURED 2026-12-09 with treg (treg-signal-volume.md): in 30 days across UK + IE, 9 confirmed posts from 8 companies, only **2 retailers**; most posts come from SIs and recruiters. A floor, not a total. Volume rescored 2 → 1. Trigger widened 2026-12-09 (title match, named client). Rerun the same day reading all 342 page-1 posts: 3 retailers pass the rule as written, 0 real replatforms onto a listed platform, 0 from the new routes. Score stays 1 |
| S2 | **Hiring a payments role** | Universal | Hiring specific roles | LinkedIn Jobs, Indeed UK | Clay "Find Jobs at Company" | Title contains "Payments" (Head of / Manager / Lead / Operations / Product); UK or IE location; last 60 days | 3 | 1 | 3 | 3 | **10** | VERIFIED (low volume) |
| S3 | **New CFO or Finance Director** (external hire, last 100 days) | Universal | New leadership | LinkedIn profiles | Clay "Find People" with job start date filter | Title in (CFO, Finance Director, Chief Financial Officer); start date ≤ 100 days; previous employer ≠ current | 2 | 2 | 3 | 2 | **9** | VERIFIED |
| S4 | **International expansion** | Universal | Hiring offshore / new market | LinkedIn Jobs (location outside UK/IE for a UK HQ company); press | Clay "Find Jobs at Company" (location field) | UK/IE HQ; ≥ 1 retail or ecommerce role in a new country in last 90 days | 3 | 2 | 2 | 3 | **10** | VERIFIED (COMPOUND: confirm the country is new by checking the previous quarter's jobs) |
| S5 | **New CTO, IT Director or Head of Ecommerce** (last 100 days) | Universal | New leadership | LinkedIn profiles | Clay "Find People" | Title list from personas.md; start ≤ 100 days | 2 | 2 | 3 | 2 | 9 | VERIFIED |
| S6 | **Store openings / refurbishment programme** announced | Niche | Events / expansion | Trade press (Retail Gazette, Drapers, Propel for F&B), company press pages | Clay HTTP + Google News search, or an n8n RSS scraper | Keywords: "new store", "opening", "refurbishment", "roll-out"; last 90 days | 2 | 2 | 1 | 3 | 8 | VERIFIED (PARTIAL: news coverage is patchy for smaller chains) |
| S7 | **Online and in-store on different providers** | Universal | Competitor customers | Website checkout scripts | BuiltWith via Clay ("Find Technology Stack") | Payment gateway detected (Worldpay, Checkout.com, Stripe, Braintree) | 2 | 3 | 1 | 2 | 8 | VERIFIED (COMPOUND only: BuiltWith cannot see in-store terminals, so it never fires alone) |
| S8 | **Loyalty programme launch or hiring** | Universal | Hiring specific roles | LinkedIn Jobs | Clay "Find Jobs" | Title contains Loyalty, CRM Manager, Customer Data; last 60 days | 2 | 2 | 3 | 2 | 9 | VERIFIED (upsell angle for Talon.One) |
| S9 | **UK card-fee regulation (PSR)** | Overlay | Regulatory change | PSR publications (market.md) | None needed: applies to every UK merchant | n/a | 2 | 3 | 3 | 1 | 9 | CONTEXT ONLY: not a trigger, because it does not say why *this* company *now* |

### Killed signals

| Signal | Why killed |
|---|---|
| Recent funding round | UK retail and F&B chains are rarely VC-funded; Crunchbase returns little (framework guardrail) |
| Website visitor de-anonymisation | Needs Adyen's own first-party data; we have none from outside |
| "Worldpay customers unhappy after the merger" | No data source can detect it; INFERRED only (market.md) |
| Headcount growth > 25% | Store chains grow by locations, not by headcount on LinkedIn; store staff are mostly not on LinkedIn (INFERRED) |

### Universal vs niche

7 of 9 signals are universal: one Clay build, with keywords swapped per segment. Only S6 (store openings, trade press differs by vertical) needs a separate source per segment, and S9 is context.

## Priority signals to build first

1. **S1 POS or ecommerce replatform (10/12; was 11 before volume was measured on 2026-12-09, see treg-signal-volume.md).** The strongest "why now": payments are chosen alongside the POS, and Adyen already partners with the main POS vendors (customers.md). Job posts are cheap and hard to fake.
2. **S2 Hiring a payments role (10/12).** A company creating a payments job is investing in payments. Low volume, so run it as a high-touch play.
3. **S4 International expansion (10/12).** Matches the END. Clothing story (local payment methods, one platform).
4. **S3 New CFO or Finance Director (9/12).** New finance leaders review costs; pairs with the PSR fee context (S9).

Which one I trust least: **S4**. "First job in a new country" needs a second check against the previous quarter, otherwise it fires on every company that already trades abroad.

## Matrix 3: Workflow tracker

| W # | Status | Workflow name | Mother intent | Segment | Persona | Channel |
|---|---|---|---|---|---|---|
| W1 | Spec approved: output/campaigns/pos-replatform-uk/workflow-spec.md | POS or ecommerce replatform | Companies using specific software (via job posts) | A, B, C | Champion → CTO | Email + LinkedIn |
| W2 | Planned | Hiring a payments role | Hiring specific roles | A, B, C | Champion | Email + LinkedIn |
| W3 | Planned | International expansion | Hiring offshore | A | Champion | Email |
| W4 | Planned | New finance leader | New leadership | A, B, C | CFO | Email |
| W5 | Planned | Loyalty push (Talon.One upsell) | Hiring specific roles | A, B | Champion | Email |
| W6 | Built in Clay 2026-12-10: output/campaigns/new-leader-uk/workflow-spec.md (merges S3 and S5; covers W4) | New leader, first 6 months | New leadership | A, B, C | Champion, CFO, CTO | Email |
