# Base IMIS v2.6.0 — CWIS Indicators and Country Localization Detailed Technical Release Notes

## 1. Purpose and Scope

Document the CWIS implementation, database dependencies and deployment requirements accompanying the [main release notes](RELEASE_NOTES.md). This is a CWIS-scoped release description, not a declaration that unrelated changes on the current checkout are approved for production. Select and verify the release commit before deployment.

The expected catalogue contains the following entries. Registration does not mean that each municipality has supplied sufficient data or completed approval.

| Outcome                                | Main indicators | Supporting counts | Registered entries |
| -------------------------------------- | --------------: | ----------------: | -----------------: |
| Equity                                 |              15 |                 0 |                 15 |
| Safety                                 |              42 |                 3 |                 45 |
| Sustainability                         |               9 |                 0 |                  9 |
| Responsibility                         |              21 |                 0 |                 21 |
| Accountability                         |              29 |                 0 |                 29 |
| Resource Planning and Management (RPM) |              43 |                 0 |                 43 |
| **Total**                        |   **159** |       **3** |      **162** |

The three supporting counts are SF-0a, SF-0b and SF-0c. Country-specific selections can contain fewer entries than the full catalogue.

## 2. Summary of Changes

| ID / PR                   | Area              | Previous behavior                                          | New behavior                                                              | Impact                        |
| ------------------------- | ----------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------- | ----------------------------- |
| Pending release reference | Country selection | Limited country context                                    | All/NP/BD setting, mappings and generation context                        | Settings, inputs and reports  |
| Pending release reference | Source forms      | Existing operational sources and older CWIS coverage       | Annual forms across six outcomes, retained evidence and approval workflow | Data entry and review         |
| Pending release reference | Calculations      | Older Safety generation and limited outcome coverage       | Revised SF-1, additional Safety dispatch and new outcome calculators      | Database routines and outputs |
| Pending release reference | Treatment Plants  | No explicit annual reuse source in the existing plant form | Plant/year measurements with import/export integration                    | Forms and annual source table |
| Pending release reference | Authorization     | Municipality super-admin could lack approval permission    | Targeted additive permission migration                                    | Actions and review pages      |
| Pending release reference | Reporting         | Renderer/country/chart inconsistencies                     | Server-selected country, saved-result filtering and PDF chart fixes       | Dashboard, Excel and PDF      |

## 3. Functional Changes

### 3.1 Country Settings and Indicator Selection

- **Background / requirement:** Support configured country applicability without duplicating the indicator definitions.
- **Affected pages or modules:** CWIS Settings, Indicator Generation Data, Generator, monitoring/dashboard and exports.
- **Workflow:** Edit CWIS Settings, save the applicable country, then enter/review annual sources and generate for the intended year. `CwisIndicatorService` reads `active_country` from `public.site_settings` and the mappings used by `cwis.indicators_for_country(...)`.
- **Permissions / roles:** Existing settings and reporting permissions remain applicable. Country selection does not confer approval permission.
- **Validation / edge cases:** All is the full configured catalogue, not a merger of independently stored national datasets. Existing `cwis.data_cwis` results remain year-based; `cwis.generation_runs` supplies their country context. Results are not relabelled when the active country changes.

### 3.2 Annual Forms, Evidence and Approval

- **Background / requirement:** Collect annual quantitative and evidence-based inputs consistently for all six outcomes.
- **Affected pages or modules:** Add Indicator Data popup, outcome forms, shared listing, detail/review pages and protected evidence routes.
- **Workflow:** Select the applicable outcome/year, save an incomplete Draft or submit validated data, review the saved inputs/evidence, then Save and Approve. Approved sources are read-only. Approval and result generation are separate operations.
- **Permissions / roles:** `Approve CWIS` gates approval. The new permission migration grants it only to the existing `Municipality - Super Admin` role on the `web` guard and preserves other role permissions. Other roles do not receive a blanket grant.
- **Validation / edge cases:** Country/year duplicate checks and required-field rules apply. Applicable Yes answers require their own supporting evidence on submission/approval; an already saved valid attachment can satisfy the requirement. Evidence accepts PDF, DOC and DOCX up to 5,120 KB per file. A larger aggregate request must still fit server/proxy limits. AJAX validation keeps selected files while the current form remains open; browser refresh does not retain local file selections.

