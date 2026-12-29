# Base IMIS v2.2.0 — Detailed Technical Release Notes

## 1. Purpose and Scope

Base IMIS v2.2.0 addresses dashboard loading delays and improves user interaction feedback during login and dashboard navigation. Initial performance measurements recorded approximately 1.48 seconds for login and 19.31 seconds for complete dashboard loading.

This release introduces asynchronous content loading for the Main, Building and Utility dashboards, authorization-scoped Main Dashboard caching, improved login submission handling, sidebar loading indicators and dynamic chart initialization.

The objective is to improve application responsiveness, reduce unnecessary processing and provide a smoother user experience while maintaining existing functionality and authorization controls.

## 2. Summary of Changes

| ID / PR   | Area                          | Previous behavior                                                             | New behavior                                                                              | Impact                                                               |
| --------- | ----------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
|  PR #226 | Main Dashboard                | Request waited for the complete dashboard workload before returning.          | Returns a shell first, then loads authorized JSON/HTML content with scoped cache support. | Faster initial feedback and reduced repeat query work.               |
| PR #226   | Building Dashboard            | Request calculated the complete page and unrelated hidden dashboard sections. | Returns a shell first and calculates only displayed content.                              | Lower render time and query count.                                   |
|  PR #226 | Utility Dashboard             | Request returned only after dashboard data and view rendering completed.      | Returns a shell first and loads authorized content asynchronously.                        | Immediate loading feedback and controlled retry behavior.            |
|  PR #226 | Login and sidebar             | Users could submit or activate the same action repeatedly while waiting.      | Selected controls display progress and temporarily block duplicate activation.            | Fewer duplicate requests and clearer user feedback.                  |
|  PR #226 | FSM chart query compatibility | Monthly provider chart used `IS TRUE` against an integer status field.      | Query uses integer processing status `1`.                                               | Prevents PostgreSQL type errors and preserves intended chart totals. |
|  PR #226 | Charts                        | Some charts initialized before asynchronously inserted markup was ready.      | Chart initializers execute after content insertion.                                       | Charts display consistently after shell-first loading.               |

## 3. Functional Changes

### 3.1 Shell-First Dashboard Loading

- **Background / requirement:** Users previously waited on a blank or incomplete page while all dashboard calculations ran.
- **Affected pages or modules:** Main IMIS Dashboard, Building Dashboard, and Utility Dashboard.
- **Workflow:** The initial route returns the page title, dashboard shell, loader, and shared client-side behavior. The browser requests the authenticated content endpoint, validates the JSON response, inserts authorized HTML, runs embedded chart initializers, and removes the loader. Controlled failures display a retry action.
- **Permissions / roles:** Existing page authorization remains in force. Shell and content routes require authentication. Content is rendered using the current user's permissions.
- **Validation / edge cases:** The loader handles success, server failure, malformed responses, retry, and expired sessions. Content responses use `private, no-store` browser caching directives.
- **Screenshots or diagrams:** See the associated AMC technical change report and QA evidence when approved for distribution.

### 3.2 Authorization-Scoped Main Dashboard Cache

- **Background / requirement:** Repeating the full Main Dashboard workload for every request caused unnecessary database and rendering cost.
- **Affected pages or modules:** Main Dashboard content endpoint, `DashboardService`, `User`, `AppServiceProvider`, and `config/dashboard.php`.
- **Workflow:** The service normalizes filters, generates an authorization/data-scope cache key, returns fresh authorized HTML when available, returns eligible stale content while scheduling refresh, and advances a namespace version when relevant Eloquent model events occur.
- **Permissions / roles:** The cache key includes user ID, service-provider ID, treatment-plant ID, sorted roles, sorted permissions, locale, normalized filters, and namespace version. A payload created for one authorization boundary must not be served to another.
- **Validation / edge cases:** Filter order does not create duplicate entries; filter values change the key; a lock limits duplicate refresh work; direct SQL updates require explicit invalidation because they bypass Eloquent events.

