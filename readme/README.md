# Lending Analytics — developer handover

This is the developer guide for the **Confluence Data Center** application in this repository. It describes the implementation inspected on **3 December 2026**, based on application commit `28a0fc62855e3b209735becda8280051d292b3bf` and workbook contract **6**. It covers the actual Excel-only delivery, including its limitations. The separate Confluence Cloud port has a different host and transport integration; do not install these HTML macros in Cloud.

## Read these first

For a complete procedural handover, use the [60-page developer procedure PDF](procedures/Lending_Analytics_Developer_Procedure.pdf) or its [editable Markdown](procedures/Lending_Analytics_Developer_Procedure.md). The PDF follows the WCSpedia export layout and includes linked contents and hierarchical bookmarks.

1. [Architecture and libraries](architecture.md): runtime, bundled dependencies, directory ownership and deployment model.
2. [Functions, callbacks and lifecycle](functions-and-lifecycle.md): shared JavaScript modules, mounting, rendering, events, drills and cleanup.
3. [Excel data contract](excel-data-contract.md): exact attachment names, worksheet mappings, header conversion, dates, validation, blanks and comparisons.
4. [Development and verification](development-and-verification.md): obtain editable sources, build, format, test and review a change.
5. [Deployment and weekly refresh](deployment-and-weekly-refresh.md): macro configuration, attachment references and replacing current/previous files.
6. [Troubleshooting and implementation caveats](troubleshooting.md): known differences between fields and widgets, loading failures and host styling.

## Separate guide for each page/tab

| Page/tab                                    | Developer guide                                | Published macro                                         |
| ------------------------------------------- | ---------------------------------------------- | ------------------------------------------------------- |
| Lending Analytics landing                   | [Landing](tabs/landing.md)                     | [lendinganalytics.html](../pages/lendinganalytics.html) |
| Portfolio Overview                          | [Portfolio](tabs/portfolio.md)                 | [portfolio.html](../pages/portfolio.html)               |
| Underwriter Summary                         | [Summary](tabs/underwriter-summary.md)         | [overview.html](../pages/overview.html)                 |
| Underwriter Workload                        | [Workload](tabs/underwriter-workload.md)       | [workload.html](../pages/workload.html)                 |
| Relationship Deep Dive                      | [Deep Dive](tabs/relationship-deep-dive.md)    | [deepdive.html](../pages/deepdive.html)                 |
| Covenants                                   | [Covenants](tabs/covenants.md)                 | [covenants.html](../pages/covenants.html)               |
| Covenants Activity                          | [Activity](tabs/covenant-activity.md)          | [activity.html](../pages/activity.html)                 |
| CCM                                         | [CCM](tabs/ccm.md)                             | [ccm.html](../pages/ccm.html)                           |
| CA Expiration                               | [CA Expiration](tabs/ca-expiration.md)         | [ca.html](../pages/ca.html)                             |
| Facility Maturity                           | [Facility Maturity](tabs/facility-maturity.md) | [facility.html](../pages/facility.html)                 |
| Insurances                                  | [Insurances](tabs/insurances.md)               | [insurance.html](../pages/insurance.html)               |
| Appraisals                                  | [Appraisals](tabs/appraisals.md)               | [appraisals.html](../pages/appraisals.html)             |
| Trends inside Portfolio; compatibility page | [Trends](tabs/trends.md)                       | [trends.html](../pages/trends.html)                     |

The landing is the parent of 11 native dashboards. Trends is included here separately because it has its own data contract and compatibility renderer, although its configured native page ID points to Portfolio.

## Workbook field dictionaries

Each dictionary lists the header order, internal JavaScript field, type, encoding and definition from the current contract. Current and previous use the same schema.

- [Facility](data/facility.md)
- [Covenants](data/covenants.md)
- [Activity](data/activity.md)
- [CCM](data/ccm.md)
- [Insurances](data/insurance.md)
- [Appraisals](data/appraisals.md)
- [Portfolio aggregated history](data/history.md)
- [Optional Covenant history](data/covenant_history.md)

The operator-facing [Data Guide](../attachments/Data_Guide.html) and the 14 example workbooks in `attachments/` accompany these documents. Samples are synthetic; use them as schemas/examples, not as production data.

## Important handover boundary

GitHub contains deployable `attachments/`, native macro fragments in `pages/`, and this `readme/` folder. The editable shared application sources, build tools, package manifest, previews and tests are retained in the **separate `Development_Source.zip`**, not in this curated Git checkout. Obtain the matching archive from the maintainer before developing. A clone alone is suitable for deployment inspection but is not a complete build workspace.

Some historical local README/installation notes describe JSON manifests, Metadata sheets, Sources workbooks or separate CA/Maturity sheets. Those instructions have been superseded. The current deployment uses the fixed Excel filenames documented here. Internal identifiers such as `manifest`, `sources`, `owner_name` and `pal_*` remain in JavaScript for compatibility; they do not imply additional upload files or those header names in new workbooks.

These documents describe code behavior, not a guarantee of live Confluence access, performance or defect-free operation. For verification commands and what they establish, see [Development and verification](development-and-verification.md).
