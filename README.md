# Lending Analytics

Portfolio analytics and credit monitoring dashboards for **Confluence Data Center**, powered by Excel attachments. Explore lending exposure, covenant activity, upcoming deadlines and underwriter workloads, then drill into the records behind each metric.

The application runs in the browser inside native Confluence pages. Confluence handles page and attachment access; no separate dashboard backend or login is required.

[Developer handover](readme/README.md) · [Installation and weekly updates](readme/deployment-and-weekly-refresh.md) · [Excel data contract](readme/excel-data-contract.md)

## Features

- Portfolio exposure, relationship analysis and consolidated historical trends.
- Monitoring for covenants, CCM, CA expiration, facility maturity, insurance and appraisals.
- Underwriter summaries, ranked workloads and critical-action breakdowns.
- Interactive charts with supporting records, methodology and expanded analyses.
- Shared filters, searchable tables, column filtering, sorting, pagination and CSV export.
- Current-versus-previous comparisons using each source's own reporting date.
- Page-scoped workbook loading with in-memory reuse of downloaded and parsed data.

## Dashboards

| Page                   | Purpose                                                       | Guide                                                 |
| ---------------------- | ------------------------------------------------------------- | ----------------------------------------------------- |
| Lending Analytics      | Landing page and dashboard navigation                         | [Landing](readme/tabs/landing.md)                     |
| Portfolio Overview     | Exposure, coverage, new deals and monitoring priorities       | [Portfolio](readme/tabs/portfolio.md)                 |
| Underwriter Summary    | Cross-domain action summary                                   | [Summary](readme/tabs/underwriter-summary.md)         |
| Underwriter Workload   | Ranked assignments, aging and critical actions                | [Workload](readme/tabs/underwriter-workload.md)       |
| Relationship Deep Dive | Relationship exposures and related monitoring records         | [Deep Dive](readme/tabs/relationship-deep-dive.md)    |
| Covenants              | Past-due and coming-due associations, aging and facility risk | [Covenants](readme/tabs/covenants.md)                 |
| Covenants Activity     | Deferred, waived and deleted covenant events                  | [Activity](readme/tabs/covenant-activity.md)          |
| CCM                    | Classification, approval deadlines and underwriter queues     | [CCM](readme/tabs/ccm.md)                             |
| CA Expiration          | CA obligations derived from Facility data                     | [CA Expiration](readme/tabs/ca-expiration.md)         |
| Facility Maturity      | Maturity deadlines and follow-up queues                       | [Facility Maturity](readme/tabs/facility-maturity.md) |
| Insurances             | Certificate exceptions and specialist workloads               | [Insurances](readme/tabs/insurances.md)               |
| Appraisals             | Product aging and upcoming appraisal deadlines                | [Appraisals](readme/tabs/appraisals.md)               |

[Trends](readme/tabs/trends.md) is part of Portfolio; a compatibility route is also included.

## Repository structure

```text
attachments/   Deployable JavaScript, CSS, images, vendor assets and sample workbooks
pages/         Native Confluence HTML macro fragments
readme/        Architecture, data contracts, developer guides and troubleshooting
README.md      Repository overview
```

This repository contains the curated deployment files. The editable shared modules, build tools, package manifest, previews and tests are provided separately in the matching **Development_Source.zip**. Obtain that archive from the maintainer to make and rebuild application changes.

## Excel inputs

Upload workbooks using these exact filenames. Current and previous files share the same columns.

| Domain               | Current file              | Previous file              |
| -------------------- | ------------------------- | -------------------------- |
| Facility / Portfolio | `Facility_current.xlsb`   | `Facility_previous.xlsb`   |
| Covenants            | `Covenants_current.xlsx`  | `Covenants_previous.xlsx`  |
| Covenant Activity    | `Activity_current.xlsx`   | `Activity_previous.xlsx`   |
| CCM                  | `CCM_current.xlsx`        | `CCM_previous.xlsx`        |
| Insurances           | `Insurances_current.xlsx` | `Insurances_previous.xlsx` |
| Appraisals           | `Appraisals_current.xlsx` | `Appraisals_previous.xlsx` |

