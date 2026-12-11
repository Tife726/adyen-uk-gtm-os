# Workflow spec: new payments, digital, finance or technology leader, first 6 months (UK & Ireland)

**Status:** STRUCTURE-APPROVED 2026-12-10. Angles and copy (Emails 1-3, section 9) done the same day. Copy sits in Clay, nothing sent.

**Source:** signals S3 (new CFO or Finance Director) and S5 (new CTO, IT Director or Head of Ecommerce) in `context/icp/signal-matrix.md`, merged into one workflow, W6 in the tracker. Picked for Week 2 because the W1 replatform trigger found 0 real replatforms in 30 days (see `output/campaigns/pos-replatform-uk/workflow-spec.md`, section 7).
**Uses:** `context/icp/icp.md`, `context/icp/personas.md`, `context/docs/research/customers.md`, `context/docs/research/company.md`, `context/docs/research/market.md`.
**Clay build:** `clay-build/` in this folder (guide, flow diagram, README with the workbook link and the measured funnel).

## 1. Mother intent [ENGINE]
A UK or Irish retailer or F&B chain that sells in stores and online has hired a payments, digital, finance or technology leader from another company in the last 6 months. A new leader reviews their stack and their suppliers in the first months, which is when a payments change gets onto the agenda. Catalog: "New leadership".

## 2. Inclusion / exclusion [ICP]
**Include**
- Person: located in the UK or Ireland; current job started in the last 6 months (start month within the last 6 calendar months); title in the list in section 3; came from a different company (signal 1).
- Company: HQ in the UK or Ireland; LinkedIn size band 201-500, 501-1,000, 1,001-5,000 or 5,001-10,000; has physical stores or sites AND sells online to consumers; segment A (fashion and specialty), B (home, garden, DIY) or C (food and beverage), per `icp.md`.

**Exclude**
- Adyen itself, its named UK customers and the payment competitors: the 41 companies in the Exclusions table (from `customers.md` and `competitors.md`), matched on domain.
- Internal promotions and moves inside the same company (not a new leader from outside).
- Interim, deputy, assistant, associate and recruiter titles; and sub-function titles (digital marketing, insight or analytics, IT service or support, infrastructure, security, FP&A, tax, treasury, revenue, reporting, finance systems, commercial finance).
- Title contains Assistant, Analyst, Coordinator, Intern, Trainee, Accountant, Store, Area, Recruit or Fractional.
- People who have already left the role (no current role at the company).
- Online-only brands and companies with no stores; manufacturers, wholesalers and hotel groups without a retail or F&B store estate.

## 3. Sources [ENGINE]
- Trigger: Clay People search (free). Filters: person country UK, Ireland; job titles (21): Head of Payments, Payments Manager, Payments Lead, Director of Payments, Head of Ecommerce, Ecommerce Director, Head of Digital, Digital Director, Chief Digital Officer, Omnichannel Director, Head of Omnichannel, Chief Financial Officer, CFO, Finance Director, Group Finance Director, Head of Finance, Chief Technology Officer, CTO, IT Director, Head of IT, Head of Retail Systems; title excludes as in section 2; current role started in the last 6 months; company industries Retail, Retail Apparel and Fashion, Retail Appliances Electrical and Electronic Equipment, Retail Luxury Goods and Jewelry, Retail Furniture and Home Furnishings, Food and Beverage Services, Food and Beverage Retail, Restaurants, Hospitality; company size 201 to 10,000; company HQ UK or Ireland; at most 3 people per company.
- Company: Clay Enrich Company (HQ, size, industry, website), then Use AI on the company description for stores, online and segment, with Claygent reading the website only when the AI answer is unclear.
- Person: Clay Enrich Person (work history: previous company, current role still open).
- Email: Clay native Work Email waterfall (Prospeo, LeadMagic, Icypeas, Findymail) with LeadMagic validation on every step; no catch-all, no unknown, no role-based addresses.

