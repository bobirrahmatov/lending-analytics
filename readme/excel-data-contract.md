# Excel attachments and data contract

## How a workbook is referenced

The macro sets `CREDIT_CONFIG.baseUrl` to the attachment host. `CreditHub.mount` creates an `attachment(name)` helper that validates a filename and appends its URL-encoded value. `CreditWorkbooks.createLoader` looks up the exact filename and worksheet in the embedded `CreditWorkbookContract`, then calls `CreditDataCache.readBuffer`. SheetJS decodes the bytes and `CreditExcel.parse` converts worksheet headers to internal fields.

```text
CREDIT_CONFIG.page = "CCM"
  -> primaryDomains.CCM = ["CCM"]
  -> contract key "ccm", current "CCM_current.xlsx", sheet "Data"
  -> /confluence/download/attachments/3845862527/CCM_current.xlsx
  -> CreditExcel.parse(buffer, { sheetName: "Data", dataOnly: true, ... })
  -> Report_Date becomes as_of_date; Underwriter becomes owner_name
  -> dataset monitoring, category CCM
  -> CreditMonitoring.main("CCM", filteredRows)
```

There is **no data JSON manifest to upload**. `manifest` in the loader is an in-memory compatibility object. `sources` is an internally constructed source-control dataset. Neither requires `credit-manifest.json`, Sources workbooks or a separate settings sheet.

## Files and worksheets

| Contract key     | Current attachment                  | Previous attachment        | Worksheet(s)                                 | Dataset/use                                         |
| ---------------- | ----------------------------------- | -------------------------- | -------------------------------------------- | --------------------------------------------------- |
| facility         | `Facility_current.xlsb`             | `Facility_previous.xlsb`   | `Data`                                       | Portfolio rows; derived CA and Facility obligations |
| covenants        | `Covenants_current.xlsx`            | `Covenants_previous.xlsx`  | `Data`                                       | Monitoring / COVENANTS                              |
| activity         | `Activity_current.xlsx`             | `Activity_previous.xlsx`   | `Data`                                       | Covenant events / activity                          |
| ccm              | `CCM_current.xlsx`                  | `CCM_previous.xlsx`        | `Data`                                       | Monitoring / CCM                                    |
| insurance        | `Insurances_current.xlsx`           | `Insurances_previous.xlsx` | `Data`                                       | Monitoring / INSURANCE                              |
| appraisals       | `Appraisals_current.xlsx`           | `Appraisals_previous.xlsx` | `Data`                                       | Monitoring / APPRAISALS                             |
| history          | `Portfolio_Aggregated_History.xlsx` | None                       | `Data`                                       | Consolidated trend aggregates                       |
| covenant_history | `Covenants_History.xlsx`            | None                       | `Data`, `Portfolio`, `Snapshots`, `Controls` | Optional historical supporting records              |

There are 14 sample files. Facility is XLSB; the other 12 files are XLSX. There is no fallback to Facility XLSX or JSON. All ordinary current/previous files have only `Data`. Optional Covenant history's `Snapshots` and `Controls` are its explicit historical contract, not the retired `Metadata` tab.

## Which page loads which files

| Page                           | Startup source domains / data                                                                          |
| ------------------------------ | ------------------------------------------------------------------------------------------------------ |
| Landing                        | No workbook requests                                                                                   |
| CCM                            | CCM current/previous only; details also remain isolated                                                |
| Activity                       | Activity current/previous                                                                              |
| CA Expiration                  | Facility current/previous; derives CA rows from `Data`                                                 |
| Facility Maturity              | Facility current/previous; derives Facility rows from `Data`                                           |
| Insurances                     | Insurances current/previous                                                                            |
| Appraisals                     | Appraisals current/previous                                                                            |
| Covenants                      | Covenants, Facility and Activity; optional Covenant history                                            |
| Portfolio                      | Facility and monitoring domains; aggregated history for its Trends section                             |
| Underwriter Summary / Workload | Facility-derived CA/Facility plus Covenants, CCM, Insurance and Appraisals                             |
| Relationship Deep Dive         | Facility and monitoring domains                                                                        |
| Legacy `trends` renderer       | History for rendering; loader has no dedicated `trends` domain selection, so initialization is broader |

Previous files are independently optional. Their failures can disable comparisons without hiding valid current data. Outside CCM, a drill or expanded analysis may call `prepareDetailSources` and broaden supporting-source loading. Startup scoping is not a promise that later interactions never need other files.

## Headers, mapping and ownership

Headers use readable underscore names, such as `Report_Date`, `Relationship_ID` and `Lead_Underwriter`. They map to stable internal JavaScript names. Examples:

| Source                       | Excel header       | JavaScript field    |
| ---------------------------- | ------------------ | ------------------- |
| All ordinary snapshots       | `Report_Date`      | `as_of_date`        |
| Facility                     | `Fac_Amount`       | `tfa`               |
| Facility                     | `Lead_Underwriter` | `owner_name`        |
| Domain monitoring / Activity | `Underwriter`      | `owner_name`        |
| Domain monitoring / Activity | `Underwriter_ID`   | `owner_id`          |
| CCM                          | `Client_Name`      | `relationship_name` |
| Activity                     | `Maker_Date`       | `event_date`        |

