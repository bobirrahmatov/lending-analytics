# Insurances

[Handover index](../README.md) · [Data contract](../excel-data-contract.md) · [Shared lifecycle](../functions-and-lifecycle.md)

## Entry points

| Item                                       | Value                                                                        |
| ------------------------------------------ | ---------------------------------------------------------------------------- |
| Configuration page key                     | `INSURANCE`                                                                  |
| Native macro                               | [insurance.html](../../pages/insurance.html)                                 |
| Generated logic                            | [credit-insurancePage.js](../../attachments/credit-insurancePage.js)         |
| Generated renderer                         | [credit-insuranceHTMLPage.js](../../attachments/credit-insuranceHTMLPage.js) |
| Editable module(s), in development archive | `credit-monitoring.js`                                                       |
| Render/derivation entry                    | `CreditMonitoring(ctx).main("INSURANCE", rows)`                              |

## Excel dependencies

Insurances_current.xlsx and Insurances_previous.xlsx, Data. Facility is not required to establish the insurance report date. Other supporting files are deferred until needed.

## Domain fields and population

Insurance is its own reporting feed. The [Insurance dictionary](../data/insurance.md) lists its ordered columns. Action_Required controls the action population; Status distinguishes certificate/review workflow. Expired_Bucket and Deficiency_Bucket are supplied classifications. Underwriter_ID identifies the assigned specialist; Underwriter is the display label, shown as Specialist where appropriate.

The dashboard accepts blank fields but does not infer a deficiency or assignment from missing data. Populated values still follow the contract. Due_Date and Effective_Due_Date are separate fields; supplying one does not automatically populate the other.

## Metrics and charts

Insurance issues counts action rows. Awaiting certificate and Pending review cards use exact statuses AWAITING_CERTIFICATE and PENDING_REVIEW across the supplied records. Specialists counts distinct nonempty assignment IDs among actions. These cards can therefore have different populations.

Insurance exception drivers groups each action by Deficiency_Bucket, falling back to Expired_Bucket and then Status. This is a precedence rule: it does not count the same record in all three categories. Certificate status covers all source records. Regional exception mix groups actions by region and supplied status, using side-by-side columns.

Specialist workload ranks by exact specialist/underwriter ID, defaults to Top 10 and offers All specialists. Counts use current actions; prior comparisons use the same selected IDs. The chart and Regional exception mix share equal-width cards. Missing IDs remain a separate group; all source records remain available in the register.

## Functions and state

The INSURANCE branch of `CreditMonitoring.main` owns KPI specs and chart definitions. `settings.specialists` is `10` or `all`; reset restores `10`. `ownerPoints` determines ranking and duplicate-name labels. `getRows`/`getMethod` link the plotted cohort to detail and methodology; `expanded` renders its supporting analysis.

Global region/product/team/assignment filters apply before ranking. A local chart selection must not permanently replace the page's full insurance population.

## Comparison and verification

Compare Insurances_current and previous using their own source dates/coverage. Missing previous data is unavailable; a matching Facility date is not a prerequisite.

Test status counts versus action counts, bucket fallback precedence, all three buckets missing, duplicate names on different IDs, more than ten specialists, Top 10/All/reset, blank dates and source-date independence. Confirm table/export includes the active cohort beyond the first visible ten rows.

## Relevant local regression checks

Run from the complete development workspace, not a deployment-only clone:

```sh
node tools/test_monitoring_presentation.cjs
node tools/test_domain_pages.cjs
node tools/test_domain_workbooks.cjs
```

For shared runtime changes, also run the full suite and rebuild the generated page pairs. These command references identify coverage; they are not a claim that tests were rerun as part of this documentation-only handover.
