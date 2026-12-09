# Workflow spec: POS or ecommerce replatform (UK & Ireland)

**Status:** STRUCTURE-APPROVED 2026-12-09 · signal 1 widened and re-approved 2026-12-09 (routes 1b and 1c, after volume measured at 1) · copy pending

**Source:** signal S1 / workflow W1 (priority signal 1) in `context/icp/signal-matrix.md`. Built with `/build-workflow-spec` method.
**Built on:** `context/icp/icp.md`, `context/icp/personas.md`, `context/docs/gtm-system.md`, `knowledge-base/playbooks/workflow-anatomy.md`.
**Facts:** `context/messaging/facts.md` does not exist yet, so every customer name or number in copy is a `{{placeholder}}` until `/campaign-copy` creates it.

## 1. Mother intent [ENGINE]
A UK or Irish multi-location retailer or F&B chain has posted a job in the last 60 days that names an implementation or migration of a POS or commerce platform Adyen already integrates with, or a POS or EPOS project without naming the platform. A consultancy or recruiter post counts when it names the retailer as the client. Catalog: "Companies using specific software", detected through "Hiring specific roles".

## 2. Inclusion / exclusion [ICP]
**Include**
- ICP box (`icp.md`): HQ in UK or IE; 10 to 1,000 locations; ecommerce site live; segment A (fashion and specialty), B (home, garden, DIY) or C (multi-site F&B).
- Trigger: signal 1 below is true.
- Recipient (`personas.md`): Head of Payments / Payments Manager if one exists; else Head of Ecommerce / Digital; else CTO / IT Director.

**Exclude**
- Existing Adyen customers: Starbucks UK, Dobbies, END. Clothing, Joe & The Juice, Comet (customers.md), plus anything HubSpot marks as customer.
- Open HubSpot deals; anyone contacted in the last 90 days; the suppression list.
- Payment companies (PSPs, acquirers).
- Job posts whose text already names Adyen (already chosen).
- Consultancy, systems integrator or recruiter posts that do not name the retail client (route 1c only fires when the client is named).
- Software vendors' own posts (the platform itself is hiring).

## 3. Sources [ENGINE]
- Trigger: LinkedIn Jobs via Clay "Find Jobs at Company" (fallback: treg `harvestapi.linkedin.search.jobs` or an Apify LinkedIn Jobs actor); Indeed UK via Apify.
- Enrichment: Clay Enrich Company (industry, headcount, HQ); BuiltWith via Clay (ecommerce platform, payment gateway); Companies House API via Clay HTTP (UK entity check); treg `companyenrich.companies.enrich` as fallback.
- People: Clay Find People at Company. Emails: Clay waterfall (`tools/rex/templates/waterfall-work-email.json`), then verification.

## 4. Signals table [ENGINE] (approved 2026-12-09)
| # | Signal | Role | How it's read | Output |
|---|---|---|---|---|
| 1 | Replatform job | trigger | True if any route fires; posted ≤ 60 days ago; UK or IE location. **1a platform:** job text matches a platform name (LS Retail, Oracle Retail, Dynamics 365 Commerce, Cegid, Aptos, Salesforce Commerce Cloud, Teamwork Commerce, NewStore, PredictSpring, Adobe Commerce) AND a project word (implementation, migration, replatform, rollout). **1b title (added 2026-12-09):** job title contains EPOS, POS (whole word, so "Position" does not match), point of sale or retail systems AND the title or text contains a project word; the employer is the retailer itself. **1c named client (added 2026-12-09):** the employer is a consultancy, systems integrator or recruiter, the post passes 1a or 1b, AND the text names a UK or Irish retailer or F&B chain as the client; that client becomes the company, and the ICP check runs on the client | true / false, plus `trigger_route` = 1a / 1b / 1c |
| 2 | Platform side | router | Store-side list (LS Retail, Oracle Retail, Dynamics 365 Commerce, Cegid, Aptos, Teamwork, NewStore, PredictSpring) vs online-side list (Salesforce Commerce Cloud, Adobe Commerce). Both match → store. Route 1b with no platform named → store (EPOS, POS and point of sale are in-store systems) | store / online |
| 3 | Segment | router | Industry + keyword map from icp.md | A / B / C |
| 4 | Location count | context-clause | Clusters: 10-49 small chain / 50-199 mid / 200-1,000 large | cluster label |
| 5 | Hiring outside UK/IE | context-clause | Any open role located outside UK or IE | true / false |
| 6 | Gateway on site | context-clause, internal only | BuiltWith gateway detection; never shown in copy | name / none |

