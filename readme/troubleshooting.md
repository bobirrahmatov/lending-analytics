# Troubleshooting and implementation caveats

## Load and data errors

| Symptom                                   | Inspect                                                                      | Corrective action                                                                                                                                  |
| ----------------------------------------- | ---------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `credit-manifest.json` 404                | Network initiator, deployed Page.js, macro configuration                     | Install the current matched workbook-mode bundles and macros. No JSON upload is required.                                                          |
| Workbook attachment 404                   | Exact filename/case/extension, attachment host and viewer permissions        | Upload under the contracted name or correct the configured base URL.                                                                               |
| “Not an XLSX/XLSB workbook”               | Response content and sign-in state                                           | An HTML login/error response or renamed non-workbook file is not valid Excel.                                                                      |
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
- **Covenant counts:** Source associations, unique covenants, facility risk groups and activity events have different denominators. Do not equate them because a screen label says “Covenants.”
- **Independent source dates:** The page can load different domain report dates. A combined “Last updated” label is not certification that every source shares one date. Inspect source-specific methodology and joins.
- **History:** Aggregate Trends cannot be filtered by an exact underwriter or facility cohort. Optional Covenant history has explicit snapshot/control sheets, despite ordinary workbooks having no Metadata.

These caveats describe the inspected implementation. They are not changes made as part of this documentation handover. If business expectations differ, change the relevant mapping/calculation and its tests together.

## A useful bug report

Record the page key, deployed build, affected widget, workbook filename/sheet, source report date, active filters, current/previous availability, expected calculation and observed value. Provide a small synthetic reproducer with the same headers and edge case. For loading problems, capture status and timing without exposing financial rows or credentials. For visual problems, include the host/browser viewport and whether the same bundle behaves differently in local preview.
