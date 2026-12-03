# Development, formatting and verification

## Obtain a complete workspace

The GitHub repository is curated for deployment. It does not contain all editable modules, `package.json`, lockfile, `tools/`, tests or local previews. Obtain the matching **Development_Source.zip** from the maintainer, extract it into a separate development directory and reconcile its generated attachments with the current repository before editing. The archive is a separate handover artifact; this guide does not claim it is downloadable from a GitHub Release.

The source archive is generated locally by `python3 tools/archive_development.py`. Keep it versioned alongside a release outside the curated repository. Do not copy production data into the archive or Git. Before relying on an old archive, compare its build inputs, generated page pair and workbook contract with the deployed version.

The workspace includes historical instructions with chronological overrides. Later instructions and the current contract take precedence over older JSON/Metadata descriptions. Use this folder as the current handover entry point.

## Install and preview

From the complete development workspace:

```sh
npm ci --ignore-scripts
npm run build
npm run preview
```

Node >=22 and Python 3 are required; the project handoff specifies Python 3.10+. The preview command serves localhost on port 8769. Open `http://127.0.0.1:8769/preview/portfolio.html` or another file under `preview/`. Use HTTP, not `file://`.

`pages/` contains production macro fragments, not standalone preview documents. Normal generated previews use demo JavaScript fixtures. They are useful for layout and interactions but do **not** prove that uploaded Excel files parse correctly. Use the workbook regression tests and an Excel-mode preview with local `baseUrl: '../attachments/'`, `mode: 'production'`, `dataMode: 'workbooks'`, explicit sample settings and the SheetJS script to exercise real sample workbooks. Do not publish that local-preview configuration to Confluence.

## Edit source, then generate

| Change                                          | Edit in development workspace                                        |
| ----------------------------------------------- | -------------------------------------------------------------------- |
| Workbook columns, aliases, encoding             | `source/dashboard/workbook-contract.json`                            |
| Excel parsing                                   | `attachments/credit-excel.js`                                        |
| Workbook filenames/scoping/derivation           | `attachments/credit-workbooks.js` and contract                       |
| Mount/navigation/loading orchestration          | `attachments/credit-dashboard.js`                                    |
| Portfolio / Trends / relationship view          | `attachments/credit-pal.js`                                          |
| Covenants and region summary tables             | `attachments/credit-covenants.js`                                    |
| Monitoring domain, workload and activity charts | `attachments/credit-monitoring.js`                                   |
| Exact exposure linking                          | `attachments/credit-covenant-risk.js`, `credit-portfolio-journey.js` |
| Shared table/filter behavior                    | `attachments/credit-tables.js`, `credit-workspace.js`                |
| Dialog/select primitives                        | `source/dashboard/ui.js`                                             |
| Styles                                          | `source/dashboard/controls.css`, `dashboard.css`                     |
| Landing content                                 | `attachments/credit-landing.js`                                      |
| Macro structure and bundle composition          | `tools/build_pages.py`                                               |

`npm run build` regenerates the embedded contract, 13 logic/renderer pairs, shared assets and macro/preview files, then checks the page package. Do not manually patch a generated `*Page.js` to implement a source change. Update this handover and the field dictionaries when public behavior or headers change.

## Formatting

`tools/format_delivery.mjs` formats application delivery JavaScript with Prettier 3.6.2, Babel parser, single quotes and a print width of 100. It runs from the build. Vendor distributions retain their upstream formatting and notices.

For an edited source module or these documents, use the local installed Prettier explicitly:

```sh
npx --no-install prettier --write --single-quote --print-width 100 attachments/credit-monitoring.js
npx --no-install prettier --check 'readme/**/*.md'
```

Formatting is not behavioral verification. Inspect generated diffs for unintended source or sample changes after building.

## Tests and what they establish

`npm test` invokes `tools/run_checks.py`, which runs page-package verification, maintained `test_*.cjs` and `test_*.py` checks, and legacy fixture release validation. The inspected baseline has 57 regression commands. Legacy JSON fixtures remain local tests; their presence does not add JSON upload requirements.

Useful focused entry points:

| Area                                           | Command                                                                                                            |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Typed XLSX/XLSB parsing                        | `node tools/test_workbook_reader.cjs`                                                                              |
| Domain files, blanks, dates and scoped loading | `node tools/test_domain_workbooks.cjs`                                                                             |
| Facility-derived CA/Maturity                   | `node tools/test_facility_data_monitoring.cjs`                                                                     |
| Current/previous comparison                    | `node tools/test_snapshots.cjs`                                                                                    |
| All workbook-backed pages                      | `node tools/test_excel_pages.cjs`                                                                                  |
| Domain rendering                               | `node tools/test_domain_pages.cjs`                                                                                 |
| Top-ten charts, aging colors, CCM isolation    | `node tools/test_monitoring_presentation.cjs`                                                                      |
| Covenant behavior / exact exposure             | `node tools/test_covenants.cjs`, `node tools/test_covenant_risk.cjs`                                               |
| Portfolio analyses / view / related journeys   | `node tools/test_pal_analysis.cjs`, `node tools/test_portfolio_view.cjs`, `node tools/test_portfolio_journey.cjs`  |
| Shared table filtering / drills                | `node tools/test_table_controls.cjs`, `node tools/test_table_drill.cjs`, `node tools/test_summary_table_drill.cjs` |
| Landing startup                                | `node tools/test_landing_startup.cjs`                                                                              |

Run the relevant focused test during development, then `npm test` for a substantive shared logic change. Visual changes also require a real-browser review: local jsdom tests cannot establish actual Confluence CSS, clipping, fonts or responsive geometry. Check ordinary and expanded views, empty data, table search/filters, all-matching export, pagination, resize and reset during loading.

For a documentation-only change, check Markdown formatting, relative links, filenames, route coverage, function names and contract mappings. Do not report the runtime suite as passing unless it was actually run for that change.

## Package and publish a runtime release

```sh
npm run package
python3 tools/archive_development.py
```

The package script runs the build, prepares canonical workbook samples, rebuilds `Data_Guide.html` and creates delivery copies. Some local delivery scripts contain a dated output directory; inspect `tools/package_delivery.py` before assuming the destination is a new release folder. Packaging synthetic examples is not a weekly live-data refresh operation.

Review every generated file and ensure each attachment/archive stays below the configured size limit. Retain the editable source archive separately. Publish the matched runtime bundle set and macros, not just one dashboard's generated JavaScript when the shared logic changed.

Before a Git push, inspect `git status`, `git diff` and the staged file list. Local `.git/info/exclude` enforces the historical curated delivery, so new `readme/` files may require explicit staging. Keep development output, credentials, live workbooks and local logs out of the commit. The user-requested `readme/` folder is an intentional addition to the curated delivery.
