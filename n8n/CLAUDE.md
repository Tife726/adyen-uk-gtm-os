# n8n workflow builder: Adyen UK & IE GTM

## What this folder is for
Build, test and fix n8n workflows for Adyen Unified Commerce in the UK and Ireland (multi-location retail and F&B that sell in stores and online).
Claude writes importable workflow JSON into this folder. I paste it into n8n myself.

## Environment
- n8n: n8n Cloud, 14 day trial started 11 Dec 2026 (instance name tifeadunade).
- Data comes from: the Week 2 Clay table New Leaders (workbook "Adyen · New Leader UK & IE (6 months) · Week 2 build"). An HTTP API column posts one row at a time to the n8n webhook (POST, path clay-leads).
- Results go to: Google Sheet "Adyen Week 4 n8n", tab "Leads".
- Context files: ../CLAUDE.md (root map and rules), ../context/icp/icp.md, and the workflow spec in ../output/campaigns/new-leader-uk/workflow-spec.md

## Tools
- n8n MCP server (n8n-mcp, set up in ../.mcp.json): search nodes, check settings and validate workflows. Never guess a node name or a parameter.
- n8n Skills (in ../.claude/skills/n8n-*): expression syntax, workflow patterns, validation, node configuration, JavaScript and Python code nodes.

## How to build
1. Read wireframe.md. If the trigger, a failure path or "Done means" is missing, ask me before building.
2. Search the n8n templates and nodes with the MCP.
3. Write the workflow as importable JSON in this folder.
4. Validate it with the MCP before showing it to me.
5. Explain each node in one line, and list what I must do by hand (credentials, picking the sheet).
6. Check the result against "Done means" in wireframe.md.
7. Log the change in this week's work log, as the root CLAUDE.md rules say.

## Fields
Clay sends exactly these: first_name, last_name, job_title, company, email, linkedin_url, fit_score.
The workflow adds route (hot / other / review) and reasons. Sheet headers are the same 9 names in that order.

## Routing rule
fit_score 70 or higher is hot, under 70 is other. If fit_score, email or company is empty or missing, it's review and gets no score.
Clay drops empty fields from the body, so a missing key counts the same as an empty one.
fit_score has to be a number from 0 to 100. Text like "85" is fine if it turns into a number, anything else goes to review.

## Conventions
- Every workflow has an error path. Errors go to me in Slack, channel #replies (workspace Adyen GTM).
- Every run writes one row to the "Runs" tab with timestamp, route and status.
- Name nodes for what they do ("Check score", not "Code1").
- Use the exact field names above.

## Rules
- Never put credentials, API keys, sheet IDs or webhook URLs in a file. That includes the Slack webhook.
- Never activate a workflow. I do that myself.
- For any AI node, use the exact model I name. If I have not named one, ask.
- Missing data goes to review. Never score or route on a guess.
- No lead data in this folder. Test rows use made up people only.
- Confirm, never assume. If a requirement is unclear, ask.

## Lessons from testing
- If Clay sends a few rows at once they land on the same Sheet row and some get lost. Send them one at a time, a few seconds apart.
- Text columns in the Clay body need quotes round them. An empty email has to go as null or Clay can't read the body. Remove empty values then drops it.
