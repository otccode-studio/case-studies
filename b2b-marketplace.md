# B2B marketplace on our own live engine

- **What it is:** OPTTOYSCHINA ([opttoyschina.com](https://opttoyschina.com)), a wholesale marketplace OTC Code built, owns and runs
- **Case page:** [otccode.com/work/marketplace](https://otccode.com/work/marketplace/)
- **Service built on it:** [marketplace development](https://otccode.com/services/marketplace-development/)

## The challenge

Hundreds of thousands of products from thousands of factories, supplied as messy Excel price lists in Chinese; buyers in dozens of countries who search in their own language — or only know what a product looks like.

## What we built

- **Catalogue pipeline:** factory Excel price lists imported with their photos, translated, cleaned of brand names a supplier has no right to use, given uniform titles. About 1.5 million titles translated.
- **AI text search:** keyword search, meaning search and an AI re-ranker together, with a model tuned per language. +31% recall on 1,285 test queries, 236 ms median.
- **Camera search in the browser:** a buyer points a phone at a product and sees the factory item. 0.8 s per search, no app, our own fine-tuned vision model (SigLIP2), 891,851 photo vectors.
- **Languages and currencies:** 4 languages, Arabic mirrored right to left, 43 currencies chosen by the buyer's country.
- **Media:** 1,044,664 photos on our own CDN, 25,599 products with video.
- **Pages for search engines and AI assistants:** 1,568 country and category pages, llms.txt in four languages.
- **Safe releases:** 17 automatic checks on every release, automatic rollback on error.

## Measured results (counted 26 November 2026, bots excluded)

| Metric | Result |
|---|---|
| Products live | 384,103 from 5,233 factories |
| Wholesale enquiries | 426 from 67 countries in 11 weeks |
| Countries visitors came from | 119 |
| Total ad spend | $20 |
| Catalogue sort | 18 ms, down from 9,663 ms on the same hardware |
| Engineering hours in the engine | ~14,310 |

## What it means for a client

A client's marketplace starts from this running engine instead of a blank page: a wholesale B2B marketplace from $39,000 in 10–12 weeks, multi-vendor from $69,000 (12–18 weeks), enterprise from $129,000 (18–28 weeks). Full source code, no platform subscription, no commission on sales, 12 months of support included.

[Open the case →](https://otccode.com/work/marketplace/)
