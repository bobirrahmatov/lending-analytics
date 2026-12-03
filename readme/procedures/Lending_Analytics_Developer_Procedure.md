# Lending Analytics Developer Procedure

Document reference: WCS-LA-DEV-001

Version / revision: 1 / 1

Status: Draft; review and approval not recorded

Prepared: 3 December 2026

Application baseline: 28a0fc62855e3b209735becda8280051d292b3bf

Documentation baseline: f54d477d412b85740dd01fbe974ddf928045b46b

Workbook contract: 6

The companion PDF uses the WCSpedia document-export layout with a linked contents page and PDF bookmarks. This Markdown is its editable procedure content. Owner, author, reviewer, approver, effective date and next review date are not recorded.

# 01. Purpose, scope and document control

This procedure enables another developer to understand, operate, change, validate and deploy the Lending Analytics dashboards hosted in Confluence Data Center. It covers the browser runtime, workbook contracts, dashboard calculations, user interactions, weekly data replacement and troubleshooting. It describes the inspected implementation rather than an intended future design.

## Document baseline

The application baseline is commit 28a0fc62855e3b209735becda8280051d292b3bf. The developer documentation baseline is f54d477d412b85740dd01fbe974ddf928045b46b. Workbook contract version is 6. This procedure was prepared on 3 December 2026. WCS-LA-DEV-001 is the reference used for this handover; it does not assert registration in an internal document-management system.

The cover uses the WCSpedia export template. Owner, author, reviewer, approver, effective date and next review date have not been supplied and remain Not recorded. The status is Draft. A Git commit or successful test run is not a recorded business approval.

## Audience and responsibilities

- The developer maintains source modules, mappings, calculations, interactions and tests.
- The data producer owns upstream standardization, source exports, report dates and reconciliation to business records.
- The deployment operator maintains native page/macros, attachment versions and the release inventory using their actual Confluence permissions.
- A reviewer checks the change, validation evidence and known limitations before the organization's normal release process. The role names here are responsibilities, not application entitlements.

## Scope boundaries

This is the Data Center application. The separate Cloud repository uses Forge and a different attachment transport. Do not copy native DC HTML macros or sidebar DOM code into a Cloud app. No dashboard backend, database, separate login or entitlement application is introduced by this procedure.

The curated GitHub repository contains deployable assets, examples and documentation. A complete development workspace also needs the matching Development_Source.zip. Synthetic workbook examples must remain separate from real financial data. No production records, credentials or private exports belong in a Git commit.

## How to use this procedure

Read architecture and data rules first. For an existing installation, use the weekly refresh procedure. For a runtime change, use the development change procedure and the relevant dashboard chapter. Follow verification and release recording before handover. Use the linked contents and PDF bookmarks to navigate; each dashboard has its own chapter.

# 02. System architecture and technology

## Runtime model

Lending Analytics is a browser application embedded in native Confluence Data Center pages through HTML macros. Confluence provides authentication, page navigation and attachment permissions. The browser downloads Excel attachments using the viewer's session, parses them locally, and renders metrics, Highcharts charts and HTML tables. There is no required dashboard backend, database, separate login or application authorization service.

This is **plain JavaScript**, organized as immediately invoked function expressions that expose `window.Credit*` namespaces. It does not use React, React hooks, Next.js, Redux or a component framework. Local state is held in closures; functions and DOM events trigger rendering.

**Runtime sequence:** Native Confluence macro -> shared assets and matching page bundle -> workbook loader -> same-origin attachment download -> SheetJS typed parsing -> source controls and comparisons -> filtered charts, tables and drills.

Landing uses a smaller bundle and does not load financial workbooks. Dashboard pages carry the shared logic bundle, but **download only the source domains selected by the loader**. Loading code for a domain and fetching that domain's workbook are different operations.

## Libraries and platform dependencies

| Dependency                                 | Version in this workspace                                | Purpose                                                                   | Where used                                                                                                                                                                       |
| ------------------------------------------ | -------------------------------------------------------- | ------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Highcharts                                 | 12.4.0                                                   | Bars, columns, pies, scatter-based bubbles, spline/areaspline charts      | [highcharts.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/highcharts.js)                                      |
| Highcharts accessibility module            | Bundled companion to Highcharts                          | Accessible chart descriptions and keyboard support                        | [highcharts-accessibility.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/highcharts-accessibility.js)          |
| SheetJS                                    | 0.20.3                                                   | XLSX/XLSB workbook decoding                                               | [xlsx.full.min.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/xlsx.full.min.js), called by `CreditExcel.parse` |
| Browser DOM, Fetch, URL, Map, Set, WeakMap | Browser APIs                                             | Transport, state, indexing and rendering                                  | Shared runtime                                                                                                                                                                   |
| ResizeObserver / MutationObserver          | Browser APIs                                             | Chart/layout reflow, native sidebar and UI adaptation                     | Workspace, UI and sidebar helpers                                                                                                                                                |
| Python                                     | Build requires Python 3; project handoff specifies 3.10+ | Generate macros/bundles/contracts, packaging and regression orchestration | Local `tools/`                                                                                                                                                                   |
| Node.js                                    | Package requires >=22                                    | JavaScript tests and formatting                                           | Local development only                                                                                                                                                           |
| jsdom                                      | 26.1.0                                                   | DOM-based regression tests                                                | Local devDependency                                                                                                                                                              |
| Prettier                                   | 3.6.2                                                    | Format generated application JavaScript                                   | Local devDependency                                                                                                                                                              |

Vendor JavaScript is uploaded as a local Confluence attachment; the published macros do not depend on a public CDN. Icons, custom dropdowns, overlays and tables are application helpers, not separate UI libraries.

## Published files versus editable files

| Location                                                                                              | Role                                                          | In curated GitHub checkout? |
| ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- | --------------------------- |
| `attachments/credit-<slug>Page.js`                                                                    | Generated shared application logic with a page/build guard    | Yes                         |
| `attachments/credit-<slug>HTMLPage.js`                                                                | Generated small renderer that mounts matching logic           | Yes                         |
| `attachments/credit-style.css`                                                                        | Generated shared control and dashboard stylesheet             | Yes                         |
| `attachments/credit-ui.js`, loading overlay, sidebar, pages registry                                  | Shared deployable helpers                                     | Yes                         |
| `attachments/*.xlsx`, `attachments/*.xlsb`                                                            | Canonical synthetic upload examples                           | Yes                         |
| `pages/*.html`                                                                                        | Content-only Confluence HTML macro fragments                  | Yes                         |
| `readme/`                                                                                             | Developer handover                                            | Yes                         |
| `attachments/credit-dashboard.js`, `credit-pal.js`, `credit-workbooks.js`, other shared module inputs | Editable source modules                                       | Development archive         |
| `source/dashboard/`                                                                                   | CSS, UI helper source, loading source, workbook-contract JSON | Development archive         |
| `tools/`, `package.json`, lockfile, `excel/dashboard/`, `preview/`                                    | Build/test tooling, canonical samples and local previews      | Development archive         |

Do not edit generated page bundles independently. Each dashboard logic file embeds the common modules, so a shared fix must be rebuilt into every page pair. `HTMLPage.js` checks the matching `CREDIT_PAGE_BUILD`; publishing only one member of a pair can block startup.

## Build assembly

`tools/build_pages.py` combines these modules in order for dashboard pages:

```text
credit-native-sidebar.js
credit-excel.js
credit-data-cache.js
credit-workbook-contract.js
credit-workbooks.js
credit-workspace.js
credit-tables.js
credit-chart-details.js
credit-portfolio-journey.js
credit-pal.js
credit-covenant-risk.js
credit-snapshots.js
credit-monitoring.js
credit-covenants.js
credit-dashboard.js
```

Landing instead combines `credit-native-sidebar.js` and `credit-landing.js`. The build generates 13 logic/renderer pairs, native macro fragments and separate preview documents. A hash-derived build identifier ties each renderer to its matching logic; it is not a data-release identifier or attachment URL suffix.

`source/dashboard/controls.css` and `dashboard.css` produce `credit-style.css`. `source/dashboard/ui.js` produces `credit-ui.js`. The compiled workbook contract comes from `source/dashboard/workbook-contract.json` through `tools/build_workbook_contract.py`.

## Host integration

The configured space is `wcs`; landing page ID is `3782729579`; attachment host ID is `3845862527`. Page IDs are centralized in [credit-pages.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/credit-pages.js). `CREDIT_CONFIG` supplies the selected page, asset base URL, context path and sample/live settings. See [deployment](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/readme/deployment-and-weekly-refresh.md) for a concrete configuration.

The optional [Space Navigation macro](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/pages/Space_Navigation.html) decorates existing native sidebar links. Confluence retains its tree, handlers, permissions and collapse state. The adapter scopes itself to the configured space and reader pages. It is not a replacement navigation application.

The optional [file-drop guard](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/pages/Space_File_Drop_Guard.html) prevents accidental drops; it does not upload data. Financial records are not persisted to localStorage or IndexedDB. Buffers, decoded workbooks, aggregates and table state are reused in memory during the page lifetime.

## Typography and styles

The dashboard inherits the host space font. Keep shared component styles scoped to the dashboard host; do not reset native Confluence geometry or unrelated dialogs. Verify font attachment access and computed styles in the actual host.

# 03. Procedure: establish a development workspace

## Inputs and expected result

Inputs are a clone of the curated repository, the matching Development_Source.zip, Node.js 22 or later, Python 3 and access to the relevant Confluence test environment. The expected result is a reproducible local workspace with known source provenance and separate synthetic fixtures. A deployment-only clone cannot run the full build because its source modules, package manifest and tools are not tracked there.

## Steps

1. Record the repository URL, branch and commit that represent the deployment to be maintained. Clone to a new working directory and inspect git status before editing.
2. Obtain the matching source archive from the maintainer. Extract into a separate directory first; inspect its manifest, tools, shared modules and workbook contract. Do not overwrite an existing workspace or live inputs blindly.
3. Compare its generated page bundles, contract version and filenames with the deployed commit. Resolve a source/deployment mismatch before making a change. Retain the original archive as the baseline.
4. Install the locked development dependencies with npm ci --ignore-scripts. This is a local development action, not a Confluence server installation.
5. Run npm run build and the relevant existing tests before editing, recording commands and results. A baseline failure is evidence to investigate, not a reason to assume the later change caused it.
6. Run npm run preview and open the standalone preview under preview/. Do not open the production macro fragment under pages/ as if it were the full local app.
7. Use a synthetic Excel-mode harness when the task involves loading, columns, dates or comparisons. Ordinary generated previews use demo JavaScript fixtures and do not establish Excel parsing behavior.
8. Confirm the selected page, sample settings, base URL and current/previous files in the harness. Never point a local fixture run at a live upload target accidentally.
9. Read the relevant dashboard chapter and identify its editable source modules. Edit those modules, not the generated per-page bundle.
10. Record the development environment, source-archive baseline and reproduction steps in the change handover.

## Completion evidence

The maintainer should be able to identify the exact source baseline, repeat the build, open the relevant preview and explain which fixtures were used. Keep local-only files and production data outside the staged change. The later development chapter gives the precise commands and test entry points.

# 04. Development commands, builds and tests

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

`tools/format_delivery.mjs` formats application delivery JavaScript with Prettier 3.6.2, Babel parser, single quotes and a print width of 100. It runs from the build. Vendor distributions retain their upstream formatting.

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

# 05. Excel contracts, attachment references and data rules

## How a workbook is referenced

The macro sets `CREDIT_CONFIG.baseUrl` to the attachment host. `CreditHub.mount` creates an `attachment(name)` helper that validates a filename and appends its URL-encoded value. `CreditWorkbooks.createLoader` looks up the exact filename and worksheet in the embedded `CreditWorkbookContract`, then calls `CreditDataCache.readBuffer`. SheetJS decodes the bytes and `CreditExcel.parse` converts worksheet headers to internal fields.

```text
CREDIT_CONFIG.page = "CCM"
  -> primaryDomains.CCM = ["CCM"]
  -> contract key "ccm", current "CCM_current.xlsx", sheet "Data"
  -> /confluence/download/attachments/3845862527/CCM_current.xlsx
  -> CreditExcel.parse(buffer, { sheetName: "Data", dataOnly: true, ... })
  -> Report_Date becomes as_of_date; Underwriter becomes owner_name
  -> dataset monitoring, category CCM
  -> CreditMonitoring.main("CCM", filteredRows)
```

There is **no data JSON manifest to upload**. `manifest` in the loader is an in-memory compatibility object. `sources` is an internally constructed source-control dataset. Neither requires `credit-manifest.json`, Sources workbooks or a separate settings sheet.

