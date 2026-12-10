# Claude Code prompts for adyen-uk-gtm-os (run in VS Code, in this order)

These are the steps that must run on this laptop: they need your GitHub login, your treg account, and your Miro and Notion sign-ins.
Open this folder in VS Code, open the Claude Code panel, choose "Trust folder", then paste one prompt at a time. Read every command Claude asks to run before you approve it.

Spend limit for the whole file: $0.30 of treg credit. Nothing here sends emails or contacts anyone.

---

## 1. Check the setup

> Read CLAUDE.md and this week's work log (work-log/2026-W50.md), then tell me in five lines what this repo is and what's left to do this week. Then run `git status`, `git log --oneline` and `gh auth status`, and tell me if anything is wrong.

You should see: 10+ commits, a clean working tree, and gh logged in as Tife726.

## 2. Put it on GitHub (brief step 3)

> Show me what's about to be pushed and confirm nothing secret is in it: no .env, no .treg/, no .claude/settings.local.json, no CSV or XLSX, no personal data. Then create a public GitHub repo called adyen-uk-gtm-os with the description "GTM Context OS for Adyen Unified Commerce in the UK & Ireland: research, ICP, signals, system and one workflow spec. Educational, public sources only." and push main to it. Give me the repo link and add it to README.md and CLAUDE.md, then commit with a clear message and push.

Why public: everything comes from public sources and the README says it isn't affiliated with Adyen.

## 3. Connect treg to this folder (once)

> Reuse my existing treg login for this project only. Create .claude/settings.local.json with an env setting TREG_CONFIG set to /Users/mac/Documents/adyen-gtm-os/.treg/config.json, and confirm .treg/ and .claude/settings.local.json are in .gitignore. Tell me when it's done.

Then start a new Claude Code session (so the setting loads) and paste:

> Run `treg balance` and tell me the balance. If it is under $0.30, stop: I'll top up at treg.to first.

## 4. treg: measure the replatform signal (S1, the workflow's trigger)

> We need real volume for signal S1 in context/icp/signal-matrix.md and the trigger in output/campaigns/pos-replatform-uk/workflow-spec.md section 4: UK or Irish retailers and F&B chains posting jobs that name a POS or commerce platform migration.
> First run `treg catalog get harvestapi.linkedin.search.jobs` and tell me the price and the parameters. Then, for each platform in the spec's signal 1 list (LS Retail, Oracle Retail, Dynamics 365 Commerce, Cegid, Aptos, Salesforce Commerce Cloud, Teamwork Commerce, NewStore, PredictSpring, Adobe Commerce), search LinkedIn jobs posted in the last 30 days located in the United Kingdom or Ireland. Use one call per platform (10 calls), with the platform name as the keyword. Stop and ask me if the total would go over $0.05.
> Classify each hiring company as: retailer or F&B chain (the employers we want), consultancy or systems integrator (posting jobs for client projects: not our buyers, but note which retailers they name if any), or software vendor (the platform itself). Then check each post's text with the spec's project words (implementation, migration, replatform, rollout) to see how many would actually fire the trigger.
> Do not save job posts, names or URLs of individuals in the repo. Save only counts to context/docs/research/treg-signal-volume.md: per platform, posts found, unique hiring companies by type, and posts that pass the project-word test; plus the date, endpoint, number of calls and dollars spent.
> Then update the S1 row in context/icp/signal-matrix.md: replace the INFERRED volume note with the measured monthly number of retailer or F&B companies that pass the test, rescore "enough volume" (3 = 30+ a month, 2 = 10 to 29, 1 = under 10) and recalculate the total. Update section 7 of the workflow spec with the measured volume. If volume is 1, tell me plainly and suggest how to widen the trigger (for example adding "EPOS" or "point of sale" titles) without breaking the spec. Log everything in work-log/2026-W50.md, then commit with a clear message and push.

## 5. treg: check the example companies in Matrix 1

