# Anthropic | IPO and post-listing valuation research

**Research update | 26 November 2026 | Historical market close: 25 November 2026**

An independent research case study tracing Anthropic's pre-IPO underwriting to its completed Nasdaq listing, with explicit distinctions between issuer financial disclosures, operating scenarios, capital structure and investment valuation.

## Executive assessment

The original report was written before final pricing; its WAIT conclusion and valuation ranges are historical. Unlike a generic hypothetical IPO framework, the company is now listed under ANT and has a final prospectus with audited 2023–25 historical statements and unaudited nine-month 2026 results. The 8-K confirms a higher offer price, enlarged issuance, a fully exercised shoe and a completed concurrent placement. The final prospectus gives separate legal-issuance and accounting-outstanding share counts because shares held in the public-benefit subsidiary are not accounting outstanding. The diluted valuation below is a static prospectus-table bridge plus the actual shoe, not a current fully diluted cap-table certification: option treasury-stock treatment is frozen at the IPO price, and post-prospectus changes are not verified. Seller proceeds do not fund Anthropic. Gross issuer proceeds are not net cash. Do not simply add gross issuance to the historical equity bridge: fees, RSU tax settlement, debt conversion, compute commitments and cash timing must reconcile. Nine-month operating loss and much larger non-operating fair-value remeasurement losses describe distinct economics. Neither adjusted earnings nor annualised consumption revenue substitutes for a sustainable FCFF estimate.

## Reproducible diagnostics

All values use the units embedded in their labels (pence, millions, billions, dollars or percentages). Calculations are generated from [inputs.json](inputs.json) by [model.mjs](model.mjs); [results.json](results.json) preserves machine-readable full precision. Historic inputs are explicitly distinguished from newly reported observations.

| Diagnostic | Value |
|---|---:|
| ipo vs preliminary mid pct | 12.1622 |
| price vs ipo pct | -0.253 |
| public gross bn | 93.541 |
| issuer public gross bn | 91.5782 |
| seller public gross bn | 1.9628 |
| private placement gross bn | 26 |
| combined gross bn | 119.541 |
| issuer gross before expenses bn | 117.5782 |
| illustrative issued economic shares bn | 13.3666 |
| illustrative accounting shares bn | 12.5198 |
| illustrative diluted shares bn | 18.2846 |
| illustrative issued equity at close bn | 1,106.6243 |
| illustrative accounting equity at close bn | 1,036.5144 |
| illustrative diluted equity at ipo bn | 1,517.6208 |
| illustrative diluted equity at close bn | 1,513.781 |
| stale entry ceiling per share | 51.9563 |
| nine month compute to revenue pct | 56.579 |
| nine month gaap op margin pct | -3.7904 |
| nine month gaap net margin pct | -312.9746 |

The static diluted share bridge includes the fully exercised shoe, excludes shares without economic rights, and uses the final prospectus's option netting and additional adjustments. The old dollar valuation band divided by the new illustrative diluted count is a denominator-only diagnostic; it is not a fresh price target or entry recommendation. Gross proceeds do not establish net cash or enterprise value. The nine-month ratios use unaudited reported results, not run-rate revenue.


## Underwriting decision and remaining work

Rebuild the actual post-offering capitalisation, share-rights and net cash bridge from final prospectus and closing disclosures; validate debt-conversion treatment, public-benefit share accounting, equity awards and future issuance; map compute contracts to recognised expense, prepayments and cash obligations; construct cohort/usage and price-cost scenarios; solve reverse valuation with a defensible risk and reinvestment framework; publish a fresh public-equity decision only after full model recalculation.

## Evidence register

| ID | Date | Source | Link | Coverage |
|---|---|---|---|---|
| HIST | 16 Nov 2026 | Original report | [Source](../../versions/research-edition/anthropic-ipo-investment-report.md) | Preliminary price range, historical valuation band and entry ceiling; not freshly validated |
| ANT1 | 18 Nov 2026 | Final SEC prospectus | [Source](https://www.sec.gov/Archives/edgar/data/2130357/000162828026074944/anthropicpbc-424b4.htm) | Offering pp.20–27 share-count bridge; p.28 reported financial results |
| ANT2 | 25 Nov 2026 | SEC Form 8-K, items 3.02 and 8.01 | [Source](https://www.sec.gov/Archives/edgar/data/2130357/000162828026075973/ant-20261119.htm) | Actual closing terms, full overallotment, placement, voting rights |
| ANT3 | 20 Nov 2026 | Issuer closing announcement | [Source](https://www.anthropic.com/news/ipo-close) | Trading date and final closing |
| PX1 | 25 Nov 2026 | Yahoo Finance historical prices | [Source](https://finance.yahoo.com/quote/ANT/history/) | Regular session close; secondary data |
| PX2 | 25 Nov 2026 | MarketMinute historical prices | [Source](https://www.wsil.marketminute.com/quote/NQ%3AANT/historical) | Close cross-check |

## Coverage and acceptance

This is a bounded source-verified update, not a completed forensic audit or refreshed investment recommendation. Original binary PDF, XLSX, PPTX and DOCX files were inventoried but the connected GitHub file/blob interface rejected binary content (UTF-8 decoding). The accessible historical Markdown and source register references were reviewed; the original workbook formulae, caches, full documents, source claims and visuals have not been independently validated. The new calculation supplement is a standalone diagnostic, not a replacement integrated model. Its calculations and assertions were evaluated in JavaScript; the archived XLSX has not been recalculated. No original artifact or archive manifest was changed. No institutional affiliation or professional certification is implied.

