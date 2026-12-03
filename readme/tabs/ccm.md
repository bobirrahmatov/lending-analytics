# CCM

[Handover index](../README.md) · [Data contract](../excel-data-contract.md) · [Shared lifecycle](../functions-and-lifecycle.md)

## Entry points

| Item                                       | Value                                                            |
| ------------------------------------------ | ---------------------------------------------------------------- |
| Configuration page key                     | `CCM`                                                            |
| Native macro                               | [ccm.html](../../pages/ccm.html)                                 |
| Generated logic                            | [credit-ccmPage.js](../../attachments/credit-ccmPage.js)         |
| Generated renderer                         | [credit-ccmHTMLPage.js](../../attachments/credit-ccmHTMLPage.js) |
| Editable module(s), in development archive | `credit-monitoring.js`                                           |
| Render/derivation entry                    | `CreditMonitoring(ctx).main("CCM", rows)`                        |

## Excel dependencies

CCM_current.xlsx and CCM_previous.xlsx only, both Data. This isolation includes charts and supporting CCM details; other domains are not loaded by expand/drill.

## Key fields and actual chart inputs

| Input                         | Meaning in this page                                                                           |
| ----------------------------- | ---------------------------------------------------------------------------------------------- |
| Report_Date                   | CCM source snapshot date, independent of Facility                                              |
| Region                        | Region grouping                                                                                |
| Relationship_ID / Client_Name | Exact client identity and optional display name                                                |
| Classification                | Supplied classification; internal `classification`                                             |
| Underwriter / Underwriter_ID  | Display assignment and exact identifier                                                        |
| Action_Required               | Yes selects the open/action cohort used by most charts                                         |
| Next_CCM_Approval_Date        | Mapped to internal `due_date`                                                                  |
| Effective_Due_Date            | Mapped to `effective_due_date`; used by the approval calendar and displayed Approval due field |
| CCM_Status                    | Separate CCM status dimension; not a replacement for Action_Required                           |

The complete schema is in the [CCM dictionary](../data/ccm.md). The common extension columns are required headers even when their values are blank.

## Metrics and widgets

Open CCMs counts Action_Required=Yes. Substandard counts the exact classification `SUBSTANDARD` in that action cohort; Special mention uses `SPECIAL_MENTION`. Relationships counts distinct relationship IDs across all supplied CCM records.

Classification by region groups action rows by Region and splits them by supplied Classification, with side-by-side bars. Credit classification uses **all** CCM rows. Underwriter queue groups action rows by `owner_name`; it is not the exact-ID/top-ten implementation used by Workload. Duplicate names may merge here.

Approval due calendar groups action rows by `effective_due_date` and renders a curved filled area chart with calendar-proportional date spacing. It shares a 50/50 row with the Underwriter queue. Undated rows remain in supporting records and an explicit undated drill; missing dates are not placed on invented time points.

## Current date-field limitation

There is no automatic fallback from Next_CCM_Approval_Date to Effective_Due_Date. Populating only the former does not populate the current calendar's X values. Similarly, setting CCM_Status to OPEN does not make Action_Required true. These are current implementation facts, not instructions to fabricate data. If the intended feed should derive one from another, implement that mapping explicitly and test it.

## Comparison and isolation

Previous data comes only from CCM_previous.xlsx and is compared using CCM source dates/coverage. `prepareDetailSources` intentionally keeps this page isolated; a related-domain section can say it is not loaded and direct the user to the owning dashboard. Never add Facility as a startup prerequisite to obtain a CCM report date.

## Verification cases

Test each chart with Action_Required Yes/No/blank independently of CCM_Status; distinguish SUBSTANDARD from longer classification codes; compare missing Effective_Due_Date with a populated Next_CCM_Approval_Date; inspect duplicate display names; and assert no other workbook requests occur when opening details.

## Relevant local regression checks

Run from the complete development workspace, not a deployment-only clone:

```sh
node tools/test_monitoring_presentation.cjs
node tools/test_domain_workbooks.cjs
node tools/test_domain_pages.cjs
```

For shared runtime changes, also run the full suite and rebuild the generated page pairs. These command references identify coverage; they are not a claim that tests were rerun as part of this documentation-only handover.