## 4. Signals table [ENGINE]
| # | Signal | Role | How it's read | Output |
|---|---|---|---|---|
| 1 | New leader from outside | trigger | Current role started in the last 6 months AND the role just before it in Enrich Person was at a different company. An internal promotion, an empty work history or a role that has ended fails | true / false |
| 2 | Persona group | router | Job title, matched by keyword after the excludes in section 2: payments, ecommerce, omnichannel, digital > digital; CFO, chief financial officer, finance director, head of finance > finance; CTO, chief technology officer, IT director, head of IT, retail systems > technology | digital / finance / technology / blank (drop) |
| 3 | Stores, online and segment | gate | Use AI on the company name, industry, description and website: has_stores, sells_online (yes / no / unclear), segment (fashion_specialty / home_garden_diy / food_beverage / other / unclear) and evidence. Unclear on stores or online in segments A to C > Claygent reads the website. Still unclear > held, never sent | pass / fail / held |
| 4 | Segment proof | context | Segment letter picks the sourced proof line: A END. Clothing (stores and online), B Dobbies (tills, terminals and online), C Starbucks UK (in-store payments only) | proof line |
| 5 | Previous company | context | Enrich Person, most recent past employer that is not the current company. If it is an Adyen customer in Exclusions, flag Champion Move | name, champion move true / false |
| 6 | Time in role | context | Months since the start date: 0 to 3 or 4 to 6 | band |

## 5. Routing matrix with angles [ENGINE]
3 persona groups x 3 segments. The segment only changes the proof line, so the angle is set by the persona group: 3 cells, all send.

| Cell | Deterministic read | What it tells us (inferred situation) | The angle it earns |
|---|---|---|---|
| 1 Digital | persona = digital AND company passes signal 3 | A new digital, ecommerce or payments leader is mapping the stack and finds store and online sales in separate payment systems | One platform for store and online payments, so the business sees one customer across channels. Proof by segment |
| 2 Finance | persona = finance AND company passes signal 3 | A new finance leader is reviewing suppliers and card costs | One provider for stores and online, with Interchange++ pricing so every card fee is shown, as the PSR pushes card-fee transparency (`market.md`). Proof by segment |
| 3 Technology | persona = technology AND company passes signal 3 | A new CTO or IT leader inherits the payment integrations | One integration for stores and online, and Store and Forward keeps in-store payments running if the connection drops (`company.md`). Proof by segment |

Branch coverage: every cell has first name, company name and a proof line (segment is required to pass signal 3). Signals 5 and 6 aren't used in copy, they're just context for me when I look at a row. Claims are limited to the sourced facts above: the C proof line says in-store payments only, because the Starbucks UK story on file covers terminals, not online.

## 6. Variables contract [ENGINE]
| Variable | Source field (Clay) | Exists in branches |
|---|---|---|
| `{{first_name}}` | New Leaders: First Name (clean), from First Name (People search) | all |
| `{{company_name}}` | New Leaders: Company (short), cleaned from Company (People search) | all |
| `{{cell}}` | New Leaders: Cell | all |
| `{{proof_line}}` | Segment Letter from Companies, read back by the Company Facts lookup | all |
| `{{previous_company}}` | New Leaders: Previous Company; internal only, not used in copy | most (blank when work history is empty) |

## 7. Cadence and channel [ENGINE]
Weekly run on new starters (the 6-month window rolls forward). Email only for the first test: 3 emails over about 10 days in the sequencer, built paused. Nothing goes out until I connect the sequencer and start it myself. Re-entry: never for the same person and role.

**Measured volume (Clay, 2026-12-10):** the free search found 104 people (25 imported first, then the rest, 3 per company). 46 passed the person and company checks, 25 joined from outside and are still in the role, 17 have a validated work email on the company domain. Weekly new volume is not yet measured (INFERRED: a share of the 104, since the window covers 6 months).

## 8. Open questions
- Hotel groups with restaurants (came in through Hospitality) mostly failed signal 3. Probably drop Hospitality from the search next time (did that for the Week 2B audience).

## 9. Copy
Written to `knowledge-base/playbooks/copy-iron-laws.md` and `copy-bans.yaml`: no "congrats", no "I saw / noticed", lowercase subjects, under 120 words (bodies run 45 to 67), one question as the CTA, each follow-up adds something new. Built in Clay as formulas on New Leaders (`Email 1 Subject` to `Email 3 Body`), blank unless `Ready to Contact?` is true. Clay writes the greeting as plain "Hi"; the `{Hi|Hey}` spintax goes in the sequencer template, not in Clay. Clay uses clean helpers for names: `First Name (clean)` and `Company (short)` (drops Ltd, Limited, plc, LLP, Inc and a UK or Ireland suffix). The sender signature comes from the sequencer. Every claim is sourced: Interchange++ and Store and Forward (`company.md`), PSR card-fee transparency (`market.md`), customer facts (`customers.md`).

