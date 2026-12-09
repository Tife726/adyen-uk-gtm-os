# Firmographics: Matrix 1 example companies

- **Endpoint:** `companyenrich.companies.enrich` (treg), $0.0098 per company found, no expansions
- **Date run:** 2026-12-09
- **Calls:** 16 (15, plus 1 re-run for GAIL's on the right domain). **Spent:** $0.1568.

The API returns two employee ranges:
- **Reported:** `reportedEmployees`. Read as the company's self-reported size, likely its LinkedIn size band (INFERRED: the API docs do not define it).
- **Estimated:** `employees`, the provider's own estimate. Store chains have many staff who are not on LinkedIn, so the estimated figure is usually lower (INFERRED).

The ICP check uses the reported range.

| Company | Domain | HQ country | Industry | Employees (reported) | Employees (estimated) | Source |
|---|---|---|---|---|---|---|
| FatFace | fatface.com | United Kingdom (Leicester) | Retail | 1K-5K | 501-1K | treg companyenrich, 2026-12-09 |
| White Stuff | whitestuff.com | United Kingdom (city Not found) | Retail Apparel and Fashion | 1K-5K | 501-1K | treg companyenrich, 2026-12-09 |
| Seasalt | seasaltcornwall.com | United Kingdom (Falmouth) | Retail Apparel and Fashion | 1K-5K | 501-1K | treg companyenrich, 2026-12-09 |
| Oliver Bonas | oliverbonas.com | United Kingdom (London) | Retail | 1K-5K | 501-1K | treg companyenrich, 2026-12-09 |
| Hobbycraft | hobbycraft.co.uk | United Kingdom (Christchurch) | Retail | 1K-5K | 501-1K | treg companyenrich, 2026-12-09 |
| Blue Diamond Garden Centres | bluediamond.gg | United Kingdom (Newent) | Retail | 1K-5K | 201-500 | treg companyenrich, 2026-12-09 |
| Notcutts | notcutts.co.uk | United Kingdom (Woodbridge) | Retail | 1K-5K | 51-200 | treg companyenrich, 2026-12-09 |
| Squire's Garden Centres | squiresgardencentres.co.uk | United Kingdom (Farnham) | Retail | 501-1K | 51-200 | treg companyenrich, 2026-12-09 |
| Hillier | hillier.co.uk | United Kingdom (Stevenage) | Retail | 501-1K | 51-200 | treg companyenrich, 2026-12-09 |
| Wickes | wickes.co.uk | United Kingdom (Watford) | Retail | 5K-10K | 1K-5K | treg companyenrich, 2026-12-09 |
| LEON | leon.co | United Kingdom (London) | Hospitality | 1K-5K | 201-500 | treg companyenrich, 2026-12-09 |
| itsu | itsu.com | United Kingdom (London) | Food and Beverage Services | 1K-5K | 201-500 | treg companyenrich, 2026-12-09 |
| Wasabi | wasabi.uk.com | United Kingdom (London) | Food and Beverage Services | 1K-5K | 201-500 | treg companyenrich, 2026-12-09 |
| GAIL's | gails.com | United Kingdom (London) | Retail (also listed: Hospitality/Restaurants) | 1K-5K | 501-1K | treg companyenrich, 2026-12-09 |
| Tortilla | tortilla.co.uk | United Kingdom (London) | Restaurants | 1K-5K | 201-500 | treg companyenrich, 2026-12-09 |

## Notes

- **Blue Diamond:** the API places HQ in Newent, UK, on the .gg domain. Matrix 1 said the head office is in Guernsey. The two sources disagree; still to confirm which is right.
- **GAIL's:** first enriched on the wrong domain (gail.co.uk), which returned a name and a country only. Re-run on gails.com (the domain confirmed by web search) on 2026-12-09: the row above. All 15 companies now pass the ICP box on HQ and reported employees.
