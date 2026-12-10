# Clay build: New Leader UK & IE (6 months)

**Workbook:** [Adyen · New Leader UK & IE (6 months) · Week 2 build](https://app.clay.com/workspaces/1479069/workbooks/wb_0tptiqz7M72JNZRZfdQ) (private to the workspace)
**Shareable link for faculty (setup only, no rows):** https://app.clay.com/shared-workbook/share_0tptv72NBEkoCy2wkkg (Share as template; the free plan has no view-access Share button)

**Funnel in one line:** 98 found in the free search · 104 imported (UK 99, IE 5) · 76 passed person checks · 46 passed person and company checks · 25 Ready to Contact · 19 verified emails found (6 recorded not found) · 17 Send Ready · 72.5 Data Credits + 239 Actions spent.
**Spec:** [`../workflow-spec.md`](../workflow-spec.md) · **Guide:** [`new-leader-uk-clay-build-guide.md`](new-leader-uk-clay-build-guide.md) · **Diagram:** [`new-leader-uk-clay-flow.png`](new-leader-uk-clay-flow.png) (source `.json`, `.html`)
**Built:** 2026-12-10, Week 2 of the Treford GTM Engineering Bootcamp. Nothing was sent; no sequencer is connected.

No lead data lives in this repo: no CSVs, names or emails. The Exclusions CSV and every person stay in Clay.

![How the Adyen new-leader workflow moves through Clay](new-leader-uk-clay-flow.png)

## Tables
| Table | Rows | Key | Auto-run |
|---|---|---|---|
| New Leaders | 104 | LinkedIn Profile (dedupe, keep oldest) | off |
| Companies | 70 | Company Domain (dedupe, keep oldest) | off |
| Exclusions | 41 | Domain | off |

## Funnel
| Step | Rows in | Rows out | Note |
|---|---|---|---|
| Free People search (count before import) | | 98 | count moves as profiles change; a later preview showed about 80 to 85 |
| Imported (25 first, then the rest, 3 per company, deduped) | | 104 | |
| Title OK (persona group set) | 104 | 76 | digital 29, finance 38, technology 9 |
| Recent start (≤ 6 months) | 104 | 104 | search already filtered it |
| Not excluded, has domain | 76 | 76 | 0 excluded |
| Unique companies sent to Companies | 76 people | 70 | |
| HQ UK/IE and size 201 to 10,000 | 70 | 70 | |
| Stores + online + segment A to C (AI, then Claygent on 12 unclear) | 70 | 42 | A 19, B 9, C 14; 1 still unclear, held |
| People at passing companies | 76 | 46 | digital 19, finance 23, technology 4 |
| Enrich Person: joined from outside AND still employed → Ready to Contact? | 46 | 25 | 20 internal moves or no history held, 1 has left |
| Work email found and validated (strict) | 25 | 19 | 6 recorded as not found |
| Email on the company's own domain → Send Ready? | 19 | 17 | 2 held for review |

Views: **Ready to send** 17 · **Held** 29 · **Dropped** 58 (104 in total, each row in exactly one).
Cells among the 25 Ready: Cell 1 Digital 10, Cell 2 Finance 13, Cell 3 Technology 2. Segments: A 11, B 5, C 9.

## Spend (Data Credits / Actions)
Measured from the workspace balance before and after each step. Cap agreed in chat: 300 DC / 600 Actions.

| Step | Rows run | Proven on | Data Credits | Actions |
|---|---|---|---|---|
| Search, formulas, lookups, Send table data, views | all | | 0 | 0 |
| Enrich Company | 70 | 1 row | 35.0 | 70 |
| Use AI: stores, online, segment | 70 | 3 rows | 7.0 | 70 |
| Claygent fallback (unclear only) | 12 | 3 rows | 1.3 | 12 |
| Enrich Person | 46 | 1 row | 21.4 | 43 |
| Work Email waterfall (4 providers) + LeadMagic validation | 25 | 1 row, then 2 | 7.8 | 44 |
| **Total** | | | **72.5** | **239** |

Cost per Send Ready row: about 4.3 DC + 14 Actions.

## Checks that caught something
- The first Enrich Person row was an internal promotion, which the search alone counts as a new leader. 20 of 46 were held for this or for an empty history.
- Claygent turned 11 of 12 unclear AI answers into clear ones, with a store-finder or shop page as evidence.
- Email 1 copy was corrected before saving: the Starbucks UK story on file covers in-store terminals only, so its proof line says in-store only; two unsourced claims were removed.
