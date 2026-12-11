# Week 3: demo request to MQL to deal

Someone asks for a demo, Clay checks the company, HubSpot makes them an MQL or not, and when I mark them SQL a deal opens. Rules are in [crm-rules.md](../../../context/docs/crm-rules.md).

Only test records went through.

## Links

HubSpot and Clay links only open in my account.
- Workflow 1, Adyen demo request to MQL: https://app-eu1.hubspot.com/workflows/149967708/platform/flow/5574076610/edit
- Workflow 2, Adyen SQL to deal: https://app-eu1.hubspot.com/workflows/149967708/platform/flow/5574083800/edit
- Dashboard: https://app-eu1.hubspot.com/reports-dashboard/149967708/view/118437966
- Clay workbook: https://app.clay.com/workspaces/1479069/workbooks/wb_0tpugorVWnud2se4Jwg

## How it works

1. Form asks for first name, work email, company and UK & IE stores. Comes in as a Lead.
2. Workflow 1 picks up Leads who filled in the form and sends them to Clay (email, contact ID, company ID).
3. Clay: personal email check, exclusions, enrich the company, HQ / size / industry, then the website check for stores and online if those pass. Writes ICP fit and reason back to the contact and employee count to the company.
4. Workflow 1 waits for ICP fit (max 10 mins):
   - Meets: MQL, owner, call task for the next working day, email to the owner
   - Doesn't meet: Unqualified
   - Needs review: nothing
5. After a call I set them to SQL.
6. Workflow 2 makes the deal at Discovery held with an amount based on company size, owned by the contact owner, then sets Opportunity. No size = no amount + a task to confirm it.

## Tests

| Test | Should be | Got |
|---|---|---|
| Fake email at Jimmy Choo | Meets | Meets (GB, 1,950 staff, stores and online). MQL, owner, call task. |
| Fake email at Target | Doesn't meet | Doesn't meet (US HQ, too big). Unqualified. |
| My Gmail | Needs review | Needs review |
| Fake email at ASOS | Doesn't meet | Needs review. Clay matched the wrong company so it never got checked. Used Target as the no instead. |
| Jimmy Choo set to SQL | Deal | Jimmy Choo Adyen deal, £250k, Discovery held, contact now Opportunity |

## Reports

Dashboard "Adyen Week 3": demo requests by ICP fit, contacts by lifecycle stage, deals by stage with amount.

## To fix

- If Clay can't enrich, ICP fit stays blank and the workflow just times out. Should write Needs review instead.
- Check the enriched domain matches the email domain (the ASOS thing).

Spend was tiny, 4 test rows in Clay. About 116 credits left.