Use the [field dictionaries](README.md#workbook-field-dictionaries) for the complete ordered mapping. The parser maps by header, but retain the supplied column order for consistent upstream exports and review. Supported aliases are explicitly listed; do not invent alternatives. `source_header` in the schema records lineage and does not automatically make every historical name an accepted alias.

Facility retains the LPTM-oriented source order. Covenants and Activity come from their own Covenant reporting feeds, not LPTM. Insurance and Appraisals each have their own contract. Historical `pal_*` internal names remain implementation details; new spreadsheet headers use business names.

## Accepted values and structural checks

- Start the header row at A1. Keep headers even when every value in a column is blank. Do not merge cells.
- Publish prepared scalar values. Formulas and Excel error cells are rejected, including formulas with cached results.
- All cell values may be blank, including identifiers, names, flags, dates and amounts. Blanks stay null; they are not automatically zeros, dates or business identities.
- Populated identifiers/text fields must be Excel text cells. Preserve leading zeros. Numeric-text tolerance applies to numeric fields, not identifiers.
- Dates must be ISO `YYYY-MM-DD` strings or Excel integer calendar dates with a date format. Ambiguous locale strings and timestamps are not silently interpreted as dates.
- Yes/No-encoded fields are text `Yes` or `No`, not worksheet checkboxes. `decode` converts them at the loader boundary. PSE and commitment use their own encodings; inspect the dictionary.
- Numeric fields accept actual finite numbers or valid numeric text: `1234.50`, `1,234.50`, `1 234.50`, `-12.5`, `1e3`, `(1,234.50)`. They do not strip currency symbols, guess decimal commas or accept partial strings. Integer fields must evaluate to integers.
- Each attachment must be **smaller than 10,000,000 bytes**. Reader bounds are 200,000 data rows and 256 columns per sheet. XLSB compression does not remove decoded-memory or parsing limits.
- Full field/type validation happens when a source sheet is parsed; combined datasets retain key/category checks. Allowing blanks does not disable structural validation or checks on populated duplicate/inconsistent identifiers.

Missing or generic numbered display names are shown as a dash/empty. The dashboard does not invent “Banker 01” or “Relationship 1” for real missing data. Exact IDs remain separate from labels and should be used for joins. Some older aggregation paths have legacy display-name grouping; see [caveats](troubleshooting.md).

## Report dates and comparisons

Each domain owns its report date. CCM and Covenants do **not** have to match Facility. More than one populated `Report_Date` within a snapshot source sheet is invalid. A blank date may be filled from the single known date in that same source; an entirely undated source stays undated. Historical dates are not guessed.

`CreditSnapshots.validate` and `compare` use the supplied previous file and compatible source identity/coverage. The previous report date must be earlier for a comparable snapshot. These are not automatically “yesterday” or “previous weekday.” UI labels carry the supplied periods; missing or incompatible previous data is unavailable, not zero change.

For a comparable numeric metric:

```text
absolute change = current metric - previous metric
percentage change = absolute change / previous metric × 100
```

Zero previous denominators need explicit presentation; for example, Portfolio coverage displays `New` when the current count is nonzero and the prior count is zero. Do not generalize one widget's zero-denominator text to every chart.

Cross-domain exposure joins are stricter than page loading: they require exact identifiers, compatible CA context and matching reporting dates. Different domain dates should leave an exposure unavailable rather than prevent the page from loading or silently use a stale balance.

## Source grains

| Dataset          | Interpretation                                                                            |
| ---------------- | ----------------------------------------------------------------------------------------- |
| portfolio        | Facility snapshot records and prepared measures/eligibility fields                        |
| monitoring       | Source obligations/associations, including derived CA/Facility obligations                |
| activity         | Events, not unique covenants or a current backlog                                         |
| history          | Disjoint aggregate dimensions per date, not individual facilities                         |
| covenant history | Dated supporting source associations plus optional exact portfolio snapshots and controls |

Covenant associations can repeat facility balances. Deduplicate exposure using the shared risk/linkage helpers before summing it. Never sum ROTCE ratios, historical balances across dates, or event counts into obligation totals. Aggregated history is exclusively for Trends; it cannot substitute for `_previous` facility records.

## Derived CA and Facility obligations

`CreditWorkbooks.deriveFacility(rows, category)` consumes Facility `Data` separately for current and previous periods.

- CA groups by relationship + CA. Explicit non-CM rows are excluded; EMEA requires `CA_Review = Yes`. Unknown eligibility remains unavailable rather than fabricated. It uses `CA_Expiration_Date`.
- Facility groups by relationship + facility. It uses `Maturity_Date`; `Maturity_Basis = DEMAND` leaves dated maturity unavailable.
- Missing IDs do not merge unrelated source rows. Conflicting dates within a group produce unknown status. Conflicting underwriter IDs clear the derived assignment.
- Past due means due date before report date. Coming due means today through report date plus three calendar months, clamped to the target month end. Later dated records are open.
- Facility critical means at least 60 days past due. CA does not infer a critical authorization workflow. Source deferral/approval workflows are not invented.

See the two [page guides](tabs/ca-expiration.md) and [Facility Maturity guide](tabs/facility-maturity.md) for presentation and test cases.

## Adding a field safely

Edit `source/dashboard/workbook-contract.json`, keeping the public header separate from the internal field. Choose a type and encoding, update the upstream export and current/previous examples consistently, regenerate the embedded contract and Data Guide, then update the consuming widget and tests. An extra header alone does not make a chart use it. Review legacy aliases and any populated-value validation in `CreditHub.validateRows`.

The dashboard is a presentation and calculation layer, not a replacement for upstream data standardization. Never “repair” missing business identifiers by generating synthetic ones during loading.
