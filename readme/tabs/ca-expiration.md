# CA Expiration

[Handover index](../README.md) · [Data contract](../excel-data-contract.md) · [Shared lifecycle](../functions-and-lifecycle.md)

## Entry points

| Item                                       | Value                                                                            |
| ------------------------------------------ | -------------------------------------------------------------------------------- |
| Configuration page key                     | `CA`                                                                             |
| Native macro                               | [ca.html](../../pages/ca.html)                                                   |
| Generated logic                            | [credit-caPage.js](../../attachments/credit-caPage.js)                           |
| Generated renderer                         | [credit-caHTMLPage.js](../../attachments/credit-caHTMLPage.js)                   |
| Editable module(s), in development archive | `credit-workbooks.js and credit-monitoring.js`                                   |
| Render/derivation entry                    | `CreditWorkbooks.deriveFacility(rows, "CA") → CreditMonitoring.main("CA", rows)` |

## Excel dependencies

Facility_current.xlsb and Facility_previous.xlsb, Data only. There is no CA workbook or CA worksheet to maintain.

## Derivation and eligibility

The loader groups Facility rows by exact Relationship_ID + CA_ID. Explicit non-CM rows are excluded. CM rows outside EMEA are eligible; EMEA CM rows also require CA_Review=Yes. Missing management/region/review can leave eligibility unknown. Do not treat unknown eligibility as an expired action.

CA_Expiration_Date is the due date. Conflicting dates within a group produce unknown status. Missing keys retain separate source rows rather than merging all blank identifiers. Derived rows retain a private `_facilityRows` reference for exact supporting drills, not another workbook tab.

Past due means expiration date before Report_Date. Coming due means today through Report_Date plus three calendar months, clamped at month end; later dates are OPEN. An undated source cannot establish status. There is no inferred authorization or deferral workflow. Derived known CA rows are not assigned a critical flag by an invented business rule.

## Metrics and widgets

The common cards are Actions required, Critical items, Coming due and Accountable underwriters. Actions are derived past-due CA entities, not every Facility row associated with a CA. Accountable underwriters counts distinct nonempty IDs with actions.

Upcoming CA expirations groups coming-due entities into remaining-day horizons (1–30 including today, 31–45, 46–60, 61–90, >90). CA expiration status includes UNKNOWN for missing/conflicting data. Underwriter action queue groups action rows by display name. Regional action movement compares current and previous CA actions by region.

## Fields and comparisons

See the [Facility dictionary](../data/facility.md), especially Report_Date, Relationship_ID, CA_ID, Management_Status, Region, CA_Review, CA_Expiration_Date, Underwriter_ID and Lead_Underwriter. Shared dimensions must be unambiguous in a derived group; conflicting assignment IDs clear the derived assignment.

Both current and previous CA populations are derived independently from their own Facility files. The comparison uses those source dates. Do not ask the producer to build a separate CA tab or copy the current derived result into previous data.

## Functions and verification

`deriveFacility` owns business entity grouping/status; the CA branch of Monitoring `main` owns the visualization. Change the derivation once for both periods, then test the page and any cross-domain summary that consumes CA rows.

Verify several facilities under one CA, the same CA_ID under different relationships, CM versus DM, EMEA review Yes/No/blank, month-end horizons, today versus yesterday, conflicting expiration dates and blank keys. Reconcile source rows in drills to the one derived entity count.

## Relevant local regression checks

Run from the complete development workspace, not a deployment-only clone:

```sh
node tools/test_facility_data_monitoring.cjs
node tools/test_domain_workbooks.cjs
node tools/test_domain_pages.cjs
```

For shared runtime changes, also run the full suite and rebuild the generated page pairs. These command references identify coverage; they are not a claim that tests were rerun as part of this documentation-only handover.
