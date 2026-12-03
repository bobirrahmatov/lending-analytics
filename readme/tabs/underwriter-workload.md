# Underwriter Workload

[Handover index](../README.md) · [Data contract](../excel-data-contract.md) · [Shared lifecycle](../functions-and-lifecycle.md)

## Entry points

| Item                                       | Value                                                                      |
| ------------------------------------------ | -------------------------------------------------------------------------- |
| Configuration page key                     | `workload`                                                                 |
| Native macro                               | [workload.html](../../pages/workload.html)                                 |
| Generated logic                            | [credit-workloadPage.js](../../attachments/credit-workloadPage.js)         |
| Generated renderer                         | [credit-workloadHTMLPage.js](../../attachments/credit-workloadHTMLPage.js) |
| Editable module(s), in development archive | `credit-monitoring.js`                                                     |
| Render/derivation entry                    | `CreditMonitoring(ctx).main("workload", rows)`                             |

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

## Relevant local regression checks

Run from the complete development workspace, not a deployment-only clone:

```sh
node tools/test_monitoring_presentation.cjs
node tools/test_domain_pages.cjs
node tools/test_snapshots.cjs
```

For shared runtime changes, also run the full suite and rebuild the generated page pairs. These command references identify coverage; they are not a claim that tests were rerun as part of this documentation-only handover.
