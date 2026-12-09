# Signals: public evidence of what makes a company need Adyen now

Raw research. All sources checked 2026-12-09. Each row is a trigger that shows up in a public Adyen win, with the evidence.

| Trigger seen in public wins | Evidence | Source |
|---|---|---|
| Consolidating several payment providers into one | Total Wine collapsed five legacy vendors; Tod's left multiple acquirers; AS Colour consolidated legacy providers | https://futurumgroup.com/?p=99603 ; https://www.adyen.com/press-and-media/tods ; https://www.adyen.com/press-and-media/as-colour-partners-with-adyen-to-complete-the-global-customer-picture |
| Store refurbishment or new store openings | Dobbies adopted Adyen during a £4m refurbishment; Total Wine opened 15 stores in 2026 | https://financialit.net/node/67020 ; https://futurumgroup.com/?p=99603 |
| International expansion | END. Clothing chose Adyen "to fuel" global expansion; SNKRDUNK expanding into physical stores and global markets | https://www.adyen.com/en_GB/press-and-media/end-clothing-chooses-adyen ; https://www.adyen.com/en_SG/press-and-media/adyen-selected-by-snkrdunk-to-support-global-payments |
| Loyalty / customer-data push | Dobbies (1.4M club members, personalised rewards); Total Wine (loyalty engine); Talon.One acquisition | https://retailtechinnovationhub.com/category/payments/dobbies-garden-centres-taps-adyen-unified-commerce-solution-for-payments-in-store-and-online ; https://www.adyen.com/press-and-media/adyen-powers-total-wine-loyalty-payments |
| New or replaced POS / commerce platform | Moose Knuckles chose Adyen for its link with Teamwork Commerce POS; Saatva via Adobe Commerce; OBI via Adyen for Platforms | https://www.adyen.com/en_SG/knowledge-hub/moose-knuckles-case-study ; https://www.adyen.com/knowledge-hub/saatva-adyen-unified-commerce |
| Launching an app or new channel | Aritzia: boutiques plus a recently launched app | https://www.adyen.com/press-and-media/aritzia-selects-adyen |
| Fraud pressure | True Alliance cut ecommerce fraud below 0.1% | https://www.adyen.com/en_GB/knowledge-hub/true-alliance-unified-commerce-case-study |
| SaaS platform launching embedded payments | yetipay, Atlas, BillingPlatform | https://www.adyen.com/en_AE/knowledge-hub/case-study-yetipay |

## Detectable data sources to check later (not yet verified in a live tool)

- Job posts mentioning payments roles (Head of Payments, Payments Manager, Payments Product Manager) and competitor names in the text: LinkedIn Jobs or Indeed through Clay "Find Jobs" or an Apify scraper. Status: to verify in Week 2.
- Ecommerce platform and checkout scripts (Salesforce Commerce Cloud, Shopify Plus, Adobe Commerce, Worldpay or Checkout.com hosted fields): BuiltWith via Clay. Status: to verify. Note: the framework says BuiltWith cannot see backend or in-store tools.
- Store openings: retailer press releases and trade press (Retail Gazette, Drapers). Status: no structured feed found; INFERRED it needs a news scraper.
- New finance or technology leader: Clay "Find People" with a start date filter. Status: standard universal signal.
- UK company size and filings: Companies House API (free). Status: exists; not yet tested.
