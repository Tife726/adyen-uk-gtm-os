# Clay Build Guide: New Leader, First 6 Months (Adyen, UK & Ireland)

A step-by-step guide to building `output/campaigns/new-leader-uk/workflow-spec.md` in Clay. Written for someone who has never built anything in Clay. Follow the parts in order. Each step tells you **why** it exists, **what to click**, **what to type**, **how to check it worked** and **what it costs**.

> **Don't skip the checks.** Run every new column on 1 row (2 to 3 for AI) before the rest. If the check fails, fix it before moving on. Auto-run stays off on every table.

This guide was written from the live build (`README.md` in this folder has the workbook link, the funnel and the spend). Where a formula is shown in code, it is the one running in the workbook, with column names in place of Clay's column chips. Two (`Recent Start?`, `Still Employed?`) are described in words instead.

---

## Contents

- [What you are building](#what-you-are-building)
- [Clay words you need](#clay-words-you-need)
- [Before you start](#before-you-start)
- [Part 0. Set up the workbook](#part-0-set-up-the-workbook)
- [Part 1. Exclusions table](#part-1-exclusions-table)
- [Part 2. Find the new leaders](#part-2-find-the-new-leaders)
- [Part 3. Free checks on each person](#part-3-free-checks-on-each-person)
- [Part 4. Companies table](#part-4-companies-table)
- [Part 5. Bring company facts back to each person](#part-5-bring-company-facts-back-to-each-person)
- [Part 6. Check the person (did they join from outside?)](#part-6-check-the-person)
- [Part 7. Route each person to a cell](#part-7-route-each-person-to-a-cell)
- [Part 8. Find and verify the work email](#part-8-find-and-verify-the-work-email)
- [Part 9. Send gate, human review and Email 1 draft](#part-9-send-gate-human-review-and-email-1-draft)
- [Part 10. Tidy up and views for the operator](#part-10-tidy-up-and-views)
- [Part 11. Sequencer (build it, don't run it)](#part-11-sequencer)
- [What it costs](#what-it-costs)
- [Final checklist](#final-checklist)
- [When something goes wrong](#when-something-goes-wrong)
- [Things the spec needs to fix](#things-the-spec-needs-to-fix)

---

## What you are building

The spec says: find payments, digital, finance and technology leaders in the UK and Ireland who **joined a retailer or F&B chain from another company in the last 6 months**, check that the company has stores and sells online in segment A, B or C, route each person to one of 3 cells (Digital, Finance, Technology), find a verified work email, and draft Email 1. Nothing is sent.

You will build **3 tables** inside **1 workbook**:

![How the Adyen new-leader workflow moves through Clay](new-leader-uk-clay-flow.png)

Each row of the picture is a table. The numbers are the order you build in. Step 0 is the list you upload first.

Why this shape:
- **People first**, because the trigger happens to a person (they started a new job).
- **Company checks happen once per company** in their own table. Three leaders at one company cost one company enrichment, not three.
- **Everything paid runs last**, and only on rows that passed every free check before it. The company gate (stores + online + segment) runs before Enrich Person and before emails, so we never pay to check a person at a company we would not contact.

What a finished row in **New Leaders** looks like, reading left to right (made-up example):

| Person | Title | Company | Started | Persona | Company ICP? | Segment | Joined from | Cell | Ready? | Work email | Send Ready? |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Sam K. | Finance Director | Example Coffee Co | 2026-08 | finance | Yes | C | Another Retailer Ltd | Cell 2 Finance · Segment C | Yes | sam.k@examplecoffee.co.uk | Yes |

---

## Clay words you need

| Word | What it means |
|---|---|
| **Workbook** | A folder of tables for one campaign. |
| **Table** | A spreadsheet. One row per person or per company. |
| **Source** | Where a table's rows come from (a Clay search, a CSV, another table). |
| **Column** | One piece of information per row: **plain** (typed or imported), **formula** (Clay calculates it, free), **enrichment / action** (Clay calls a provider or AI, usually costs). |
| **Formula** | A small calculation. Free. Clay's AI helper writes one from a plain-English description; keep that description on the column. |
| **Enrichment** | A column that looks something up (company size, work history, an email). Costs Actions and usually Data Credits. |
| **Use AI / Claygent** | AI columns. Use AI answers from what you give it; Claygent also browses the web. Both cost. |
| **Lookup** | Reads a matching row from another table in the workbook. Free. Always match on domain here. |
| **Send table data** | Copies rows from this table into another table. Free. |
| **Run condition** ("Only run if") | A rule on a paid column: it runs only where the rule is true. |
| **Auto-run** | When on, new columns run on every row by themselves. **Keep it off.** |
| **Waterfall** | One column that tries several email providers in order and stops at the first valid hit. |
| **Actions / Data Credits** | Clay's two usage meters. Check both before and after each paid step. |
| **View** | A saved filter on a table, like "only rows ready to send". |

---

## Before you start

- [ ] Clay workspace open; note the Data Credits and Actions balance (Settings → Plans & billing, or the credit counter top right). This build used about 73 Data Credits and 239 Actions; set yourself a cap before you start (ours: 300 / 600).
- [ ] No email-provider keys needed: Clay's own accounts are used and charged in Data Credits.
- [ ] The spec is open next to you. Sections 2 (who's in and out), 3 (search filters), 4 (signals), 5 (cells) and 6 (variables) are what you build.
- [ ] The Exclusions CSV is ready (Part 1).
- [ ] Test size: import **25 people** first. Add the rest only after Parts 3 to 6 check out.

---

## Part 0. Set up the workbook

**Why:** one place for everything in this campaign.

1. In Clay, **+ New** → **Workbook**. Put it in a folder `Adyen` → `WF1 - New Leaders UK & IE`.
2. Name: `Adyen · New Leader UK & IE (6 months) · Week 2 build`.
3. Description: *"Signal: payments, digital, finance or technology leaders at UK/IE retailers and F&B chains with stores and online, who joined from another company in the last 6 months. Spec: adyen-uk-gtm-os/output/campaigns/new-leader-uk/workflow-spec.md. 3 cells, nothing sent from Clay."*

**Check:** the workbook shows that name and description. **Cost:** free.

---

## Part 1. Exclusions table

**Why:** spec section 2 says never contact Adyen itself, its named UK customers or payment competitors. One table, checked by every other table on **domain**.

### 1.1 Make the CSV

Columns: `Company Name | Domain | Type | Source`. 41 rows, built from `context/docs/research/customers.md` and `competitors.md`:
- `self`: Adyen (adyen.com).
- `customer`: the customers named in `customers.md` (for example Starbucks, Dobbies, END. Clothing, Joe & The Juice, Comet, H&M, Mango, McDonald's, Lavazza and the other named brands), with the UK and global domain where both exist.
- `competitor`: Stripe, Checkout.com, Worldpay, Global Payments, PayPal, Braintree, Airwallex, Mollie, Square, Payoneer, Wise, Worldline, GoCardless, Dojo, Teya, Elavon, Barclaycard.

Leave a domain blank rather than guess it (one customer, OnCommerce, has no confirmed domain). Fill blanks later by checking the company's own website. Keep the CSV out of git (`*.csv` is gitignored).

### 1.2 Import it

1. In the workbook: **+ Add** → **Import CSV** → pick the file. Name the table `Exclusions`.
2. Click the **Domain** column header → **Edit column** → type **URL**.
3. Table settings (⚙ bottom right) → **Auto-update** off.

**Check:** 41 rows; the Type column only holds `self`, `customer`, `competitor`. **Cost:** free.

---

## Part 2. Find the new leaders

**Why:** spec section 3. The trigger is a person starting a new job, so the search is the source.

1. **+ Add** → **Find people** (Clay People search). Filters, from spec section 3:
   - **Person country:** United Kingdom, Ireland.
   - **Job title** (any of, add them one at a time and wait a second between each, or Clay merges two tags into one): the 21 titles in spec section 3.
   - **Job title excludes:** Assistant, Analyst, Coordinator, Intern, Trainee, Accountant, Store, Area, Recruit, Fractional.
   - **Current role start date:** within the last 6 months.
   - **Company industry:** the 9 industries in spec section 3.
   - **Company size:** 201-500, 501-1,000, 1,001-5,000, 5,001-10,000.
   - **Company HQ:** United Kingdom, Ireland.
   - **Limit per company:** 3.
2. Read the count Clay shows before importing and write it in the work log (ours: 98, later about 80 to 85 on a second preview; the number moves as profiles change).
3. Import **25** first. Name the table `New Leaders`.
4. Table settings → **Auto-update** off. **Dedupe** on `LinkedIn Profile`, keep the oldest.
5. Clay hides most of the search result inside the source column. Make it visible with formula columns (Part 3 starts with them).
6. After Parts 3 to 6 check out on the 25, use **Add new results** to bring in the rest (ours: 104 rows after dedupe).

**Check:** 25 rows, each with a name, title, company and LinkedIn URL; no duplicates. **Cost:** free.

---

## Part 3. Free checks on each person

**Why:** spec sections 2 and 4 (signal 2). Throw out wrong titles, old starts and excluded companies before anything costs money.

### 3.1 Pull hidden fields out as columns

| Column | Plain English | Formula |
|---|---|---|
| `Start Date` | The start date of the matched current job, from the search result | `{{Retail Executives, UK & Ireland}}?.matched_experience?.start_date \|\| ""` |
| `Company Domain` (URL) | The company's domain, lowercased, without http, www or a path | `({{source}}?.matched_experience?.company?.domain \|\| "").toLowerCase().replace(/^https?:\/\//,"").replace(/^www\./,"").replace(/\/.*$/,"")` |
| `Company LinkedIn URL` (URL) | The company's LinkedIn page from the matched job | `{{source}}?.matched_experience?.company?.social_urls?.linkedin \|\| ""` |

(`{{source}}` is the search column, named after the saved search.)

### 3.2 Persona Group (router, signal 2)

- **Plain English:** *"From Job Title: blank if it is interim, deputy, assistant, associate or recruiter, or a sub-function (digital marketing, insight, analytics, IT service, support, infrastructure, security, FP&A, tax, treasury, revenue, reporting, finance systems, commercial finance). Otherwise digital for payments, ecommerce, omnichannel or digital; finance for CFO, chief financial officer, finance director or head of finance; technology for CTO, chief technology officer, IT director, head of IT or retail systems."*
- **Formula:**
```javascript
(t => (!t || /\b(interim|deputy|assistant|associate|recruit\w*)\b/.test(t) || /digital marketing|insight|analytics|digital transformation|it service|service management|support|infrastructure|security|finance -|finance systems|reporting|revenue|corporate functions|commercial finance|fp&a|\btax\b|treasury/.test(t)) ? "" : /\b(payments?|e-?commerce|omni-?channel|digital)\b/.test(t) ? "digital" : /\b(cfo|chief financial officer|finance director|head of finance)\b/.test(t) ? "finance" : /\b(cto|chief technology officer|it director|head of it|retail systems)\b/.test(t) ? "technology" : "")(String({{Job Title}} || "").toLowerCase())
```
- **Check:** "Head of Ecommerce" → digital; "Group Finance Director" → finance; "Head of IT Service Management" → blank; "Interim CFO" → blank.

### 3.3 The other gates

| Column | Plain English | Formula |
|---|---|---|
| `Days in Role` (number) | Days since Start Date (month-only dates count from the 1st) | `(s => !s ? null : Math.floor((Date.now() - new Date(s.length === 7 ? s + "-01" : s).getTime()) / 86400000))(String({{Start Date}} \|\| ""))` |
| `Title OK?` | True if Persona Group is not blank | `!!{{Persona Group}}` |
| `Recent Start?` | True if the start month is within the last 6 calendar months | months between the start month and this month ≤ 6 (built as a month difference on `Start Date`) |
| `Exclusion Match` (lookup) | Look up Company Domain in Exclusions → Domain | **+ Add column** → **Lookup single row in other table**: table `Exclusions`, column `Domain`, operator equals, value `{{Company Domain}}`. Run condition: none (free) |
| `Excluded?` | True if the lookup found a record | `!!{{Exclusion Match}}?.record` |
| `Pass Person Gates?` | True if Title OK, Recent Start, not Excluded and the domain is filled | `{{Title OK?}} === true && {{Recent Start?}} === true && {{Excluded?}} !== true && !!{{Company Domain}}` |

**Check:** add a temporary test row with a domain from the Exclusions table, confirm `Exclusion Match` says Record Found and `Excluded?` is true, then delete the row. On our 104 rows: Title OK 76, Recent 104, Excluded 0, Pass 76 (digital 29, finance 38, technology 9).
**Cost:** free.

---

## Part 4. Companies table

**Why:** spec signal 3 is a company question. Answer it once per company.

### 4.1 Send each company once

1. **+ Add** → **Table** → name it `Companies`. Settings: Auto-update off; dedupe on `Company Domain`, keep oldest.
2. In New Leaders: **+ Add column** → **Send table data** → table `Companies`. Send `Company Domain`, `Company` (as Company Name) and `Company LinkedIn URL`.
3. **Run condition:** `{{Pass Person Gates?}} === true`. Run it on all rows (free).

**Check:** Companies has one row per unique domain among passing people (ours: 76 people → 70 companies). **Cost:** free.

### 4.2 Enrich Company (paid)

1. **+ Add column** → **Enrich Company** (Clay). Input: `Company LinkedIn URL`. **Run condition:** `!!{{Company LinkedIn URL}}`.
2. Run on **1 row**. Check HQ country, size band and industry against the company's LinkedIn page.
3. Run on the rest.
4. Pull the fields out as formulas: `Country Code` = `{{Enrich Company}}?.country || ""`, `Employees` = `{{Enrich Company}}?.employee_count ?? null`, `Size Band` = `{{Enrich Company}}?.size || ""`, `Industry`, `Description`, `Website` the same way.
5. Gates: `HQ UK or IE?` = `["GB", "IE"].includes({{Country Code}})`; `Size OK?` = `["201-500", "501-1,000", "1,001-5,000", "5,001-10,000"].includes({{Size Band}})`.

**Check:** ours: 70 of 70 enriched, all pass HQ and size (the search already filtered both). **Cost:** 0.5 Data Credits + 1 Action per company (70 companies: 35 DC + 70 Actions).

### 4.3 Stores, online and segment (Use AI, signal 3)

1. **+ Add column** → **Use AI**. Model: the default Clay-managed model (we used GPT 6 Luna).
2. Prompt (paste, then turn each `[Column]` into a column chip):
   > *You classify one company for an Adyen Unified Commerce campaign aimed at UK and Irish retailers and food and beverage chains that sell in physical locations and online. Company: [Company Name] Domain: [Company Domain] LinkedIn industry: [Industry] Website: [Website] Description: [Description]. Answer only from the description and what you reliably know about this specific company. If you are not sure, answer unclear. Do not guess. has_stores: yes if the company runs its own physical shops, stores, restaurants, cafes, bakeries, pubs, bars or garden centres open to consumers. no if it sells only online, only wholesale or business to business, or only runs hotels. unclear if you cannot tell. sells_online: yes if consumers can buy from it on its own website or app (ecommerce, click and collect or online food ordering). no if not. unclear if you cannot tell. segment: fashion_specialty (clothing, footwear, beauty, fragrance, jewellery, gifts, hobby, electricals, vaping or other specialty retail), home_garden_diy (homeware, furniture, bedding, garden centres, DIY, farm and rural retail), food_beverage (restaurants, cafes, bakeries, pubs, bars, quick service food), other (hotels, manufacturers, wholesalers, B2B services, anything else), or unclear. evidence: one short sentence naming the words in the description or the fact you based the answers on.*
3. Output format: **JSON**, exactly these fields:
   - `has_stores`: one of `yes`, `no`, `unclear`
   - `sells_online`: one of `yes`, `no`, `unclear`
   - `segment`: one of `fashion_specialty`, `home_garden_diy`, `food_beverage`, `other`, `unclear`
   - `evidence`: text
4. **Run condition:** `{{HQ UK or IE?}} === true && {{Size OK?}} === true`
5. Run on **3 rows you can judge yourself**: a food chain you know has shops and online ordering, a fashion brand with stores, and a food manufacturer (should be no / no / other). Fix the prompt and re-run the same rows if any answer is wrong. Then the rest.

**What `unclear` means** (also written in the column's description in Clay): not a fail yet. If the company is in segment A, B or C and stores or online is unclear, Claygent checks the website (4.4). If it is still unclear after that, the company does not pass and its people are **held**, never sent.
**Check:** ours: 31 clear yes/yes in A to C; 12 sent to Claygent; the rest no or other. **Cost:** 0.1 Data Credits + 1 Action per company (70: 7 DC + 70 Actions).

### 4.4 Claygent fallback (paid, only on unclear)

1. **+ Add column** → **Claygent** (Use AI with web browsing). Same JSON fields. Prompt: check the company's own website (home page, store or restaurant finder, locations page, online shop or ordering page). Ordering only through Deliveroo, Just Eat or Uber Eats counts as no for sells_online. Evidence must include the page URL used.
2. **Run condition:** HQ and Size OK, AI segment is fashion_specialty, home_garden_diy or food_beverage, AND (AI has_stores is unclear OR AI sells_online is unclear).
3. Prove on **3 rows**, then the rest.

**Check:** ours: 12 run, 11 became yes/yes with a store-finder or shop URL as evidence, 1 still unclear (held). **Cost:** about 0.1 Data Credits + 1 Action per row (12: 1.3 DC + 12 Actions).

### 4.5 Company decision formulas

| Column | Plain English | Formula |
|---|---|---|
| `Has Stores` | Web answer if Claygent ran, else the AI answer | `{{Claygent}}?.has_stores \|\| {{Use AI}}?.has_stores \|\| ""` |
| `Sells Online` | Same, for sells_online | `{{Claygent}}?.sells_online \|\| {{Use AI}}?.sells_online \|\| ""` |
| `Segment` | Same, for segment | `{{Claygent}}?.segment \|\| {{Use AI}}?.segment \|\| ""` |
| `Segment Letter` | A, B or C from Segment; blank for other or unclear | `({"fashion_specialty": "A", "home_garden_diy": "B", "food_beverage": "C"})[{{Segment}}] \|\| ""` |
| `ICP Pass?` | HQ and size pass, stores yes, online yes, segment A to C. Unclear fails (held) | `{{HQ UK or IE?}} === true && {{Size OK?}} === true && {{Has Stores}} === "yes" && {{Sells Online}} === "yes" && !!{{Segment Letter}}` |
| `Proof Customer` | The sourced proof story for the segment | `({"A": "END. Clothing", "B": "Dobbies", "C": "Starbucks UK"})[{{Segment Letter}}] \|\| ""` |

**Check:** ours: 42 of 70 companies pass (A 19, B 9, C 14). **Cost:** free.

---

## Part 5. Bring company facts back to each person

**Why:** routing (Part 7) and the email lines need company facts on the person's row. One lookup, then one formula per fact.

1. In New Leaders: **+ Add column** → **Lookup single row in other table**: table `Companies`, column `Company Domain`, equals `{{Company Domain}}`. Name it `Company Facts`. Run condition: `{{Pass Person Gates?}} === true`. Free.
2. One formula per fact:

| Column | Formula |
|---|---|
| `Company ICP Pass?` | `{{Company Facts}}?.record?.["ICP Pass?"] === true` |
| `Company Segment` | `{{Company Facts}}?.record?.["Segment Letter"] \|\| ""` |
| `Proof Customer` | `{{Company Facts}}?.record?.["Proof Customer"] \|\| ""` |
| `Company Size Band` | `{{Company Facts}}?.record?.["Size Band"] \|\| ""` |
| `Company Industry` | `{{Company Facts}}?.record?.["Industry"] \|\| ""` |

**Check:** ours: 46 people pass both the person gates and Company ICP Pass? (digital 19, finance 23, technology 4). If you add a column to Companies later, re-run the lookup (lookups are cached). **Cost:** free.

---

## Part 6. Check the person

**Why:** spec signal 1. The search only says the role is new. Enrich Person shows whether they came from another company or were promoted internally.

1. **+ Add column** → **Enrich Person** (Clay). Input: `LinkedIn Profile`.
2. **Run condition:** `{{Pass Person Gates?}} === true && {{Company ICP Pass?}} === true`
3. Run on **1 row** and read the work history. Our first row was an internal promotion (financial controller to head of finance at the same company), which is exactly the case the check must catch.
4. Then the rest.
5. Formulas:

| Column | Plain English | Formula |
|---|---|---|
| `Previous Company` | Most recent past employer that is not the current company (internal moves skipped) | `(e => (c => (e.filter(x => !x.is_current && x.company && x.company !== c)[0] \|\| {}).company \|\| "")(((e.filter(x => x.is_current)[0]) \|\| e[0] \|\| {}).company))({{Enrich Person}}?.experience \|\| [])` |
| `Joined From Outside?` | True if the role just before the current one was at a different company | `(e => (c => !!c && !!e.filter(x => !x.is_current)[0] && e.filter(x => !x.is_current)[0].company !== c)(((e.filter(x => x.is_current)[0]) \|\| e[0] \|\| {}).company))({{Enrich Person}}?.experience \|\| [])` |
| `Still Employed?` | True if there is a current role with no end date at this company (matched on name or company LinkedIn URL) | `some()` over `experience`: `is_current && !end_date` and company name or URL equals this row's company |
| `Previous Co. in Exclusions` (lookup) | Look up Previous Company in Exclusions → Company Name. Run only if Previous Company is filled | free lookup |
| `Champion Move?` | True if the previous company is an Adyen customer | `{{Previous Co. in Exclusions}}?.record?.["Type"] === "customer"` |

**Check:** ours: 46 enriched (3 with no data), 26 joined from outside, 41 still employed, 25 both. Every held row we read was right: internal promotions, empty histories and one leader who had already left. **Cost:** 0.5 Data Credits + 1 Action per person found (46: 21.4 DC + 43 Actions).

---

## Part 7. Route each person to a cell

**Why:** spec section 5. Persona group picks the angle, segment picks the proof line.

#### `Cell`: which cell this row belongs to (routes on Persona Group and Company Segment)

- **Plain English:** *"If Persona Group and Company Segment are filled and Company ICP Pass? is true: Cell 1 Digital, Cell 2 Finance or Cell 3 Technology from Persona Group, then the segment letter. Otherwise No cell with the reason, so every row has a value."*
- **Formula:**
```javascript
{{Persona Group}} && {{Company Segment}} && {{Company ICP Pass?}} === true ? ({"digital":"Cell 1 Digital","finance":"Cell 2 Finance","technology":"Cell 3 Technology"})[{{Persona Group}}] + " · Segment " + {{Company Segment}} : {{Pass Person Gates?}} !== true ? "No cell: failed person checks" : "No cell: company not in ICP"
```

#### `Ready to Contact?`: the gate for the paid email search

- **Plain English:** *"True only if Pass Person Gates?, Company ICP Pass?, Joined From Outside? and Still Employed? are all true and Cell is set."*
- **Formula:**
```javascript
{{Pass Person Gates?}} === true && {{Company ICP Pass?}} === true && {{Joined From Outside?}} === true && {{Still Employed?}} === true && String({{Cell}} || "").startsWith("Cell")
```
- **Check:** ours: every row has a value (46 in a cell, 28 "No cell: failed person checks", 30 "No cell: company not in ICP"); 25 Ready (Digital 10, Finance 13, Technology 2).
- **Cost:** free.

Add two plain text columns now: `Human Decision` (type `drop` to drop a row) and `Human Note`.

---

## Part 8. Find and verify the work email

**Why:** spec section 3 (Email). Only Ready rows, strict validation, stop at the first valid hit.

1. **+ Add column** → **Find work email** → choose the **waterfall**. Providers in this order: **Prospeo**, **LeadMagic**, **Icypeas**, **Findymail**.
2. Inputs: Full name = `Full Name`; Company domain = `Company Domain`.
3. Validation: **LeadMagic** on every step. Settings: validation strategy conservative; **include catch-all off; include unknown off; exclude role-based on; exclude disposable on; require validation success on.**
4. **Run condition:** `{{Ready to Contact?}} === true`
5. Run on **1 row**. Watch the steps: a step that finds nothing hands over to the next; a found email is validated before it is accepted. Then 2 more rows, then the rest.

**Check:** ours: the first row went through all 4 providers and was recorded as not found (no charge); the next two were found by LeadMagic and validated `valid` on the company domain, and the later steps did not run. All 25 Ready rows: 19 found, 6 recorded as not found. **Cost:** Data Credits only on a hit plus 1 Action per step that runs (25 rows: 7.8 DC + 44 Actions).

---

## Part 9. Send gate, human review and Email 1 draft

| Column | Plain English | Formula |
|---|---|---|
| `Email Matches Company?` | True if the domain after the @ equals Company Domain (stops parent-group or old-employer emails) | `!!{{Work Email}} && String({{Work Email}}).toLowerCase().split("@")[1] === String({{Company Domain}} \|\| "").toLowerCase()` |
| `Send Ready?` | Ready, email matches, and nobody typed drop | `{{Ready to Contact?}} === true && {{Email Matches Company?}} === true && String({{Human Decision}} \|\| "").toLowerCase() !== "drop"` |
| `Needs a Human?` | Person and company passed, but not Ready, and nobody has decided yet | `{{Pass Person Gates?}} === true && {{Company ICP Pass?}} === true && {{Ready to Contact?}} !== true && !{{Human Decision}}` |
| `Dropped?` | Person gates failed, company failed after the lookup ran, or a human typed drop | `{{Pass Person Gates?}} !== true \|\| ({{Company ICP Pass?}} === false && !!{{Company Facts}}) \|\| String({{Human Decision}} \|\| "").toLowerCase() === "drop"` |

### Email 1 to 3 (stretch, drafts only)

The full copy and its rules are in spec section 9. Six formula columns, each blank unless `Ready to Contact?` is true: `Email 1 Subject`, `Email 1 Body`, `Email 2 Subject`, `Email 2 Body`, `Email 3 Subject`, `Email 3 Body`. Each one picks its lines from a small lookup on `Persona Group` (the cell) and, for Email 2, `Company Segment` (the customer story), for example:

```javascript
{{Ready to Contact?}} !== true ? "" : "Hi " + {{First Name (clean)}} + ",\n\n" + ({"A":"One example that may be close to home: END. Clothing ...","B":"... Dobbies ...","C":"... Starbucks ..."})[{{Company Segment}}] + "\n\n" + ({"digital":"...","finance":"...","technology":"..."})[{{Persona Group}}] + "\n\nWould it help to see how they set it up?"
```

Paste the line text from spec section 9 word for word. Greetings are plain "Hi" in Clay; the `{Hi|Hey}` spintax goes in the sequencer template. First add two helper formulas: `First Name (clean)` (first word of First Name, capital first letter) and `Company (short)` (Company without Ltd, Limited, plc, LLP, Inc or a UK / Ireland suffix), and use them in every email line.

**Check:** read one full sequence per cell aloud; no "undefined", no blank line; scan every Send Ready row against `copy-bans.yaml`. Ours: 17 of 17 pass, bodies 45 to 67 words. **Cost:** free.

---

## Part 10. Tidy up and views

1. **Descriptions:** every formula keeps its plain-English description (the AI-helper text) so the next person can read the logic. Every paid column has its run condition written out in plain English too.
2. **Groups and colours** (New Leaders, left to right): 1 Person (grey), 2 Free person checks (blue), 3 Company facts (violet), 4 Signal: new leader from outside (orange), 5 Route and gate (yellow), 6 Work Email waterfall (red), 7 Send gate and human review (green), 8 Email 1 draft (pink). Companies: 1 Company (grey), 2 Enrich Company + fit (blue), 3 Stores + online (orange), 4 ICP decision (green).
3. **Views** on New Leaders (each row lands in exactly one):
   - `Ready to send`: Send Ready? is checked.
   - `Held`: Dropped? not checked AND Send Ready? not checked.
   - `Dropped`: Dropped? is checked.

**Check:** ours: 17 + 29 + 58 = 104. **Cost:** free.

---

## Part 11. Sequencer

Not built yet: angles and copy approved 2026-12-10, but no sequencer account is connected. Next: push the `Ready to send` view to a **paused** sequence with First Name, Company, all six Email 1 to 3 Subject and Body columns mapped, and do not start it.

---

## What it costs

| Paid step | Runs on | Rough cost | Ours (measured) |
|---|---|---|---|
| Enrich Company | each company with a LinkedIn URL | 0.5 DC + 1 Action | 70 → 35 DC + 70 Actions |
| Use AI (stores, online, segment) | companies passing HQ and size | 0.1 DC + 1 Action | 70 → 7 DC + 70 Actions |
| Claygent fallback | A to C companies with an unclear answer | about 0.1 DC + 1 Action | 12 → 1.3 DC + 12 Actions |
| Enrich Person | people passing person and company gates | 0.5 DC + 1 Action | 46 → 21.4 DC + 43 Actions |
| Work Email waterfall + validation | Ready rows | DC on a hit, 1 Action per step run | 25 → 7.8 DC + 44 Actions |
| **Total** | | | **72.5 DC + 239 Actions** |

Free: the search, every formula, both lookups, Send table data, views.

Worked example for a 25-person test: about 23 companies → 11.5 DC + 23 Actions (Enrich Company), 2.3 DC + 23 Actions (AI), about 0.5 DC + 4 Actions (Claygent), about 11 people → 5.5 DC + 11 Actions (Enrich Person), about 6 Ready → 2 DC + 11 Actions (emails). Roughly 22 DC + 72 Actions.

---

## Final checklist

- [ ] Auto-run off on all 3 tables.
- [ ] Every paid column has a run condition, and was proven on 1 row (AI on 2 to 3).
- [ ] Every lookup matches on domain (Exclusions, Companies); the previous-company check is a name match, used for context only.
- [ ] No duplicate people (LinkedIn) or companies (domain).
- [ ] No excluded company in `Ready to send`.
- [ ] Held rows (internal moves, no history, left, no valid email, unclear company) are not Send Ready.
- [ ] 3 sample drafts read aloud, one per cell.
- [ ] Sequencer not started.
- [ ] Spend written in the work log, per step.

---

## When something goes wrong

| What you see | Likely cause | Fix |
|---|---|---|
| A new formula shows as plain text | Created as a text column | Delete it and add it again as a **Formula** column |
| Two title tags became one ("CTOIT Director") | Typed too fast in the search filter | Remove it, add each title with a short pause |
| Lookup says no record for a company you know is there | Domains differ (www, https, upper case) | Use the cleaned `Company Domain` formula on both sides |
| AI answers `unclear` on many rows | Short or missing description | Let Claygent check the website; don't loosen the prompt to force a yes |
| Waterfall cells stay "run condition not met" | Row is not Ready, or Company Domain is blank | Check `Ready to Contact?` and the domain first |
| Enrich Person says no data | Private or very new profile | Leave it held; a human can check LinkedIn by hand |
| Email found on another domain | Parent group or agency address | `Email Matches Company?` keeps it out of Send Ready; review in Held |

---

## Things the spec needs to fix

1. Section 9: Emails 1 to 3 approved 2026-12-10. Next is the paused sequencer draft once PlusVibe is connected.
2. Section 3: the Hospitality industry mostly brought in hotel groups that fail signal 3. Consider dropping it from the search.
3. Section 7: weekly new volume is not measured. Re-run the free search next week, import only new rows, and count them.
4. Section 4, signal 1: people with an empty work history are held. Decide whether a human check is worth it for those, or drop them.