Equity field definitions are stored in `cwis.form_fields`. Other outcome forms also depend on their deployed configuration/service definitions; installing only that table does not install every outcome form. Existing evidence references and physical files must be preserved together. The Equity storage helper turns upload failures into field errors rather than a partial successful save.

### 3.3 Generation and Safety Calculations

- **Workflow:** The generation controller validates the reporting year and applicable source approvals. `public.generate_cwis_with_rpm(year)` enters nested outcome wrappers and the existing row-creation/calculation flow. Individual updaters read approved annual inputs and relevant IMIS operational records, write `cwis.data_cwis`, and retain generation context/audit records.
- **Revised SF-1:** Uses the confirmed private-toilet household basis; related SF-1 functions apply their documented service-chain/source rules. SF-1b uses the previous-year eligible containment records.
- **SF-1e:** Transaction/trip volumes are summed without treating every trip as a daily rate. Annual plant capacity includes the annualization factor; collection volume is annualized only when explicitly configured as a daily rate.
- **SF-1g:** Uses the configured BOD threshold with strict less-than comparison. Review the saved threshold and sample-year scope.
- **Additional Safety:** Adds waiting-time, public-space and qualitative worker/policy inputs and dispatch. SF-3d/SF-4c default to the confirmed literal sum of waiting time divided by users. Do not describe this as a conventional weighted mean.
- **Preserved behavior:** Other older Safety formulas outside the revised scope are retained. SF-0a/SF-0b/SF-0c are counts, not percentage indicators.
- **Open clarification:** SF-6f residential scope remains pending until the responsible owner confirms the intended scope; do not silently choose it during deployment.

Sustainability reuse percentages use the plant's explicit annual measurements. SS-2 and SS-3 follow the confirmed written equations as ratios, without an added multiplication by 100. Qualitative indicators use their approved answers/evidence rather than invented numeric scores. Missing inputs can legitimately yield No data and must not be silently presented as zero.

### 3.4 Treatment Plant Annual Measurements

- **Affected pages or modules:** Treatment Plant add/edit/show and related spreadsheet import/export.
- **Storage:** `cwis.treatment_plant_annual_sustainability`, linked to `fsm.treatment_plants.id`; these are not extra annual columns on the plant master record.
- **Fields:** `data_year`, `treated_effluent_generated_volume`, `treated_effluent_reused_volume`, `treated_biosolids_generated_volume`, and `treated_biosolids_reused_volume`.
- **Validation / edge cases:** Unique plant/year, nonnegative measurements and reused volume not exceeding generated volume. Data Year is explicit, not inferred from `created_at`. These are annual-average KLD measurements; the reuse calculation uses the data year corresponding to the reporting year's previous year.

### 3.5 Dashboard and Export

Applicable indicators display as outcome-colored values/charts. Finite Safety percentages can render as doughnuts; ratios and supporting counts must not be forced into percentage charts. Missing values remain No data.

PDF generation reads saved results on the server and uses the active server-side country for content and filename. It does not depend on browser canvas IDs. PDF readiness still requires a working renderer and writable temporary storage in the actual web runtime. An administrator must inspect logged renderer failures; a generic error banner alone does not identify the root cause.

## 4. API and Integration Changes (if applicable)

These are authenticated web interfaces; no new public third-party API contract is introduced.