## Files and worksheets

| Contract key     | Current attachment                  | Previous attachment        | Worksheet(s)                                 | Dataset/use                                         |
| ---------------- | ----------------------------------- | -------------------------- | -------------------------------------------- | --------------------------------------------------- |
| facility         | `Facility_current.xlsb`             | `Facility_previous.xlsb`   | `Data`                                       | Portfolio rows; derived CA and Facility obligations |
| covenants        | `Covenants_current.xlsx`            | `Covenants_previous.xlsx`  | `Data`                                       | Monitoring / COVENANTS                              |
| activity         | `Activity_current.xlsx`             | `Activity_previous.xlsx`   | `Data`                                       | Covenant events / activity                          |
| ccm              | `CCM_current.xlsx`                  | `CCM_previous.xlsx`        | `Data`                                       | Monitoring / CCM                                    |
| insurance        | `Insurances_current.xlsx`           | `Insurances_previous.xlsx` | `Data`                                       | Monitoring / INSURANCE                              |
| appraisals       | `Appraisals_current.xlsx`           | `Appraisals_previous.xlsx` | `Data`                                       | Monitoring / APPRAISALS                             |
| history          | `Portfolio_Aggregated_History.xlsx` | None                       | `Data`                                       | Consolidated trend aggregates                       |
| covenant_history | `Covenants_History.xlsx`            | None                       | `Data`, `Portfolio`, `Snapshots`, `Controls` | Optional historical supporting records              |

There are 14 sample files. Facility is XLSB; the other 12 files are XLSX. There is no fallback to Facility XLSX or JSON. All ordinary current/previous files have only `Data`. Optional Covenant history's `Snapshots` and `Controls` are its explicit historical contract, not the retired `Metadata` tab.

## Which page loads which files

| Page                           | Startup source domains / data                                                                          |
| ------------------------------ | ------------------------------------------------------------------------------------------------------ |
| Landing                        | No workbook requests                                                                                   |
| CCM                            | CCM current/previous only; details also remain isolated                                                |
| Activity                       | Activity current/previous                                                                              |
| CA Expiration                  | Facility current/previous; derives CA rows from `Data`                                                 |
| Facility Maturity              | Facility current/previous; derives Facility rows from `Data`                                           |
| Insurances                     | Insurances current/previous                                                                            |
| Appraisals                     | Appraisals current/previous                                                                            |
| Covenants                      | Covenants, Facility and Activity; optional Covenant history                                            |
| Portfolio                      | Facility and monitoring domains; aggregated history for its Trends section                             |
| Underwriter Summary / Workload | Facility-derived CA/Facility plus Covenants, CCM, Insurance and Appraisals                             |
| Relationship Deep Dive         | Facility and monitoring domains                                                                        |
| Legacy `trends` renderer       | History for rendering; loader has no dedicated `trends` domain selection, so initialization is broader |

Previous files are independently optional. Their failures can disable comparisons without hiding valid current data. Outside CCM, a drill or expanded analysis may call `prepareDetailSources` and broaden supporting-source loading. Startup scoping is not a promise that later interactions never need other files.

## Headers, mapping and ownership

Headers use readable underscore names, such as `Report_Date`, `Relationship_ID` and `Lead_Underwriter`. They map to stable internal JavaScript names. Examples:

| Source                       | Excel header       | JavaScript field    |
| ---------------------------- | ------------------ | ------------------- |
| All ordinary snapshots       | `Report_Date`      | `as_of_date`        |
| Facility                     | `Fac_Amount`       | `tfa`               |
| Facility                     | `Lead_Underwriter` | `owner_name`        |
| Domain monitoring / Activity | `Underwriter`      | `owner_name`        |
| Domain monitoring / Activity | `Underwriter_ID`   | `owner_id`          |
| CCM                          | `Client_Name`      | `relationship_name` |
| Activity                     | `Maker_Date`       | `event_date`        |

