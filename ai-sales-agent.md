# AI sales & order-entry agent for wholesale distributors

- **Client type:** small and mid-sized B2B distributors in the USA, Canada, Europe and the Gulf
- **Status:** live public demo at [otccode.com/demo/ai-sales-agent](https://otccode.com/demo/ai-sales-agent/)
- **Built by:** OTC Code

## The problem

At a typical distributor, two or three people retype every customer order: PDFs, e-mails, spreadsheets, scans and photos. Reading the document is the easy half. The hard half is matching the buyer's codes to the catalog, converting cases and boxes, applying contract prices and limits, checking stock — and knowing when to stop and ask a person.

## What the agent does

1. Reads an order from e-mail, Excel, PDF, a scan or a photo, in any language.
2. Finds each product by your code, the buyer's own code or the name. If it is not sure, it shows the close products and a person chooses. It never guesses.
3. Converts cases, boxes and packs by code and never promises more than is in stock.
4. Prices every line from your price list and rules — by code, never by the AI.
5. Sends a discount or credit above the limits to a manager in Slack or Microsoft Teams.
6. Drafts the quote (Excel and PDF, five languages) and the order in the ERP: QuickBooks Online and Enterprise, Fishbowl, Cin7, Odoo, Zoho Inventory, NetSuite, SAP Business One, Microsoft Dynamics 365. A person approves before anything is sent or posted.

## Measured results

Test run on 2 December 2026: 100 hard orders, 549 lines, five languages (English, Spanish, French, German, Arabic), four example catalogs with 711 products. The orders and the answer key were written independently of the team that built the agent.

| Metric | Result |
|---|---|
| Made-up products or prices | 0 |
| Products picked by guesswork | 0 |
| Lines matched correctly or handed to a person | 543 of 549 (98.9%) |
| Wrong quantity priced without asking | 0 |
| Typical order read and quoted | 4.2 s (longest, 28 lines: 13.7 s) |
| AI cost of the whole run (100 orders + 300 follow-up questions) | $0.29 — under 1 cent per order |

The report also lists what failed in the first round and the six lines the agent still gets wrong: [full test report](https://otccode.com/insights/ai-order-entry-agent-100-orders-test/). The test set is public under CC BY 4.0: [wholesale-order-entry-test-set](https://github.com/otccode-studio/wholesale-order-entry-test-set).

## Why it works on a low-cost model

The AI only reads the buyer's text. Matching, units, stock, prices, discounts and totals are calculated by code from the catalog and the company's rules, so the result does not depend on how clever the model is. On the live demo the model costs a median of $0.0001 per request (493 runs, 28 November 2026). A client can switch to a model from OpenAI, Anthropic or Google, or one inside their own cloud, without changing prices or rules.

## Price and terms

- Free test on 100 of your past orders, one week, mutual NDA, no contract.
- Standard from $24,000, live in 6–8 weeks; Enterprise from $45,000, live in 10–12 weeks.
- 12 months of support included, then from $1,250 a month (optional — the agent keeps running if you cancel).
- Full source code, runs in your own cloud. No fee per user or per order.

[Try the live agent →](https://otccode.com/demo/ai-sales-agent/)