| Field                         | Detail                                                                                                                                                                                         |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Listing                       | GET `/cwis/generator-data` and `/cwis/generator-data/data`                                                                                                                                 |
| Equity source                 | GET `/cwis/generator-data/create`; POST `/cwis/generator-data`; PUT `/cwis/generator-data/{submission}`                                                                                  |
| Other outcome sources         | Corresponding `/cwis/{outcome}-data` route families for safety, sustainability, responsibility, accountability and rpm                                                                       |
| Review / approval / calculate | GET `/{submission}/review`; POST `/{submission}/approve`; POST `/{submission}/calculate`, under the appropriate source route family                                                      |
| Evidence                      | GET `/cwis/generator-data/{submission}/documents/{document}` for Equity; corresponding outcome source routes for the other forms                                                             |
| PDF request                   | POST `/cwis/chart/download-pdf`; authenticated `List CWIS` access, integer year from 1 through 9999; optional country must be a valid configured code                                      |
| PDF response                  | PDF download with server-selected country filename, `X-CWIS-Country` and private/no-store cache control; invalid input returns 422, unauthorized access 403 and handled renderer failure 503 |
| Authentication / validation   | Session authentication, CSRF and operation-specific authorization remain required. Form save/update/approve actions use relative URLs; POST/PUT endpoints are not converted to GET             |
| External dependency           | Existing NSD publication actions remain; verify configured environment credentials/connectivity and external acceptance separately                                                             |

Review the actual route/controller before scripting an endpoint: the route-family notation above is explanatory, not a literal URL or a guarantee of identical request payloads across outcomes.

## 5. Database Changes (if applicable)

| Migration / Script                                                | Tables / Fields                                                                                                          | Purpose                                                         | Execution order / risk                                              |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------- | ------------------------------------------------------------------- |
| Nine files in `database/migrations/cwis/equity`                 | Equity submissions, subsidies, personnel, policy, documents; shared country mappings, form fields and generation context | Equity sources, common country support and calculation dispatch | Keep original filenames; SQL dependencies must ship with migrations |
| 27 October Safety install/settings and 29 October SF-1e alignment | Safety functions and site settings                                                                                       | Revised parameters/calculators                                  | Replaces installed functions; review existing configured values     |
| 29 October Sustainability source/audit/plant/install migrations   | Sustainability submissions/financials/campaigns and annual plant measurements                                            | Sources, approval audit and calculations                        | Source tables before calculator installation                        |
| 30 October Responsibility tables/install migrations               | Responsibility submissions and answers                                                                                   | Qualitative source workflow and generation                      | Preserve existing evidence paths                                    |
| 31 October Accountability and RPM table/install migrations        | Outcome submissions and answers                                                                                          | Additional outcome workflow and generation                      | Deploy outcome code and SQL together                                |
| 4 November count and emptying-helper migrations                   | Supporting count functions and shared helper                                                                             | Whole-number counts; integer-status compatibility               | No conversion of operational emptying-status data                   |
| 7 November Safety D2.2 source/install migrations                  | Safety submissions, answers, waiting times, public spaces and generation audit                                           | Additional source UI, metadata and calculation dispatch         | Installer also invokes the Safety metadata seeder                   |
| 18 November approval-permission migration                         | Permission and existing municipality super-admin role assignment                                                         | Restore intended reviewer access                                | Additive; rollback deliberately does not revoke prior grants        |

