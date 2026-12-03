# Deployment and weekly data refresh

## Native page configuration

Each file in [pages](../pages/portfolio.html) is a content-only fragment for its own Confluence Data Center HTML macro. Keep one matching dashboard root/configuration per page. Do not concatenate several page bundles into one macro.

The live CCM configuration has this shape:

```js
window.CREDIT_CONFIG = {
  mode: "production",
  dataMode: "workbooks",
  sampleData: false,
  allowSampleData: false,
  spaceKey: "wcs",
  page: "CCM",
  contextPath: "/confluence",
  baseUrl: "/confluence/download/attachments/3845862527/",
  pageIds: window.CREDIT_PAGE_IDS || {},
};
```

The supplied example macros deliberately have `sampleData: true` and `allowSampleData: true`. Change both to false for live data. The workbook no longer carries provenance metadata; the runtime cannot automatically distinguish synthetic and live rows. `sampleData` describes the uploaded source, while `allowSampleData` gates whether that source is permitted.

Load the page registry, UI helper, loading overlay, Highcharts, accessibility module, SheetJS, matching `Page.js`, then matching `HTMLPage.js` in the order shown in the supplied macro. Load the shared stylesheet too. Landing omits chart and Excel libraries and preloads its hero JPEG.

## Stable attachment references

Application files, images and workbooks are stored on attachment page `3845862527`. For example:

```text
/confluence/download/attachments/3845862527/Facility_current.xlsb
/confluence/download/attachments/3845862527/CCM_current.xlsx
/confluence/download/attachments/3845862527/credit-ccmPage.js
```

These are relative-to-origin URLs using the viewer's Confluence session. Keep exact case, underscores and extensions. The runtime does not search for alternative filenames or the latest dated name. Reupload a new version of the same attachment name; do not rename a weekly file to `CCM_2026_12_03.xlsx` without changing the contract and rebuilding.

If the attachment host or context path changes, update the macro/build configuration and page registry where appropriate. Updating a display title does not update the attachment URL. Default references do not use version query parameters or content hashes.

## Initial application installation

1. Upload the shared runtime assets and matched per-page logic/renderer attachments from the verified release.
2. Upload the required current workbooks and any previous/history files needed for the intended pages. Start from the example schemas, replacing synthetic rows with your prepared values.
3. Paste each matching fragment into its native page's HTML macro, set live/sample configuration deliberately, and confirm the native page IDs in `credit-pages.js`.
4. If requested, install `Space_Navigation.html` once in the existing space header/include. Attaching that HTML alone does not execute it.
5. Open each page as an ordinary intended viewer. Confirm attachment permissions, source dates, key totals, tables, comparisons and detail access.

Native Confluence permissions remain authoritative. There is no separate dashboard entitlement setup. Do not add a service account token to browser JavaScript.

## Weekly refresh

For each domain being refreshed:

1. Prepare the new current export using the same workbook filename, worksheet and headers. Publish values, not formulas. Include that source's own `Report_Date`.
2. Preserve the intended earlier snapshot as the corresponding `_previous` workbook. A previous file can be omitted if comparison is unavailable; do not relabel an unrelated snapshot as the previous period.
3. Validate populated types, same-source dates, identifiers and business totals upstream and with the workbook checks. Different domains may legitimately have different report dates.
4. Upload previous and current files as new attachment versions, completing the refresh before directing users to reload. Facility has only `Data`; no additional CA/Maturity tabs need updating.
5. Update `Portfolio_Aggregated_History.xlsx` when adding the consolidated trend period. Update optional `Covenants_History.xlsx` only when maintaining its historical records/controls.
6. Reload the dashboards and reconcile the displayed source dates and totals to the export. An already-loaded page retains its in-memory snapshot until reload.

Do not upload `credit-manifest.json`, `credit-previous.json`, Sources or Documents workbooks. There is no “manifest last” step. There are no Metadata tabs, release IDs or manually entered row counts in ordinary current/previous workbooks.

## Limits of a weekly update

Multiple attachment uploads are **not atomic**. A visitor during replacement may receive files from different upload moments. Independent source dates are allowed, and without release metadata the app cannot certify that all same-date uploads belong to one complete business release. Source/key/type checks and comparison eligibility do not solve that coordination problem. Complete the uploads together operationally and reconcile after refresh.

Previous snapshots are used per domain. Covenant exposure comparisons additionally need compatible Facility snapshots. Missing/different-date matches should show unavailable exposure rather than fabricate it. Historical aggregate rows cannot fill that gap.

## Images, fonts and version troubleshooting

The published landing assets are JPEG attachments: `lending-analytics-hero.jpg`, `lending-portfolio.jpg`, `lending-underwriting.jpg` and `lending-monitoring.jpg`. Keep these names synchronized with the landing macro/bundle. The hero is preloaded; other image loading still depends on transfer and decoding, so “instant” loading is not guaranteed.

Host fonts are inherited. Check the Confluence space stylesheet and font attachment access if typography differs from local preview. The dashboard's own CSS cannot make an unavailable font file load successfully.

A JSON 404 in the current Excel deployment indicates stale or mismatched logic/macros, or execution of a legacy path. Replace the matched application attachments and macros; do not create a dummy JSON file. A build mismatch message means the logic/renderer pair is from different builds. See [troubleshooting](troubleshooting.md).
