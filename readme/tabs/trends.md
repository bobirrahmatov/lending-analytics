# Portfolio Trends and compatibility route

[Handover index](../README.md) · [Data contract](../excel-data-contract.md) · [Shared lifecycle](../functions-and-lifecycle.md)

## Entry points

| Item                                       | Value                                                                  |
| ------------------------------------------ | ---------------------------------------------------------------------- |
| Configuration page key                     | `trends`                                                               |
| Native macro                               | [trends.html](../../pages/trends.html)                                 |
| Generated logic                            | [credit-trendsPage.js](../../attachments/credit-trendsPage.js)         |
| Generated renderer                         | [credit-trendsHTMLPage.js](../../attachments/credit-trendsHTMLPage.js) |
| Editable module(s), in development archive | `credit-pal.js`                                                        |
| Render/derivation entry                    | `CreditPAL(ctx).trends(rows); embedded overview uses trendTable`       |

## Excel dependencies

Portfolio_Aggregated_History.xlsx, Data, is the only analytical source for Trends. Native navigation resolves Trends to Portfolio. The legacy trends renderer still goes through broader initialization because primaryDomains has no trends entry.

## Aggregate contract

Trends is normally shown inside Portfolio as Trend Analysis by Region & Product. `trends.html` and its generated pair remain compatibility artifacts, while `CREDIT_PAGE_IDS.trends` points to the Portfolio page ID. Do not create a new Sources or extra native Trends dashboard without an explicit navigation change.

The [history dictionary](../data/history.md) defines disjoint rows by Report_Date + Region + Product_Program + Product_Sub_Program + Committed_Uncommitted + PSE_Non_PSE. Store consolidated exposure/count measures, not individual facilities or underwriter snapshots. Duplicate known grains are rejected. Compatibility identity/owner fields must remain blank, and Comparison_Ready cannot be Yes.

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

## Relevant local regression checks

Run from the complete development workspace, not a deployment-only clone:

```sh
node tools/test_pal_analysis.cjs
node tools/test_summary_table_drill.cjs
node tools/test_domain_workbooks.cjs
```

For shared runtime changes, also run the full suite and rebuild the generated page pairs. These command references identify coverage; they are not a claim that tests were rerun as part of this documentation-only handover.
