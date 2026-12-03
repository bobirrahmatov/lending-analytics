# Appraisals

[Handover index](../README.md) · [Data contract](../excel-data-contract.md) · [Shared lifecycle](../functions-and-lifecycle.md)

## Entry points

| Item                                       | Value                                                                          |
| ------------------------------------------ | ------------------------------------------------------------------------------ |
| Configuration page key                     | `APPRAISALS`                                                                   |
| Native macro                               | [appraisals.html](../../pages/appraisals.html)                                 |
| Generated logic                            | [credit-appraisalsPage.js](../../attachments/credit-appraisalsPage.js)         |
| Generated renderer                         | [credit-appraisalsHTMLPage.js](../../attachments/credit-appraisalsHTMLPage.js) |
| Editable module(s), in development archive | `credit-monitoring.js`                                                         |
| Render/derivation entry                    | `CreditMonitoring(ctx).main("APPRAISALS", rows)`                               |

## Excel dependencies

Appraisals_current.xlsx and Appraisals_previous.xlsx, Data. Their report dates are independent of Facility. Other supporting files load only if a detail interaction needs them.

## Source and metrics

Appraisals has its own schema, including Appraisal_Description, Appraisal_Remarks, status, due dates, Days_Past_Due and action/critical/coming-due flags. See the [Appraisals dictionary](../data/appraisals.md). It is not an LPTM column-order derivative.

Headline cards count Action_Required=Yes, the critical subset, Coming_Due=Yes, and distinct nonempty underwriter IDs with actions. The dashboard does not infer those feed flags from the chart title. Age is based on supplied positive days past due for action rows; missing/nonpositive values are retained as unavailable aging.

## Charts and scaling

Aging by product is a horizontal ranking of actionable appraisal obligations. Its Aging band selector chooses All or one exact band; the product ranking then uses that cohort. It includes all programs instead of drawing a crowded multi-series stack for each of ten or more products. Product labels are data-driven.

Appraisal aging shows the five bands 1–30, 31–45, 46–60, 61–90 and >90, retaining missing aging. Upcoming appraisal deadlines selects Coming_Due rows and groups by **Effective_Due_Date**. It uses a curved line with real calendar spacing. Missing dates stay in supporting records and an undated drill control; no artificial zero-date buckets are added.

Appraisal underwriter queue groups actionable rows by display name. Unlike the explicitly top-ten exact-ID queues, this is a name-grouped queue. Keep that distinction when interpreting duplicate names.

## State and lifecycle

`settings.productAge` defaults to `all`; `CreditMonitoring.reset` restores it. The APPRAISALS branch in `main` builds the controls and chart definitions. `age` computes the presentation bucket, and `dueDate` reads `effective_due_date`. The shared `draw` helper maps the line to the curved Highcharts presentation and binds exact source records to points.

Use shared getRows/getMethod/expanded callbacks for drills and methodology. Table search and local filters should remain scoped to the current selected cohort. Full source records remain available even if a chart excludes them for missing dates.

## Comparisons and verification

Previous data comes from Appraisals_previous.xlsx, not consolidated history. Report dates/coverage are checked independently for this feed. Validate at least 11 products, long labels, every aging boundary, missing Days_Past_Due, selector reset, irregular deadline gaps, undated upcoming records and same-name underwriters. Test that changing the aging selector updates its chart cohort without rewriting other widgets' populations.

## Relevant local regression checks

Run from the complete development workspace, not a deployment-only clone:

```sh
node tools/test_monitoring_presentation.cjs
node tools/test_domain_pages.cjs
node tools/test_domain_workbooks.cjs
```

For shared runtime changes, also run the full suite and rebuild the generated page pairs. These command references identify coverage; they are not a claim that tests were rerun as part of this documentation-only handover.