- Ordinary current/previous workbooks use a single `Data` sheet. CA Expiration and Facility Maturity are derived from Facility `Data`.
- `Portfolio_Aggregated_History.xlsx` supplies consolidated Trends data.
- Optional `Covenants_History.xlsx` provides historical supporting records through its documented worksheets.
- Each source owns its `Report_Date`; different domains do not have to share a reporting date.
- Blank cell values are accepted. Populated values must satisfy the declared types, and all contracted headers must remain present.
- Previous files are optional; missing or incompatible data leaves comparisons unavailable.
- No JSON data manifest or Metadata sheet is required.

The 14 workbooks in `attachments/` contain **synthetic sample data**. Use them as templates and replace their rows with your prepared exports. See the [field dictionaries](readme/README.md#workbook-field-dictionaries) for exact headers, mappings and accepted values.

## Deploy to Confluence Data Center

1. Upload the runtime assets and required workbooks to the configured attachment host page.
2. Add the matching fragment from `pages/` to an HTML macro on each dashboard's native Confluence page.
3. Configure the attachment base URL, context path and native page IDs for your environment.
4. For live data, set `sampleData: false` and `allowSampleData: false` in each macro. Supplied example macros enable synthetic samples.
5. Open the pages as an intended viewer and reconcile source dates, totals, comparisons and supporting records.

The supplied configuration targets space `wcs` and attachment page `3845862527`. Page IDs are defined in [credit-pages.js](attachments/credit-pages.js). `pages/` contains macro fragments, not standalone preview documents.

For weekly updates, upload new versions under the same workbook filenames, preserve the intended earlier snapshots in the `_previous` files and reload the dashboards after completing the upload. Multiple attachment updates are not atomic; coordinate the refresh and check the displayed source dates afterward.

See the [deployment guide](readme/deployment-and-weekly-refresh.md) for the complete workflow. These macros target Data Center; the Confluence Cloud port uses a separate integration.

## Technology

- **JavaScript, HTML and CSS:** browser runtime, shared UI controls and native macro integration.
- **Highcharts:** interactive charts and accessible chart presentation.
- **SheetJS:** XLSX and XLSB parsing in the browser.
- **Python and Node.js:** development builds, packaging and regression checks.
- **Prettier and jsdom:** JavaScript formatting and DOM-based tests.

The runtime uses plain JavaScript modules, callback-based lifecycle methods and DOM events. It does not use React hooks. See [architecture](readme/architecture.md) and [functions and lifecycle](readme/functions-and-lifecycle.md) for implementation details.

## Development

From the complete development workspace obtained through `Development_Source.zip`:

```sh
npm ci --ignore-scripts
npm run build
npm test
npm run preview
```

Open `http://127.0.0.1:8769/preview/portfolio.html` for a local preview. Edit shared source modules and rebuild the generated page bundles; do not patch generated `*Page.js` files independently. Normal local previews use demo fixtures, so workbook parsing and live Confluence behavior need separate verification.

See [development and verification](readme/development-and-verification.md) for prerequisites, targeted tests, formatting and packaging.

## Documentation

- [Developer procedure PDF](readme/procedures/Lending_Analytics_Developer_Procedure.pdf) - 60 pages in the WCSpedia export format, with linked contents and bookmarks.
- [Editable procedure](readme/procedures/Lending_Analytics_Developer_Procedure.md)
- [Developer handover and page guides](readme/README.md)
- [Architecture and libraries](readme/architecture.md)
- [Functions, callbacks and lifecycle](readme/functions-and-lifecycle.md)
- [Excel attachment contract](readme/excel-data-contract.md)
- [Deployment and weekly refresh](readme/deployment-and-weekly-refresh.md)
- [Troubleshooting and implementation caveats](readme/troubleshooting.md)