> Matrix 1 in context/icp/signal-matrix.md names 15 example companies whose fit hasn't been checked. First run `treg catalog get companyenrich.companies.enrich` and tell me the price. Then enrich these domains (15 calls): fatface.com, whitestuff.com, seasaltcornwall.com, oliverbonas.com, hobbycraft.co.uk, bluediamond.gg, notcutts.co.uk, squiresgardencentres.co.uk, hillier.co.uk, wickes.co.uk, leon.co, itsu.com, wasabi.uk.com, gails.com, tortilla.co.uk. Stop and ask me if the total would go over $0.20.
> Save one row per company to context/docs/research/firmographics.md: name, domain, HQ country, industry, employee count, and "Source: treg companyenrich, <today's date>". Write "Not found" for anything the API doesn't return. Don't guess.
> Then test each one against the ICP box in context/icp/icp.md (HQ in UK or Ireland; 250 to 20,000 employees; sells in stores and online). In Matrix 1, keep the ones that pass, move the ones that fail into a "Checked, not a fit" line with the reason (Blue Diamond's head office is in Guernsey, so say what the data shows), and replace "fit and current provider NOT verified" with "fit checked with treg on <date>; current payment provider not verified". If the employee counts show the ICP's 250 floor is wrong, tell me and suggest a new band, but don't change icp.md without my OK. Log it in work-log/2026-W50.md with the spend, then commit with a clear message and push.

## 6. Miro: draw the GTM system (stretch step 13)

> Install the Miro plugin for this project only: run `claude plugin marketplace add miroapp/miro-ai`, then `claude plugin install miro@miro-ai --scope project`. Tell me when it's done.

Then start a new session, type `/mcp`, pick miro, choose Authenticate and sign in to your team in the browser. Then paste:

> Use the miro-gtm-flowchart skill to put our GTM system on Miro. The spec is already written and built: diagrams/adyen-uk-gtm-system.json, with the laid-out SVG at diagrams/adyen-uk-gtm-system.svg. First rebuild it with the skill's script to confirm there are no warnings. Then ask me before creating a new board called "Adyen UK GTM System". Follow the skill's step 4 exactly: read Miro's composer guide (no step, then design, then dsl), call canvas_create_from_svg with the full SVG, and check that failed_items is empty. Save the board link at the top of context/docs/gtm-system.md (replace the line "A Miro version is planned") and in the Tools section of CLAUDE.md. Then ask me for a screenshot so we can fix any clipped text. Commit with a clear message and push.

## 7. Notion: publish the docs (stretch step 14)

Create an empty page in Notion first, called "Treford GTM Bootcamp". Then paste:

> Add the Notion MCP to this project only: run `claude mcp add --transport http --scope project notion https://mcp.notion.com/mcp`. Tell me when it's done.

Then type `/mcp`, pick notion, choose Authenticate and allow access. Start a new session if notion isn't listed. Then paste:

> Publish this Context OS to Notion under my page "Treford GTM Bootcamp". Create a page called "Adyen UK GTM OS" with child pages that mirror our folders: Context (with ICP and Docs under it) and Campaigns. Make one page per file: context/icp/icp.md, context/icp/personas.md, context/icp/signal-matrix.md, context/docs/gtm-system.md and output/campaigns/pos-replatform-uk/workflow-spec.md. Skip the raw research in context/docs/research and the empty folders. Copy each file faithfully, including every table. Notion can't draw Mermaid, so on the GTM system page put the Miro board link where the Mermaid chart is. At the top of each page add one line: "Source of truth: GitHub" followed by https://github.com/Tife726/adyen-uk-gtm-os and the file path. Then add the Notion link to CLAUDE.md under Tools, commit with a clear message and push.

Open the ICP and signal-matrix pages afterwards to check the tables came across.

## 8. Close the loop (brief step 9 finish + step 14)

> Update work-log/2026-W50.md with everything done today, mark each item in weekly-priorities/2026-W50.md done or not, and add what's next. Make sure CLAUDE.md lists every file and tool. Then run the brief's "What done looks like" checklist against this repo, one line per item with pass or fail, and fix anything that fails. Show me what's about to be committed, then commit everything with a clear message and push. Finally show me the commit history.

Then add the repo link to your Build Log.

## 9. Week 2: check and push the Clay build files

Claude wrote the Week 2 files straight into this folder on 2026-12-10 (the Clay build itself is done in Clay). Paste:

> Week 2 files were added outside this session: output/campaigns/new-leader-uk/ (workflow-spec.md and clay-build/ with the guide, flow diagram .png/.html/.json and README.md), plus edits to CLAUDE.md, context/icp/signal-matrix.md, weekly-priorities/2026-W50.md, work-log/2026-W50.md and tools/claude-code-prompts.md. Before committing: run git status and git diff --stat; confirm no CSV, XLSX, .env, .treg/ or settings.local.json is staged; grep the new files for "@" and confirm the only email address is the made-up example in the guide; grep for em dashes (expect 0 in the new files). Open the clay-build README and check the Clay link is there. Then commit everything with the message "Week 2: Clay build for the new-leader workflow (spec, build guide, flow diagram, README with funnel and spend)" and push. Show me the commit and add its hash to the 2026-12-10 entries in work-log/2026-W50.md, then commit and push that too.