The [main release notes](RELEASE_NOTES.md#42-upgrade-from-previous-version) list all scoped paths: **nine nested files plus eighteen root files = 27 migrations**. Laravel orders pending files by migration filename; preserving names avoids rerunning moved Equity migrations.

**Required metadata:** `cwis.data_source` is the indicator catalogue; `cwis.indicator_country` stores country assignments; `cwis.form_fields` stores Equity form definitions. `cwis.data_cwis` contains generated annual results, not form labels. Preserve metadata when preparing an empty operational dataset. Do not truncate these tables as a substitute for an approved data-cleaning plan.

**Seeders:** Use the seven exact classes in the main release notes, including namespaced Equity catalogue/form seeders and all outcome data-source seeders. Review legacy fixed-ID catalogue collisions and municipality-specific country assignments before running them. Do not use example mappings or the broad application seeder as a production repair.

**SQL assets:** Ship `database/sql/cwis/equity` including the original Equity submission guard needed for rollback, together with `cwis_safety_revised.sql`, `cwis_safety_counts.sql`, `cwis_safety_d22.sql` and the Sustainability/Responsibility/Accountability/RPM calculation SQL files under `database/sql`. Migrations install these definitions; changing an SQL file alone does not rerun an applied migration.

**Data migration/backfill:** These notes do not authorize deletion, automatic historical result regeneration or a bulk evidence move. Review existing IDs, uniqueness conflicts, source approval state and result country context on a restored staging copy first. Preserve the complete database and uploads before applying function replacements.

## 6. Configuration, Infrastructure and Dependencies

| Item                 | Old behavior                                      | New requirement                                                               | Action                                                                                                      |
| -------------------- | ------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| PHP / dependencies   | Existing application runtime                      | PHP compatible with `^8.1` and the approved Composer lockfile               | Install locked production dependencies through the approved build procedure                                 |
| PostgreSQL / PostGIS | Existing operational database                     | Existing schemas and legacy functions plus CWIS migrations                    | Verify baseline; scoped CWIS migrations do not bootstrap the whole application                              |
| Country              | Earlier/default setting may remain                | Reviewed All/NP/BD setting and applicable mappings                            | Confirm saved value and catalogue after seeding                                                             |
| Safety choices       | Older settings may be incomplete                  | Household basis, volume unit, waiting aggregation and SF-6f scope             | Review settings after migrations; do not override confirmed municipality values blindly                     |
| Storage              | Root-created directories may be unwritable by PHP | Persistent uploads and temp directories writable by verified web UID/GID      | Correct scoped ownership/group access; never use world-writable permissions as the default fix              |
| Upload limits        | Default PHP/proxy limits                          | Multiple valid files may exceed default aggregate limits                      | Review `upload_max_filesize`, `post_max_size` and proxy request limits; retain 5 MB per-file validation |
| PDF                  | Binary path/quotes may differ per environment     | Executable `wkhtmltopdf`, correct `WKHTML_PDF_BINARY`, writable temp path | Test inside the actual application container/runtime and clear cached configuration                         |
| HTTPS                | Reverse proxy can expose incorrect scheme         | Correct environment, URL and explicitly trusted forwarded protocol            | Verify final network requests; do not weaken CSRF or authorization                                          |
| Authorization cache  | Existing permission cache may omit new grant      | New permission migration and cache refresh                                    | Verify both visible actions and denied unauthorized requests                                                |

Evidence may use existing public-disk Equity references and private `storage/app/cwis/{outcome}-documents` locations for other outcomes. Do not bulk relocate files or expose private documents with a public symlink. Maintain stored disk/path references and authorized delivery.

## 7. Deployment and Rollback Runbook

### Preconditions

- [ ] Approved release SHA/tag, previous version and maintenance owner recorded.
- [ ] Full database, uploads and environment/configuration backups created and recovery approach reviewed.
- [ ] Upgrade tested on a restored staging copy, including existing catalogue IDs and country assignments.
- [ ] Actual Compose service, environment, database and shared storage confirmed; the repository does not prescribe a universal Compose deployment.
- [ ] Web UID/GID, upload limits, PDF renderer and temporary storage checked.
- [ ] Queue/scheduler and other writers scheduled for pause; user acceptance and reopening owner identified.

### Deployment Procedure

1. Pause writers and enter maintenance mode. Deploy the approved complete code/image, with migrations and SQL assets; preserve production configuration and `APP_KEY`.
2. Install locked production dependencies through the approved deployment build. Do not run `composer update`.
3. Run the complete scoped migration and reviewed metadata-seeder commands in section 4.2 of the main notes. Choose Docker Compose or direct PHP, not both. Stop on failure; do not continue through missing migrations or seeders.
4. Complete storage/renderer/settings checks, then clear application and permission caches. Verify the migration status and catalogue before generating any results.
5. Perform the acceptance checks in section 8. Reopen only after the release owner approves; resume paused writers and monitor errors.

For direct PHP, the complete migration command corresponding to the Docker block is:

```bash
php artisan migrate --force \
  --path=database/migrations/cwis/equity \
  --path=database/migrations/2026_10_27_000001_install_revised_cwis_safety_functions.php \
  --path=database/migrations/2026_10_27_000002_configure_cwis_safety_parameters.php \
  --path=database/migrations/2026_10_29_000001_align_sf_1e_document_formula.php \
  --path=database/migrations/2026_10_29_000002_create_cwis_sustainability_draft_tables.php \
  --path=database/migrations/2026_10_29_000003_add_sustainability_approval_audit.php \
  --path=database/migrations/2026_10_29_000004_create_treatment_plant_annual_sustainability.php \
  --path=database/migrations/2026_10_29_000005_install_cwis_sustainability_calculations.php \
  --path=database/migrations/2026_10_30_000001_create_cwis_responsibility_tables.php \
  --path=database/migrations/2026_10_30_000002_install_cwis_responsibility_calculations.php \
  --path=database/migrations/2026_10_31_000001_create_cwis_accountability_tables.php \
  --path=database/migrations/2026_10_31_000002_install_cwis_accountability_calculations.php \
  --path=database/migrations/2026_10_31_000003_create_cwis_rpm_tables.php \
  --path=database/migrations/2026_10_31_000004_install_cwis_rpm_calculations.php \
  --path=database/migrations/2026_11_04_000001_install_cwis_safety_count_indicators.php \
  --path=database/migrations/2026_11_04_000002_align_cwis_emptying_status_helper.php \
  --path=database/migrations/2026_11_07_000001_create_cwis_safety_d22_sources.php \
  --path=database/migrations/2026_11_07_000002_install_cwis_safety_d22_functions.php \
  --path=database/migrations/2026_11_18_000001_grant_cwis_approval_to_municipality_super_admin.php
```

Use the same prefix substitution for maintenance, seeders and cache commands: `sudo docker compose run --rm artisan` becomes `php artisan`. This does not remove any of the preconditions or seeders from the complete procedure.

If using `storage:setup`, run it as the verified application user rather than creating new root-owned upload folders. For example, after setting the actual environment-specific IDs:

```bash
: "${APP_UID:?Set the verified web runtime UID}"
: "${APP_GID:?Set the verified web runtime GID}"
sudo docker compose run --rm --user "$APP_UID:$APP_GID" artisan storage:setup
```

This command creates/checks required storage directories; it is not proof that an already deployed web process has correct ownership, mounts or renderer access. Existing ownership problems require a reviewed scoped correction.

### Rollback / Recovery

Keep maintenance mode and writers paused after a failed deployment. Record the failure, pending/applied migration state and exact code reference before selecting recovery. Do not use an unreviewed blanket `migrate:rollback`: function replacements, preserved permission grants and source-data dependencies are not guaranteed to reverse cleanly as one batch.

Prefer the pre-agreed coordinated restore of application code, database and affected persistent files when rollback is required. Some migration SQL retains function backups, but restoring those routines is a database-owner task, not a substitute for a complete backup or a tested recovery plan. Do not delete new evidence to make old code start. Verify restored authorization, uploads, generation and reporting before reopening. Recovery has not been executed or certified as part of preparing these notes.

## 8. QA and Acceptance Summary

| Test area                      | Verification performed                                                                         | Result                                   | Evidence / ticket                                     |
| ------------------------------ | ---------------------------------------------------------------------------------------------- | ---------------------------------------- | ----------------------------------------------------- |
| Documentation/source alignment | Reviewed relevant routes, controllers/services, migration inventory, configuration and seeders | Static review only                       | Repository source; release owner to link approved SHA |
| Migration and link inventory   | Release-document paths and command references checked during preparation                       | Documentation check only                 | Release documentation validation                      |
| Fresh/upgrade deployment       | Requires compatible baseline and restored staging data                                         | Pending current staging execution        | Deployment owner to attach log                        |
| Draft / submit / approval      | Requires all six outcomes, invalid inputs and municipality/unauthorized roles                  | Pending current acceptance               | QA owner to attach cases/results                      |
| Evidence                       | Requires retained attachment, missing per-answer evidence, PDF/DOC/DOCX and size-limit cases   | Pending current acceptance               | QA owner to attach evidence                           |
| Generation                     | Requires approved sources, country/year context, revised Safety and missing-data cases         | Pending current acceptance               | Database/functional owner to confirm                  |
| Treatment Plant                | Requires annual row add/edit/remove/reload and spreadsheet round trip                          | Pending current acceptance               | QA owner to confirm                                   |
| Dashboard / Excel / PDF        | Requires matching country/year results, charts, renderer and runtime permissions               | Pending environment verification         | QA/deployment owner to confirm                        |
| Rollback                       | Requires restored data/files and service verification                                          | Not executed for this documentation task | Recovery owner to approve                             |

Preparing these notes does not constitute a new application test run, production deployment or formal QA sign-off. No migrations or data-cleaning operations are authorized by the QA table. Complete regression and acceptance evidence before publication.

## 9. Risks, Limitations and Known Issues

| Issue / Risk                              | Impact                                                                                              | Mitigation / Workaround                                                           | Owner / Follow-up          |
| ----------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | -------------------------- |
| SF-6f scope awaiting confirmation         | Indicator may remain unavailable                                                                    | Confirm intended residential scope before setting it                              | CWIS functional owner      |
| Year-based result storage                 | Cannot preserve independent simultaneous NP/BD result sets for one year in the current result table | Use recorded generation country; do not relabel results after switching           | Reporting/database owner   |
| Missing source or historical attributes   | No data or limits on historical interpretation                                                      | Complete approved annual inputs; document operational-source snapshot limitations | Municipality/data owner    |
| Partial code/schema/metadata deployment   | Missing outcomes, fields or undefined functions                                                     | Deploy complete scoped changes and required seeders together                      | Deployment owner           |
| Existing catalogue IDs or custom mappings | Seeder conflict or unexpected applicability                                                         | Review restored staging data and configured mappings before seeding               | Database owner             |
| SQL file changed after migration ran      | Installed function remains unchanged                                                                | Deliver a reviewed new update migration; do not falsify migration history         | Development/database owner |
| Root-owned storage or missing renderer    | Upload or PDF failure                                                                               | Verify web-runtime ownership, persistent mounts, binary and temp access           | Infrastructure owner       |
| Release metadata and acceptance pending   | Notes cannot certify a published release                                                            | Record approved tag/date/baseline and QA approval before publication              | Release owner              |

## 10. Supporting Files and References

- [Main GitHub release notes](RELEASE_NOTES.md)
- [CWIS technical documentation](<https://github.com/base-imis/web_app/blob/master/documentations/code_documents/07%20-%20CWIS%20IMS.md>)
- [Data dictionary](https://github.com/base-imis/web_app/blob/master/documentations/data_dictionary/data_dictionary.md)
- Deployment runbook in Section 7: include the 18 November approval migration even where older examples end on 7 November.
- Source implementation: `routes/web.php`, `app/Http/Controllers/Cwis`, `app/Services/Cwis`, `app/Support/CwisEvidence.php`, and outcome definitions under `config`.
- Reporting: `app/Http/Controllers/ChartController.php`, `public/js/cwis-pdf-export.js`, `config/snappy.php` and CWIS report/dashboard views.
- Database: `database/migrations/cwis/equity`, scoped root migrations listed above, `database/sql/cwis/equity`, outcome SQL assets and required metadata seeders.
- Approval: `database/seeders/CwisApprovalPermissionSeeder.php` and `database/migrations/2026_11_18_000001_grant_cwis_approval_to_municipality_super_admin.php`.

Private study documents, training decks, local data, credentials and unrelated branch changes are not release package dependencies. Record approved GitHub PR/ticket/release links at publication rather than treating a local test branch as the release baseline.

## 11. Change History

| Document revision | Date       | Editor                          | Change                                                                                                                                                                                                  |
| ----------------- | ---------- | ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1.0               | 2026-11-12 | **IMIS Development Team** | CWIS release notes in the supplied format, including full catalogue, country selection, source workflows, Safety, Treatment Plant inputs, metadata deployment, authorization and reporting requirements |
| 1.1               | 2026-12-29 | **IMIS Development Team** | Aligned release version and supporting references with v2.6.0.                                                                                                                                          |