### 3.3 Login and Sidebar Duplicate-Action Controls

- **Background / requirement:** Users could repeatedly click login or dashboard links while navigation was still in progress.
- **Affected pages or modules:** Login Blade view, shared sidebar, and shared dashboard loader.
- **Workflow:** A valid login submission changes the button to a signing-in state and disables repeat submission. Dashboard navigation shows progress only on the selected item and blocks repeat mouse or keyboard activation for that item while navigation is active.
- **Permissions / roles:** No authorization rules or credentials handling are changed.
- **Validation / edge cases:** Invalid login attempts restore the submit control. Browser Back/Forward recovery clears stale loading state. Unselected sidebar items retain normal behavior unless the selected navigation is intentionally locked.

### 3.4 Chart Initialization and Integer-Status Compatibility

- **Background / requirement:** Charts inserted asynchronously must initialize after their canvas markup exists. The monthly provider query also needed to match the integer application-status model.
- **Affected pages or modules:** Selected Building/FSM dashboard chart views, `DashboardService`, and `FsmDashboardService`.
- **Workflow:** Chart scripts run after HTML insertion. Monthly provider chart records are filtered with `emptying_status = 1`, where `0` is Not Started, `1` is Processing, and `2` is Completed.
- **Permissions / roles:** Existing chart permissions and service-provider scoping remain unchanged.
- **Validation / edge cases:** QA must compare chart totals with filtered source records and verify that the integer-status query does not change the intended processing-only totals.

### 3.5 Primary Source-Code Scope

| Area                         | Verified release files                                                                                                                                                                                                 |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Controllers                  | `app/Http/Controllers/HomeController.php`, `BuildingInfo/BuildingDashboardController.php`, `UtilityInfo/UtilityDashboardController.php`                                                                          |
| Services                     | `app/Services/DashboardService.php`, `app/Services/Fsm/FsmDashboardService.php`                                                                                                                                    |
| Cache scope and invalidation | `app/Models/User.php`, `app/Providers/AppServiceProvider.php`, `config/dashboard.php`                                                                                                                            |
| Login and navigation         | `resources/views/auth/login.blade.php`, `resources/views/includes/sidebar.blade.php`                                                                                                                               |
| Shared loading               | `resources/views/dashboard/_asyncDashboardLoader.blade.php`                                                                                                                                                          |
| Dashboard shells/content     | `resources/views/dashboard/indexAdmin.blade.php`, `_content.blade.php`, `buildingDashboardShell.blade.php`, `buildingDashboard.blade.php`, `utilityDashboardShell.blade.php`, `utilityDashboard.blade.php` |
| Chart compatibility          | Selected files under `resources/views/dashboard/buildings/` and `resources/views/dashboard/fsmCharts/`                                                                                                             |
| Routes                       | `routes/web.php`                                                                                                                                                                                                     |
| Automated tests              | `DashboardOptimizationTest.php`, `DashboardServiceCacheTest.php`, `BuildingDashboardOptimizationTest.php`, `UtilityDashboardLoadingTest.php`                                                                   |
| Technical documentation      | `documentations/code_documents/03 - Dashboard.md`, `04 - Buildings .md`, `08 - Utility IMS.md`                                                                                                                   |

## 4. API and Integration Changes

The release adds internal authenticated web endpoints. It does not modify a public API, mobile API, or external integration contract.

