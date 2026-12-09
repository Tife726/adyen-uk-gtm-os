# treg research prompts (run in Claude Code inside this folder)

treg runs from this laptop only (its API isn't reachable from Claude's cloud workspace).
## Prompt 0: connect treg to this folder (once)

Reuse my existing treg login for this project only: create .claude/settings.local.json with an env setting TREG_CONFIG set to /Users/mac/Documents/adyen-gtm-os/.treg/config.json, and make sure .treg/ and .claude/settings.local.json are in .gitignore. Then start a new session and run `treg balance` to confirm it works.
Budget for both prompts: $0.30 total. Check the price before every call.

## Prompt 1: measure the replatform signal (S1)

Run `treg balance`. If the balance is under $0.30, stop and tell me.
Then, using `harvestapi.linkedin.search.jobs` (check the price with `treg catalog get` first), search LinkedIn jobs posted in the last 30 days, located in the United Kingdom or Ireland, for each of these platform names together with one of the words implementation, migration, replatform or rollout: LS Retail, Oracle Retail, Dynamics 365 Commerce, Cegid, Aptos, Salesforce Commerce Cloud, Teamwork Commerce, NewStore, PredictSpring, Adobe Commerce.
Do not save the raw results in the repo (they contain people's data). Save only counts to context/docs/research/treg-signal-volume.md: per platform, the number of posts and the number of unique hiring companies, plus how many of those companies look like retailers or F&B chains (not consultancies or SIs). Add the date, endpoint, number of calls and dollars spent.
Then update the S1 row in context/icp/signal-matrix.md: replace the INFERRED volume with the measured number, rescore "enough volume" if needed, and log it in this week's work log.

## Prompt 2: verify the example companies in Matrix 1

Using `companyenrich.companies.enrich` (check the price first), enrich these domains: fatface.com, whitestuff.com, seasaltcornwall.com, oliverbonas.com, hobbycraft.co.uk, bluediamond.gg, notcutts.co.uk, squiresgardencentres.co.uk, hillier.co.uk, wickes.co.uk, leon.co, itsu.com, wasabi.uk.com, gail.co.uk, tortilla.co.uk.
Save one row per company to context/docs/research/firmographics.md: name, domain, HQ country, industry, employee count, and source "treg companyenrich, <date>". Mark anything the API didn't return as "Not found".
Then update Matrix 1 in context/icp/signal-matrix.md: keep companies that fit the ICP box (UK/IE HQ, 250 to 20,000 employees), remove ones that don't and say why, and change "fit NOT verified" to "fit checked with treg on <date>". Log it and tell me the total spend.

## After both

Commit this with a clear message and push it.
