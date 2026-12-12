# AI nesting platform for garment factories

- **Product:** Hasmik ([hasmik.ai](https://hasmik.ai)), our customer's platform for garment brands and factories, built by OTC Code
- **Case page:** [otccode.com/work/nesting](https://otccode.com/work/nesting/) — run the engine on 48 pieces in your browser

## The challenge

Software that reads factory CAD files, lays pattern pieces out on fabric and issues cutting-room documents has traditionally come from very large companies. The maker of the CAD system in this demo, Gerber Technology, was bought by Lectra in 2021 for €175 million in cash plus 5 million shares.

## What we built — eight systems between the file and the knife

1. **Read** factory CAD files: DXF in AAMA and ASTM notation, RUL, PRJ, archives.
2. **Audit** every piece in about 4 seconds per file.
3. **Ask** only what is unclear: 24 questions, 16 of 16 wrong answers refused with a reason.
4. **Nest** the layout: 48 pieces, 30 seconds of search, 5 mm gaps.
5. **Plan** plies, spreads and metres of each fabric.
6. **Check** every marker against the garment passport before release.
7. **Issue** 30 documents: PDF and Excel in English, Russian and Chinese, a QR code on every bundle.
8. **Cut:** plotter files at 1:1 in DXF, AAMA, PLT (HPGL), PDF and SVG.

## Measured results (release build, 26 November 2026)

| Metric | Result |
|---|---|
| Lines of our own code | ~490,000 |
| Automated tests | 8,100+, run in two modes on every build |
| Commits | 6,600+ |
| Time to build | 3.5 months |
| Public Gerber AccuMark samples processed without a crash | 8 of 8 |
| Demo order: fabric used by pieces | 75.37% |
| Demo order: fabric saved by 30 s of search | 2.3 m on one order (ten plies) |
| Upload to full 30-file package | 89 s on our server |

The search core is the open-source Sparrow solver; reading CAD files, the analyzer, the cutting-room rules, the cutting plan, the documents, the plotter files and the tests are ours.

[Run the engine →](https://otccode.com/work/nesting/)
