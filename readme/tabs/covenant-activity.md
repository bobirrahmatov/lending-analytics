# Covenants Activity

[Handover index](../README.md) · [Data contract](../excel-data-contract.md) · [Shared lifecycle](../functions-and-lifecycle.md)

## Entry points

| Item                                       | Value                                                                      |
| ------------------------------------------ | -------------------------------------------------------------------------- |
| Configuration page key                     | `activity`                                                                 |
| Native macro                               | [activity.html](../../pages/activity.html)                                 |
| Generated logic                            | [credit-activityPage.js](../../attachments/credit-activityPage.js)         |
| Generated renderer                         | [credit-activityHTMLPage.js](../../attachments/credit-activityHTMLPage.js) |
| Editable module(s), in development archive | `credit-monitoring.js`                                                     |
| Render/derivation entry                    | `CreditMonitoring(ctx).main("activity", rows)`                             |

## Excel dependencies

Activity_current.xlsx and Activity_previous.xlsx, Data sheets. Other domain files are deferred until a supporting interaction needs them.

## Event source and fields

This feed comes from the Covenant activity reporting process, not Facility/LPTM. The leading field is `Maker_Date`, mapped to `event_date`; `Report_Date` is the snapshot reporting date. They answer different questions. `Event_ID`, Covenant_ID, Relationship_ID, Underwriter_ID, the source event/compliance field and Month preserve event identity and grouping. See the [Activity dictionary](../data/activity.md), especially the compliance/event encoding.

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

## Relevant local regression checks

Run from the complete development workspace, not a deployment-only clone:

```sh
node tools/test_monitoring_presentation.cjs
node tools/test_domain_pages.cjs
node tools/test_domain_workbooks.cjs
```

For shared runtime changes, also run the full suite and rebuild the generated page pairs. These command references identify coverage; they are not a claim that tests were rerun as part of this documentation-only handover.
