# Week 2B: Audience + Workflow (Adyen UK & IE)

Tested on 10 companies. Not published yet and auto-enrich is off (see cost below).

Links
- Audience segment: https://app.clay.com/workspaces/1479069/companies/audience/audseg_0tptznot5aZq4gz4vSJ
- Workflow: https://app.clay.com/workspaces/1479069/workflows/tc-workflows/wf_0tptzru2vvZtfTBqRbY
- Ready for review segment: https://app.clay.com/workspaces/1479069/companies/audience/audseg_0tpu0sbF6umbJJXw6cd
- Needs research segment: https://app.clay.com/workspaces/1479069/companies/audience/audseg_0tpu0u044XPihBtCM4n
- Screenshots (anyone with the link can view): https://drive.google.com/drive/folders/1uGa_5nLT5LJjS_lAt0eS9PZ5_359wVqP

The Clay links only open inside my workspace, so the screenshots are there for anyone else.

## Who's in it

Companies, not people. UK or Irish retailers and F&B chains with 501 to 5,000 staff. That's the size where they have enough stores and a proper online channel for Unified Commerce to matter, but they're not big enterprise accounts yet.

How I got there:
- Pulled companies with the free Find Companies search: HQ in the UK or Ireland, 8 retail and F&B industries, 201 to 10,000 staff. About 1,860 found, 1,744 ended up in the audience after matching on LinkedIn URL and domain. Free.
- Segment = company size 501-1,000 or 1,001-5,000. 757 companies.

What I left out
- Hospitality. Hotels buy payments through their property systems, it's a different sale.
- The 39 domains in my Week 2 Exclusions table (current Adyen customers, open deals, do not contact). Taken out at import.
- 201-500 and 5,001-10,000 are still in the audience, just not this segment. Smaller chains usually don't have a separate online team and the biggest ones would be enterprise.
- Size and industry still let in some that don't fit at all, like Christie's (auction house) and Rolls-Royce Motor Cars. That's what the enrichment is for.

## Enrichment

A Claygent ("Store Commerce Checker") that goes to the company's own website and checks two things:
- do they have their own stores / restaurants / cafes (yes, no, unclear)
- can you buy from them on their own site or app (yes, no, unclear). Ordering only through Deliveroo / Just Eat / Uber Eats doesn't count.

It also keeps the page it used, so I can check it. Takes Company name and Domain from the segment and writes back to the same company record.

This is what actually decides if they qualify. If a company doesn't have both stores and online, the Adyen pitch doesn't really work.

I started with Clay's Classify node because it's free, but after 3 tests it still couldn't decide on 5 or 6 out of 10 and it said Gymshark wasn't a fit (they have stores and sell online). So I switched to the website check.

## Routing rule

Code step after the agent:
- stores yes AND online yes = Ready for review
- stores no OR online no = Not a fit
- anything else = Needs research

Writes 3 fields back to the company: Adyen route, Adyen ICP category, Adyen ICP confidence (e.g. "stores: yes, online: yes, source: <link>").

Destinations are 2 saved segments filtered on Adyen route:
- Route: Ready for review. These go on to the Week 2 people search and copy.
- Route: Needs research. I check the website, fix the domain and rerun.

Not a fit just stays on the record. Nothing gets sent from this workflow.

## Test (10 companies)

| Route | Companies | Right? |
|---|---|---|
| Ready for review (4) | Selfridges, Gymshark, Jimmy Choo, Alexander McQueen | Yes, all have stores and sell online. It found their store finder pages |
| Not a fit (4) | ASOS, FARFETCH, Christie's, Rolls-Royce Motor Cars | Yes, online only / marketplace / auction house / car maker |
| Needs research (2) | Harrods, THG | Harrods should be ready, but the domain I imported is harrodscareers.com so it couldn't confirm online. THG is a group with lots of brands so fair enough |

8 right, 2 to check, none wrongly marked ready. All 10 wrote back fine and show up in the right segment.

The Harrods one is a data issue not the rule. Next time I'll check the domain before the agent runs, or use the website field from LinkedIn.

## Cost

- About 1 Data Credit + 1.9 Actions per company for the agent. The code step and write back are free.
- Spent 9.6 DC + 10 Actions on this (setting up the agent + the 10 test). Classify tests were free.
- Running all 757 would be around 757 credits, way over my 300 cap. So it's staying a draft for now. Plan is batches of 50, or tighten the segment first.
- Total so far for the course: about 82 DC / 249 Actions out of 300 / 600.

Didn't use the CLI for this one.
