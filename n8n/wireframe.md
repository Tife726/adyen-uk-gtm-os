# Wireframe card: Clay to Sheet (New Leaders)

| Field | Answer |
|---|---|
| Trigger | A row in the Clay New Leaders table. The HTTP API column posts it to the n8n webhook (POST, path clay-leads). Auto-run is off, I run it by hand, and it only runs when Fit Score isn't empty. |
| Input | first_name, last_name, job_title, company, email, linkedin_url, fit_score. fit_score is a number 0 to 100 (Fit Score formula in Clay). email comes from Work Email, so most rows that never got an email arrive without it. |
| Steps | 1. Webhook takes the row. 2. Check score: look at fit_score, email and company, then set route and reasons. 3. Add the row to the Leads tab. 4. Write one line to the Runs tab. 5. Route it hot, other or review. |
| Branches | Missing or empty fit_score, email or company, or a fit_score that isn't a number from 0 to 100 > review. Otherwise fit_score 70 or higher > hot, under 70 > other. |
| Output | Every row goes to the Leads tab in the Google Sheet "Adyen Week 4 n8n" with route and reasons. Hot also posts a short alert to Slack #replies. Other ends there. Review ends there and waits for me to look at it. |
| If it fails | Empty field: Clay leaves the key out, so missing counts as empty and it goes to review, never a guessed score. Sheets down or the append fails: the error output posts to Slack #replies with the email and company so I don't lose the lead. n8n down: Clay shows an error on the cell and I rerun that row. Runs twice: the row is appended twice (no dedupe yet), I'd see it in the Sheet and the Runs tab. Two rows at the same time: they can land on the same Sheet row, so I send one row at a time. |
| Done means | 1. A test row with fit_score 85 lands in Leads as hot and posts to Slack. 2. A test row with fit_score 40 lands as other. 3. A test row with no email lands as review with "Missing: email". 4. 5 real rows from Clay land in the Sheet with the right route. 5. The workflow is Active and on the Production URL. |