Use the [field dictionaries](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/readme/README.md#workbook-field-dictionaries) for the complete ordered mapping. The parser maps by header, but retain the supplied column order for consistent upstream exports and review. Supported aliases are explicitly listed; do not invent alternatives. `source_header` in the schema records lineage and does not automatically make every historical name an accepted alias.

Facility retains the LPTM-oriented source order. Covenants and Activity come from their own Covenant reporting feeds, not LPTM. Insurance and Appraisals each have their own contract. Historical `pal_*` internal names remain implementation details; new spreadsheet headers use business names.

## Accepted values and structural checks

- Start the header row at A1. Keep headers even when every value in a column is blank. Do not merge cells.
- Publish prepared scalar values. Formulas and Excel error cells are rejected, including formulas with cached results.
- All cell values may be blank, including identifiers, names, flags, dates and amounts. Blanks stay null; they are not automatically zeros, dates or business identities.
- Populated identifiers/text fields must be Excel text cells. Preserve leading zeros. Numeric-text tolerance applies to numeric fields, not identifiers.
- Dates must be ISO `YYYY-MM-DD` strings or Excel integer calendar dates with a date format. Ambiguous locale strings and timestamps are not silently interpreted as dates.
- Yes/No-encoded fields are text `Yes` or `No`, not worksheet checkboxes. `decode` converts them at the loader boundary. PSE and commitment use their own encodings; inspect the dictionary.
- Numeric fields accept actual finite numbers or valid numeric text: `1234.50`, `1,234.50`, `1 234.50`, `-12.5`, `1e3`, `(1,234.50)`. They do not strip currency symbols, guess decimal commas or accept partial strings. Integer fields must evaluate to integers.
- Each attachment must be **smaller than 10,000,000 bytes**. Reader bounds are 200,000 data rows and 256 columns per sheet. XLSB compression does not remove decoded-memory or parsing limits.
- Full field/type validation happens when a source sheet is parsed; combined datasets retain key/category checks. Allowing blanks does not disable structural validation or checks on populated duplicate/inconsistent identifiers.

Missing or generic numbered display names are shown as a dash/empty. The dashboard does not invent "Banker 01" or "Relationship 1" for real missing data. Exact IDs remain separate from labels and should be used for joins. Some older aggregation paths have legacy display-name grouping; see [caveats](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/readme/troubleshooting.md).

## Report dates and comparisons

Each domain owns its report date. CCM and Covenants do **not** have to match Facility. More than one populated `Report_Date` within a snapshot source sheet is invalid. A blank date may be filled from the single known date in that same source; an entirely undated source stays undated. Historical dates are not guessed.

`CreditSnapshots.validate` and `compare` use the supplied previous file and compatible source identity/coverage. The previous report date must be earlier for a comparable snapshot. These are not automatically "yesterday" or "previous weekday." UI labels carry the supplied periods; missing or incompatible previous data is unavailable, not zero change.

For a comparable numeric metric:

```text
absolute change = current metric - previous metric
percentage change = absolute change / previous metric × 100
```

Zero previous denominators need explicit presentation; for example, Portfolio coverage displays `New` when the current count is nonzero and the prior count is zero. Do not generalize one widget's zero-denominator text to every chart.

Cross-domain exposure joins are stricter than page loading: they require exact identifiers, compatible CA context and matching reporting dates. Different domain dates should leave an exposure unavailable rather than prevent the page from loading or silently use a stale balance.

## Source grains

| Dataset          | Interpretation                                                                            |
| ---------------- | ----------------------------------------------------------------------------------------- |
| portfolio        | Facility snapshot records and prepared measures/eligibility fields                        |
| monitoring       | Source obligations/associations, including derived CA/Facility obligations                |
| activity         | Events, not unique covenants or a current backlog                                         |
| history          | Disjoint aggregate dimensions per date, not individual facilities                         |
| covenant history | Dated supporting source associations plus optional exact portfolio snapshots and controls |

Covenant associations can repeat facility balances. Deduplicate exposure using the shared risk/linkage helpers before summing it. Never sum ROTCE ratios, historical balances across dates, or event counts into obligation totals. Aggregated history is exclusively for Trends; it cannot substitute for `_previous` facility records.

## Derived CA and Facility obligations

`CreditWorkbooks.deriveFacility(rows, category)` consumes Facility `Data` separately for current and previous periods.

- CA groups by relationship + CA. Explicit non-CM rows are excluded; EMEA requires `CA_Review = Yes`. Unknown eligibility remains unavailable rather than fabricated. It uses `CA_Expiration_Date`.
- Facility groups by relationship + facility. It uses `Maturity_Date`; `Maturity_Basis = DEMAND` leaves dated maturity unavailable.
- Missing IDs do not merge unrelated source rows. Conflicting dates within a group produce unknown status. Conflicting underwriter IDs clear the derived assignment.
- Past due means due date before report date. Coming due means today through report date plus three calendar months, clamped to the target month end. Later dated records are open.
- Facility critical means at least 60 days past due. CA does not infer a critical authorization workflow. Source deferral/approval workflows are not invented.

See the two [page guides](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/readme/tabs/ca-expiration.md) and [Facility Maturity guide](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/readme/tabs/facility-maturity.md) for presentation and test cases.

## Adding a field safely

Edit `source/dashboard/workbook-contract.json`, keeping the public header separate from the internal field. Choose a type and encoding, update the upstream export and current/previous examples consistently, regenerate the embedded contract and Data Guide, then update the consuming widget and tests. An extra header alone does not make a chart use it. Review legacy aliases and any populated-value validation in `CreditHub.validateRows`.

The dashboard is a presentation and calculation layer, not a replacement for upstream data standardization. Never "repair" missing business identifiers by generating synthetic ones during loading.

# 06. Runtime functions, callbacks and lifecycle

## There are no React hooks

The application uses closures, callback objects and browser events. Terms such as "mount," "before render" and "on close" describe application functions, not React APIs. A page factory receives a `ctx` object from `CreditHub.mount`, reads state through callbacks, returns render/lookup/reset functions and keeps its own widget settings in memory.

Editable module names below refer to the **development archive**. Their code is embedded in the tracked [Portfolio logic bundle](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/credit-portfolioPage.js) and the other dashboard logic bundles. Search those bundles for a namespace when inspecting a GitHub-only checkout.

## Data layer

| Module / public API                                                                      | Responsibility                                                                 | Important inputs/results                                                                 |
| ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------- |
| `credit-excel.js`: `CreditExcel.parse(buffer, options)`                                  | Decode and validate one worksheet                                              | `dataset`, `sheetName`, `aliases`, `fields`, `dataOnly`; returns an envelope with `rows` |
| `credit-workbooks.js`: `CreditWorkbooks.createLoader(options)`                           | Resolve domain workbooks, scope downloads, convert fields and compose datasets | `attachment`, `validate`, `page`, `allowDemo`, `sampleData`; asynchronous loader factory |
| `CreditWorkbooks.decode(value, encoding, field)`                                         | Convert Yes/No, PSE/non-PSE and commitment text                                | Returns boolean or canonical commitment text; blank remains null                         |
| `CreditWorkbooks.deriveFacility(rows, category)`                                         | Derive CA or Facility monitoring entities                                      | Category `CA` or `FACILITY`; retains source rows privately for drills                    |
| Loader `load(name)`                                                                      | Obtain memoized normalized dataset                                             | `monitoring`, `portfolio`, `activity`, `sources`, `history`                              |
| Loader `previous()`                                                                      | Load selected previous files and validate comparable snapshots                 | Returns datasets plus independently collected errors                                     |
| Loader `covenantHistory()`                                                               | Read optional historical sheets and controls                                   | Source rows, portfolio rows, snapshot definitions                                        |
| Loader `expand()`                                                                        | Broaden supporting domains for a detail interaction                            | Clears dataset aggregation cache while retaining buffers and parsed sheets               |
| Loader `invalidate(name)`                                                                | Remove a dataset result                                                        | Does not itself replace a workbook attachment or guarantee a network refetch             |
| `credit-data-cache.js`: `CreditDataCache.readBuffer(url)`                                | Same-origin binary transport                                                   | ArrayBuffer consumed by the Excel parser                                                 |
| `CreditDataCache.index`, `select`, `sum`, `verifySources`                                | Index/filter/reconcile normalized data                                         | Preserve the dataset's grain and source controls                                         |
| `credit-snapshots.js`: `CreditSnapshots.validate`, `compare`, `scope`, `covenantHistory` | Current/previous comparisons and compatible historical envelope                | Readiness, dates, reason and prior population                                            |

`CreditDataCache.readJSON` and its older `createLoader` still support legacy test paths. They are not the published workbook workflow. Published logic sets `CREDIT_DATA_FORMAT = 'xlsx'` and forces workbook mode outside demo mode.

The workbook loader has three maps: buffers by filename, parsed sheets by filename/sheet, and combined datasets by name. At most three independent downloads run concurrently. SheetJS uses dense storage; a WeakMap reuses the decoded workbook for the same buffer, and date conversion is cached within a parse. These caches live in browser memory, not across page navigations.

## Page and domain factories

| Module / API                                                              | Responsibility                                                                                                                                                                                                  |
| ------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `credit-dashboard.js`: `CreditHub.validateRows(name, rows, { keysOnly })` | Validate normalized dataset fields and keys. Full sheet checks and combined key checks are distinct.                                                                                                            |
| `CreditHub.mount(root)`                                                   | Own configuration, initial load, filters, navigation, render scheduling, register and export.                                                                                                                   |
| `credit-pal.js`: `CreditPAL(ctx)`                                         | Portfolio, aggregate Trends and Relationship Deep Dive. Returns `overview`, `trends`, `deepdive`, `settings`, `getRows`, `getMethod`, `getAnalysis`, `filterFields`, `filterRows`, `reset`.                     |
| `CreditCovenantAging`                                                     | Shared five-band bucketing, normalization, coming-due calculation and semantic colors.                                                                                                                          |
| `credit-covenants.js`: `CreditCovenantsData`                              | Source-specific covenant/event normalization helpers.                                                                                                                                                           |
| `CreditCovenants(ctx)`                                                    | Covenant KPIs, chart/table definitions, exact supporting cohorts and expanded analyses. Returns `main`, `expanded`, `settings`, `getTableRows`, `getRows`, `getDefinition`, `getMethod`, `detailCols`, `reset`. |
| `credit-covenant-risk.js`: `CreditCovenantRisk`                           | Exact facility linkage, amount coverage and covenant comparison. APIs include `facilityKey`, `facilities`, `amounts`, `comparison`, `delta`, `validateHistory`, `portfolioReconciles`, `exposureComparison`.    |
| `credit-monitoring.js`: `CreditMonitoring(ctx)`                           | Summary, Workload, Activity and category pages. Returns `main`, `expanded`, `getRows`, `getDefinition`, `getMethod`, `reset`.                                                                                   |
| `credit-landing.js`: `CreditHub.mount(root)`                              | Separate landing-only implementation; editorial cards, navigation, FAQ and image fallbacks.                                                                                                                     |

Do not treat `CreditPAL` or an internal `pal_*` field as proof that a feed comes from LPTM. The runtime shares presentation helpers while workbook ownership remains domain-specific.

## Shared interaction APIs

| API                                                        | Use and integration rule                                                                                                                                               |
| ---------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `CreditUI.dialog(options)` / `popover(options)`            | Accessible shared surfaces. Supply `onMount(handle)` to wire content and `onClose(reason, handle)` for close behavior. Handles expose the element and close lifecycle. |
| `CreditUI.enhance(container)` / `destroy(container)`       | Enhance inputs/selects and clean up associated wrappers, observers and popups. Use around content replacement.                                                         |
| `CreditLoadingOverlay.create({ target })`                  | Startup overlay; `show`, `paint`, `wait`, `destroy`. Paint before expensive work so the loading state can be displayed.                                                |
| `CreditWorkspace({ root, nav, esc, filters, reflow })`     | Filter drawer, widget arrangement and chart reflow; returned `apply` runs after rendering.                                                                             |
| `CreditControls` / `CreditIcons`                           | Shared adaptive controls and SVG icons. Use shared icons rather than host font glyphs.                                                                                 |
| `CreditTables.createState()`                               | Table search, column filters, sort and pagination state.                                                                                                               |
| `CreditTables.select(rows, columns, state)`                | Produce the complete filtered/sorted cohort before pagination.                                                                                                         |
| `CreditTables.decorate(...)` / `pagination(...)`           | Bind search/filter/sort controls and Previous / Page n of n / Next.                                                                                                    |
| `CreditTables.bindRows(...)`                               | Associate rendered rows with actual records and dispatch a drill. Never join on formatted cell text.                                                                   |
| `CreditTables.enhanceStatic(root)` / `releaseStatic(root)` | Add table behavior to summary markup and restore it during lifecycle changes.                                                                                          |
| `CreditChartDetails(options)`                              | Expanded analyses, inline drills, metric details, methodology and export scope.                                                                                        |
| `CreditPortfolioJourney(options)`                          | Portfolio hierarchy navigation and related records with exact identity/context matching.                                                                               |
| `CreditAnalysisOverlay` / `CreditDonut`                    | Shared expanded chart layout and donut presentation.                                                                                                                   |
| `CreditSidebar`                                            | Native DC sidebar decoration and refresh. Keep native navigation behavior.                                                                                             |

## Startup and rendering sequence

1. A macro establishes `#credit-ui`, `#credit-hub` and `CREDIT_CONFIG`, then loads helpers/vendor assets in order.
2. `credit-<slug>Page.js` verifies the root and page key and installs the runtime namespaces. It writes `CREDIT_PAGE_BUILD`.
3. `credit-<slug>HTMLPage.js` checks the same build/page and the `data-credit-started` guard, then calls `CreditHub.mount(root)` once.
4. `mount` initializes state: selected tab, region, underwriter ID, team and product; table defaults are page 0 and 10 rows. Supported query parameters restore cross-page filters.
5. `initialize` creates the workbook loader for the page and loads monitoring/source controls for its selected domains. It constructs the toolbar, filter model and content host.
6. It creates page factories, `CreditChartDetails`, `CreditWorkspace` and `CreditPortfolioJourney`, wiring callbacks to the same current state/data.
7. `render` loads previous data and page-specific datasets, including Portfolio history or Covenant detail inputs when needed. It updates filters, source date and record counts, then invokes the appropriate domain renderer.
8. Shared table, UI, control and workspace enhancement runs after content creation. Highcharts instances are tracked for reflow and destruction.

`render(targets)` supports partial widget refreshes. A serial counter ensures a stale asynchronous request cannot commit after a newer filter/reset request. Pending partial targets are combined; a full render takes precedence. Old charts are destroyed only after the winning request reaches its commit boundary. Keep this boundary intact when adding asynchronous work.

## The important callback contracts

`CreditChartDetails` is wired with:

- `prepareSources`: asynchronously load supporting sources before a detail needs them.
- `getCharts`: current chart objects.
- `getRows(id)`: the exact widget source cohort, resolved from Covenant, Monitoring or PAL registries.
- `getCustomDefinition(id)` and `getCustomMethod(id)`: population, title and methodology.
- `renderCustomAnalysis(analysis)`: use Covenant or Monitoring expanded renderer if it owns the widget.
- `getAnalysis`, `getContext`: active filters, page scope and analysis settings.
- `renderRelated`: ask `CreditPortfolioJourney.relatedDetail` for related records.
- `onChartDrill`, `onExpand`: synchronize Portfolio selection/inline state.

Its returned `beforeRender()` clears inline state, closes drawers/drills and restores expanded content before the next render. `apply()` attaches controls after render. `getRows` must return the actual source records, not a reconstruction from chart labels. `exportRows()` and `tableExportRows()` expose the active detailed/filtered cohort to the page's export handler.

`CreditPortfolioJourney` receives `prepareSources`, `getRows`, `getData`, `getSettings`, `getCharts`, `methodology` and `getScope`. Its `reset()` clears inline selection and unwinds the navigation stack. Its exports follow the active journey instead of silently reverting to the full page.

For CCM, `prepareDetailSources` deliberately does not expand unrelated domains. Detail callbacks should show those sources as not loaded and direct the user to the owning dashboard.

## Events and state boundaries

`CreditTables.bindRows` dispatches `credit:table-drill` with `{ rows, label, table, trigger }` unless the caller supplies its own selection callback. `CreditHub` receives it only for tables inside its root and calls `chartDetails.drillTable`. `credit:table-reset` clears associated table drills.

Page filters change the full page population. A local chart/table drill operates on its widget cohort and preserves its breadcrumb and metric. Table search/column filters operate within the current register or drill. Page reset clears relevant page and widget settings and restores the 10-row default; a local table reset must not silently clear unrelated page filters.

Cross-page navigation uses configured native page IDs and carries `credit_region`, `credit_owner_id`, `credit_team_lead`, `credit_product` and, when supported, `credit_drill`. It uses same-origin URLs. A missing page ID produces an explanatory dialog rather than an invented destination.

## Adding a widget

Add the widget to the owning page factory. Define its source cohort, title, methodology, grouping and comparison first. Register its rows in that factory's registry so information, expansion, click-through and export resolve the same population. Use shared card/table/chart helpers, add it to the chart collector, and respect `shouldDraw` for partial renders.

If the widget is a summary table, bind each row/cell to its real cohort. If it is a chart, attach source rows to points rather than mapping back through a label. Use shared number/date formatters and semantic aging colors. Include empty, missing-date, zero-denominator and unavailable-comparison behavior. Extend a targeted test and rebuild all page bundles.

# 07. Installation and deployment configuration

## Native page configuration

Each file in [pages](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/pages/portfolio.html) is a content-only fragment for its own Confluence Data Center HTML macro. Keep one matching dashboard root/configuration per page. Do not concatenate several page bundles into one macro.

The live CCM configuration has this shape:

```js
window.CREDIT_CONFIG = {
  mode: "production",
  dataMode: "workbooks",
  sampleData: false,
  allowSampleData: false,
  spaceKey: "wcs",
  page: "CCM",
  contextPath: "/confluence",
  baseUrl: "/confluence/download/attachments/3845862527/",
  pageIds: window.CREDIT_PAGE_IDS || {},
};
```

The supplied example macros deliberately have `sampleData: true` and `allowSampleData: true`. Change both to false for live data. The workbook no longer carries provenance metadata; the runtime cannot automatically distinguish synthetic and live rows. `sampleData` describes the uploaded source, while `allowSampleData` gates whether that source is permitted.

Load the page registry, UI helper, loading overlay, Highcharts, accessibility module, SheetJS, matching `Page.js`, then matching `HTMLPage.js` in the order shown in the supplied macro. Load the shared stylesheet too. Landing omits chart and Excel libraries and preloads its hero JPEG.

## Stable attachment references

Application files, images and workbooks are stored on attachment page `3845862527`. For example:

```text
/confluence/download/attachments/3845862527/Facility_current.xlsb
/confluence/download/attachments/3845862527/CCM_current.xlsx
/confluence/download/attachments/3845862527/credit-ccmPage.js
```

These are relative-to-origin URLs using the viewer's Confluence session. Keep exact case, underscores and extensions. The runtime does not search for alternative filenames or the latest dated name. Reupload a new version of the same attachment name; do not rename a weekly file to `CCM_2026_12_03.xlsx` without changing the contract and rebuilding.

If the attachment host or context path changes, update the macro/build configuration and page registry where appropriate. Updating a display title does not update the attachment URL. Default references do not use version query parameters or content hashes.

## Initial application installation

1. Upload the shared runtime assets and matched per-page logic/renderer attachments from the verified release.
2. Upload the required current workbooks and any previous/history files needed for the intended pages. Start from the example schemas, replacing synthetic rows with your prepared values.
3. Paste each matching fragment into its native page's HTML macro, set live/sample configuration deliberately, and confirm the native page IDs in `credit-pages.js`.
4. If requested, install `Space_Navigation.html` once in the existing space header/include. Attaching that HTML alone does not execute it.
5. Open each page as an ordinary intended viewer. Confirm attachment permissions, source dates, key totals, tables, comparisons and detail access.

Native Confluence permissions remain authoritative. There is no separate dashboard entitlement setup. Do not add a service account token to browser JavaScript.

## Weekly refresh

For each domain being refreshed:

1. Prepare the new current export using the same workbook filename, worksheet and headers. Publish values, not formulas. Include that source's own `Report_Date`.
2. Preserve the intended earlier snapshot as the corresponding `_previous` workbook. A previous file can be omitted if comparison is unavailable; do not relabel an unrelated snapshot as the previous period.
3. Validate populated types, same-source dates, identifiers and business totals upstream and with the workbook checks. Different domains may legitimately have different report dates.
4. Upload previous and current files as new attachment versions, completing the refresh before directing users to reload. Facility has only `Data`; no additional CA/Maturity tabs need updating.
5. Update `Portfolio_Aggregated_History.xlsx` when adding the consolidated trend period. Update optional `Covenants_History.xlsx` only when maintaining its historical records/controls.
6. Reload the dashboards and reconcile the displayed source dates and totals to the export. An already-loaded page retains its in-memory snapshot until reload.

Do not upload `credit-manifest.json`, `credit-previous.json`, Sources or Documents workbooks. There is no "manifest last" step. There are no Metadata tabs, release IDs or manually entered row counts in ordinary current/previous workbooks.

## Limits of a weekly update

Multiple attachment uploads are **not atomic**. A visitor during replacement may receive files from different upload moments. Independent source dates are allowed, and without release metadata the app cannot certify that all same-date uploads belong to one complete business release. Source/key/type checks and comparison eligibility do not solve that coordination problem. Complete the uploads together operationally and reconcile after refresh.

Previous snapshots are used per domain. Covenant exposure comparisons additionally need compatible Facility snapshots. Missing/different-date matches should show unavailable exposure rather than fabricate it. Historical aggregate rows cannot fill that gap.

## Images, fonts and version troubleshooting

The published landing assets are JPEG attachments: `lending-analytics-hero.jpg`, `lending-portfolio.jpg`, `lending-underwriting.jpg` and `lending-monitoring.jpg`. Keep these names synchronized with the landing macro/bundle. The hero is preloaded; other image loading still depends on transfer and decoding, so "instant" loading is not guaranteed.

Host fonts are inherited. Check the Confluence space stylesheet and font attachment access if typography differs from local preview. The dashboard's own CSS cannot make an unavailable font file load successfully.

A JSON 404 in the current Excel deployment indicates stale or mismatched logic/macros, or execution of a legacy path. Replace the matched application attachments and macros; do not create a dummy JSON file. A build mismatch message means the logic/renderer pair is from different builds. See [troubleshooting](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/readme/troubleshooting.md).

# 08. Procedure: refresh weekly Excel data

## Inputs and result

Inputs are prepared current exports, the intended earlier snapshots and access to the configured attachment host. The result is a set of stable-name attachments whose displayed report dates and totals reconcile to the producer's records. Different domains may legitimately report on different dates. This procedure does not create an atomic multi-file release.

## Step 1: identify the changed domains

List the files being refreshed and each file's Report_Date. Facility supplies Portfolio plus derived CA and Facility obligations. Covenants and Activity come from their separate Covenant feeds. CCM, Insurances and Appraisals own their own data and dates. Update consolidated history only when adding or correcting a historical aggregate period.

## Step 2: preserve the comparison snapshot

Retain the intended earlier version of each changed source as its \_previous file. Do not overwrite the previous snapshot with the new current data. Do not assume the previous date must be the previous weekday: it is the earlier supplied report date for that domain. If a valid previous file is unavailable, keep the comparison unavailable rather than generating an estimated delta.

## Step 3: prepare the worksheets

Use the exact stable filenames and the current header schema. Ordinary sources have one Data sheet. Facility is XLSB; other domain sources are XLSX. Keep all contracted columns, use prepared scalar values, retain text identifiers and leading zeros, and encode applicable flags as Yes/No text. Blank cells are allowed. Do not add Metadata, Sources or document-register workbooks. Do not add separate CA or Maturity sheets.

## Step 4: validate before uploading

Reconcile source row counts and business totals outside the dashboard. Check header presence, duplicate/unknown columns, populated numeric/date/text types and report-date consistency within each snapshot. Confirm each attachment is below 10,000,000 bytes. There may be multiple dates in aggregate or historical files, but an ordinary current/previous source sheet has one populated Report_Date.

## Step 5: replace attachment versions

Upload to the configured host using each exact contracted filename, replacing the attachment version rather than creating a dated filename. Finish the previous/current changes and any intended history updates before asking users to reload. No credit-manifest.json upload or manifest-last operation exists in this deployment.

## Step 6: reconcile after reload

Open the owning dashboard as an intended viewer, reload and inspect the source date, record count, key metrics and comparison label. CCM must load its own files without needing Facility. For CA and Facility pages, reconcile the derived entity population, not raw Facility row count. For Covenant exposures, check same-date Facility matching separately from Covenant row loading.

## Step 7: record the refresh

Record the exact filenames, source dates, prior dates, attachment versions if available, totals checked, exceptions and completion time. Retain previous attachment versions according to the existing operating process. An already-open browser page may still hold its earlier in-memory data until reload.

## Example: independent report dates

An illustrative refresh might use Facility Report_Date 2026-12-03, Covenants Report_Date 2026-12-02 and CCM Report_Date 2026-12-01. These source dates are permitted. Covenant counts still load. Exact Covenant-to-Facility exposure linkage can be unavailable because the snapshots do not match. Do not change a real Report_Date merely to make exposure linkage appear complete.

## Exception handling

A malformed populated value should be corrected in the export or mapping, not replaced with zero. A missing display name should remain empty or a dash. If only a previous file is missing, verify valid current content still works and that comparisons show unavailable. If a wrong attachment was uploaded, follow the controlled restoration procedure rather than altering IDs/dates to fit the wrong file.

# 09. Procedure: implement a dashboard change

## Step 1: define the behavior

Write the requested change as a concrete trigger and expected result. Identify the page, widget, active filters, source cohort, data grain and comparison period. For a calculation, define numerator, denominator, exclusions, null behavior and zero-denominator behavior. A chart type change must not silently change the population.

## Step 2: reproduce with a small synthetic case

Use the same headers and edge cases as the real issue, but no production records. Include missing identifiers/names, blank dates, duplicate display names, inconsistent supplied values where relevant, and current/previous examples. For rankings, include more groups than the visible limit. Record the observed baseline before editing.

## Step 3: change the owning layer

- For a header, alias or encoding, edit the workbook contract and its producer-facing template.
- For typed parsing, edit credit-excel.js. Numeric conversion must consume the entire value; never apply it to identifier columns.
- For filenames, source scoping or CA/Facility derivation, edit credit-workbooks.js. Preserve page isolation and shared parsing.
- For a chart or KPI, edit credit-pal.js, credit-covenants.js or credit-monitoring.js according to ownership.
- For shared tables, overlays, filters or drills, edit the shared helper and test multiple consuming pages.
- For host CSS, edit the shared source styles and inspect the actual Confluence DOM. Do not use global resets that change unrelated native controls.

## Step 4: maintain the interaction contract

Register each widget's exact source records and methodology. Bind chart points and summary table cells to real cohorts, not displayed labels. Preserve the difference between global filters, local widget drills and table filters. Keep previous comparisons on compatible sources and the selected current ranking keys. Expanded views and exports must resolve the same population.

## Step 5: rebuild and verify

Run the targeted regression, npm run build and the full suite for a substantive shared change. Format application JavaScript using the maintained build settings. Review generated diffs across every page pair. For a visual change, inspect main/expanded views, narrow widths, keyboard focus, scrolling and host styles in a real browser.

## Step 6: package and document

Regenerate the Data Guide and examples when changing columns, and update the per-page developer guide. Package the matched runtime and source archive. Document what changed, why, data assumptions, tests actually run and limits of the evidence. Keep live data out of package samples and Git.

## Worked change patterns

**Adding a field:** add the public header/internal mapping/type, retain current/previous parity, update the upstream export, regenerate the embedded contract and guide, then explicitly consume the field in a widget. The parser rejects unsupported headers; adding a spreadsheet column alone is insufficient.

**Adding a chart:** define source cohort and comparison, register getRows/getMethod, attach exact rows to each point, include the chart in lifecycle tracking, and preserve partial-render rules. Test blank/zero/unavailable cases and export parity.

**Changing a top-ten chart:** rank current data by the intended exact identifier, apply deterministic tie-breaks and compare the same selected IDs in previous data. Keep full page KPIs and source register outside the top-ten slice.

**Changing a date mapping:** distinguish due_date from effective_due_date. For CCM, the current approval chart reads Effective_Due_Date, not an automatic fallback from Next_CCM_Approval_Date. A new fallback is a business-rule change that needs an explicit rule and tests.

# 10. Lending Analytics landing

## Entry points

| Item                                       | Value                                                                                                                                                                                 |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Configuration page key                     | `lendingAnalytics`                                                                                                                                                                    |
| Native macro                               | [lendinganalytics.html](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/pages/lendinganalytics.html)                                 |
| Generated logic                            | [credit-lendinganalyticsPage.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/credit-lendinganalyticsPage.js)         |
| Generated renderer                         | [credit-lendinganalyticsHTMLPage.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/credit-lendinganalyticsHTMLPage.js) |
| Editable module(s), in development archive | `credit-landing.js`                                                                                                                                                                   |
| Render/derivation entry                    | `CreditHub.mount(root)`                                                                                                                                                               |

## Excel dependencies

No Excel files. The landing bundle does not invoke the workbook loader.

## Purpose and content

This is the parent page for the 11 native dashboards. It renders the editorial introduction, hero image, three subject cards, explicit links to dashboards and an FAQ. It is navigation content, not a financial snapshot; it has no report-date KPI or previous-file comparison.

The native page ID is `3782729579`. Shared `credit-pages.js` resolves destinations. Links must remain separate for cards with multiple destinations so a user can choose the intended dashboard. The native Confluence sidebar supplies page-tree navigation.

## Assets and lifecycle

The published images are `lending-analytics-hero.jpg`, `lending-portfolio.jpg`, `lending-underwriting.jpg` and `lending-monitoring.jpg`. The macro preloads the hero at high priority. Missing image handlers hide the affected figure while retaining copy and navigation. The FAQ uses buttons with expanded state and inert/hidden answer panels.

The generated landing Page.js contains the sidebar adapter and `credit-landing.js`; it does not include the full dashboard logic. The matching HTMLPage.js still checks its build/page before mounting. Shared UI enhancement and sidebar refresh run after the content is inserted; the loading overlay is destroyed in `finally`.

## Making a change

Edit landing copy, card definitions or FAQ in the shared landing source. Update the image attachment name and preload reference together when changing a hero. Rebuild the landing pair and macro; changes to shared CSS/UI may affect all dashboards. A weekly workbook refresh does not require changing this macro.

## Verification cases

Open every dashboard link, collapse/expand the native sidebar, use the FAQ with keyboard controls and test a missing image. Confirm no workbook requests originate from the landing and that failed imagery does not remove navigation. Local image speed does not establish live attachment speed.

**Local checks:** `node tools/test_landing_startup.cjs`; `node tools/test_all_pages.cjs`. Run from the complete development workspace.

# 11. Portfolio Overview

## Entry points

| Item                                       | Value                                                                                                                                                                   |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Configuration page key                     | `portfolio`                                                                                                                                                             |
| Native macro                               | [portfolio.html](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/pages/portfolio.html)                                 |
| Generated logic                            | [credit-portfolioPage.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/credit-portfolioPage.js)         |
| Generated renderer                         | [credit-portfolioHTMLPage.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/credit-portfolioHTMLPage.js) |
| Editable module(s), in development archive | `credit-pal.js`                                                                                                                                                         |
| Render/derivation entry                    | `CreditPAL(ctx).overview(rows)`                                                                                                                                         |

## Excel dependencies

Facility_current.xlsb and Facility_previous.xlsb provide portfolio measures. Covenants, CCM, Insurances and Appraisals current/previous provide monitoring populations; CA and Facility obligations are derived from Facility Data. Portfolio_Aggregated_History.xlsx supplies the embedded Trends section. Supporting journeys can later request Activity/history.

## Purpose and source grain

Portfolio combines facility exposures, prepared eligibility flags, monitoring priorities and consolidated history. Facility `Data` follows the LPTM-oriented schema. Domain monitoring records retain their own grain and report dates; do not sum their repeated facility amounts into Portfolio totals. See the [Facility dictionary](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/readme/data/facility.md).

## Metrics and widgets

| Widget                                 | Calculation/population                                                                                                           |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Total facility amount                  | Sum `tfa` mapped from `Fac_Amount` in the selected Facility rows                                                                 |
| Outstanding                            | Sum supplied `total_os`                                                                                                          |
| Unused commitment / unused uncommitted | Sum the corresponding prepared balance fields                                                                                    |
| Portfolio coverage                     | Distinct Facility IDs, distinct Relationship IDs, distinct relationships flagged CA expired, distinct facilities flagged expired |
| CAs & Facilities Expiring              | Prepared eligible expiry-month populations for reporting month plus next two months                                              |
| New Facilities Approved                | Prepared period approval fields; methodology identifies first approval and relevant regions                                      |
| New deals                              | Prepared current/prior period flags, distinct facilities and TFA; compact product rows support more than ten programs            |
| Deals Pending Closure                  | Prepared pending-period flags and approval-age bands; table counts and TFA                                                       |
| Top Relationships & ROTCE              | Rank relationships by selected exposure measure; show supplied ROTCE markers with the 12% target                                 |
| Monitoring priorities                  | One bubble per monitoring domain; X = actions, Y = critical actions, area proportional to action/upcoming population             |
| Trend Analysis by Region & Product     | Consolidated history with recent dates and period growth; see the separate Trends guide                                          |

Coverage is below the main KPI cards in a shared segmented stats container. `snapshot(rows)` defines its four cohorts and variance presentation. Coverage comparisons use a valid previous Facility snapshot with the same active scope. They do not use aggregate history.

`priorityBubbles` renders Highcharts scatter points with explicit radii (`42 × sqrt(domain population / largest population)`) to achieve proportional area without a separate bubble module. Upcoming excludes records already counted as actions. Overlapping domains retain exact source records and a shared overlap label; do not add arbitrary jitter that changes the meaning of the axes.

`newDealList` builds the compact product comparison view. Product values are data-driven; do not hardcode the sample's four products or use a different bar scale for every row. Period selectors are short choices and intentionally do not need a search input.

## Prepared fields and methodology

Many eligibility flags are supplied in Facility, such as `New_Deal_Year_To_Date`, `Facility_Approved_Year_To_Date`, `Pending_Closure_Year_To_Date`, `Eligible_CA_Expired` and SBL spread fields. They map to legacy internal `pal_*` fields. The display is not a substitute for upstream preparation of those flags. Follow the dictionary and the widget's `getMethod` definition when changing a calculation.

ROTCE is not additive. The ranked relationship view takes a supplied numeric value from its rows; inconsistent relationship values/periods need upstream reconciliation. It hides the secondary top percentage axis while keeping markers, tooltip values and target.

## State, data view and interactions

Shared page filters cover region, underwriter, team and product. `CreditPAL.settings` adds management, subprogram, PSE/commitment, facility type, ranking and period selectors. `filterFields` and `filterRows` integrate them with the shared drawer. `getRows`, `getMethod` and `getAnalysis` expose exact cohorts for expansion and methodology.

The Charts/Data switch is owned by CreditHub. Data can show facilities, linked monitoring records, or selected records after a chart drill. Unmatched selected rows remain available instead of disappearing. `CreditPortfolioJourney` handles deeper supporting navigation; table and export scope must follow that selection.

## Verification cases

Reconcile each monetary KPI to the same filtered source rows. Check coverage uniqueness and expiration flags; zero prior values; missing previous files; blank IDs; more than ten product programs; coincident priority bubbles; same-name/different-ID relationships; cross-domain date mismatches; and Charts/Data/export cohort parity.

**Local checks:** `node tools/test_pal_analysis.cjs`; `node tools/test_portfolio_view.cjs`; `node tools/test_portfolio_journey.cjs`; `node tools/test_domain_workbooks.cjs`. Run from the complete development workspace.

# 12. Underwriter Summary

## Entry points

| Item                                       | Value                                                                                                                                                                 |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Configuration page key                     | `overview`                                                                                                                                                            |
| Native macro                               | [overview.html](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/pages/overview.html)                                 |
| Generated logic                            | [credit-overviewPage.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/credit-overviewPage.js)         |
| Generated renderer                         | [credit-overviewHTMLPage.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/credit-overviewHTMLPage.js) |
| Editable module(s), in development archive | `credit-monitoring.js`                                                                                                                                                |
| Render/derivation entry                    | `CreditMonitoring(ctx).main("overview", rows)`                                                                                                                        |

## Excel dependencies

Facility_current/previous.xlsb plus Covenants, CCM, Insurances and Appraisals current/previous. Facility derives CA and Facility monitoring rows. Activity is not a headline obligation input.

## Purpose and population

This page is a cross-domain action summary. Its input is the combined `monitoring` dataset after global filters. A row is actionable only when `action_required === true`. Domain counts refer to source obligations/associations, not unique relationships or a sum of balances.

The six headline cards are Past due covenants, CA actions, Past due facilities, Open CCMs, Insurance issues and Past due appraisals. In this shared renderer, each card selects its category and the action flag. Titles are presentation labels: the rule is not a second universal status/date calculation. CA and Facility action flags are derived; the other feeds supply them.

## Widgets

| Widget                            | Population and grouping                                                               |
| --------------------------------- | ------------------------------------------------------------------------------------- |
| Action distribution               | All actionable rows by monitoring category                                            |
| Underwriter & specialist workload | Current top eight underwriter IDs by actionable count, then displayed/grouped by name |
| Regional distribution             | Actionable rows by source Region                                                      |
| Critical items by category        | Actionable rows also carrying Critical, grouped by category                           |
| Action register                   | Source records with identifier, domain, assignment and due/status context             |

The top-eight selection is specific to Summary. It is not the top-ten Workload implementation. Its name grouping can merge selected IDs with the same display name, a current behavior to understand before changing it.

## Comparisons and filters

`CreditSnapshots.compare` receives the monitoring domains and active filters. Each domain supplies its own report date and previous file; coverage must be compatible before a combined change is presented. A missing comparison is unavailable rather than an estimated change.

Global filters use `owner_id`, region, team and product. A chart click opens that exact action/critical/category cohort. Supporting record preparation can broaden source loading on detail interaction; this page is intentionally cross-domain.

## Developer entry points

The `main` branch constructs KPI `specs`, chart plans and the register. `define`, `metric` and `card` register methodology and cohorts; `draw` attaches source records to Highcharts points; `expanded` builds the shared detailed analysis. Use these paths for new widgets so information buttons, drill and export agree.

## Verification cases

Check action flags separately from lifecycle statuses, distinguish Critical from all actions, verify combined totals equal the domain counts under the same filters, and test incomplete previous coverage. Keep the selected top-eight IDs stable for the prior comparison. Test a blank assignment and duplicate display names without inventing identities.

**Local checks:** `node tools/test_domain_pages.cjs`; `node tools/test_snapshots.cjs`; `node tools/test_domain_workbooks.cjs`. Run from the complete development workspace.

# 13. Underwriter Workload

## Entry points

| Item                                       | Value                                                                                                                                                                 |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Configuration page key                     | `workload`                                                                                                                                                            |
| Native macro                               | [workload.html](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/pages/workload.html)                                 |
| Generated logic                            | [credit-workloadPage.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/credit-workloadPage.js)         |
| Generated renderer                         | [credit-workloadHTMLPage.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/credit-workloadHTMLPage.js) |
| Editable module(s), in development archive | `credit-monitoring.js`                                                                                                                                                |
| Render/derivation entry                    | `CreditMonitoring(ctx).main("workload", rows)`                                                                                                                        |

## Excel dependencies

Facility current/previous for derived CA/Facility, plus Covenants, CCM, Insurances and Appraisals current/previous for their action queues.

## Purpose and metrics

This page measures actionable obligations by accountable underwriter. It is a workload count, not staff utilization, effort hours, capacity or productivity. Events from Activity are not mixed into its obligation denominator.

| KPI                     | Rule                                                                    |
| ----------------------- | ----------------------------------------------------------------------- |
| Actionable items        | Count rows with Action_Required = Yes                                   |
| Active underwriters     | Distinct nonempty Underwriter_ID among action rows                      |
| Average per underwriter | Action count divided by that distinct ID count; unavailable with no IDs |
| Critical actions        | Action rows also marked Critical = Yes                                  |

Unassigned actions remain in the numerator. Consequently the average can include work without an assigned ID; it must not be interpreted as measured effort per named employee.

## Top ten and stacked charts

`ownerKey` groups by exact underwriter ID, with one separate unassigned group for missing IDs. `ownerPoints` ranks current count descending, then display name and ID for ties. The Workload chart takes the first ten groups; the prior cohort uses those same keys. An unassigned group can occupy a top-ten position. All records remain in KPI totals and the source register.

Workload by Underwriter has **one horizontal stacked bar per selected group**. Blue Other actions and red Critical are mutually exclusive. Segment counts appear inside bars and sum to the total; a critical action must not appear in both segments.

Action priorities by monitoring area similarly has one stacked column per category. Its summary strip shows total actions, critical actions, other actions and monitoring-area count across the full filtered action population. This is independent of the top-ten chart. The insight ranks areas by critical action count and reports ties and share of all critical work.

Regional workload shows action share; Team workload movement compares action counts by team; Action aging groups positive Days_Past_Due into the five bands with unknown/nonpositive aging separate.

## Functions and state

The `workload` branch in `main` defines the selected owner cohort, `risk` segmentation and all plans. `prioritySeries` builds mutually exclusive action segments. `expanded` preserves top-ten/stacked behavior for the appropriate detail chart. `getRows` supplies exact cohorts for table and export, rather than only the names shown on the axis.

Global filters affect rankings and totals before slicing the top ten. Left-aligned category labels share the same gutter. Do not slice the underlying register or KPI dataset simply to keep the chart small.

## Verification cases

Use at least 12 underwriters, tied counts, duplicate names on different IDs and missing IDs. Verify segment sums, top-ten order, same-ID previous comparison, and full-register totals. Test a current critical flag with no age, zero underwriters and incomplete previous domains.

**Local checks:** `node tools/test_monitoring_presentation.cjs`; `node tools/test_domain_pages.cjs`; `node tools/test_snapshots.cjs`. Run from the complete development workspace.

# 14. Relationship Deep Dive

## Entry points

| Item                                       | Value                                                                                                                                                                 |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Configuration page key                     | `deepdive`                                                                                                                                                            |
| Native macro                               | [deepdive.html](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/pages/deepdive.html)                                 |
| Generated logic                            | [credit-deepdivePage.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/credit-deepdivePage.js)         |
| Generated renderer                         | [credit-deepdiveHTMLPage.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/credit-deepdiveHTMLPage.js) |
| Editable module(s), in development archive | `credit-pal.js`                                                                                                                                                       |
| Render/derivation entry                    | `CreditPAL(ctx).deepdive(rows)`                                                                                                                                       |

## Excel dependencies

Facility_current/previous.xlsb supplies the relationship exposure. Covenants, CCM, Insurances and Appraisals supply related monitoring; Facility also derives CA/Maturity. Related detail preparation can load optional supporting domains.

## Selection and identity

The page starts with a searchable relationship selector built from Facility `relationship_id` values in scope. It retains IDs in selector labels to distinguish relationships whose display name is missing or duplicated. Selecting a relationship filters Facility rows by exact Relationship_ID, and the monitoring population by that same selected ID.

A blank display name renders a dash in the banner, not an invented relationship name. The selector and separate ID display are identifiers, not replacement business names. If a global filter removes the selected ID, selection is cleared.

## Metrics and content

Headline metrics are TFA, OSUC, Outstanding, facility count and ROTCE. Facility count uses composite region + relationship + facility tuples in this view. Monetary comparisons select the same relationship from a compatible prior Facility snapshot.

ROTCE is shown only when the selected rows have one distinct numeric supplied value; multiple values produce an unavailable metric with a mixed-values note. This differs from the ranked Portfolio chart's first-supplied-value behavior and should remain explicit.

Exposure by Region compares TFA and OSUC and lists source assignments. Exposure by Product groups TFA. Monitoring indicators include expired CAs, expired facilities, past-due Covenants and CCM status information using their specific flags/statuses. Facility and related monitoring tables provide source identifiers and supporting details.

## State and hooks

`CreditPAL.settings.relationship` stores the selected ID; `deepTab` stores the local record view. Selection resets the table and triggers `ctx.render()`. `CreditSnapshots.compare` supplies Facility comparison readiness. `CreditPortfolioJourney.relatedDetail` resolves deeper records, using identifiers and context rather than matching display labels.

Page-level relationship selection and local drills are different scopes. Back/close should restore the relationship context. Export should reflect the current detailed/table scope, not every relationship in the workbook.

## Data considerations

Domain files can carry different dates; a relationship-level monitoring listing is not proof that its exposures can be joined to the current Facility amount. Exact exposure helpers enforce date/key/CA compatibility. Keep missing or ambiguous links visible. Never attach a balance to a record solely because the relationship name looks similar.

## Verification cases

Test selecting, clearing and filtering out a relationship; same-name different IDs; a blank label; inconsistent ROTCE values; missing prior Facility; cross-region facilities; unmatched monitoring; and related-view export after back/reset.

**Local checks:** `node tools/test_pal_analysis.cjs`; `node tools/test_portfolio_journey.cjs`; `node tools/test_domain_pages.cjs`. Run from the complete development workspace.

# 15. Covenants

## Entry points

| Item                                       | Value                                                                                                                                                                   |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Configuration page key                     | `COVENANTS`                                                                                                                                                             |
| Native macro                               | [covenants.html](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/pages/covenants.html)                                 |
| Generated logic                            | [credit-covenantsPage.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/credit-covenantsPage.js)         |
| Generated renderer                         | [credit-covenantsHTMLPage.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/credit-covenantsHTMLPage.js) |
| Editable module(s), in development archive | `credit-covenants.js`                                                                                                                                                   |
| Render/derivation entry                    | `CreditCovenants(ctx).main(rows, activity)`                                                                                                                             |

## Excel dependencies

Covenants_current/previous.xlsx owns covenant obligations and report dates. Activity_current/previous.xlsx supplies event analysis. Facility_current/previous.xlsb supports exact exposure links. Covenants_History.xlsx is optional historical supporting data.

## Source ownership and population

Covenants and Activity originate from their own Covenant reporting feeds, not LPTM. The Covenant renderer normalizes source rows through `CreditCovenantsData`. Its primary grain is a source covenant association. The same Covenant_ID may have several facility/source associations; do not label a source-row count as a unique covenant-number count.

The four headline cohorts are active source associations (past due plus coming due), past-due Action Needed, coming-due associations and distinct nonempty relationship IDs across the filtered file. The Past Due / Coming Due selector changes the aging analysis and corresponding details.

## Aging and regional tables

`CreditCovenantAging` normalizes exact source bands, falling back to compatible days/dates when needed. The fixed presentation is:

| Band                | Color   |
| ------------------- | ------- |
| 1-30                | #00875A |
| 31-45               | #57A773 |
| 46-60               | #E9B949 |
| 61-90               | #D97706 |
| >90                 | #D92D20 |
| Missing/unavailable | #98A2B3 |

Today is included in the first coming-due band. Unknown aging remains separate. These colors apply to main and expanded views; they must not be assigned by series position.

Aging Severity by Region is a **summary table**, matching the Activity by Region treatment. `severityTable(id, rows, status)` builds Region, aging-band columns, optional missing aging and Total. Main widget ID is `cov-severity`; expanded analyses also reuse this helper. Each row/cell retains its exact source cohort for a drill. Totals include missing aging when present.

The separate Past/Coming Due Covenants by Region table also includes Population: all supplied covenant rows in the region. Its aging and Total columns use only the selected status. Those two denominators deliberately differ.

## Activity and facility risk

Activity by Region uses Maker Date event months, the last three present in the selected event type and scope. NAM/LATAM roll up to Americas in this activity view. Latest change compares consecutive months; an incomplete current month uses the same elapsed day in the prior month, clamped to month end. This is not a clearance rate or daily movement.

Facility Covenant Risk deduplicates region + relationship + facility keys and assigns the highest observed state: over 90 past due, other past due, coming due only, other. `CreditCovenantRisk.facilities` links only compatible same-date Facility records with consistent CA context. `amounts` and `exposureComparison` avoid repeating balances across covenant associations. Unmatched and ambiguous links remain visible in the Risk Watchlist and details.

## Details and comparisons

The detail modes include source covenant-facility links, relationship/underwriter groups, covenant records and all source records. `getTableRows`, `getRows`, `getDefinition` and `getMethod` supply the correct population. `wireTableDrills` binds actual records; displayed table text is not a join key.

KPI comparisons use the supplied previous Covenant file via `CreditSnapshots`/`CreditCovenantRisk`, not consolidated history. Exposure deltas additionally require compatible previous Facility linkage. Optional Covenant history does not silently replace a missing previous snapshot.

## Verification cases

Test all five aging boundaries, missing age, source-band precedence, past/coming toggles, regional cell drills and table totals. Include repeated covenant associations, a mismatched report date, conflicting CA links, missing facility keys and duplicate exposure candidates. Verify an incomplete activity month and main/expanded table parity.

# 16. Covenants Activity

## Entry points

| Item                                       | Value                                                                                                                                                                 |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Configuration page key                     | `activity`                                                                                                                                                            |
| Native macro                               | [activity.html](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/pages/activity.html)                                 |
| Generated logic                            | [credit-activityPage.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/credit-activityPage.js)         |
| Generated renderer                         | [credit-activityHTMLPage.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/credit-activityHTMLPage.js) |
| Editable module(s), in development archive | `credit-monitoring.js`                                                                                                                                                |
| Render/derivation entry                    | `CreditMonitoring(ctx).main("activity", rows)`                                                                                                                        |

## Excel dependencies

Activity_current.xlsx and Activity_previous.xlsx, Data sheets. Other domain files are deferred until a supporting interaction needs them.

## Event source and fields

This feed comes from the Covenant activity reporting process, not Facility/LPTM. The leading field is `Maker_Date`, mapped to `event_date`; `Report_Date` is the snapshot reporting date. They answer different questions. `Event_ID`, Covenant_ID, Relationship_ID, Underwriter_ID, the source event/compliance field and Month preserve event identity and grouping. See the [Activity dictionary](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/readme/data/activity.md), especially the compliance/event encoding.

Rows represent events. Repeated changes to one covenant can legitimately produce several events; do not deduplicate them by Covenant_ID or compare event totals to the outstanding Covenant backlog as if they were the same population.

## Metrics and charts

Headline cards count Deferred, Waived and Deleted events, plus distinct relationship IDs. Covenant activity by month groups events by month and event type; Activity mix groups the supplied event types. Regional activity by month splits events by source region. The latter and Activity by underwriter use equal-width chart cards.

Activity by underwriter shows the top ten **current event counts by exact Underwriter_ID**. `ownerKey`, `ownerPoints` and `addTopUnderwriters` perform selection with count, name and ID tie-breaking. Blank IDs form one unassigned group; same-name IDs stay separate. Prior comparisons use the same selected keys. Page totals and the activity register retain all underwriters.

## Dates and comparisons

Current/previous comparisons use Activity's own Report_Date and source controls, not Facility's report date. Maker dates position events in time. Keep that separate from the Covenant page's selected three-month activity table, whose Latest change uses the elapsed-month rule. The same input can support different documented comparisons without changing its grain.

Undated/missing values remain unavailable; do not manufacture a Maker_Date or underwriter just to fill a chart. The source contract validates populated event types and scalar values.

## Functions and interactions

CreditHub loads `activity`, applies the page filter model and calls the shared Monitoring factory's activity branch. Chart plans carry their source rows, and `getRows` exposes them to shared details/export. The Activity-specific expanded view uses the same current top-ten selection for the underwriter chart. Register columns include covenant number, relationship, activity, maker date, underwriter and region; supporting views can expose additional source fields.

## Verification cases

Use more than ten IDs, duplicate names, missing IDs and tied counts. Test repeated events on one covenant, dates crossing month/year boundaries, an unavailable previous file, invalid supplied event codes, filter/reset and export matching the selected chart cohort.

**Local checks:** `node tools/test_monitoring_presentation.cjs`; `node tools/test_domain_pages.cjs`; `node tools/test_domain_workbooks.cjs`. Run from the complete development workspace.

# 17. CCM

## Entry points

| Item                                       | Value                                                                                                                                                       |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Configuration page key                     | `CCM`                                                                                                                                                       |
| Native macro                               | [ccm.html](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/pages/ccm.html)                                 |
| Generated logic                            | [credit-ccmPage.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/credit-ccmPage.js)         |
| Generated renderer                         | [credit-ccmHTMLPage.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/credit-ccmHTMLPage.js) |
| Editable module(s), in development archive | `credit-monitoring.js`                                                                                                                                      |
| Render/derivation entry                    | `CreditMonitoring(ctx).main("CCM", rows)`                                                                                                                   |

## Excel dependencies

CCM_current.xlsx and CCM_previous.xlsx only, both Data. This isolation includes charts and supporting CCM details; other domains are not loaded by expand/drill.

## Key fields and actual chart inputs

| Input                         | Meaning in this page                                                                           |
| ----------------------------- | ---------------------------------------------------------------------------------------------- |
| Report_Date                   | CCM source snapshot date, independent of Facility                                              |
| Region                        | Region grouping                                                                                |
| Relationship_ID / Client_Name | Exact client identity and optional display name                                                |
| Classification                | Supplied classification; internal `classification`                                             |
| Underwriter / Underwriter_ID  | Display assignment and exact identifier                                                        |
| Action_Required               | Yes selects the open/action cohort used by most charts                                         |
| Next_CCM_Approval_Date        | Mapped to internal `due_date`                                                                  |
| Effective_Due_Date            | Mapped to `effective_due_date`; used by the approval calendar and displayed Approval due field |
| CCM_Status                    | Separate CCM status dimension; not a replacement for Action_Required                           |

The complete schema is in the [CCM dictionary](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/readme/data/ccm.md). The common extension columns are required headers even when their values are blank.

## Metrics and widgets

Open CCMs counts Action_Required=Yes. Substandard counts the exact classification `SUBSTANDARD` in that action cohort; Special mention uses `SPECIAL_MENTION`. Relationships counts distinct relationship IDs across all supplied CCM records.

Classification by region groups action rows by Region and splits them by supplied Classification, with side-by-side bars. Credit classification uses **all** CCM rows. Underwriter queue groups action rows by `owner_name`; it is not the exact-ID/top-ten implementation used by Workload. Duplicate names may merge here.

Approval due calendar groups action rows by `effective_due_date` and renders a curved filled area chart with calendar-proportional date spacing. It shares a 50/50 row with the Underwriter queue. Undated rows remain in supporting records and an explicit undated drill; missing dates are not placed on invented time points.

## Current date-field limitation

There is no automatic fallback from Next_CCM_Approval_Date to Effective_Due_Date. Populating only the former does not populate the current calendar's X values. Similarly, setting CCM_Status to OPEN does not make Action_Required true. These are current implementation facts, not instructions to fabricate data. If the intended feed should derive one from another, implement that mapping explicitly and test it.

## Comparison and isolation

Previous data comes only from CCM_previous.xlsx and is compared using CCM source dates/coverage. `prepareDetailSources` intentionally keeps this page isolated; a related-domain section can say it is not loaded and direct the user to the owning dashboard. Never add Facility as a startup prerequisite to obtain a CCM report date.

## Verification cases

Test each chart with Action_Required Yes/No/blank independently of CCM_Status; distinguish SUBSTANDARD from longer classification codes; compare missing Effective_Due_Date with a populated Next_CCM_Approval_Date; inspect duplicate display names; and assert no other workbook requests occur when opening details.

**Local checks:** `node tools/test_monitoring_presentation.cjs`; `node tools/test_domain_workbooks.cjs`; `node tools/test_domain_pages.cjs`. Run from the complete development workspace.

# 18. CA Expiration

## Entry points

| Item                                       | Value                                                                                                                                                     |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Configuration page key                     | `CA`                                                                                                                                                      |
| Native macro                               | [ca.html](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/pages/ca.html)                                 |
| Generated logic                            | [credit-caPage.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/credit-caPage.js)         |
| Generated renderer                         | [credit-caHTMLPage.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/credit-caHTMLPage.js) |
| Editable module(s), in development archive | `credit-workbooks.js and credit-monitoring.js`                                                                                                            |
| Render/derivation entry                    | `CreditWorkbooks.deriveFacility(rows, "CA") -> CreditMonitoring.main("CA", rows)`                                                                         |

## Excel dependencies

Facility_current.xlsb and Facility_previous.xlsb, Data only. There is no CA workbook or CA worksheet to maintain.

## Derivation and eligibility

The loader groups Facility rows by exact Relationship_ID + CA_ID. Explicit non-CM rows are excluded. CM rows outside EMEA are eligible; EMEA CM rows also require CA_Review=Yes. Missing management/region/review can leave eligibility unknown. Do not treat unknown eligibility as an expired action.

CA_Expiration_Date is the due date. Conflicting dates within a group produce unknown status. Missing keys retain separate source rows rather than merging all blank identifiers. Derived rows retain a private `_facilityRows` reference for exact supporting drills, not another workbook tab.

Past due means expiration date before Report_Date. Coming due means today through Report_Date plus three calendar months, clamped at month end; later dates are OPEN. An undated source cannot establish status. There is no inferred authorization or deferral workflow. Derived known CA rows are not assigned a critical flag by an invented business rule.

## Metrics and widgets

The common cards are Actions required, Critical items, Coming due and Accountable underwriters. Actions are derived past-due CA entities, not every Facility row associated with a CA. Accountable underwriters counts distinct nonempty IDs with actions.

Upcoming CA expirations groups coming-due entities into remaining-day horizons (1-30 including today, 31-45, 46-60, 61-90, >90). CA expiration status includes UNKNOWN for missing/conflicting data. Underwriter action queue groups action rows by display name. Regional action movement compares current and previous CA actions by region.

## Fields and comparisons

See the [Facility dictionary](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/readme/data/facility.md), especially Report_Date, Relationship_ID, CA_ID, Management_Status, Region, CA_Review, CA_Expiration_Date, Underwriter_ID and Lead_Underwriter. Shared dimensions must be unambiguous in a derived group; conflicting assignment IDs clear the derived assignment.

Both current and previous CA populations are derived independently from their own Facility files. The comparison uses those source dates. Do not ask the producer to build a separate CA tab or copy the current derived result into previous data.

## Functions and verification

`deriveFacility` owns business entity grouping/status; the CA branch of Monitoring `main` owns the visualization. Change the derivation once for both periods, then test the page and any cross-domain summary that consumes CA rows.

Verify several facilities under one CA, the same CA_ID under different relationships, CM versus DM, EMEA review Yes/No/blank, month-end horizons, today versus yesterday, conflicting expiration dates and blank keys. Reconcile source rows in drills to the one derived entity count.

**Local checks:** `node tools/test_facility_data_monitoring.cjs`; `node tools/test_domain_workbooks.cjs`; `node tools/test_domain_pages.cjs`. Run from the complete development workspace.

# 19. Facility Maturity

## Entry points

| Item                                       | Value                                                                                                                                                                 |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Configuration page key                     | `FACILITY`                                                                                                                                                            |
| Native macro                               | [facility.html](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/pages/facility.html)                                 |
| Generated logic                            | [credit-facilityPage.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/credit-facilityPage.js)         |
| Generated renderer                         | [credit-facilityHTMLPage.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/credit-facilityHTMLPage.js) |
| Editable module(s), in development archive | `credit-workbooks.js and credit-monitoring.js`                                                                                                                        |
| Render/derivation entry                    | `CreditWorkbooks.deriveFacility(rows, "FACILITY") -> CreditMonitoring.main("FACILITY", rows)`                                                                         |

## Excel dependencies

Facility_current.xlsb and Facility_previous.xlsb, Data only. No Maturity worksheet or separate Facility monitoring workbook is loaded.

## Derived entity and date rules

The source is the same Facility Data used by Portfolio. The monitoring derivation groups exact Relationship_ID + Facility_ID. It uses Maturity_Date and the period's own Report_Date. Duplicate source rows can collapse to one entity; missing business keys are retained separately, and conflicting dates become unknown.

Maturity_Basis=DEMAND leaves dated maturity unavailable. Past due is due date before report date. Coming due includes today through three calendar months from report date, clamped at month end. Days past due is nonnegative when known; an action is past due, and a critical Facility action is **at least 60 days past due**. Do not confuse that threshold with the >90 aging band.

## Metrics and charts

Common KPIs count Actions required, Critical items, Coming due and distinct accountable underwriter IDs with actions. Upcoming facility maturities groups remaining days into the standard horizons. Past due aging shows action rows by aging band; missing ages remain separate.

Product maturity pressure groups actions by product, distinguishing critical from other actions. The Underwriter follow-up queue shows the top ten current action counts by exact Underwriter_ID, with display-name/ID tie-breaking. Previous rows are restricted to the same selected IDs. Missing IDs form an unassigned group. Full page totals and the register are not restricted to ten underwriters.

## Fields and interactions

Key columns are Report_Date, Relationship_ID, Facility_ID, Maturity_Date, Maturity_Basis, Underwriter_ID, Lead_Underwriter, Region and Product_Program. See the [Facility dictionary](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/readme/data/facility.md). Supplied amounts remain facility snapshot data; the maturity chart counts derived obligations, not balances.

The source rows behind each derived item are retained privately. Shared chart definitions and table drills must preserve that lineage. Broad supporting analysis may load other domains later; it must not change the derived status by borrowing a different domain's report date.

## Developer changes and verification

Edit `deriveFacility` for grouping/date/critical logic and the FACILITY branch in `CreditMonitoring.main` for presentation. The top-ten helper is shared with Activity, so changing it affects both pages and expanded views.

Test demand maturity, 59/60/61 days past due, report-date equality, three-month month-end clamping, repeated facility rows, conflicting owner/date fields, missing keys and at least 12 underwriters. Compare derived current and previous counts independently and verify the source register still contains every entity.

**Local checks:** `node tools/test_facility_data_monitoring.cjs`; `node tools/test_monitoring_presentation.cjs`; `node tools/test_domain_pages.cjs`. Run from the complete development workspace.

# 20. Insurances

## Entry points

| Item                                       | Value                                                                                                                                                                   |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Configuration page key                     | `INSURANCE`                                                                                                                                                             |
| Native macro                               | [insurance.html](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/pages/insurance.html)                                 |
| Generated logic                            | [credit-insurancePage.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/credit-insurancePage.js)         |
| Generated renderer                         | [credit-insuranceHTMLPage.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/credit-insuranceHTMLPage.js) |
| Editable module(s), in development archive | `credit-monitoring.js`                                                                                                                                                  |
| Render/derivation entry                    | `CreditMonitoring(ctx).main("INSURANCE", rows)`                                                                                                                         |

## Excel dependencies

Insurances_current.xlsx and Insurances_previous.xlsx, Data. Facility is not required to establish the insurance report date. Other supporting files are deferred until needed.

## Domain fields and population

Insurance is its own reporting feed. The [Insurance dictionary](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/readme/data/insurance.md) lists its ordered columns. Action_Required controls the action population; Status distinguishes certificate/review workflow. Expired_Bucket and Deficiency_Bucket are supplied classifications. Underwriter_ID identifies the assigned specialist; Underwriter is the display label, shown as Specialist where appropriate.

The dashboard accepts blank fields but does not infer a deficiency or assignment from missing data. Populated values still follow the contract. Due_Date and Effective_Due_Date are separate fields; supplying one does not automatically populate the other.

## Metrics and charts

Insurance issues counts action rows. Awaiting certificate and Pending review cards use exact statuses AWAITING_CERTIFICATE and PENDING_REVIEW across the supplied records. Specialists counts distinct nonempty assignment IDs among actions. These cards can therefore have different populations.

Insurance exception drivers groups each action by Deficiency_Bucket, falling back to Expired_Bucket and then Status. This is a precedence rule: it does not count the same record in all three categories. Certificate status covers all source records. Regional exception mix groups actions by region and supplied status, using side-by-side columns.

Specialist workload ranks by exact specialist/underwriter ID, defaults to Top 10 and offers All specialists. Counts use current actions; prior comparisons use the same selected IDs. The chart and Regional exception mix share equal-width cards. Missing IDs remain a separate group; all source records remain available in the register.

## Functions and state

The INSURANCE branch of `CreditMonitoring.main` owns KPI specs and chart definitions. `settings.specialists` is `10` or `all`; reset restores `10`. `ownerPoints` determines ranking and duplicate-name labels. `getRows`/`getMethod` link the plotted cohort to detail and methodology; `expanded` renders its supporting analysis.

Global region/product/team/assignment filters apply before ranking. A local chart selection must not permanently replace the page's full insurance population.

## Comparison and verification

Compare Insurances_current and previous using their own source dates/coverage. Missing previous data is unavailable; a matching Facility date is not a prerequisite.

Test status counts versus action counts, bucket fallback precedence, all three buckets missing, duplicate names on different IDs, more than ten specialists, Top 10/All/reset, blank dates and source-date independence. Confirm table/export includes the active cohort beyond the first visible ten rows.

**Local checks:** `node tools/test_monitoring_presentation.cjs`; `node tools/test_domain_pages.cjs`; `node tools/test_domain_workbooks.cjs`. Run from the complete development workspace.

# 21. Appraisals

## Entry points

| Item                                       | Value                                                                                                                                                                     |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Configuration page key                     | `APPRAISALS`                                                                                                                                                              |
| Native macro                               | [appraisals.html](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/pages/appraisals.html)                                 |
| Generated logic                            | [credit-appraisalsPage.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/credit-appraisalsPage.js)         |
| Generated renderer                         | [credit-appraisalsHTMLPage.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/credit-appraisalsHTMLPage.js) |
| Editable module(s), in development archive | `credit-monitoring.js`                                                                                                                                                    |
| Render/derivation entry                    | `CreditMonitoring(ctx).main("APPRAISALS", rows)`                                                                                                                          |

## Excel dependencies

Appraisals_current.xlsx and Appraisals_previous.xlsx, Data. Their report dates are independent of Facility. Other supporting files load only if a detail interaction needs them.

## Source and metrics

Appraisals has its own schema, including Appraisal_Description, Appraisal_Remarks, status, due dates, Days_Past_Due and action/critical/coming-due flags. See the [Appraisals dictionary](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/readme/data/appraisals.md). It is not an LPTM column-order derivative.

Headline cards count Action_Required=Yes, the critical subset, Coming_Due=Yes, and distinct nonempty underwriter IDs with actions. The dashboard does not infer those feed flags from the chart title. Age is based on supplied positive days past due for action rows; missing/nonpositive values are retained as unavailable aging.

## Charts and scaling

Aging by product is a horizontal ranking of actionable appraisal obligations. Its Aging band selector chooses All or one exact band; the product ranking then uses that cohort. It includes all programs instead of drawing a crowded multi-series stack for each of ten or more products. Product labels are data-driven.

Appraisal aging shows the five bands 1-30, 31-45, 46-60, 61-90 and >90, retaining missing aging. Upcoming appraisal deadlines selects Coming_Due rows and groups by **Effective_Due_Date**. It uses a curved line with real calendar spacing. Missing dates stay in supporting records and an undated drill control; no artificial zero-date buckets are added.

Appraisal underwriter queue groups actionable rows by display name. Unlike the explicitly top-ten exact-ID queues, this is a name-grouped queue. Keep that distinction when interpreting duplicate names.

## State and lifecycle

`settings.productAge` defaults to `all`; `CreditMonitoring.reset` restores it. The APPRAISALS branch in `main` builds the controls and chart definitions. `age` computes the presentation bucket, and `dueDate` reads `effective_due_date`. The shared `draw` helper maps the line to the curved Highcharts presentation and binds exact source records to points.

Use shared getRows/getMethod/expanded callbacks for drills and methodology. Table search and local filters should remain scoped to the current selected cohort. Full source records remain available even if a chart excludes them for missing dates.

## Comparisons and verification

Previous data comes from Appraisals_previous.xlsx, not consolidated history. Report dates/coverage are checked independently for this feed. Validate at least 11 products, long labels, every aging boundary, missing Days_Past_Due, selector reset, irregular deadline gaps, undated upcoming records and same-name underwriters. Test that changing the aging selector updates its chart cohort without rewriting other widgets' populations.

**Local checks:** `node tools/test_monitoring_presentation.cjs`; `node tools/test_domain_pages.cjs`; `node tools/test_domain_workbooks.cjs`. Run from the complete development workspace.

# 22. Portfolio Trends and compatibility route

## Entry points

| Item                                       | Value                                                                                                                                                             |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Configuration page key                     | `trends`                                                                                                                                                          |
| Native macro                               | [trends.html](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/pages/trends.html)                                 |
| Generated logic                            | [credit-trendsPage.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/credit-trendsPage.js)         |
| Generated renderer                         | [credit-trendsHTMLPage.js](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/attachments/credit-trendsHTMLPage.js) |
| Editable module(s), in development archive | `credit-pal.js`                                                                                                                                                   |
| Render/derivation entry                    | `CreditPAL(ctx).trends(rows); embedded overview uses trendTable`                                                                                                  |

## Excel dependencies

Portfolio_Aggregated_History.xlsx, Data, is the only analytical source for Trends. Native navigation resolves Trends to Portfolio. The legacy trends renderer still goes through broader initialization because primaryDomains has no trends entry.

## Aggregate contract

Trends is normally shown inside Portfolio as Trend Analysis by Region & Product. `trends.html` and its generated pair remain compatibility artifacts, while `CREDIT_PAGE_IDS.trends` points to the Portfolio page ID. Do not create a new Sources or extra native Trends dashboard without an explicit navigation change.

The [history dictionary](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/readme/data/history.md) defines disjoint rows by Report_Date + Region + Product_Program + Product_Sub_Program + Committed_Uncommitted + PSE_Non_PSE. Store consolidated exposure/count measures, not individual facilities or underwriter snapshots. Duplicate known grains are rejected. Compatibility identity/owner fields must remain blank, and Comparison_Ready cannot be Yes.

## Table calculations

`trendRows` filters supported dimensions. `trendTable` finds the supplied snapshot dates, displays the latest four and orders products by the chosen measure at the latest date. The measure selector offers TFA, OSUC and Outstanding; PSE and Commitment selectors narrow the aggregate population.

For MoM, QoQ and YoY, it finds the most recent supplied snapshot in the calendar month one, three or twelve months before the latest date. It computes `(current - prior) / prior`. Missing period rows or a zero prior denominator produce a dash. This is not interpolation, a rolling daily window or the ordinary `_previous` workbook comparison.

Balances are summed across disjoint dimensions **within one date**, never across the four snapshot columns. Growth cells retain current/prior source rows for drill interpretation. The table shows Product category and a Total row; the active region filter controls regional scope.

## Unsupported filters

Exact facility drills, underwriter, team, management status, subprogram and facility-type filter states can make the current Trends presentation unavailable. The UI explicitly asks the user to clear unsupported facility/assignment filters. Do not apply a current Facility allocation ratio to historical aggregates to make them appear filterable.

Although subprogram exists in the stored aggregate grain, the current trend UI's eligibility guard disables the analysis when the Portfolio subprogram filter is active. Schema detail and exposed filter behavior are not identical.

## Functions and extension points

`CreditPAL.trends` creates the table and wires controls. `trendRows`, `trendTable`, `summaryRow` and `wireSummaryJourneys` preserve cohort-to-cell links. `getRows('pal-trends')` exposes the current aggregate cohort unless unsupported filters disable it. Shared table enhancement supplies search/filter/sort/pagination where applied.

## Verification cases

Use irregular snapshot dates, a missing comparison month, zero prior amounts, duplicate aggregate grains, mixed product/region/PSE/commitment values and a blank optional subprogram. Confirm no facility/underwriter records enter the historical file and no aggregate history is used to fill missing KPI previous snapshots. Review the compatibility route's broader loading separately from its analytical source.

**Local checks:** `node tools/test_pal_analysis.cjs`; `node tools/test_summary_table_drill.cjs`; `node tools/test_domain_workbooks.cjs`. Run from the complete development workspace.

# 23. Troubleshooting and implementation caveats

## Load and data errors

| Symptom                                   | Inspect                                                                      | Corrective action                                                                                                                                  |
| ----------------------------------------- | ---------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `credit-manifest.json` 404                | Network initiator, deployed Page.js, macro configuration                     | Install the current matched workbook-mode bundles and macros. No JSON upload is required.                                                          |
| Workbook attachment 404                   | Exact filename/case/extension, attachment host and viewer permissions        | Upload under the contracted name or correct the configured base URL.                                                                               |
| "Not an XLSX/XLSB workbook"               | Response content and sign-in state                                           | An HTML login/error response or renamed non-workbook file is not valid Excel.                                                                      |
| Missing/unrecognized/duplicate column     | A1 header row, contract dictionary, aliases                                  | Retain every contracted header; remove unsupported additions or extend the contract deliberately.                                                  |
| Numeric field must be finite              | Exact cell and declared type                                                 | Blank is allowed; publish an actual number or supported numeric text. Currency units, malformed grouping and decimal-comma guesses remain invalid. |
| Text field must be Excel text             | Identifier formatting/value type                                             | Export IDs as text, preserving leading zeros. Numeric-text tolerance does not apply to IDs.                                                        |
| Invalid date                              | Cell value and number format                                                 | Use ISO date text or a proper Excel calendar date.                                                                                                 |
| Formula/error cell rejected               | Workbook cell type                                                           | Export prepared scalar values rather than formulas or Excel error cells.                                                                           |
| One Report_Date required per source sheet | Distinct populated dates in that one snapshot                                | Split historical snapshots from current data. Other domains do not need the same date.                                                             |
| Previous snapshot unavailable             | Previous file presence, report date order, source coverage, relevant filters | Provide a compatible earlier file; do not turn unavailable into zero.                                                                              |
| Matching dashboard logic required         | Build identifier and page key in both generated files                        | Publish the matching Page.js/HTMLPage.js pair and macro.                                                                                           |

Reload after replacing a workbook or runtime attachment. In-memory rejected/cached requests can survive an in-page retry; a full reload gives a fresh loader. Do not claim that deleting one dataset cache guarantees a new download.

## Slow loading

Use the browser Network panel to separate script transfer, workbook download and rendering. The workbook reader decodes locally on the browser thread; it yields periodically, but it is not a Web Worker implementation. Dense SheetJS storage and memoization reduce repeated work, while larger decoded sheets and broad cross-domain pages still cost time.

Check that the page is running the current scoped loader. CCM should request only its current/previous workbooks, including details. Portfolio/Summary/Workload need multiple monitoring domains, and supporting drills on other pages can intentionally broaden loading. The compatibility Trends renderer does not have a dedicated narrow domain selection. Do not use that route as proof of isolated history loading.

File size, network, Confluence authentication, browser memory, host scripts and source row count all matter. Local synthetic benchmarks are not a live five-second guarantee. XLSB can reduce transfer size but still needs parsing. Do not add persistent browser storage of financial records to mask a transport problem.

## Tables, charts and host styles

Compare computed styles on `#credit-ui`, table headings, filter-row cells, input wrappers and SVGs. Confluence styles can change font, line height, background, margins or icon visibility. Use shared scoped selectors and shared icon helpers; avoid unscoped resets. Column filter buttons belong beside the search input in the filter row. Pagination is Previous / Page n of n / Next with a 10-row default, and export uses all matching rows rather than only the visible page.

Before replacing a table/chart, clear its inline/expanded drill lifecycle. Check narrow widths, horizontal scrolling, dropdown popover positions, keyboard focus, reset while loading and exported row count. The current native sidebar adapter should decorate the host tree; do not replace native collapse handlers to fix a visual issue.

## Data semantics that a maintainer must not assume

- **CCM date fields:** `Next_CCM_Approval_Date` maps to `due_date`; the Approval due calendar and displayed Approval due register field use `effective_due_date` from `Effective_Due_Date`. There is no automatic fallback between them in the current loader. Populate the effective field for this visualization or implement/test an explicit mapping change.
- **CCM actions:** Classification by region, Approval due calendar and Underwriter queue use rows with `Action_Required = Yes`. `CCM_Status = OPEN` alone does not put a record in those cohorts. Credit classification uses all supplied CCM rows.
- **Names versus IDs:** The top-ten Activity, Facility follow-up, Workload and Insurance rankings use exact underwriter IDs. Some older queues, including CCM, group by `owner_name`. Same-name IDs can therefore merge in those specific views; do not describe them as universally exact-ID rankings.
- **Summary rank:** Underwriter Summary selects eight underwriter IDs and then presents groups by name. It is not the top-ten Workload chart.
- **Portfolio ROTCE:** The relationship view uses a supplied numeric ROTCE found in the relationship's rows. It is not a sum of ratios or an independently recomputed capital-return calculation; confirm consistent source values/periods upstream.
- **Prepared Portfolio flags:** Several Portfolio populations rely on prepared `New_Deal_*`, approval, pending-closure, expiration and SBL fields. Naming a widget after a business rule does not mean every rule is recomputed in the browser. Consult its field dictionary and method definition.
- **Unknown dimensions:** Blank cells are accepted, but missing IDs can reduce distinct counts and prevent links. Blank dates can make comparisons unavailable. That is different from rejecting the file for incompleteness.
- **Covenant counts:** Source associations, unique covenants, facility risk groups and activity events have different denominators. Do not equate them because a screen label says "Covenants."
- **Independent source dates:** The page can load different domain report dates. A combined "Last updated" label is not certification that every source shares one date. Inspect source-specific methodology and joins.
- **History:** Aggregate Trends cannot be filtered by an exact underwriter or facility cohort. Optional Covenant history has explicit snapshot/control sheets, despite ordinary workbooks having no Metadata.

These caveats describe the inspected implementation. They are not changes made as part of this documentation handover. If business expectations differ, change the relevant mapping/calculation and its tests together.

## A useful bug report

Record the page key, deployed build, affected widget, workbook filename/sheet, source report date, active filters, current/previous availability, expected calculation and observed value. Provide a small synthetic reproducer with the same headers and edge case. For loading problems, capture status and timing without exposing financial rows or credentials. For visual problems, include the host/browser viewport and whether the same bundle behaves differently in local preview.

# 24. Procedure: verify, release and restore

## Verification layers

First verify types and normalized records. Then verify calculations and exact cohorts. Next verify rendering and interaction behavior. Finally verify the deployment and attachment reads as an actual intended viewer. Passing one layer does not prove the others. Local fixtures do not establish live permissions, fonts, network speed or host CSS.

## Release checklist

1. Record the source commit, workbook contract version, source archive and changed modules.
2. Confirm all requested behaviors against a written checklist, including nulls, unknown dates, current/previous availability and exact-ID handling.
3. Run focused tests and the required full regression suite; preserve actual command results. Investigate failures rather than marking them passed based on an earlier run.
4. Build and package the matched runtime files. Check each macro page key, logic/renderer build pairing, shared assets and exact attachment filenames.
5. Inspect charts, dialogs, tables and export behavior in a real browser for visual/interaction changes. Check narrow widths, long labels, empty populations and reset during loading.
6. Review staged files to exclude production data, credentials, local backups and logs. Preserve synthetic provenance of example workbooks.
7. Upload the complete affected runtime set and native macro updates. Use the existing organizational release process; do not infer a business approval from the cover of this document.
8. Open every affected page with an intended viewer account. Confirm asset status, source dates, totals, filters, comparisons, drills and export scope.
9. Record the deployed attachment versions/build, evidence, known limitations and the recovery baseline.

## Minimum user-flow checks

A useful pass includes opening a page, selecting a global filter, drilling a chart, opening methodology, expanding an analysis, searching/filtering its table, exporting all matching rows, closing/backing out and resetting. Confirm no stale render overwrites a newer filter selection. For CCM, verify workbook requests remain isolated even when opening details. For top-ten views, ensure the register still includes all groups.

## Restoration procedure

1. Identify whether the issue is runtime files, macro configuration, source data or access. Capture the page key, build, source dates and failing request before changing anything.
2. Select a known compatible previous runtime set or workbook version. Do not pair an old renderer with a new logic bundle, or restore a workbook schema incompatible with the active contract.
3. Restore the complete required set through normal Confluence attachment/page version controls. Preserve the failed version for investigation according to the operating process.
4. Reload as an intended viewer and repeat the specific failed workflow plus key totals/comparison checks.
5. Record what was restored, the resulting build/data dates, remaining limitations and the follow-up action. A browser cache clear is not evidence that the underlying wrong file was corrected.

## Evidence record

Use a short release record containing: change ID or commit; source/archive baseline; affected page keys; contract version; attachment filenames/versions; report dates; synthetic scenarios; commands and results; browser/environment; reconciled totals; unresolved limitations; deployment time; and restoration reference. Store business approvals only if they actually occurred in the organization's process.

# 25. Reference index and developer handover checklist

## Repository references

The root README is the GitHub overview. The readme folder is the detailed technical handover. Workbook dictionaries provide every public header, internal field, type, encoding and definition. Each dashboard chapter links to its matching macro and generated logic/renderer. The source archive supplies the editable modules and tools required to rebuild them.

## Handover acceptance

- The receiving developer can explain how a native macro reaches CreditHub.mount and how a workbook filename resolves to an attachment URL.
- They can distinguish the curated repository from the complete development archive and rebuild from the correct baseline.
- They can identify the module owning each requested page, the page key and the corresponding source files.
- They can map Report_Date and Underwriter_ID from Excel into normalized fields and explain why source dates need not match across domains.
- They can distinguish current/previous comparisons, aggregated Trends and optional Covenant history.
- They can explain blank acceptance, populated-value validation, exact identifiers, exposure deduplication and unavailable comparisons.
- They can reproduce a small synthetic issue, change its owning source layer, run relevant tests and review generated differences.
- They can execute a weekly refresh and a compatible restoration without inventing metadata, dates or display names.
- They know the CCM due-date field distinction, name-grouped queue limitations and the lack of atomic multi-file uploads.
- They can record what was tested and what remains unverified in live Confluence.

## Maintaining this procedure

Update the editable Markdown and PDF together when runtime behavior, field mappings, deployment steps or meaningful limitations change. Record the new application/documentation baseline and regenerate the contents and bookmarks. Keep review/approval fields truthful. Re-render and inspect every page after a significant formatting or content change. The PDF is a handover snapshot; the repository source at the recorded commit explains the baseline.

## Workbook dictionary links

[Facility / Portfolio](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/readme/data/facility.md); [Covenants](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/readme/data/covenants.md); [Covenant Activity](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/readme/data/activity.md); [CCM](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/readme/data/ccm.md); [Insurances](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/readme/data/insurance.md); [Appraisals](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/readme/data/appraisals.md); [Portfolio aggregate history](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/readme/data/history.md); [Optional Covenant history](https://github.com/bobirrahmatov/lending-analytics/blob/f54d477d412b85740dd01fbe974ddf928045b46b/readme/data/covenant_history.md)
