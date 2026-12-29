# Base IMIS v2.0.0 — Detailed Technical Release Notes

## 1. Purpose and Scope

The Scheduled Desludging Module (SDM) incorporates learnings and operational experiences from the customization and implementation of IMIS for the scheduled desludging initiative of **Dhaka North City Corporation (DNCC), Bangladesh**. The original initiative focused on digitizing planned desludging in DNCC's Zone 3 using GIS-based building and containment information. These experiences informed improvements incorporated into Base IMIS for broader municipal use.

This release adds Scheduled Desludging and Scheduled Desludging Reintegration to the existing Fecal Sludge Information Management System (FSIMS). The module generates a temporary service queue from containment, building, provider-coverage and scheduling data, prioritizes containments, proposes service dates, and assigns operational providers by ward. Service Provider contract and ward-coverage enhancements support that assignment process. Configurable scheduling parameters allow the implementation to accommodate DNCC's local operating requirements and those of other target municipalities.

An accepted schedule is handed to the existing application form; a disagreed schedule moves to reintegration. The established application → emptying → sludge collection → feedback records remain the service chain. Supervisory Assessment is not part of this module's intended workflow.

Audience: PM, Technical Team, QA, Implementation Team and deployment owners. The scheduling-only boundary excludes ANF, multi-trip, sludge collection log, Places and expanded API work. Supervisory Assessment is not an intended workflow stage; its residual dependency is a release gate. The reviewed package records 2026-10-13 as its preparation date, not the release date.

## 2. Summary of Changes

