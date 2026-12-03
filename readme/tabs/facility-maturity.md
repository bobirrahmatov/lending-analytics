# Facility Maturity

[Handover index](../README.md) · [Data contract](../excel-data-contract.md) · [Shared lifecycle](../functions-and-lifecycle.md)

## Entry points

| Item                                       | Value                                                                                        |
| ------------------------------------------ | -------------------------------------------------------------------------------------------- |
| Configuration page key                     | `FACILITY`                                                                                   |
| Native macro                               | [facility.html](../../pages/facility.html)                                                   |
| Generated logic                            | [credit-facilityPage.js](../../attachments/credit-facilityPage.js)                           |
| Generated renderer                         | [credit-facilityHTMLPage.js](../../attachments/credit-facilityHTMLPage.js)                   |
| Editable module(s), in development archive | `credit-workbooks.js and credit-monitoring.js`                                               |
| Render/derivation entry                    | `CreditWorkbooks.deriveFacility(rows, "FACILITY") → CreditMonitoring.main("FACILITY", rows)` |

## Excel dependencies

Facility_current.xlsb and Facility_previous.xlsb, Data only. No Maturity worksheet or separate Facility monitoring workbook is loaded.

## Derived entity and date rules

The source is the same Facility Data used by Portfolio. The monitoring derivation groups exact Relationship_ID + Facility_ID. It uses Maturity_Date and the period's own Report_Date. Duplicate source rows can collapse to one entity; missing business keys are retained separately, and conflicting dates become unknown.

Maturity_Basis=DEMAND leaves dated maturity unavailable. Past due is due date before report date. Coming due includes today through three calendar months from report date, clamped at month end. Days past due is nonnegative when known; an action is past due, and a critical Facility action is **at least 60 days past due**. Do not confuse that threshold with the >90 aging band.

## Metrics and charts

Common KPIs count Actions required, Critical items, Coming due and distinct accountable underwriter IDs with actions. Upcoming facility maturities groups remaining days into the standard horizons. Past due aging shows action rows by aging band; missing ages remain separate.

Product maturity pressure groups actions by product, distinguishing critical from other actions. The Underwriter follow-up queue shows the top ten current action counts by exact Underwriter_ID, with display-name/ID tie-breaking. Previous rows are restricted to the same selected IDs. Missing IDs form an unassigned group. Full page totals and the register are not restricted to ten underwriters.

## Fields and interactions

Key columns are Report_Date, Relationship_ID, Facility_ID, Maturity_Date, Maturity_Basis, Underwriter_ID, Lead_Underwriter, Region and Product_Program. See the [Facility dictionary](../data/facility.md). Supplied amounts remain facility snapshot data; the maturity chart counts derived obligations, not balances.

The source rows behind each derived item are retained privately. Shared chart definitions and table drills must preserve that lineage. Broad supporting analysis may load other domains later; it must not change the derived status by borrowing a different domain's report date.

## Developer changes and verification

Edit `deriveFacility` for grouping/date/critical logic and the FACILITY branch in `CreditMonitoring.main` for presentation. The top-ten helper is shared with Activity, so changing it affects both pages and expanded views.

Test demand maturity, 59/60/61 days past due, report-date equality, three-month month-end clamping, repeated facility rows, conflicting owner/date fields, missing keys and at least 12 underwriters. Compare derived current and previous counts independently and verify the source register still contains every entity.

## Relevant local regression checks

Run from the complete development workspace, not a deployment-only clone:

```sh
node tools/test_facility_data_monitoring.cjs
node tools/test_monitoring_presentation.cjs
node tools/test_domain_pages.cjs
```

For shared runtime changes, also run the full suite and rebuild the generated page pairs. These command references identify coverage; they are not a claim that tests were rerun as part of this documentation-only handover.
