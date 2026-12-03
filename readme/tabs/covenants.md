# Covenants

[Handover index](../README.md) · [Data contract](../excel-data-contract.md) · [Shared lifecycle](../functions-and-lifecycle.md)

## Entry points

| Item                                       | Value                                                                        |
| ------------------------------------------ | ---------------------------------------------------------------------------- |
| Configuration page key                     | `COVENANTS`                                                                  |
| Native macro                               | [covenants.html](../../pages/covenants.html)                                 |
| Generated logic                            | [credit-covenantsPage.js](../../attachments/credit-covenantsPage.js)         |
| Generated renderer                         | [credit-covenantsHTMLPage.js](../../attachments/credit-covenantsHTMLPage.js) |
| Editable module(s), in development archive | `credit-covenants.js`                                                        |
| Render/derivation entry                    | `CreditCovenants(ctx).main(rows, activity)`                                  |

## Excel dependencies

Covenants_current/previous.xlsx owns covenant obligations and report dates. Activity_current/previous.xlsx supplies event analysis. Facility_current/previous.xlsb supports exact exposure links. Covenants_History.xlsx is optional historical supporting data.

## Source ownership and population

Covenants and Activity originate from their own Covenant reporting feeds, not LPTM. The Covenant renderer normalizes source rows through `CreditCovenantsData`. Its primary grain is a source covenant association. The same Covenant_ID may have several facility/source associations; do not label a source-row count as a unique covenant-number count.

The four headline cohorts are active source associations (past due plus coming due), past-due Action Needed, coming-due associations and distinct nonempty relationship IDs across the filtered file. The Past Due / Coming Due selector changes the aging analysis and corresponding details.

## Aging and regional tables

`CreditCovenantAging` normalizes exact source bands, falling back to compatible days/dates when needed. The fixed presentation is:

| Band                | Color   |
| ------------------- | ------- |
| 1–30                | #00875A |
| 31–45               | #57A773 |
| 46–60               | #E9B949 |
| 61–90               | #D97706 |
| >90                 | #D92D20 |
| Missing/unavailable | #98A2B3 |

Today is included in the first coming-due band. Unknown aging remains separate. These colors apply to main and expanded views; they must not be assigned by series position.

Aging Severity by Region is a **summary table**, matching the Activity by Region treatment. `severityTable(id, rows, status)` builds Region, aging-band columns, optional missing aging and Total. Main widget ID is `cov-severity`; expanded analyses also reuse this helper. Each row/cell retains its exact source cohort for a drill. Totals include missing aging when present.

The separate Past/Coming Due Covenants by Region table also includes Population: all supplied covenant rows in the region. Its aging and Total columns use only the selected status. Those two denominators deliberately differ.

## Activity and facility risk

Activity by Region uses Maker Date event months, the last three present in the selected event type and scope. NAM/LATAM roll up to Americas in this activity view. Latest change compares consecutive months; an incomplete current month uses the same elapsed day in the prior month, clamped to month end. This is not a clearance rate or daily movement.

Facility Covenant Risk deduplicates region + relationship + facility keys and assigns the highest observed state: over 90 past due, other past due, coming due only, other. `CreditCovenantRisk.facilities` links only compatible same-date Facility records with consistent CA context. `amounts` and `exposureComparison` avoid repeating balances across covenant associations. Unmatched and ambiguous links remain visible in the Risk Watchlist and details.

## Details and comparisons

The detail modes include source covenant–facility links, relationship/underwriter groups, covenant records and all source records. `getTableRows`, `getRows`, `getDefinition` and `getMethod` supply the correct population. `wireTableDrills` binds actual records; displayed table text is not a join key.

KPI comparisons use the supplied previous Covenant file via `CreditSnapshots`/`CreditCovenantRisk`, not consolidated history. Exposure deltas additionally require compatible previous Facility linkage. Optional Covenant history does not silently replace a missing previous snapshot.

## Verification cases

Test all five aging boundaries, missing age, source-band precedence, past/coming toggles, regional cell drills and table totals. Include repeated covenant associations, a mismatched report date, conflicting CA links, missing facility keys and duplicate exposure candidates. Verify an incomplete activity month and main/expanded table parity.

## Relevant local regression checks

Run from the complete development workspace, not a deployment-only clone:

```sh
node tools/test_covenants.cjs
node tools/test_covenant_risk.cjs
node tools/test_summary_table_drill.cjs
node tools/test_monitoring_presentation.cjs
```

For shared runtime changes, also run the full suite and rebuild the generated page pairs. These command references identify coverage; they are not a claim that tests were rerun as part of this documentation-only handover.
