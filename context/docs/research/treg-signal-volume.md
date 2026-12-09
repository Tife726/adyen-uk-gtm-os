# Signal volume measured with treg

Counts only. Raw job posts were kept outside the repo (they contain people's data) and are not saved here.

## S1: POS or ecommerce replatform (LinkedIn job posts)

- **Date run:** 2026-12-09
- **Search endpoint:** `harvestapi.linkedin.search.jobs` (treg), $0.001 list price, charged $0.0005 per call
- **Description endpoint:** `harvestapi.linkedin.job.get` (treg), $0.001 per call
- **Query, per platform and per location:** `"<platform>" AND (implementation OR migration OR replatform OR rollout)`, `location` = United Kingdom, then Ireland, `postedLimit=month` (last 30 days), `sortBy=relevance`, page 1 only (up to 25 results)
- **Calls:** 90 (21 searches, including 1 test, and 69 description lookups)
- **Spent:** $0.0795 (balance $10.05 before, $9.97 after)

### Method

1. LinkedIn's search ignores the Boolean query and matches loosely. The 20 searches reported 2,584 results in total, and page 1 held 324 unique posts. In a first test of 10 "LS Retail" results, only 1 description named LS Retail. **LinkedIn's result totals are not a usable volume.**
2. So a post counts only if its title or full description names the platform **and** contains implement, migrate, replatform or roll out. Descriptions were checked for the top 4 results of each search plus the 10 test results: 69 unique posts, checked against all 10 platform names.
3. The 255 page-1 posts that were not checked, and everything past page 1, are **not counted**. Every number below is a **floor**, not a total.
4. A hiring company counts as a retailer or F&B chain only if the company sells to consumers through its own stores or site. Consultancies, SIs, recruiters, manufacturers and airports are excluded.

### Results (last 30 days, UK + Ireland)

| Platform | Confirmed posts | Unique hiring companies | Of which retailers or F&B chains |
|---|---|---|---|
| LS Retail | 1 | 1 | 0 |
| Oracle Retail (incl. Xstore) | 2 | 2 | 0 |
| Dynamics 365 Commerce | 0 | 0 | 0 |
| Cegid | 0 | 0 | 0 |
| Aptos | 0 | 0 | 0 |
| Salesforce Commerce Cloud | 5 | 4 | 2 |
| Teamwork Commerce | 0 | 0 | 0 |
| NewStore | 0 | 0 | 0 |
| PredictSpring | 0 | 0 | 0 |
| Adobe Commerce | 1 | 1 | 0 |
| **Total** | **9** | **8** | **2** |

- One retailer posted two of the Salesforce Commerce Cloud jobs, under two LinkedIn company pages. It counts once.
- One of the two retailers is in Ireland, the other in the UK.
- 6 of the 8 hiring companies are consultancies, SIs, recruiters or non-retail firms. Their posts may be for an unnamed retail client, but that client cannot be identified from the post.
- Another 4 checked posts named a platform (Adobe Commerce 2, Salesforce Commerce Cloud 2) but had no project word, so they are not counted.

### What this means (INFERRED)

- Measured floor: **2 retailer or F&B companies a month** across the 10 platforms in UK and Ireland. The same few posts kept coming back across the 20 searches, whatever platform was named. In the one search checked deeper (positions 5 to 10), no new match turned up. So the unchecked posts probably hold few more, but this was not measured.
- Store-system platforms (LS Retail, Oracle Retail, Cegid, Aptos, NewStore, PredictSpring, Teamwork) showed 0 retailer posts. Their posts come from SIs and recruiters. Not measured: whether those name the retail client in the description.
- To get a fuller count: check every page-1 description (about 255 more calls, about $0.26), widen the window to 60 days. (Adding Shopify Plus was suggested here, but on 2026-12-09 it was removed from the matrix filter to match the spec: no verified Adyen partnership.)

## S1 rerun: every page-1 post read, routes 1b and 1c added (2026-12-09)

Run after the spec widened signal 1 (routes 1b title match and 1c named client). Counts only; raw posts kept outside the repo and not saved.

- **Date run:** 2026-12-09
- **Endpoints:** `harvestapi.linkedin.search.jobs` ($0.0005 charged per call) and `harvestapi.linkedin.job.get` ($0.001 per call), both via treg
- **Window:** last 30 days (`postedLimit=month`). The endpoint has no 60-day option, so the spec's 60-day window could not be measured.
- **Searches:** 48. Route 1a: the same 20 platform x location searches as the first run, page 1. Route 1b: `EPOS`, `POS`, `point of sale`, `retail systems` x UK and Ireland, every page (up to 6), 28 calls.
- **Descriptions read:** 342 of 342 needed (every unique page-1 post from 1a, plus every 1b post whose title has the term), plus 1 test repeat.
- **Calls:** 391. **Spent:** $0.3675 (balance $9.82 before, $9.45 after). Cap agreed: $0.50.

### Method

1. Rule as written in the spec: title or text names a platform AND contains a project word (implement, migrate, replatform, roll out); UK or IE location. Platform aliases counted: Xstore (Oracle Retail), LS Central (LS Retail), Magento (Adobe Commerce), SFCC (Salesforce Commerce Cloud).
2. Then each passing post was read, to see if it describes a real replatform at the hiring company or only lists the platform as a skill.
3. 1b: title contains EPOS, POS (whole word), point of sale or retail systems, plus a project word. 1c: a consultancy, SI or recruiter post that passes 1a or 1b and names a UK or Irish retail or F&B client.
4. Company types as in the first run. "Other" is airports, manufacturers and B2B distributors.

### Results (last 30 days, UK + Ireland)

| Platform | Posts passing the rule | Unique companies | Retailer or F&B | SI, consultancy or recruiter | Software vendor | Other |
|---|---|---|---|---|---|---|
| LS Retail | 1 | 1 | 0 | 1 | 0 | 0 |
| Oracle Retail (incl. Xstore) | 7 | 6 | 0 | 6 | 0 | 0 |
| Dynamics 365 Commerce | 0 | 0 | 0 | 0 | 0 | 0 |
| Cegid | 0 | 0 | 0 | 0 | 0 | 0 |
| Aptos | 0 | 0 | 0 | 0 | 0 | 0 |
| Salesforce Commerce Cloud | 9 | 7 | 2 | 2 | 1 | 2 |
| Teamwork Commerce | 0 | 0 | 0 | 0 | 0 | 0 |
| NewStore | 0 | 0 | 0 | 0 | 0 | 0 |
| PredictSpring | 0 | 0 | 0 | 0 | 0 | 0 |
| Adobe Commerce | 10 | 7 | 2 | 3 | 1 | 1 |
| **All (deduplicated)** | **24** | **18** | **3** | **10** | **2** | **3** |

A post naming two platforms counts in both rows, so rows do not add up to the total.

- **Route 1a:** 3 retailers pass the rule as written. Read in full, **none is a replatform onto a listed platform**. One is moving its European ecommerce to a platform not on the list (it names Salesforce Commerce Cloud only as useful experience). One is already on Salesforce Commerce Cloud, and the project word is about AI automation. One already runs Adobe Commerce, and the role is release management.
- **Route 1b:** 4 posts have the term in the title. 1 is a retailer's own post (a POS support role with no project word), so it does not fire. 1 passes the rule only through "implementing permanent fixes", posted by a recruiter for an unnamed client. **Retailers firing 1b: 0.**
- **Route 1c:** 6 consultancy posts describe real POS rollouts (Oracle Xstore deployments across a store estate, a luxury retail POS rollout in about 36 countries, LS Retail implementations). **None names the retail client. Route 1c: 0.**
- Compared with the first run (2 retailers from 69 descriptions): reading all 342 adds 1 retailer to the rule-as-written count, and 0 real replatforms.

### What this means (INFERRED)

- **Measured monthly volume, rule as written: 3 retailers or F&B chains. Real replatforms onto a listed platform: 0.** The volume score stays 1 (under 10 a month), and the trigger also has a precision problem: the rule fires mostly on posts that list a platform as a skill.
- Real POS rollouts are happening (6 consultancy posts), but job posts hide the client. So job posts alone cannot find the retailer.
- 1b and 1c added no volume in this window.
