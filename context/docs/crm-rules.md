# CRM rules (HubSpot)

How a demo request becomes a deal. If HubSpot and this file don't match, fix HubSpot.

Portal is "Adyen" (EU), currency GBP, time zone Lagos.

## Lifecycle stages

Kept HubSpot's default order. Things only move forward.

| Stage | When | Who moves it |
|---|---|---|
| Lead | Filled in the demo form | The form |
| MQL | Clay says Meets criteria (UK/IE HQ, 201 to 10k staff, retail or F&B, own stores and sells online, not a customer) | Workflow 1 |
| SQL | We've had a call and there's a real payments problem | Me, by hand |
| Opportunity | There's a deal in the pipeline | Workflow 2 |
| Customer | Closed won | By hand for now |

Doesn't meet stays a Lead and goes Unqualified. Needs review stays a Lead until I look at it (there's a segment for it).

## Lead status

New, Attempting, Connected, Open deal, Bad timing, Unqualified. Took out the rest so it's actually used.

## ICP fields (contact)

- ICP fit: Meets criteria / Doesn't meet criteria / Needs review. Clay sets it.
- ICP reason: one line from Clay on why.
- UK & IE store count: from the form, not used for the ICP.

Needs review = personal email, no company data, or the website check wasn't sure.

## Pipeline: Adyen UK & IE Unified Commerce

| Stage | Win % | Means | Must fill in |
|---|---|---|---|
| Discovery held | 20% | First call done, they told us the problem | |
| Payments review | 40% | We know stores, countries, current provider, volume, who signs | Card volume, decision maker |
| Proposal and pricing | 60% | They have our proposal and pricing | Amount |
| Pilot and integration | 75% | Pilot stores or POS work agreed | |
| Contracting | 90% | Terms agreed, contract and procurement going on | |
| Closed won | 100% | Signed | |
| Closed lost | 0% | Said no or went quiet | Lost reason |

## Deal fields

Primary pain, annual card volume, current payment providers, decision maker, lost reason.

## Starting amount

My own rough numbers (INFERRED) so the pipeline isn't empty. Replace once we know card volume.
- 201 to 999 staff: £80k
- 1,000 to 4,999: £250k
- 5,000 to 10,000: £600k
- size unknown: no amount, owner gets a "Confirm deal amount" task

## Owners

- Every MQL gets an owner (round robin, won't overwrite) and a call task for the next working day.
- Deal owner = contact owner.
