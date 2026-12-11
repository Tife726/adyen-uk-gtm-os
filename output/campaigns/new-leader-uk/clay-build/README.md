# Clay build: New Leader UK & IE (6 months)

Workbook: [Adyen · New Leader UK & IE (6 months) · Week 2 build](https://app.clay.com/workspaces/1479069/workbooks/wb_0tptiqz7M72JNZRZfdQ) (only opens in my workspace)
Link for faculty (template, setup only, no rows): https://app.clay.com/shared-workbook/share_0tptv72NBEkoCy2wkkg. The free plan doesn't have a view only share so I used Share as template.

Funnel: 98 found in the free search, 104 imported (UK 99, IE 5), 76 passed the person checks, 46 passed person + company, 25 ready to contact, 19 verified emails (6 not found), 17 send ready. Spent 72.5 Data Credits + 239 Actions.

Spec: [../workflow-spec.md](../workflow-spec.md), build guide: [new-leader-uk-clay-build-guide.md](new-leader-uk-clay-build-guide.md), diagram: [new-leader-uk-clay-flow.png](new-leader-uk-clay-flow.png)

Week 4: added Fit Score (0-100) and Send to n8n columns. Details in the n8n folder and section 10 of the spec.

Nothing has been sent, no sequencer connected yet. No lead data in the repo, the exclusions CSV and all the people stay in Clay.

![Clay flow](new-leader-uk-clay-flow.png)

## Tables

| Table | Rows | Dedupe on | Auto-run |
|---|---|---|---|
| New Leaders | 104 | LinkedIn Profile | off |
| Companies | 70 | Company Domain | off |
| Exclusions | 41 | Domain | off |

## Funnel

| Step | In | Out | Notes |
|---|---|---|---|
| Free People search | | 98 | this number moves around, I saw 80-85 on a later preview |
| Imported (25 first, then the rest, 3 per company) | | 104 | |
| Title OK | 104 | 76 | digital 29, finance 38, tech 9 |
| Started in the last 6 months | 104 | 104 | the search already filtered this |
| Not excluded + has a domain | 76 | 76 | nobody excluded |
| Unique companies | 76 people | 70 | |
| HQ UK/IE + 201-10,000 staff | 70 | 70 | |
| Stores + online + segment A-C (AI, then Claygent on 12 unclear) | 70 | 42 | A 19, B 9, C 14, 1 still unclear so held |
| People at companies that passed | 76 | 46 | digital 19, finance 23, tech 4 |
| Joined from another company and still there | 46 | 25 | 20 were internal moves or had no history, 1 already left |
| Work email found + validated | 25 | 19 | 6 not found |
| Email on their own company domain | 19 | 17 | 2 held |

Views: Ready to send 17, Held 29, Dropped 58 (104 total, every row is in one of them).
The 25 ready: Digital 10, Finance 13, Tech 2. Segments A 11, B 5, C 9.

## Spend

I checked the workspace balance before and after each step. My cap was 300 DC / 600 Actions.

| Step | Rows | Tested on first | DC | Actions |
|---|---|---|---|---|
| Search, formulas, lookups, views | all | | 0 | 0 |
| Enrich Company | 70 | 1 | 35 | 70 |
| Use AI (stores, online, segment) | 70 | 3 | 7 | 70 |
| Claygent (only the unclear ones) | 12 | 3 | 1.3 | 12 |
| Enrich Person | 46 | 1 | 21.4 | 43 |
| Email waterfall + validation | 25 | 1, then 2 | 7.8 | 44 |
| Total | | | 72.5 | 239 |

Roughly 4.3 DC + 14 Actions per send ready person.

## Things the checks caught

- The first Enrich Person row was someone promoted internally. The search counts that as a new leader, it isn't. 20 of the 46 were held for this or an empty history.
- Claygent sorted 11 of the 12 the AI couldn't decide on, using their store finder or shop pages.
- My Email 1 proof line for Starbucks UK said stores and online, but what I have only covers their in-store terminals. Fixed it and took out two other claims I couldn't source.
