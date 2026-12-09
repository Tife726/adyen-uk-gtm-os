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