| Field                          | Main Dashboard                                                                | Building Dashboard                                                      | Utility Dashboard                                                       |
| ------------------------------ | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Method and route               | `GET /dashboard/content`                                                    | `GET /building-info/buildings/buildingdashboard/content`              | `GET /utilityinfo/utilitydashboard/content`                           |
| Authentication / authorization | Authenticated session; content rendered for current user and scoped cache key | Authenticated session; existing Building permissions                    | Authenticated session; existing Utility permissions                     |
| Request changes                | Optional supported filters such as `year`                                   | No new public request contract                                          | No new public request contract                                          |
| Success response               | JSON `{status: "ok", html, meta}`                                           | JSON `{status: "ok", html}`                                           | JSON `{status: "ok", html}`                                           |
| Error behavior                 | JSON error with HTTP 500; shared loader provides retry                        | JSON error with HTTP 500; shared loader provides retry                  | JSON error with HTTP 500; shared loader provides retry                  |
| Browser caching                | `Cache-Control: private, no-store`                                          | `Cache-Control: private, no-store`                                    | `Cache-Control: private, no-store`                                    |
| Backward compatibility         | Additive internal route; existing dashboard URL remains the entry point       | Additive internal route; existing dashboard URL remains the entry point | Additive internal route; existing dashboard URL remains the entry point |
| External dependency            | Existing Laravel cache/lock driver                                            | None introduced                                                         | None introduced                                                         |

## 5. Database Changes

No database schema or stored-data change is introduced by this release.

| Migration / Script | Tables / Fields | Purpose        | Execution order / risk                             |
| ------------------ | --------------- | -------------- | -------------------------------------------------- |
| None               | None            | Not applicable | Do not run a release-specific migration or seeder. |

- **Data migration / backfill:** None.
- **Seeders:** None.
- **Indexes / constraints / permissions:** No changes.
- **Backup considerations:** A normal pre-deployment database and application/configuration backup remains required by the deployment process even though this release has no migration.
- **Rollback limitations:** No database rollback is required for this release. Application rollback must use the previously approved tag or commit.

## 6. Configuration, Infrastructure and Dependencies

| Item                                  | Old value / behavior                | New requirement                                              | Action                                                                                  |
| ------------------------------------- | ----------------------------------- | ------------------------------------------------------------ | --------------------------------------------------------------------------------------- |
| `DASHBOARD_CACHE_TTL_SECONDS`       | No release-specific setting         | Optional; default 180 seconds                                | Set only when an approved environment-specific freshness value is required.             |
| `DASHBOARD_CACHE_STALE_TTL_SECONDS` | No release-specific setting         | Optional; default 1,800 seconds                              | Set only when approved stale retention differs from the default.                        |
| Cache and lock driver                 | Existing application driver         | Shared driver recommended for multiple application instances | Confirm Redis or equivalent shared cache/lock availability for multi-server production. |
| PHP / Composer                        | Existing supported project versions | No new package                                               | Install the locked production dependencies from the approved tag.                       |
| NPM / frontend packages               | Existing locked packages            | No new package                                               | No release-specific NPM installation or build dependency.                               |
| Database / GeoServer / mobile         | Existing deployment                 | No change                                                    | No release-specific action.                                                             |

Do not add credentials, private keys, production data, or secrets to these settings or release artifacts.

## 7. Deployment and Rollback Runbook

### Preconditions

- [ ] Supported v2.1.0 source or deployed predecessor is confirmed.
- [ ] Final v2.2.0 Dashboard and Login Optimization tag and release date are approved.
- [ ] Database, application, and configuration backups are complete and recoverable.
- [ ] Previous deployed tag or commit is recorded as the rollback point.
- [ ] Cache/lock driver is confirmed, especially for multi-server production.
- [ ] Focused automated tests and mandatory manual QA are accepted.
- [ ] Release diff is checked to exclude unrelated VAPT, CWIS, FSM, dependency, and documentation changes.

### Deployment Procedure