Shopify Plus left out: no verified Adyen partnership found.

## 5. Routing matrix with angles [ENGINE] (approved 2026-12-09)
2 platform sides × 3 segments = 6 cells.

| Cell | Deterministic read | What it tells us (inferred situation) | The angle it earns |
|---|---|---|---|
| A-store | segment = A AND side = store | A fashion or specialty chain is replacing its in-store POS, so in-store payments get re-integrated during the project whatever happens | Choose the payments partner during the POS project, not after: one that already plugs into {{platform_name}} and ties store sales to the online customer record (END. Clothing precedent) |
| A-online | segment = A AND side = online | A fashion brand is moving its ecommerce platform, so checkout payments are being rebuilt | Use the replatform to put online and stores on one acquirer, with local payment methods for shoppers abroad |
| B-store | segment = B AND side = store | A home, garden or DIY chain is replacing tills across stores that also run cafés or services | One platform for tills, café and services in the same store (Dobbies precedent: retail, hospitality and experiences) |
| B-online | segment = B AND side = online | A home or garden retailer is rebuilding its online store | Link online orders to the in-store club or loyalty programme so members are recognised in both channels |
| C-store | segment = C AND side = store | A multi-site F&B chain is changing EPOS across its sites | Fast checkout through the rollout, with offline payments if the connection drops (Store and Forward; Starbucks UK precedent) |
| C-online | segment = C AND side = online | An F&B chain is rebuilding its online ordering or app platform | The app and the counter recognise the same customer, so offers work in both places. INFERRED: no F&B app case found yet |

Branch coverage: every cell has `{{job_title}}` and segment. `{{platform_name}}` is empty when route 1b fires with no platform named: the cell then drops any claim that Adyen integrates with the platform, and refers to the project in general terms (A-store keeps the END. Clothing precedent, without "plugs into {{platform_name}}"). No cell depends on signals 4-6, which only add colour.

## 6. Variables contract [ENGINE]
| Variable | Source field | Exists in branches |
|---|---|---|
| `{{first_name}}` | Find People: first name | all |
| `{{company_name}}` | Enrich Company: name (cleaned) | all |
| `{{platform_name}}` | Signal 1 regex match (first platform matched) | all routes 1a and 1c; may be empty on 1b (see branch coverage in section 5) |
| `{{trigger_route}}` | Signal 1 route that fired (1a / 1b / 1c); internal only, never shown in copy | all |
| `{{job_title}}` | Job post title (cleaned: strip location and "(m/f/d)") | all |
| `{{location_band}}` | Signal 4 cluster label | all where enrichment returns a count; else omit the clause |
| `{{abroad_line}}` | Signal 5 = true | A-online, A-store only when true |
| `{{proof_customer}}` | `context/messaging/facts.md` | all (placeholder until facts.md exists) |

## 7. Cadence and channel [ENGINE]
Always-on, weekly run (job posts are high velocity). 3 emails over about 10 days (PlusVibe) + 2 LinkedIn touches (HeyReach). Re-entry allowed after 90 days if a new replatform post appears.

**Measured volume (treg, 2026-12-09, see `context/docs/research/treg-signal-volume.md`):** in the last 30 days across UK + IE, the trigger fired on 9 posts from 8 companies, and only **2 were retailers or F&B chains**. That is a floor (page 1 only, 69 of 324 descriptions checked, 30 days not 60), but it scores 1 on volume: a weekly run would surface well under one new account a week. Ways to widen the trigger are proposed in the work log, 2026-12-09; routes 1b (title match) and 1c (named client) were approved and added to section 4 on 2026-12-09. Rerun 2026-12-09 with every page-1 post read and the new routes added: 3 retailers or F&B chains pass the rule as written in 30 days, none of them a real replatform onto a listed platform, and routes 1b and 1c add 0. Volume score stays 1. As built, this trigger alone will not feed a weekly run (INFERRED).
