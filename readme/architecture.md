# Architecture and libraries

## Runtime model

Lending Analytics is a browser application embedded in native Confluence Data Center pages through HTML macros. Confluence provides authentication, page navigation and attachment permissions. The browser downloads Excel attachments using the viewer's session, parses them locally, and renders metrics, Highcharts charts and HTML tables. There is no required dashboard backend, database, separate login or application authorization service.

This is **plain JavaScript**, organized as immediately invoked function expressions that expose `window.Credit*` namespaces. It does not use React, React hooks, Next.js, Redux or a component framework. Local state is held in closures; functions and DOM events trigger rendering.

```mermaid
flowchart TD
  A[Native Confluence page and HTML macro] --> B[Shared CSS, UI and vendor attachments]
  B --> C[Matching Page.js logic bundle]
  C --> D[HTMLPage.js calls CreditHub.mount]
  D --> E[CreditWorkbooks fixed filename contract]
  E --> F[Same-origin Confluence attachment downloads]
  F --> G[SheetJS and CreditExcel typed parsing]
  G --> H[Domain rows and source-date controls]
  H --> I[Page filters, comparisons and aggregations]
  I --> J[Charts, tables, methodology and drills]
```

Landing uses a smaller bundle and does not load financial workbooks. Dashboard pages carry the shared logic bundle, but **download only the source domains selected by the loader**. Loading code for a domain and fetching that domain's workbook are different operations.

## Libraries and platform dependencies

| Dependency                                 | Version in this workspace                                | Purpose                                                                   | Where used                                                                         |
| ------------------------------------------ | -------------------------------------------------------- | ------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Highcharts                                 | 12.4.0                                                   | Bars, columns, pies, scatter-based bubbles, spline/areaspline charts      | [highcharts.js](../attachments/highcharts.js)                                      |
| Highcharts accessibility module            | Bundled companion to Highcharts                          | Accessible chart descriptions and keyboard support                        | [highcharts-accessibility.js](../attachments/highcharts-accessibility.js)          |
| SheetJS                                    | 0.20.3                                                   | XLSX/XLSB workbook decoding                                               | [xlsx.full.min.js](../attachments/xlsx.full.min.js), called by `CreditExcel.parse` |
| Browser DOM, Fetch, URL, Map, Set, WeakMap | Browser APIs                                             | Transport, state, indexing and rendering                                  | Shared runtime                                                                     |
| ResizeObserver / MutationObserver          | Browser APIs                                             | Chart/layout reflow, native sidebar and UI adaptation                     | Workspace, UI and sidebar helpers                                                  |
| Python                                     | Build requires Python 3; project handoff specifies 3.10+ | Generate macros/bundles/contracts, packaging and regression orchestration | Local `tools/`                                                                     |
| Node.js                                    | Package requires >=22                                    | JavaScript tests and formatting                                           | Local development only                                                             |
| jsdom                                      | 26.1.0                                                   | DOM-based regression tests                                                | Local devDependency                                                                |
| Prettier                                   | 3.6.2                                                    | Format generated application JavaScript                                   | Local devDependency                                                                |

Vendor JavaScript is uploaded as a local Confluence attachment; the published macros do not depend on a public CDN. Icons, custom dropdowns, overlays and tables are application helpers, not separate UI libraries. Preserve [third-party notices](../attachments/THIRD_PARTY_NOTICES.txt) and [SheetJS license](../attachments/SheetJS-LICENSE.txt). Bundling a library does not establish an organization's license entitlement.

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

The configured space is `wcs`; landing page ID is `3782729579`; attachment host ID is `3845862527`. Page IDs are centralized in [credit-pages.js](../attachments/credit-pages.js). `CREDIT_CONFIG` supplies the selected page, asset base URL, context path and sample/live settings. See [deployment](deployment-and-weekly-refresh.md) for a concrete configuration.

The optional [Space Navigation macro](../pages/Space_Navigation.html) decorates existing native sidebar links. Confluence retains its tree, handlers, permissions and collapse state. The adapter scopes itself to the configured space and reader pages. It is not a replacement navigation application.

The optional [file-drop guard](../pages/Space_File_Drop_Guard.html) prevents accidental drops; it does not upload data. Financial records are not persisted to localStorage or IndexedDB. Buffers, decoded workbooks, aggregates and table state are reused in memory during the page lifetime.

## Typography and styles

The dashboard inherits the host space's font and protects its components with scoped styles under the dashboard host. It does not ship a new Citi font family through `@font-face` in the generated controls base. Correct corporate fonts must be available in the host environment. Check computed styles in Confluence if a local preview differs; local previews use their own body fallback font.

Use the shared styles for tables, filters, cards and icons. A one-page CSS override can diverge from other pages because every macro uses the common stylesheet. Avoid global selectors that alter native Confluence geometry or hide unrelated dialogs.

## Confluence Cloud boundary

The separate `lending-analytics-cloud` repository uses Forge Custom UI and a bridge/resolver attachment transport. These DC macros rely on HTML execution, same-origin attachment URLs and native host DOM access. Those assumptions do not transfer directly to Cloud. This guide documents the DC source and artifacts only; inspect the Cloud repository before changing its deployment or transport.
