# Functions, callbacks and lifecycle

## There are no React hooks

The application uses closures, callback objects and browser events. Terms such as “mount,” “before render” and “on close” describe application functions, not React APIs. A page factory receives a `ctx` object from `CreditHub.mount`, reads state through callbacks, returns render/lookup/reset functions and keeps its own widget settings in memory.

Editable module names below refer to the **development archive**. Their code is embedded in the tracked [Portfolio logic bundle](../attachments/credit-portfolioPage.js) and the other dashboard logic bundles. Search those bundles for a namespace when inspecting a GitHub-only checkout.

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
