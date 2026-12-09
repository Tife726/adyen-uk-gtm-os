# ICP: Adyen Unified Commerce, UK & Ireland

**Scope.** One motion: outbound to UK & Ireland businesses that sell both in physical locations and online, for Adyen's Unified Commerce solution.
Why this motion (sources in `context/docs/research/`): EMEA was 57% of net revenue in H2 2025 (company.md); FY2025 point-of-sale volume grew 34%, faster than total volume (company.md); recent named UK wins are multi-location retail and F&B (customers.md); UK card-fee regulation is active (market.md).
Out of scope for this file: Adyen for Platforms (SaaS) and Digital-only merchants. Both are listed as segments in `signal-matrix.md` for later.

## Layer 1: Firmographic

| Attribute | In | Evidence |
|---|---|---|
| Geography | HQ or main trading entity in the UK or Ireland | UK MD and UK press releases (company.md, customers.md) |
| Channels | Physical locations AND an ecommerce site or app | Every UK win sells in both (Dobbies, END., Starbucks: customers.md) |
| Location count | 10 to 1,000 UK & IE locations | Range of public wins: 11 (CeX Malaysia) to 943 (Starbucks Europe), customers.md. INFERRED floor of 10 |
| Employees | 250 to 20,000 | INFERRED from the location band. Open question: Adyen's real lower limit. No minimum is published (company.md, pricing) |
| Industries | Fashion and specialty retail; home, garden and DIY; multi-site food & beverage and hospitality | customers.md (END., Dobbies, Starbucks, Joe & The Juice) |
| Stage | Established, trading profitably or PE-owned; growing locations or channels | INFERRED. Funding is not a useful axis for this market (see signal-matrix.md) |

## Layer 2: Technographic

| What they use | What it implies | Evidence |
|---|---|---|
| A POS or commerce platform Adyen partners with: LS Retail, Oracle Retail, Microsoft Dynamics, Cegid, Aptos, Salesforce, Teamwork Commerce, NewStore, PredictSpring | Short integration path; Adyen already plugs in | Partner list, customers.md |
| Ecommerce on Salesforce Commerce Cloud, Adobe Commerce or Shopify Plus | Enterprise-grade online stack; detectable with BuiltWith | Saatva via Adobe Commerce (customers.md). Detection still to verify (signals.md) |
| Different providers for online and in-store (two or more acquirers or gateways) | The core "consolidate" story Adyen tells | Total Wine (five vendors), Tod's, AS Colour (customers.md) |
| A loyalty or membership programme | Fit for Unified Commerce data plus Talon.One | Dobbies 1.4M club members; Talon.One acquisition (customers.md, company.md) |

## Layer 3: Intent signals (detail in signal-matrix.md)

- Hiring payments roles (Head of Payments, Payments Manager, Payments Operations).
- New CFO, Finance Director, CTO or Head of Ecommerce in the last 100 days.
- Store openings, a refurbishment programme or international expansion announced.
- POS or ecommerce replatforming (job posts or press mentioning the new system).
- Loyalty programme launch or relaunch.

## Layer 4: Persona (detail in personas.md)

- Champion: Head of Payments / Payments Manager (if one exists) or Head of Ecommerce / Digital.
- Economic buyer: CFO or Finance Director.
- Influencer: CTO or IT Director.

## Layer 5: Engagement readiness

| Level | Evidence we can see | What it means |
|---|---|---|
| Cold | No touch | Signal-led outbound only |
| Aware | Visited an Adyen event (Adyen Experience, eTail UK) or downloaded a report | Not available to us from outside. Open question: needs Adyen first-party data |
| Engaged | Replied, attended a webinar, or follows Adyen UK leaders on LinkedIn | Route to an account executive |

INFERRED: From outside Adyen we can only work at "Cold". The engagement layer becomes usable once a CRM and first-party data exist (see gtm-system.md).

## Not a fit

| Who | Why |
|---|---|
| Online-only merchants | Different motion (Digital segment), not Unified Commerce |
| Single-site independents and micro-SMBs | Below the inferred floor; better served by SaaS platforms on Adyen for Platforms |
| Existing Adyen customers (Starbucks UK, Dobbies, END., Joe & The Juice, Comet) | Already won. Suppress them |
| Payment service providers and acquirers | Competitors, not buyers |
| Merchants whose main market is Africa | No local acquiring licence found (company.md) |
| Regulated high-risk categories (gambling, adult) | Open question: not researched. Excluded until checked |

## Open questions

1. Is there a real revenue or volume floor? No minimum is published.
2. Which UK in-store competitors (Elavon, Barclaycard, Dojo, Teya) do these merchants use today? Not verified.
3. Can Adyen take in-store payments in Ireland from the same set-up? Not verified.

## Challenge log (step 6: read as a sceptical Head of Sales)

Weakest parts of the first draft, and what changed:
1. **The size band was invented.** The first draft said "£50m+ revenue". No source supports a revenue number. Changed to a location band taken from real wins, with the employee band marked INFERRED and the floor listed as open question 1.
2. **"Retailers that want unified commerce" was generic.** Any payments company could say it. Replaced it with observable tests: sells in stores AND online, uses an Adyen POS partner, or runs two or more acquirers.
3. **Engagement readiness claimed data we don't have.** Removed "website visitors". Stated plainly that from outside we work at "Cold".
4. **Africa was in scope.** Moved it to "Not a fit", because no local acquiring licence was found.