| Commit ID                                                                                                                                | Area                   | Previous behavior                                            | New behavior                                                                          | Impact                |
| ---------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------------------- | --------------------- |
| [`142cc69e`](https://github.com/base-imis/web_app/commit/142cc69e)                                                                      | Scheduled Desludging   | Existing application-based service chain                     | Generated queue, priority/date allocation, regeneration and provider matching         | User / DB             |
| [`142cc69e`](https://github.com/base-imis/web_app/commit/142cc69e)                                                                      | Reintegration          | No scheduled reintegration workflow documented               | Disagreed containment can re-enter application confirmation                           | User / DB             |
| [`88c209f4`](https://github.com/base-imis/web_app/commit/88c209f4)                                                                      | Service Provider       | Prior form lacks new contract and multi-ward coverage fields | PDF contract, ward coverage and uncovered-ward information                            | User / DB             |
| [`142cc69e`](https://github.com/base-imis/web_app/commit/142cc69e)                                                                      | Application            | Manual application flow                                      | Existing form reused in session-backed confirmation; assessment dependency unresolved | User / validation     |
| [`142cc69e`](https://github.com/base-imis/web_app/commit/142cc69e)                                                                      | Database / permissions | Existing FSM tables and roles                                | Queue, coverage, settings and new permission groups                                   | Database / deployment |
| [`16d7c931`](https://github.com/base-imis/web_app/commit/16d7c931)                                                                      | QA                     | Existing test coverage                                       | Scheduling and provider regression test files                                         | QA                    |
| [`88cae219`](https://github.com/base-imis/web_app/commit/88cae219), [`1253e2d2`](https://github.com/base-imis/web_app/commit/1253e2d2) | Documentation          | Existing FSM reference and data dictionary                   | Scheduling and provider workflow documentation                                        | Technical reference   |

### 2.1 Commit traceability

**Reviewed release branch:** `v2.0.0-schedule-desludging`
**Reviewed comparison:** [`20b3ff41..1253e2d2`](https://github.com/base-imis/web_app/compare/20b3ff41...1253e2d2)
**Reviewed head:** [`1253e2d2`](https://github.com/base-imis/web_app/commit/1253e2d2)

The following eight commits are included in the reviewed scheduling-only snapshot, listed oldest first. The IDs and exact commit titles are taken from the supplied Commit Traceability and Change Manifest (prepared 2026-10-13).

| Commit ID                                                           | Exact commit title                                                                                       | Scope / contribution                                                  |
| ------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| [`88c209f4`](https://github.com/base-imis/web_app/commit/88c209f4) | feat(service-provider): add contract documents and service areas                                         | Service Provider contracts and service-area wards                     |
| [`142cc69e`](https://github.com/base-imis/web_app/commit/142cc69e) | feat(desludging): add scheduling and reintegration modules                                               | Scheduling, reintegration and application handoff                     |
| [`16d7c931`](https://github.com/base-imis/web_app/commit/16d7c931) | test(desludging): add feature tests                                                                      | Scheduling and service-provider regression tests                      |
| [`bf3748ae`](https://github.com/base-imis/web_app/commit/bf3748ae) | Merge branch 'base-imis:v2.0.0-new_modules' into v2.0.0-new_modules                                      | Historical integration merge                                          |
| [`88cae219`](https://github.com/base-imis/web_app/commit/88cae219) | docs(fsm): update data dictionary and technical guide                                                    | Data dictionary and technical guide                                   |
| [`072fb746`](https://github.com/base-imis/web_app/commit/072fb746) | Merge branch 'v2.0.0-new_modules' of https://github.com/Lakashdev/imis_1.3.0-nsd into v2.0.0-new_modules | Historical integration merge                                          |
| [`50927a82`](https://github.com/base-imis/web_app/commit/50927a82) | Merge scheduling-only changes into clean desludging branch                                               | Clean scheduling-only branch assembly                                 |
| [`1253e2d2`](https://github.com/base-imis/web_app/commit/1253e2d2) | docs(fsm): update scheduling and service provider workflows                                              | Scheduling and service-provider workflow documentation; reviewed head |

The historical integration merges `bf3748ae` and `072fb746` retain their original mixed-branch names but precede the excluded feature commits. `50927a82` assembles the clean scheduling-only branch; the original PR merge `f089cc2d` is a comparison reference, **not an included clean-branch commit**. The subsequently consolidated document 05 and release-package working-tree changes have no new commit ID in the supplied manifest.

### 2.2 Commits outside the v2.0.0 release scope

The nine commits below were recorded as absent from the reviewed clean branch. They are listed for traceability only, not as features or fixes delivered in v2.0.0.

| Commit ID                                                           | Exact commit title                                                      |
| ------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| [`dd54409d`](https://github.com/base-imis/web_app/commit/dd54409d) | feat(anf): Added ANF feature                                            |
| [`11b6eb65`](https://github.com/base-imis/web_app/commit/11b6eb65) | feat(multi-trip): Added Multi Trip Feature                              |
| [`88746d44`](https://github.com/base-imis/web_app/commit/88746d44) | feat(sludge-log): Added Sludge Collection Log                           |
| [`96332db8`](https://github.com/base-imis/web_app/commit/96332db8) | feat(places): Added Places Module                                       |
| [`5d7b0456`](https://github.com/base-imis/web_app/commit/5d7b0456) | feat(migration): Necessary migration files                              |
| [`aa691141`](https://github.com/base-imis/web_app/commit/aa691141) | feat(test): Added the Test files                                        |
| [`acf3b20b`](https://github.com/base-imis/web_app/commit/acf3b20b) | feat(API): API Changes                                                  |
| [`03de7850`](https://github.com/base-imis/web_app/commit/03de7850) | feat(fix): Adding the missing code                                      |
| [`8778cd61`](https://github.com/base-imis/web_app/commit/8778cd61) | fix(fsm): restore missing status enums and fix sludge collection syntax |

The first eight excluded commits are recorded as ancestors of the local v2.0.1 branch. `8778cd61` was also absent from that v2.0.1 history; its applicability requires a separate decision. Confirm the final release head before publication. No new commit, PR, tag, or production approval is claimed here.

### 2.3 Technical implementation summary

| **Area**          | **Change**                                                                                                                                                                                                                | **Repository Path / Reference**                                                                                                          |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Scheduling service      | Calculates priority, allocates dates under daily capacity, rebuilds the queue, assigns provider coverage and handles accept/disagree/reintegration handoffs. Regeneration is transactional and uses a PostgreSQL advisory lock. | `app/Services/Fsm/DesludgingScheduleService.php`                                                                                             |
| Web controllers/views   | Adds schedule and reintegration screens and actions.                                                                                                                                                                            | `app/Http/Controllers/Fsm/DesludgingScheduleController.php`, `DesludgingReintegrationController.php`; `resources/views/fsm/desludging-*` |
| Application integration | Stores selected schedule context in the session and uses confirmation mode in the existing application flow.                                                                                                                    | `ApplicationController.php`, `ApplicationService.php`, `ApplicationRequest.php`                                                          |
| Data model              | Adds a generated queue, provider/ward mapping, scheduling columns on containments, provider coverage fields and scheduling settings.                                                                                            | `database/migrations/2026_08_*.php`; `documentations/data_dictionary/data_dictionary.md`                                                   |
| Authorization           | Seeds schedule/reintegration permission groups and grants them through existing role seeders; no new role is introduced.                                                                                                        | `database/seeders/PermissionsSeeder.php`; `database/seeders/RolePermissions/`                                                              |
| Tests                   | Adds feature tests for generation, regeneration, decline/reintegration, acceptance/application and role permissions. Presence in the repository is verified; execution is not claimed here.                                     | `tests/Feature/Fsm/Desludging*Test.php`                                                                                                      |

Date allocation selects non-deleted, never-emptied containments with active/null status and orders by priority, FSTP distance and ID. The temporary queue has broader membership (null/0/3 status, excluding open applications) and sequences by FSTP distance, priority and ID. These are distinct implemented rules, not a single identical ordering.

## 3. Functional Changes

### 3.1 Scheduled Desludging

**Related commit(s):** [`142cc69e`](https://github.com/base-imis/web_app/commit/142cc69e).

- **Background / requirement:** Apply learnings from the DNCC scheduled desludging initiative to generate a service queue before the existing FSM service chain.
- **Affected pages or modules:** Schedule screen, queue DataTable, regeneration, containments and provider coverage.
- **Workflow:** Generate or regenerate priorities, proposed dates, queue rows and provider assignments. Display owner/building context, ward, priority, sequence, proposed date and provider. Accept opens application confirmation; disagree removes the row from the active queue and marks containment status 4.
- **Permissions / roles:** List, Regenerate, Confirm and Delete Schedule Desludging; existing scoped municipality and provider roles.
- **Validation / edge cases:** Regeneration is transactional and uses advisory locks; reject invalid capacity and account for weekends, holidays and existing bookings. Uncovered rows may remain unassigned. Date allocation and queue membership/order differ as described in Section 2. A simultaneous regeneration is expected to return 409 (QA confirmation pending).

### 3.2 Scheduled Desludging Reintegration

**Related commit(s):** [`142cc69e`](https://github.com/base-imis/web_app/commit/142cc69e).

- **Background / requirement:** Support operational follow-up by reintegrating containments whose proposed schedule was declined.
- **Affected pages or modules:** Reintegration screen and existing application form.
- **Workflow:** List disagreed containments; confirmation resolves operational provider coverage for the building's current ward and returns to application creation.
- **Permissions / roles:** List Schedule Reintegration and Confirm Schedule Reintegration.
- **Validation / edge cases:** Check current ward coverage; confirmation does not itself create an application. Full handoff remains blocked by the dependency described in Section 9.

### 3.3 Application Confirmation

**Related commit(s):** [`142cc69e`](https://github.com/base-imis/web_app/commit/142cc69e).

- **Affected pages or modules:** ApplicationController, ApplicationService, ApplicationRequest, model, create form.
- **Workflow:** Preserve selected schedule context in session; open existing application confirmation; on successful save, remove queue rows and mark containment status 1.
- **Validation / edge cases:** Enforce one open application per containment in application logic. Resolve residual assessment-date dependency. Existing manual application and downstream emptying, sludge collection and feedback remain in scope for regression.

### 3.4 Service Provider Management

**Related commit(s):** [`88c209f4`](https://github.com/base-imis/web_app/commit/88c209f4).

- **Background / requirement:** Maintain provider contracts and ward-level service coverage to support operational assignments in the scheduled desludging workflow, informed by the DNCC implementation experience.
- **Affected pages or modules:** Service Provider Add, Edit and Details.
- **Permissions / roles:** Existing Add, Edit and View Service Provider permissions.
- **Validation / edge cases:** PDF up to 5 MB; at least one valid ward selection for creation; coverage compatibility and upload recovery discussed below.

#### Add

The add screen loads all municipality wards and operational-status options. An information popover identifies wards without an operational provider, combining CSV and normalized coverage. The list is informational; overlapping coverage remains possible and office ward is separate from service-area wards.

Create requires company/contact details, a valid user-unique email, at least one integer service-area selection and a PDF contract up to 5 MB. The controller stores the contract on the public disk under `contract_documents/` with a sanitized company name and timestamp. The service saves positive, unique, sorted ward values in both `service_area` CSV and `fsm.service_provider_wards` rows. Company names must be unique among non-deleted providers.

The optional create-user setting creates a linked `Service Provider - Admin` account, with company name as the account name and the email local part as the username. The password is conditional on that setting and must satisfy confirmation and configured complexity/uncompromised-password rules. Provider and optional account creation are not a single transaction.

#### Edit

The edit form binds the provider and existing CSV ward selections. Submitted old input takes precedence after validation failure. The existing contract is preserved without a new upload; a replacement must still be PDF and at most 5 MB. The controller stores the replacement, deletes the old file when present, then updates the provider record. This ordering has no automatic file rollback on a later database failure.

Editing replaces the normalized coverage rows and compatibility CSV. Saving non-operational status unassigns this provider from applications whose `emptying_status` is false, allowing later reassignment. The action does not edit the linked admin account or regenerate the temporary schedule immediately.

#### Details and access

The details screen displays provider identity, email, office ward, address, contact, readable status, contract link and CSV service-area wards. Missing contract paths and empty coverage show `Not available`; missing providers return 404. A contract URL does not verify physical file existence. Add/Edit/View are protected respectively by `Add Service Provider`, `Edit Service Provider` and `View Service Provider`.

Exact controller/request/service rules and provider route tables are in [the consolidated FSM technical document](<https://github.com/base-imis/web_app/blob/1253e2d2/documentations/code_documents/05%20-%20Fecal%20Sludge%20IMS.md#service-providers>).

### 3.5 Changed Implementation Files and Permissions

**Related commit(s):** [`88c209f4`](https://github.com/base-imis/web_app/commit/88c209f4), [`142cc69e`](https://github.com/base-imis/web_app/commit/142cc69e), [`16d7c931`](https://github.com/base-imis/web_app/commit/16d7c931), [`88cae219`](https://github.com/base-imis/web_app/commit/88cae219), [`1253e2d2`](https://github.com/base-imis/web_app/commit/1253e2d2).

- New schedule and reintegration controllers, `DesludgingScheduleService`, `DesludgingSchedule` model, and Blade views under the FSM directories.
- Existing application controller, service, request, model, create view, sidebar and `routes/web.php` modified for the handoff.
- Database migrations add the temporary schedule queue, provider service-area/contract-document fields, normalized provider-ward coverage, containment scheduling fields, schedule settings, unassigned queue support, and containment-summary trigger changes.
- `PermissionsSeeder.php` and existing municipality/provider role-permission seeders updated.
- Desludging feature tests added under `tests/Feature/Fsm`.
- Related documentation: `documentations/data_dictionary/data_dictionary.md` and `documentations/code_documents/05 - Fecal Sludge IMS.md`.

| **Seeder File**                                                                                                                                      | **Purpose / Role**                                                                                                                                                                                      |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `database/seeders/PermissionsSeeder.php`                                                                                                                 | Adds `Schedule Desludging` and `Schedule Reintegration` permission groups. The controller-enforced actions are List, Regenerate, Confirm and Delete for schedule, and List and Confirm for reintegration. |
| `database/seeders/RolePermissions/MunicipalityHelpDeskSeeder.php`                                                                                        | Grants schedule and reintegration permissions to the existing Municipality Help Desk role.                                                                                                                    |
| `database/seeders/RolePermissions/ServiceProviderAdminSeeder.php` and `ServiceProviderHelpDeskSeeder.php`                                              | Grant the groups to existing provider roles; data visibility is still scoped in controller/service queries.                                                                                                   |
| `database/seeders/RolePermissions/MunicipalityExecutiveSeeder.php`, `MunicipalityITAdminSeeder.php` and `MunicipalitySanitationDepartmentSeeder.php` | Update selected existing municipality-role permissions for this module. Review the exact grant in each seeder before production execution.                                                                    |

Seed permissions before the approved role-permission seeders. Do not infer a new role or a supported action solely from a seeded permission name. Run the deployment-approved seeders only after reviewing their broader role effects.

## 4. API and Integration Changes (if applicable)

All routes below are web routes under `/fsm` and require authentication. The named controller permission is enforced for the listed action.

| **Method** | **Endpoint / Interface**              | **Purpose**                                 | **Access / Permission**      |
| ---------------- | ------------------------------------------- | ------------------------------------------------- | ---------------------------------- |
| GET              | `/fsm/desludging-schedule`                | Schedule screen                                   | `List Schedule Desludging`       |
| GET              | `/fsm/desludging-schedule/data`           | Queue DataTable                                   | `List Schedule Desludging`       |
| POST             | `/fsm/desludging-schedule/regenerate`     | Recalculate and rebuild schedule                  | `Regenerate Schedule Desludging` |
| POST             | `/fsm/desludging-schedule/accept`         | Begin application confirmation                    | `Confirm Schedule Desludging`    |
| POST             | `/fsm/desludging-schedule/{bin}/disagree` | Remove row and mark containment disagreed         | `Delete Schedule Desludging`     |
| GET              | `/fsm/desludging-reintegration`           | Reintegration screen                              | `List Schedule Reintegration`    |
| GET              | `/fsm/desludging-reintegration/data`      | Reintegration DataTable                           | `List Schedule Reintegration`    |
| POST             | `/fsm/desludging-reintegration/confirm`   | Begin application confirmation from reintegration | `Confirm Schedule Reintegration` |

No new mobile API endpoint is introduced by these schedule/reintegration routes. The existing application and emptying interfaces are reused. Additional seeded permission names do not imply additional route actions.

| Field                          | Detail                                                                                                                              |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| Authentication / authorization | Authenticated web routes with named action permissions above and existing data scoping.                                             |
| Request changes                | Schedule/reintegration actions and session-backed application confirmation; exact payload schema not supplied.                      |
| Response changes               | DataTable endpoints and confirmation workflow; exact response schemas not supplied; concurrent regeneration expected to return 409. |
| Backward compatibility         | Existing application/emptying interfaces reused; full regression pending.                                                           |
| External dependency            | No new scheduling mobile API or external service introduced.                                                                        |

Example requests and responses were not supplied. Do not treat these web routes as new mobile endpoints.

## 5. Database Changes

The following migrations are present with the Scheduled Desludging work and must be reviewed as part of release deployment. They are listed in migration timestamp order.

| Migration / Script                                                                              | Tables / Fields                                                 | Purpose                                                                                                             | Execution order / risk                                                                        |
| ----------------------------------------------------------------------------------------------- | --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `2026_08_14_100641_add_contract_document_pdf_and_service_area_to_service_providers_table.php` | Service providers: contract document, service area              | Adds service-provider fields used for contract-document handling and service-area coverage.                         | 1. Supporting migration for provider configuration and schedule assignment.                   |
| `2026_08_19_110110_create_desludging_schedule_temp_table.php`                                 | Temporary Scheduled Desludging queue                            | Creates the temporary Scheduled Desludging queue table.                                                             | 2. Core Scheduled Desludging migration.                                                       |
| `2026_08_20_114613_add_scheduling_fields_to_containments_table.php`                           | Containments: scheduling fields, FSTP distance and nearest FSTP | Adds containment fields required by schedule generation and ordering.                                               | 3. Core Scheduled Desludging migration.                                                       |
| `2026_08_20_115109_create_service_provider_wards_table.php`                                   | `fsm.service_provider_wards`                                  | Creates normalized ward-level service-provider coverage.                                                            | 4. Core provider-assignment migration.                                                        |
| `2026_08_26_000001_limit_containment_summary_update_triggers.php`                             | Containment summary update triggers                             | Adjusts the scope of containment-summary update triggers for the new scheduling changes.                            | 5. Supporting database-behavior migration; verify against the target database before release. |
| `2026_08_26_000002_add_desludging_schedule_settings.php`                                      | `public.site_settings`: desludging_schedule                   | Adds the Scheduled Desludging configuration settings used by regeneration and capacity/date allocation.             | 6. Core configuration migration.                                                              |
| `2026_08_26_000003_allow_unassigned_desludging_schedule_rows.php`                             | Temporary schedule queue: provider assignment                   | Allows generated schedule rows to remain without a service-provider assignment when no valid coverage is available. | 7. Core migration supporting uncovered wards.                                                 |

**Migration review rule:** do not treat every pending migration in `v2.0.0-schedule-desludging` as automatically approved for this release. Confirm the migration list in the deployment environment with `php artisan migrate:status`, then execute only the approved release scope.

- **Data migration / backfill:** FSTP distance and closest plant fields are added, but no distance computation/backfill is included. No expected counts supplied.
- **Seeders:** See Section 3.5 for permissions and Section 7 for exact classes and sequence.
- **Indexes / constraints:** New logical queue/provider-ward relationships lack declared foreign keys. Unique provider/containment pairs allow duplicate unassigned rows under PostgreSQL NULL semantics; one-open-application check is application-level.
- **Backup considerations:** Database, existing settings and uploaded contracts. Review rollback limitations in Section 7.

## 6. Configuration, Infrastructure and Dependencies

| Item                           | Old value / behavior         | New requirement                                        | Action                                 |
| ------------------------------ | ---------------------------- | ------------------------------------------------------ | -------------------------------------- |
| PostgreSQL                     | Existing FSM and GIS schemas | Transaction-level advisory locks and schemas available | Verify connection and database         |
| Provider documents             | New contract upload          | Public disk `contract_documents/`                    | Verify storage access                  |
| Ward / containment / FSTP data | Existing source data         | Valid links, wards, provider coverage and distances    | Verify coverage, units and data source |
| Docker Compose                 | Environment-specific         | Verified `artisan` service and database target       | Confirm before use                     |

- PostgreSQL must support the scheduling service's transaction-level advisory locks. The application's configured database connection and existing `fsm`, `building_info`, `layer_info` and `public` schemas must be available.
- Building-to-containment links, valid building wards and operational provider ward coverage are needed for useful assignment. The code can leave rows unassigned when no provider covers a ward.
- `fstp_distance` and `closest_fstp_id` are added to containments, but these migrations do not calculate or backfill distances. Confirm an approved data source and units before relying on distance ordering.
- Do not commit credentials, production connection strings or confidential provider documents.

## 7. Deployment and Rollback Runbook

### Deployment Procedure

1. Confirm the approved release branch, commit/tag, maintenance window and rollback plan.
2. Back up the application database and uploaded/provider-document files.
3. Review the current migration state before making database changes.
4. Execute the approved Scheduled Desludging migrations in timestamp order.
5. Run `PermissionsSeeder` first, then the approved role-permission seeders.
6. Confirm locality-specific scheduling settings and provider coverage, verify public storage access, and clear Laravel caches/optimized files.
7. Run the Scheduled Desludging test suite using a separate dedicated QA database, never production.
8. Smoke-test schedule generation, regeneration, provider assignment, unassigned rows, disagreement/reintegration and application handoff.
9. Verify the existing emptying → sludge collection → feedback stages before QA sign-off.

### Standard PHP Artisan Commands

#### A. Check migration status

```bash
php artisan migrate:status
```

#### B. Run Scheduled Desludging migrations

Run the approved migrations in this order:

```bash
php artisan migrate --path=database/migrations/2026_08_14_100641_add_contract_document_pdf_and_service_area_to_service_providers_table.php

php artisan migrate --path=database/migrations/2026_08_19_110110_create_desludging_schedule_temp_table.php

php artisan migrate --path=database/migrations/2026_08_20_114613_add_scheduling_fields_to_containments_table.php

php artisan migrate --path=database/migrations/2026_08_20_115109_create_service_provider_wards_table.php

php artisan migrate --path=database/migrations/2026_08_26_000001_limit_containment_summary_update_triggers.php

php artisan migrate --path=database/migrations/2026_08_26_000002_add_desludging_schedule_settings.php

php artisan migrate --path=database/migrations/2026_08_26_000003_allow_unassigned_desludging_schedule_rows.php
```

#### C. Run permission and role-permission seeders

Run `PermissionsSeeder` before the role-permission seeders:

```bash
php artisan db:seed --class="Database\Seeders\PermissionsSeeder"

php artisan db:seed --class="Database\Seeders\RolePermissions\MunicipalityHelpDeskSeeder"

php artisan db:seed --class="Database\Seeders\RolePermissions\ServiceProviderAdminSeeder"

php artisan db:seed --class="Database\Seeders\RolePermissions\ServiceProviderHelpDeskSeeder"

php artisan db:seed --class="Database\Seeders\RolePermissions\MunicipalityExecutiveSeeder"

php artisan db:seed --class="Database\Seeders\RolePermissions\MunicipalityITAdminSeeder"

php artisan db:seed --class="Database\Seeders\RolePermissions\MunicipalitySanitationDepartmentSeeder"
```

#### D. Post-deployment Laravel checks (test command is for isolated QA only)

```bash
php artisan optimize:clear
php artisan test --filter=Desludging
```

### Docker Compose Deployment Commands

The supplied deployment notes use an `artisan` Docker Compose service. This clean repository has no Compose file, so its existence has not been verified here. Use the following equivalents only in an environment whose Compose configuration defines that service and points it at the approved release and database:

```bash
docker compose run --rm artisan <artisan-command>
```

#### A. Check migration status with Docker

```bash
docker compose run --rm artisan migrate:status
```

#### B. Run Scheduled Desludging migrations with Docker

```bash
docker compose run --rm artisan migrate --path=database/migrations/2026_08_14_100641_add_contract_document_pdf_and_service_area_to_service_providers_table.php

docker compose run --rm artisan migrate --path=database/migrations/2026_08_19_110110_create_desludging_schedule_temp_table.php

docker compose run --rm artisan migrate --path=database/migrations/2026_08_20_114613_add_scheduling_fields_to_containments_table.php

docker compose run --rm artisan migrate --path=database/migrations/2026_08_20_115109_create_service_provider_wards_table.php

docker compose run --rm artisan migrate --path=database/migrations/2026_08_26_000001_limit_containment_summary_update_triggers.php

docker compose run --rm artisan migrate --path=database/migrations/2026_08_26_000002_add_desludging_schedule_settings.php

docker compose run --rm artisan migrate --path=database/migrations/2026_08_26_000003_allow_unassigned_desludging_schedule_rows.php
```

**Conditional migration — run only after explicit release approval:**

```bash
docker compose run --rm artisan migrate --path=database/migrations/2026_08_31_000001_add_supervisory_assessment_date_to_applications_table.php
```

#### C. Run permission and role-permission seeders with Docker

```bash
docker compose run --rm artisan db:seed --class="Database\Seeders\PermissionsSeeder"

docker compose run --rm artisan db:seed --class="Database\Seeders\RolePermissions\MunicipalityHelpDeskSeeder"

docker compose run --rm artisan db:seed --class="Database\Seeders\RolePermissions\ServiceProviderAdminSeeder"

docker compose run --rm artisan db:seed --class="Database\Seeders\RolePermissions\ServiceProviderHelpDeskSeeder"

docker compose run --rm artisan db:seed --class="Database\Seeders\RolePermissions\MunicipalityExecutiveSeeder"

docker compose run --rm artisan db:seed --class="Database\Seeders\RolePermissions\MunicipalityITAdminSeeder"

docker compose run --rm artisan db:seed --class="Database\Seeders\RolePermissions\MunicipalitySanitationDepartmentSeeder"
```

#### D. Post-deployment Laravel checks (test command is for isolated QA only) with Docker

```bash
docker compose run --rm artisan optimize:clear

docker compose run --rm artisan test --filter=Desludging
```

#### E. Existing WMS Link Seeder Command

If the target environment also requires the existing WMS link data to be seeded/refreshed, use the deployment command already used by the team:

```bash
docker compose run --rm artisan db:seed --class=WmsLinkSeeder
```

This WMS seeder command is included as a deployment reference; it is not introduced by the Scheduled Desludging module itself.

### Copy/Paste Docker Deployment Block

For convenience, the approved migration/seeder commands are listed in execution order. Review the initial migration status before proceeding, run only applicable commands, and stop on any failure. Run the final test command separately in isolated QA, not production. The supervisory-assessment migration is intentionally excluded from this block because it requires a separate release decision.

```bash
docker compose run --rm artisan migrate:status

docker compose run --rm artisan migrate --path=database/migrations/2026_08_14_100641_add_contract_document_pdf_and_service_area_to_service_providers_table.php
docker compose run --rm artisan migrate --path=database/migrations/2026_08_19_110110_create_desludging_schedule_temp_table.php
docker compose run --rm artisan migrate --path=database/migrations/2026_08_20_114613_add_scheduling_fields_to_containments_table.php
docker compose run --rm artisan migrate --path=database/migrations/2026_08_20_115109_create_service_provider_wards_table.php
docker compose run --rm artisan migrate --path=database/migrations/2026_08_26_000001_limit_containment_summary_update_triggers.php
docker compose run --rm artisan migrate --path=database/migrations/2026_08_26_000002_add_desludging_schedule_settings.php
docker compose run --rm artisan migrate --path=database/migrations/2026_08_26_000003_allow_unassigned_desludging_schedule_rows.php

docker compose run --rm artisan db:seed --class="Database\Seeders\PermissionsSeeder"
docker compose run --rm artisan db:seed --class="Database\Seeders\RolePermissions\MunicipalityHelpDeskSeeder"
docker compose run --rm artisan db:seed --class="Database\Seeders\RolePermissions\ServiceProviderAdminSeeder"
docker compose run --rm artisan db:seed --class="Database\Seeders\RolePermissions\ServiceProviderHelpDeskSeeder"
docker compose run --rm artisan db:seed --class="Database\Seeders\RolePermissions\MunicipalityExecutiveSeeder"
docker compose run --rm artisan db:seed --class="Database\Seeders\RolePermissions\MunicipalityITAdminSeeder"
docker compose run --rm artisan db:seed --class="Database\Seeders\RolePermissions\MunicipalitySanitationDepartmentSeeder"

docker compose run --rm artisan optimize:clear
```

Run `docker compose run --rm artisan test --filter=Desludging` separately in isolated QA.

After running the commands, verify the migration state again:

```bash
docker compose run --rm artisan migrate:status
```

These examples omit `--force`. For an approved production deployment, the operator may need that flag for non-interactive migration/seeder execution. Confirm the target environment and release scope first; do not run unrelated pending migrations or broad role seeders by default.

### Rollback / Recovery

Record the approved deployment SHA/tag, previous application SHA, database backup location/time and contract-file backup before deployment. If validation fails, stop release acceptance and restore application code using the deployment's previous artifact; coordinate schema/data compatibility before restarting traffic.

Prefer the approved database-backup recovery procedure when data or migrations must be reversed. A blanket `migrate:rollback` can roll back unrelated migrations in the same batch and is not a scheduling-only recovery instruction. Dropping the new queue or coverage table can discard useful generated/configuration data. The unassigned-row migration's `down()` intentionally does not restore provider-ID NOT NULL because null assignments may exist.

Provider PDF uploads/deletions are outside database rollback. Restore required files separately from the matching backup. Role-seeder grants also need explicit review during recovery; restoring application code alone does not revoke permissions. After recovery, check provider coverage, baseline manual service delivery and map/summary behavior, including the trigger definitions changed by the release.

No tested rollback or named decision owner is recorded. Confirm recovery procedure and accountable release owner before rollout.

## 8. QA and Acceptance Summary

**Regression test commit:** [`16d7c931`](https://github.com/base-imis/web_app/commit/16d7c931).

Run the existing regression files in an isolated test database:

```bash
php artisan test --filter=Desludging
php artisan test --filter=ServiceProviderCreationTest
php artisan test --filter=ServiceProviderCrudTest
```

For a verified Compose environment, substitute `docker compose run --rm artisan` for `php artisan`. The feature tests use transactions but still connect to a real database; use a dedicated test database, not production. No migrations, seeders or deployment commands were executed while preparing this package.

QA execution date, environment, results, reviewer and production sign-off remain to be recorded. Finalized documents do not mean the release has passed these gates.

- **Regression coverage:** Source lists required provider, schedule, reintegration, application, authorization and existing FSM chain checks.
- **Recorded limited evidence:** 35 changed non-Blade PHP files passed syntax checks; eight direct scheduling behavior checks passed on 2026-10-13. The syntax-check and direct behavior evidence does not establish full feature-test completion.
- **Outstanding issues:** Scheduled confirmation dependency and complete UI/database acceptance; production deployment, PR and tag pending.
- **Release acceptance / approval:** Not recorded; do not interpret document finalization as QA sign-off.

## 9. Risks, Limitations and Known Issues

| Issue / Risk                                             | Impact                                                           | Mitigation / Workaround                               | Owner / Follow-up        |
| -------------------------------------------------------- | ---------------------------------------------------------------- | ----------------------------------------------------- | ------------------------ |
| Temporary queue regenerated                              | IDs change and existing rows recreated                           | Do not use temporary IDs as permanent references      | Development / operations |
| Dual coverage storage                                    | CSV and normalized rows may diverge                              | Keep both in sync; verify create/edit                 | QA / operations          |
| Logical relationships, NULL uniqueness                   | Orphans/duplicate unassigned rows possible                       | Test integrity and monitor duplicates                 | Development / QA         |
| Overlapping or missing ward coverage                     | Provider selection may differ; unassigned rows possible          | Verify coverage and assignment rules                  | Operations / QA          |
| No FSTP distance backfill                                | Distance-based ordering may lack reliable data                   | Validate approved source and units                    | Implementation           |
| One open application checked only in code                | Concurrent requests may challenge integrity                      | Test edge cases and review constraint strategy        | Development / QA         |
| Provider PDF and role changes not covered by DB rollback | File loss or permission mismatch                                 | Matching file backup and explicit permission recovery | Deployment owner         |
| Conflicting source-document branch/reference             | Publication could target wrong branch or obsolete technical file | Confirm final SHA and consolidated doc before release | Release owner            |

- Regeneration deletes and recreates all temporary queue rows. Their IDs are not permanent references.
- Provider coverage is stored both as a CSV (`service_providers.service_area`) and normalized ward rows. Both are read during the compatibility period; keep them synchronized.
- Queue and provider-ward relationships are logical references without declared database foreign keys in the new migrations. The provider/containment unique pair does not prevent duplicate unassigned rows under PostgreSQL null semantics.
- Initial distribution of uncovered wards is shuffled/round-robin among eligible operational providers with no coverage. Where providers overlap, the lowest provider ID is selected.
- The one-open-application-per-containment rule is checked in application code, not protected by a partial unique database index.
- `2026_08_31_000001_add_supervisory_assessment_date_to_applications_table.php` is present in this branch but is not an in-scope Scheduled Desludging feature. It must be explicitly approved, deferred, or otherwise handled as part of resolving the scheduled-confirmation dependency. Review the full pending migration list before a blanket `php artisan migrate`.

## 10. Supporting Files and References

- [Main GitHub release draft](RELEASE_NOTES.md)
- **User manual:** [IMIS User Manual (PDF)](<https://github.com/base-imis/user_manual/blob/master/User%20Manual/User%20Manual.pdf>)
- **Deployment manual:** [IMIS Deployment Manual (Linux) v2](<https://github.com/base-imis/deployment_documentation/blob/master/deployment_manual/IMIS%20Deployment%20Manual%20%28Linux%29_v2.md>)
- **Code documentation:** [05 - Fecal Sludge IMS](<https://github.com/base-imis/web_app/blob/master/documentations/code_documents/05%20-%20Fecal%20Sludge%20IMS.md>)
- **Data dictionary:** [IMIS Data Dictionary](https://github.com/base-imis/web_app/blob/master/documentations/data_dictionary/data_dictionary.md)
- Commit traceability: Section 2.1 (included commits) and Section 2.2 (excluded commits). Source: `Base_IMIS_v2.0.0_Scheduled_Desludging_Commit_Traceability.md` (separate source manifest; included and excluded commit IDs are reproduced in Section 2).
- [Source repository](https://github.com/base-imis/web_app)
- **Release tag:** v2.0.0 Schedule Desludging
- [Recorded comparison](https://github.com/base-imis/web_app/compare/20b3ff41...1253e2d2)
- Reviewed snapshot references: [Fecal Sludge IMS code documentation](<https://github.com/base-imis/web_app/blob/1253e2d2/documentations/code_documents/05%20-%20Fecal%20Sludge%20IMS.md>) and [data dictionary](https://github.com/base-imis/web_app/blob/1253e2d2/documentations/data_dictionary/data_dictionary.md) — repository references; consolidated working-tree edits may not yet be committed.
- Deployment guide: Section 7. Route documentation: Section 4. Migration paths: Section 5. QA records and issue links: pending.
- GitHub PR/tag and updated reviewed SHA must be recorded after approval and commit.

## 11. Change History

| Document revision | Date       | Editor                          | Change                                                                                                                                                  |
| ----------------- | ---------- | ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1.0               | 2026-12-21 | **IMIS Development Team** | Reorganized supplied release package into main and detailed templates, retained commands and evidence, and recorded unresolved publication information. |
