# Relationship Deep Dive

[Handover index](../README.md) · [Data contract](../excel-data-contract.md) · [Shared lifecycle](../functions-and-lifecycle.md)

## Entry points

| Item                                       | Value                                                                      |
| ------------------------------------------ | -------------------------------------------------------------------------- |
| Configuration page key                     | `deepdive`                                                                 |
| Native macro                               | [deepdive.html](../../pages/deepdive.html)                                 |
| Generated logic                            | [credit-deepdivePage.js](../../attachments/credit-deepdivePage.js)         |
| Generated renderer                         | [credit-deepdiveHTMLPage.js](../../attachments/credit-deepdiveHTMLPage.js) |
| Editable module(s), in development archive | `credit-pal.js`                                                            |
| Render/derivation entry                    | `CreditPAL(ctx).deepdive(rows)`                                            |

## Excel dependencies

Facility_current/previous.xlsb supplies the relationship exposure. Covenants, CCM, Insurances and Appraisals supply related monitoring; Facility also derives CA/Maturity. Related detail preparation can load optional supporting domains.

## Selection and identity

The page starts with a searchable relationship selector built from Facility `relationship_id` values in scope. It retains IDs in selector labels to distinguish relationships whose display name is missing or duplicated. Selecting a relationship filters Facility rows by exact Relationship_ID, and the monitoring population by that same selected ID.

A blank display name renders a dash in the banner, not an invented relationship name. The selector and separate ID display are identifiers, not replacement business names. If a global filter removes the selected ID, selection is cleared.

## Metrics and content

Headline metrics are TFA, OSUC, Outstanding, facility count and ROTCE. Facility count uses composite region + relationship + facility tuples in this view. Monetary comparisons select the same relationship from a compatible prior Facility snapshot.

ROTCE is shown only when the selected rows have one distinct numeric supplied value; multiple values produce an unavailable metric with a mixed-values note. This differs from the ranked Portfolio chart's first-supplied-value behavior and should remain explicit.

Exposure by Region compares TFA and OSUC and lists source assignments. Exposure by Product groups TFA. Monitoring indicators include expired CAs, expired facilities, past-due Covenants and CCM status information using their specific flags/statuses. Facility and related monitoring tables provide source identifiers and supporting details.

## State and hooks

`CreditPAL.settings.relationship` stores the selected ID; `deepTab` stores the local record view. Selection resets the table and triggers `ctx.render()`. `CreditSnapshots.compare` supplies Facility comparison readiness. `CreditPortfolioJourney.relatedDetail` resolves deeper records, using identifiers and context rather than matching display labels.

Page-level relationship selection and local drills are different scopes. Back/close should restore the relationship context. Export should reflect the current detailed/table scope, not every relationship in the workbook.

## Data considerations

Domain files can carry different dates; a relationship-level monitoring listing is not proof that its exposures can be joined to the current Facility amount. Exact exposure helpers enforce date/key/CA compatibility. Keep missing or ambiguous links visible. Never attach a balance to a record solely because the relationship name looks similar.

## Verification cases

Test selecting, clearing and filtering out a relationship; same-name different IDs; a blank label; inconsistent ROTCE values; missing prior Facility; cross-region facilities; unmatched monitoring; and related-view export after back/reset.

## Relevant local regression checks

Run from the complete development workspace, not a deployment-only clone:

```sh
node tools/test_pal_analysis.cjs
node tools/test_portfolio_journey.cjs
node tools/test_domain_pages.cjs
```

For shared runtime changes, also run the full suite and rebuild the generated page pairs. These command references identify coverage; they are not a claim that tests were rerun as part of this documentation-only handover.
