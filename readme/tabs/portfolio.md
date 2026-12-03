# Portfolio Overview

[Handover index](../README.md) · [Data contract](../excel-data-contract.md) · [Shared lifecycle](../functions-and-lifecycle.md)

## Entry points

| Item                                       | Value                                                                        |
| ------------------------------------------ | ---------------------------------------------------------------------------- |
| Configuration page key                     | `portfolio`                                                                  |
| Native macro                               | [portfolio.html](../../pages/portfolio.html)                                 |
| Generated logic                            | [credit-portfolioPage.js](../../attachments/credit-portfolioPage.js)         |
| Generated renderer                         | [credit-portfolioHTMLPage.js](../../attachments/credit-portfolioHTMLPage.js) |
| Editable module(s), in development archive | `credit-pal.js`                                                              |
| Render/derivation entry                    | `CreditPAL(ctx).overview(rows)`                                              |

## Excel dependencies

Facility_current.xlsb and Facility_previous.xlsb provide portfolio measures. Covenants, CCM, Insurances and Appraisals current/previous provide monitoring populations; CA and Facility obligations are derived from Facility Data. Portfolio_Aggregated_History.xlsx supplies the embedded Trends section. Supporting journeys can later request Activity/history.

## Purpose and source grain

Portfolio combines facility exposures, prepared eligibility flags, monitoring priorities and consolidated history. Facility `Data` follows the LPTM-oriented schema. Domain monitoring records retain their own grain and report dates; do not sum their repeated facility amounts into Portfolio totals. See the [Facility dictionary](../data/facility.md).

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

## Relevant local regression checks

Run from the complete development workspace, not a deployment-only clone:

```sh
node tools/test_pal_analysis.cjs
node tools/test_portfolio_view.cjs
node tools/test_portfolio_journey.cjs
node tools/test_domain_workbooks.cjs
```

For shared runtime changes, also run the full suite and rebuild the generated page pairs. These command references identify coverage; they are not a claim that tests were rerun as part of this documentation-only handover.
