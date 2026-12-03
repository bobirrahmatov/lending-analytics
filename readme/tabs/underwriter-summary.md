# Underwriter Summary

[Handover index](../README.md) · [Data contract](../excel-data-contract.md) · [Shared lifecycle](../functions-and-lifecycle.md)

## Entry points

| Item                                       | Value                                                                      |
| ------------------------------------------ | -------------------------------------------------------------------------- |
| Configuration page key                     | `overview`                                                                 |
| Native macro                               | [overview.html](../../pages/overview.html)                                 |
| Generated logic                            | [credit-overviewPage.js](../../attachments/credit-overviewPage.js)         |
| Generated renderer                         | [credit-overviewHTMLPage.js](../../attachments/credit-overviewHTMLPage.js) |
| Editable module(s), in development archive | `credit-monitoring.js`                                                     |
| Render/derivation entry                    | `CreditMonitoring(ctx).main("overview", rows)`                             |

## Excel dependencies

Facility_current/previous.xlsb plus Covenants, CCM, Insurances and Appraisals current/previous. Facility derives CA and Facility monitoring rows. Activity is not a headline obligation input.

## Purpose and population

This page is a cross-domain action summary. Its input is the combined `monitoring` dataset after global filters. A row is actionable only when `action_required === true`. Domain counts refer to source obligations/associations, not unique relationships or a sum of balances.

The six headline cards are Past due covenants, CA actions, Past due facilities, Open CCMs, Insurance issues and Past due appraisals. In this shared renderer, each card selects its category and the action flag. Titles are presentation labels: the rule is not a second universal status/date calculation. CA and Facility action flags are derived; the other feeds supply them.

## Widgets

| Widget                            | Population and grouping                                                               |
| --------------------------------- | ------------------------------------------------------------------------------------- |
| Action distribution               | All actionable rows by monitoring category                                            |
| Underwriter & specialist workload | Current top eight underwriter IDs by actionable count, then displayed/grouped by name |
| Regional distribution             | Actionable rows by source Region                                                      |
| Critical items by category        | Actionable rows also carrying Critical, grouped by category                           |
| Action register                   | Source records with identifier, domain, assignment and due/status context             |

The top-eight selection is specific to Summary. It is not the top-ten Workload implementation. Its name grouping can merge selected IDs with the same display name, a current behavior to understand before changing it.

## Comparisons and filters

`CreditSnapshots.compare` receives the monitoring domains and active filters. Each domain supplies its own report date and previous file; coverage must be compatible before a combined change is presented. A missing comparison is unavailable rather than an estimated change.

Global filters use `owner_id`, region, team and product. A chart click opens that exact action/critical/category cohort. Supporting record preparation can broaden source loading on detail interaction; this page is intentionally cross-domain.

## Developer entry points

The `main` branch constructs KPI `specs`, chart plans and the register. `define`, `metric` and `card` register methodology and cohorts; `draw` attaches source records to Highcharts points; `expanded` builds the shared detailed analysis. Use these paths for new widgets so information buttons, drill and export agree.

## Verification cases

Check action flags separately from lifecycle statuses, distinguish Critical from all actions, verify combined totals equal the domain counts under the same filters, and test incomplete previous coverage. Keep the selected top-eight IDs stable for the prior comparison. Test a blank assignment and duplicate display names without inventing identities.

## Relevant local regression checks

Run from the complete development workspace, not a deployment-only clone:

```sh
node tools/test_domain_pages.cjs
node tools/test_snapshots.cjs
node tools/test_domain_workbooks.cjs
```

For shared runtime changes, also run the full suite and rebuild the generated page pairs. These command references identify coverage; they are not a claim that tests were rerun as part of this documentation-only handover.
