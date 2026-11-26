# Historical research review — scope and acceptance

**Audited starting commit:** `961f6e263c77344b0daf580faea9f4f25c588aef`. **Information date:** 16 November 2026 (historical source edition).

## Owner's numerical freeze

Preserve every original financial figure, assumption, valuation, scenario, forecast, price target and research conclusion. Do not refresh the historical information date or introduce later market data. Do not alter Excel inputs or formula outputs. Any verified discrepancy must be documented, not silently repaired. Numerical changes require separate owner approval. Explanations, methodology, sources, structure and professional presentation may be improved without changing the numerical record or misrepresenting its reliability.

## Project-specific review focus

Explain the preliminary offering versus final terms distinction without substituting later figures; distinguish gross proceeds, issuer cash and selling-holder proceeds, share-count definitions, run-rate versus recognised revenue, cash consumption and operating versus financing-related losses.

## Coverage

The repository inventory, original root README, archive manifest and accessible historical narrative were inspected in the initial review. Full original workbook formula-level verification, complete binary report and presentation inspection, and cross-document reconciliation have not been completed. The initial connector requests for binary content failed. No independent professional certification is represented. No final quality score has been assigned. Historical financial figures are preserved, not declared independently correct.

The previously proposed November refresh is withdrawn from the active branch tree under the owner's instruction. All original research artifacts and the original archive manifest remain unchanged. Git history preserves the prior draft for traceability.

## Read-only workbook structural inspection — 26 November 2026

Original workbook bytes were retrieved via the authenticated GitHub contents interface at the audited starting commit. The ZIP central directory was parsed, stored/DEFLATE members decoded and each member CRC-32 and uncompressed length checked. Workbook relationship targets were resolved and worksheet XML inspected for formula elements, stored result values, cached error cells and literal broken-reference tokens. Namespaced worksheet tags were included. No workbook was modified or exported.

| File | Git blob SHA | Worksheets | Formula cells |
|---|---|---:|---:|
| `reports/anthropic-ipo-dcf-model-ahmet-kayra-sener.xlsx` | `3c55b4c107f4cf37cb1ea53ee5d965ce88ef1d3c` | 8 | 541 |
| `versions/research-edition/anthropic-ipo-valuation-model.xlsx` | `ea27552e41dd21c34e8b2d764b3984416221a9b4` | 4 | 233 |

For both inspected workbooks: all ZIP member checks passed; every detected formula cell contained a nonempty stored result; no cached error-typed cells, literal `#REF!` formula tokens, external workbook-link XML parts or embedded VBA project were detected. Workbook calculation metadata requests full calculation on load. These are structural checks, not a calculation-engine run, Excel compatibility certification, source reconciliation, circularity proof or independent validation of inputs, forecasts or valuation. Counts refer to formula-bearing cells, not unique formulas. Cached values can be stale or incorrect.

The presentation edition contains additional Bear schedule, Base schedule, Bull schedule and Model checks worksheets. This is a structural distinction, not an independent confirmation of their numerical correctness.

Remaining: fresh recalculation in a supported spreadsheet engine; cell-level formula and scenario checks; historical primary-source validation; cross-deliverable reconciliation; complete publication and confidentiality review. Any numerical discrepancy must be recorded separately without modifying the original figures.

## Archive integrity — 26 November 2026

All 10 entries in the original `ARCHIVE_MANIFEST.json` were fetched as base64 from the audited starting commit, decoded to bytes, and compared against the manifest's SHA-256 digest and size. The SHA-256 implementation passed the standard ASCII "abc" known-answer test before use. 10/10 entries matched both digest and size. This verifies byte preservation relative to the recorded manifest, not authorship, factual accuracy, or visual quality. No archived file or manifest was edited.

## Workbook edition parity — 26 November 2026

Both workbook editions were decoded directly from GitHub. All 340 original numeric/Boolean-or-formula cells match the corresponding presentation cells, including all 233 original formula cells, by sheet name, address, formula text and cached value. No original such cell was removed or changed. The presentation edition adds 308 formula cells across the Bear schedule, Base schedule, Bull schedule and Model checks sheets. This establishes preserved original computational cells, not the accuracy of their inputs or an independent calculation of the additional schedules. Text, formatting, comments, metadata and defined names were outside this comparison.

Both archived files remain byte-for-byte unchanged.

## Independent formula evaluation — 26 November 2026

Both exact GitHub workbook blobs were decoded and their worksheet cells extracted. An independent recursive arithmetic evaluator parsed the actual formula expressions, resolved absolute/relative A1 and cross-sheet references, expanded ranges, and implemented SUM, SUMPRODUCT, NPV (period-end), ROUND and arithmetic operators. It used hardcoded numeric input cells and recursively evaluated formula dependencies, not cached formula results as inputs. Unsupported expressions, non-numeric hardcodes, invalid references, non-finite values and dependency cycles were treated as errors. Results were compared against stored values with tolerance absolute 1e-8 + relative 1e-9.

| Edition | Formula cells | Matched | Errors or mismatches |
|---|---:|---:|---:|
| Historical source edition | 233 | 233 | 0 |
| Presentation edition | 541 | 541 | 0 |

Maximum absolute difference in either workbook was 1.14e-13. No blank-cell reference or circular dependency was encountered. All three added schedule-to-DCF reconciliation cells (B27 on Bear, Base and Bull schedule) evaluate to zero. Eight Model checks formula cells were also evaluated, including the positive discount-rate/terminal-growth spreads; their values reproduce the stored results.

This independently reproduces the numeric expressions in these two specific workbooks, including the 308 additional presentation formulas. It is a scoped evaluator rather than an Excel-compatible spreadsheet engine; it does not establish rendering, arbitrary edit behavior, full Excel compatibility, input/source accuracy, or economic validity of the valuation methodology. Both original workbooks remain unchanged and no subsequent market data were introduced.

## Selected historical source reconciliation — 26 November 2026

The [10 November 2026 preliminary S-1/A](https://www.sec.gov/Archives/edgar/data/2130357/000162828026072484/anthropicpbc-sx1ax2.htm) cover confirms the preliminary $70–78 offering range and 825 million offered shares, comprising 801,351,354 issuer shares and 23,648,646 selling-stockholder shares. Selling-stockholder proceeds do not accrue to the issuer. The capital structure table on pp. 24–25 also provides the adjusted totals of 7,430,143,944 Class A shares, 7,804,580,273 Class N shares, 1,704,567,865 options and 1,073,701,297 RSUs. Their sum is 18,012,993,379 economic shares and awards, reconciling to the rounded 18.013 billion denominator referenced in the historical report; this is an adjusted dilution convention rather than basic outstanding shares or GAAP diluted EPS shares. Other reported financial inputs and economic assumptions remain outside this selected verification. The preliminary information date and all archived figures remain unchanged; no final IPO terms were substituted.
