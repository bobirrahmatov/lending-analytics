# Lending Analytics landing

[Handover index](../README.md) · [Data contract](../excel-data-contract.md) · [Shared lifecycle](../functions-and-lifecycle.md)

## Entry points

| Item                                       | Value                                                                                      |
| ------------------------------------------ | ------------------------------------------------------------------------------------------ |
| Configuration page key                     | `lendingAnalytics`                                                                         |
| Native macro                               | [lendinganalytics.html](../../pages/lendinganalytics.html)                                 |
| Generated logic                            | [credit-lendinganalyticsPage.js](../../attachments/credit-lendinganalyticsPage.js)         |
| Generated renderer                         | [credit-lendinganalyticsHTMLPage.js](../../attachments/credit-lendinganalyticsHTMLPage.js) |
| Editable module(s), in development archive | `credit-landing.js`                                                                        |
| Render/derivation entry                    | `CreditHub.mount(root)`                                                                    |

## Excel dependencies

No Excel files. The landing bundle does not invoke the workbook loader.

## Purpose and content

This is the parent page for the 11 native dashboards. It renders the editorial introduction, hero image, three subject cards, explicit links to dashboards and an FAQ. It is navigation content, not a financial snapshot; it has no report-date KPI or previous-file comparison.

The native page ID is `3782729579`. Shared `credit-pages.js` resolves destinations. Links must remain separate for cards with multiple destinations so a user can choose the intended dashboard. The native Confluence sidebar supplies page-tree navigation.

## Assets and lifecycle

The published images are `lending-analytics-hero.jpg`, `lending-portfolio.jpg`, `lending-underwriting.jpg` and `lending-monitoring.jpg`. The macro preloads the hero at high priority. Missing image handlers hide the affected figure while retaining copy and navigation. The FAQ uses buttons with expanded state and inert/hidden answer panels.

The generated landing Page.js contains the sidebar adapter and `credit-landing.js`; it does not include the full dashboard logic. The matching HTMLPage.js still checks its build/page before mounting. Shared UI enhancement and sidebar refresh run after the content is inserted; the loading overlay is destroyed in `finally`.

## Making a change

Edit landing copy, card definitions or FAQ in the shared landing source. Update the image attachment name and preload reference together when changing a hero. Rebuild the landing pair and macro; changes to shared CSS/UI may affect all dashboards. A weekly workbook refresh does not require changing this macro.

## Verification cases

Open every dashboard link, collapse/expand the native sidebar, use the FAQ with keyboard controls and test a missing image. Confirm no workbook requests originate from the landing and that failed imagery does not remove navigation. Local image speed does not establish live attachment speed.

## Relevant local regression checks

Run from the complete development workspace, not a deployment-only clone:

```sh
node tools/test_landing_startup.cjs
node tools/test_all_pages.cjs
```

For shared runtime changes, also run the full suite and rebuild the generated page pairs. These command references identify coverage; they are not a claim that tests were rerun as part of this documentation-only handover.