Refer to the [IMIS Deployment Manual (Linux) v2](<https://github.com/base-imis/deployment_documentation/blob/master/deployment_manual/IMIS%20Deployment%20Manual%20%28Linux%29_v2.md>) for standard deployment guidance. The following steps are specific to this release.

1. Fetch remote refs and deploy the approved commit from the release branch or the approved v2.2.0 tag once published.
2. Install locked production Composer dependencies without development packages.
3. Do not run release-specific migrations or seeders.
4. Apply approved optional cache TTL environment values, if any.
5. Clear and rebuild Laravel configuration, route, and view caches.
6. Restart applicable PHP, web, queue, or container services.
7. Run login and dashboard smoke tests, authorization checks, cache-isolation checks, and production timing measurements.

```bash
git fetch --all --tags
git checkout v2.2.0-dashboard-login-optimization
# Confirm the checked-out commit matches the approved release.
composer install --no-dev --optimize-autoloader
php artisan optimize:clear
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

### Rollback / Recovery

If login, dashboard access, authorization isolation, chart values, or stability checks fail, stop the rollout and return to the previously recorded approved tag or commit. Install that version's locked production dependencies, clear and rebuild Laravel caches, restart affected services, and smoke-test login and dashboard access. No release-specific database reversal is required because this release does not add migrations or backfills. The release owner must approve the rollback decision according to the deployment process.

## 8. QA and Acceptance Summary

The results below are recorded in the supplied technical release notes; they were not rerun during this documentation revision.

| Test area                      | Verification performed                                                                           | Result         | Evidence / reference                                    |
| ------------------------------ | ------------------------------------------------------------------------------------------------ | -------------- | ------------------------------------------------------- |
| Main Dashboard cache and scope | TTL minimum, normalized filters, scope boundaries, fresh/stale behavior, locks, and invalidation | PASS, 9 tests  | `tests/Unit/DashboardOptimizationTest.php`            |
| Dashboard cache service        | Scope-key isolation, reuse, invalidation, and authorized HTML isolation                          | PASS, 3 tests  | `tests/Unit/DashboardServiceCacheTest.php`            |
| Building Dashboard             | Shell-first response, JSON/HTML contract, and authentication                                     | PASS, 3 tests  | `tests/Feature/BuildingDashboardOptimizationTest.php` |
| Utility Dashboard              | Shell-first response, JSON/HTML contract, and authentication                                     | PASS, 3 tests  | `tests/Feature/UtilityDashboardLoadingTest.php`       |
| Focused automated total        | Four release-specific files re-run during document preparation                                   | PASS, 18 tests | Local release worktree output                           |

- **Regression coverage:** Run applicable full web regression in addition to the 18 focused tests. Verify Main, Building, Utility, FSM-linked charts, login/logout, permissions, responsive layout, browser console, HTTP status codes, and Laravel logs.
- **Outstanding issues:** Manual UI acceptance, production performance measurements, final release-diff review, and sign-off remain open.
- **Release acceptance / approval:** Technical Lead, QA Lead, and release owner approval are required before publishing the tag.

## 9. Risks, Limitations and Known Issues

| Issue / Risk                          | Impact                                                                                    | Mitigation / Workaround                                                                                      | Owner / Follow-up                |
| ------------------------------------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | -------------------------------- |
| Cache key or authorization regression | Cached HTML could expose content outside the intended user/data scope.                    | Keep full authorization/data scope in the key; run cross-role/provider/plant isolation tests before release. | Development and QA               |
| Multi-server local cache              | Different instances may hold inconsistent entries or locks.                               | Use Redis or another shared cache and lock driver.                                                           | DevOps                           |
| Direct SQL updates                    | Eloquent model events do not invalidate the Main Dashboard cache immediately.             | Call explicit invalidation or wait for the approved TTL when integrations bypass Eloquent.                   | Integration owners               |
| Stale operational information         | Users may briefly see an authorized stale response while background refresh occurs.       | Keep approved fresh/stale windows and confirm widget freshness expectations.                                 | Product owner and Technical Lead |
| Building/Utility uncached content     | These dashboards still run their content queries on each request.                         | Monitor timings and plan later query/caching optimization if required.                                       | Development                      |
| One grouped content payload           | A single slow query can delay the whole dashboard content group.                          | Use logs and profiling to identify slow queries; consider widget-level endpoints later.                      | Development                      |
| Chart status compatibility            | Boolean predicates against integer status fields cause PostgreSQL errors or wrong totals. | Keep monthly provider filtering at processing status `1`; include chart-value regression tests.            | Development and QA               |
| Production performance variance       | Local measurements may not represent production load, data volume, or network latency.    | Capture controlled production-like cold/warm and concurrent results before acceptance.                       | QA and DevOps                    |

## 10. Supporting Files and References

- **Source:** https://github.com/base-imis/web_app
- **Release branch:** [v2.2.0-dashboard-login-optimization](https://github.com/base-imis/web_app/tree/v2.2.0-dashboard-login-optimization)
- **Release tag:** v2.2.0 Dashboard and Login Optimization
- **Comparison:** [v2.1.0...v2.2.0-dashboard-login-optimization](https://github.com/base-imis/web_app/compare/v2.1.0...v2.2.0-dashboard-login-optimization) — confirm the approved predecessor and release head.
- **Upstream pull request:** [PR #226](https://github.com/base-imis/web_app/pull/226)
- **Upstream merge commit:** [`4fef326c`](https://github.com/base-imis/web_app/commit/4fef326c22754465f3509bcd8359a273ea6942e1)
- **Main release notes:** [RELEASE_NOTES.md](RELEASE_NOTES.md)
- **User manual:** [IMIS User Manual (PDF)](<https://github.com/base-imis/user_manual/blob/master/User%20Manual/User%20Manual.pdf>)
- **Deployment manual:** [IMIS Deployment Manual (Linux) v2](<https://github.com/base-imis/deployment_documentation/blob/master/deployment_manual/IMIS%20Deployment%20Manual%20%28Linux%29_v2.md>)
- **Code documentation:**
  - [03 - Dashboard](<https://github.com/base-imis/web_app/blob/master/documentations/code_documents/03%20-%20Dashboard.md>)
  - [04 - Buildings](<https://github.com/base-imis/web_app/blob/master/documentations/code_documents/04%20-%20Buildings%20.md>)
  - [08 - Utility IMS](<https://github.com/base-imis/web_app/blob/master/documentations/code_documents/08%20-%20Utility%20IMS.md>)
- **Data dictionary:** [IMIS Data Dictionary](https://github.com/base-imis/web_app/blob/master/documentations/data_dictionary/data_dictionary.md)

### Commit Traceability

The commit titles and historical branch names below are retained from the supplied source record. Confirm ancestry against the approved release branch before publication.

| Commit                                                              | Purpose                                                                        |
| ------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| [`13f9859a`](https://github.com/base-imis/web_app/commit/13f9859a) | `perf(dashboard): add scoped asynchronous loading`                           |
| [`6adb83fc`](https://github.com/base-imis/web_app/commit/6adb83fc) | `fix(auth): prevent duplicate login submissions`                             |
| [`5ce7e5db`](https://github.com/base-imis/web_app/commit/5ce7e5db) | `test(dashboard): add optimization coverage`                                 |
| [`fa1270d4`](https://github.com/base-imis/web_app/commit/fa1270d4) | `docs(release): document v2.0.2 optimization`                                |
| [`635627d4`](https://github.com/base-imis/web_app/commit/635627d4) | `fix(dashboard): handle integer emptying status in provider chart`           |
| [`4fef326c`](https://github.com/base-imis/web_app/commit/4fef326c) | Upstream merge of PR #226 into `v2.0.2-dashboard-login-optimization-release` |

## 11. Change History

| Document revision | Date       | Editor                          | Change                                                                                                                              |
| ----------------- | ---------- | ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| 1.02026-12-29     | 2026-11-9  | **IMIS Development Team** | Prepared the detailed release documentation using the approved Base IMIS release-note structure.                                    |
| 1.1               | 2026-12-29 | **IMIS Development Team** | Updated release version and supporting documentation, removed internal issue references and unavailable supporting-file references. |