**Email 1, day 0.** Subject by cell: Digital `store and online payments`, Finance `card fees at {{company_name}}`, Technology `payment integrations`.

> {Hi|Hey} {{first_name}},
>
> [cell line, below]
>
> Is / How high [cell question] at {{company_name}}?

- **Digital:** The first months in a new digital role usually mean mapping how stores and online fit together, payments included. When the two run on separate payment systems, it gets hard to see one customer across both. Adyen runs store and online payments on one platform, so the same shopper shows up once. *Is joining up the channels on your list at {{company_name}}?*
- **Finance:** New finance leaders usually start with supplier costs, and card fees tend to be one of the bigger lines. With the PSR pushing for card-fee transparency, comparing providers is easier than it used to be. Adyen prices cards at Interchange++, so every fee is shown, with stores and online on one provider. *Is payment cost on your list yet at {{company_name}}?*
- **Technology:** Stepping into a technology role usually means inheriting the payment integrations, for the tills and for the website. Adyen is one integration for stores and online, and Store and Forward keeps card payments going in store if the connection drops. *How high are payments on your list at {{company_name}}?*

**Email 2, day 3 to 4.** New value: the segment's customer story. Subject by segment: A `end. clothing and adyen`, B `dobbies and adyen`, C `starbucks and adyen`.

> {Hi|Hey} {{first_name}},
>
> One example that may be close to home: [segment story]
>
> [cell line]
>
> Would it help to see how they set it up?

- **A:** END. Clothing moved its stores and its global ecommerce onto Adyen, and its CTO said it simplified their payments operations.
- **B:** Dobbies, 53 garden centres with 1.4M club members, put its tills, terminals and online onto Adyen in the middle of a store refurbishment.
- **C:** Starbucks runs Adyen terminals in 943 stores across the UK, Austria and Switzerland, with more than 20M cups sold through Adyen so far.
- Cell lines: Digital "The part digital teams tend to care about is seeing the same shopper in store and online.", Finance "For finance, the useful part is one provider and one fee model to compare across channels.", Technology "For technology teams, the useful part is one integration to look after across channels."

**Email 3, day 7 to 10.** Subject `right person?`

> {Hi|Hey} {{first_name}},
>
> Last note from me on this.
>
> If [area] at {{company_name}} sit with someone else, who would be the right person to ask?
>
> And if the first months are simply too full, is it worth picking up again in the spring?

- Area by cell: Digital "payments for stores and online", Finance "payment providers and card fees", Technology "payment and POS integrations".

QA on the 17 Send Ready rows, 2026-12-10: 0 banned words or characters, 0 blank or unresolved values, Email 1 bodies 51 to 67 words, Email 2 54 to 60, Email 3 45 to 50; subjects lowercase apart from the company name, 2 to 8 words (finance subjects with long company names reach 8).

## 10. n8n: Clay to Sheet (Week 4)
**Routing rule:** a row with a Fit Score of 70 or higher is hot, under 70 is other, and a row with no fit score, email or company goes to review and doesn't get a score.

- **Trigger:** an HTTP API column on New Leaders posts each row to the n8n webhook (POST, path clay-leads). Auto-run off, and it only runs when Fit Score isn't empty.
- **Fit Score (Clay formula, free):** Title OK? 15, Company ICP Pass? 35, Joined From Outside? 35, segment A 10 / B 6 / C 3, Still Employed? 5. Out of 100. My own weights (INFERRED), picked so an internal move at a good company lands at 65 and stays under 70.
- **hot:** row goes to the Leads tab and a short alert goes to Slack #replies.
- **other:** row goes to the Leads tab, nothing else.
- **review:** row goes to the Leads tab with the reason (for example "Missing: email") and I look at it by hand. Most rows land here because the email waterfall only ran on the 25 ready to contact.
- Every run also writes a line to the Runs tab. If the Sheet append fails, the error goes to Slack #replies.
- Card, rules and JSON: `n8n/wireframe.md`, `n8n/CLAUDE.md`, `n8n/clay-to-sheet.json`.
