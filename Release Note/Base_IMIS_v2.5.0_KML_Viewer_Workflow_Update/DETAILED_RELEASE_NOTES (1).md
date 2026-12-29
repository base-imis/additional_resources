# Base IMIS v2.5.0 — KML Viewer Workflow Update

## 1. Purpose and Scope

Base IMIS v2.5.0 enhances municipal spatial data visualization and reporting by replacing the former KML Drag and Drop presentation with a controlled file-selection workflow. The revised map-index workflow is presented to users as **KML Viewer** and uses file selection through the KML Viewer control.

The release covers KML parsing and display, municipality-boundary intersection validation, polygon-based building analysis, multi-sheet Excel reporting, safe export behavior, and related automated tests. It does not introduce a database schema change or a new authentication model.

## 2. Summary of Changes

| Commit / PR                                                                          | Area                             | Previous behavior                               | New behavior                                                                                                      | Impact              |
| ------------------------------------------------------------------------------------ | -------------------------------- | ----------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ------------------- |
| [`a9952178`](https://github.com/base-imis/web_app/commit/a99521781dd29cf86efa3debaf78db2e27603d21) | Map interface                    | Existing KML Drag and Drop workflow             | KML Viewer file-selection workflow with feature parsing, validation, map rendering, and report submission         | User / API          |
| [`a9952178`](https://github.com/base-imis/web_app/commit/a99521781dd29cf86efa3debaf78db2e27603d21) | Geometry validation              | Legacy geometry handling                        | Named and legacy geometry payloads are accepted; supported features are checked against the municipality boundary | User / API          |
| [`a9952178`](https://github.com/base-imis/web_app/commit/a99521781dd29cf86efa3debaf78db2e27603d21) | Polygon analysis                 | Limited or existing KML analysis flow           | Polygon features can retrieve related buildings and display summary information                                   | User / Reporting    |
| [`a9952178`](https://github.com/base-imis/web_app/commit/a99521781dd29cf86efa3debaf78db2e27603d21) | KML reporting                    | Existing export behavior                        | Multi-sheet KML summary workbook with a Build-Contain List                                                        | Reporting           |
| [`a9952178`](https://github.com/base-imis/web_app/commit/a99521781dd29cf86efa3debaf78db2e27603d21) | Export compatibility and privacy | Export compatibility and masking required fixes | Owner fields remain masked and KML viewer exports support the revised payloads                                    | Privacy / Reporting |

## 3. Functional Changes

### 3.1 KML Viewer Workflow

- **Background / requirement:** Replace the previous KML Drag and Drop presentation with a supported, controlled file-selection workflow for viewing KML data on the map.
- **Affected page or module:** `resources/views/maps/index.blade.php`.
- **Workflow:**
  1. An authenticated user opens the Maps page.
  2. The user selects **KML Viewer**.
  3. The user selects a `.kml` file through the file picker.
  4. OpenLayers parses the file and converts supported features for display.
  5. The application validates whether the feature geometries intersect the municipality boundary.
  6. Accepted features are rendered in the KML layer and the map fits to their extent.
  7. Polygon features may trigger related building analysis and summary reporting.
- **Permissions / roles:** The user must be authenticated and must retain the existing map and layer permissions.
- **Validation / edge cases:** Empty files, malformed KML, unsupported geometries, files with more than 1,000 features, and files with no features intersecting the municipality are rejected or reported with user-facing feedback.
- **Workflow note:** Drag-and-drop is not the supported user workflow for this release.

### 3.2 Municipality Boundary Validation

- **Endpoint:** `POST /maps/check-geometry`.
- **Supported geometry types:** Point, line, and polygon geometries represented as WKT.
- **Payload compatibility:** The endpoint accepts named objects containing `name` and `wkt`, and preserves support for legacy WKT string payloads.
- **Result:** Each geometry receives an intersection result and, where applicable, a validation message. Intersection is not a full-containment rule. Verify fully inside, fully outside, partial intersections and boundary-touching features during QA. Unnamed features are labeled `Unnamed Feature`.
- **Unsupported input:** Missing geometry and unsupported geometry types are returned as validation results and do not trigger an intersection query.

### 3.3 Polygon Building Summary

- **Endpoint:** `POST /maps/get-kml-summary-info`.
- **Behavior:** Polygon geometries are filtered and used to find related buildings. Matching buildings are displayed in a separate map layer and summary information is shown to the user.
- **Processing limit:** Polygon summary lookup is bounded to the first 100 valid polygons per request.
- **Failure behavior:** If no valid polygon features are supplied, the endpoint returns an unsuccessful response indicating that no polygon features were found.

### 3.4 KML Summary Report

- **Endpoint:** `POST /maps/get-kml-info-report-csv`.
- **Output:** A multi-sheet Excel workbook generated by `SummaryInfoMultiSheetKmlExport`.
- **Build-Contain List:** The workbook includes a sheet titled **Build-Contain List** with:
  - Polygon Name
  - BIN
  - Containment ID
- **Data handling:** Polygon names are escaped in rendered report content, and owner fields in standard KML exports remain masked.

## 4. API and Integration Changes

| Field                              | Detail                                                                                                                                         |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Geometry validation route          | `POST /maps/check-geometry`                                                                                                                  |
| Geometry validation authentication | Existing authenticated web session and map permissions                                                                                         |
| Geometry validation request        | `geometries` array containing named `{name, wkt}` objects or legacy WKT strings                                                            |
| Geometry validation response       | JSON response containing `success` and per-feature `details` with name, WKT, intersection status, and validation messages where applicable |
| Polygon summary route              | `POST /maps/get-kml-summary-info`                                                                                                            |
| Polygon summary request            | `geometries` array containing KML-derived WKT values or named objects                                                                        |
| Polygon summary response           | Building summary data or an unsuccessful response when no valid polygons are supplied                                                          |
| Report route                       | `POST /maps/get-kml-info-report-csv`                                                                                                         |
| Report request                     | JSON-encoded KML polygon data submitted as `kml_dragdrop_geom` with geometry and name values                                                 |
| Report response                    | Downloadable Excel workbook containing KML summary sheets                                                                                      |
| GIS integration                    | Authenticated `/gis/wms` and `/gis/wfs` proxy routes; GeoServer URLs and authentication keys remain server-side                            |
| Backward compatibility             | Existing legacy WKT string input remains accepted by geometry validation and summary handling                                                  |

## 5. Database Changes

| Migration / Script | Tables / Fields | Purpose                                                               | Execution order / risk                           |
| ------------------ | --------------- | --------------------------------------------------------------------- | ------------------------------------------------ |
| None               | None            | The KML Viewer enhancement uses existing spatial and application data | No feature-specific migration or seeder required |

- **Data migration / backfill:** None.
- **Seeders:** None.
- **Indexes / constraints / permissions:** No new database constraint is introduced. Existing application and map permissions continue to apply.
- **Backup considerations:** Follow the normal application and database backup procedure for the release. No KML Viewer-specific data conversion is required.
- **Rollback limitations:** Application code can be rolled back through the standard deployment process. Any generated downloaded workbooks are client-side artifacts and are not rolled back by the application.

## 6. Configuration, Infrastructure and Dependencies

| Item                  | Old value / behavior                    | New requirement                                            | Action                                                                                  |
| --------------------- | --------------------------------------- | ---------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Map interface         | Existing KML Drag and Drop presentation | KML Viewer file-selection workflow                         | Deploy the approved application assets and clear application/browser caches as required |
| GIS proxy             | Existing authenticated map proxy        | KML Viewer continues to use `/gis/wms` and `/gis/wfs`  | Confirm existing proxy and GeoServer settings are valid                                 |
| GeoServer credentials | Server-side configuration               | Must remain server-side and absent from browser JavaScript | Verify deployment configuration without publishing secrets                              |
| Layer permissions     | Existing map and layer permissions      | Required for the authenticated user’s map workflow        | Confirm role and permission assignments                                                 |
| Database schema       | Existing schema                         | No new schema requirement                                  | No migration required for this feature                                                  |

## 7. Deployment and Rollback Runbook

### Preconditions

- [ ] Confirm the approved v2.5.0 release branch, tag and commit before deployment.
- [ ] Approved release version and tag confirmed.
- [ ] Supported source version and upgrade path confirmed.
- [ ] Application and database/configuration backups completed and recoverable.
- [ ] GIS proxy, GeoServer connectivity, and map permissions validated.
- [ ] QA owner has reviewed the KML Viewer test procedure.

### Deployment Procedure

Use the [IMIS Deployment Manual (Linux) v2](https://github.com/base-imis/deployment_documentation/blob/master/deployment_manual/IMIS%20Deployment%20Manual%20%28Linux%29_v2.md) for the standard application installation and deployment procedure.

1. Deploy the approved release tag or artifact.
2. Install/build frontend dependencies and assets using the standard project deployment procedure.
3. Apply standard verified migrations, if required by other changes in the release. No KML Viewer-specific migration is required.
4. Confirm existing GIS proxy and GeoServer environment configuration.
5. Clear application caches and restart services according to the deployment process.
6. Log in with a permitted user and complete the post-deployment KML Viewer checks in this document.

### Rollback / Recovery

1. Stop or pause deployment according to the environment runbook if post-deployment validation fails.
2. Restore the previously approved application artifact or tag.
3. Rebuild or restore frontend assets and clear application caches.
4. Restore database state only if another release change requires it; the KML Viewer enhancement itself does not require a database rollback.
5. Re-run the Maps page and KML Viewer smoke tests before reopening access.

The deployment owner must confirm the exact release artifact, cache commands, service restart commands, and rollback decision before production rollout.

## 8. QA and Acceptance Summary

Coverage and procedures below are recorded in the supplied technical note. No tests were executed during this documentation revision; coverage is not equivalent to a passing test result.

| Test area                          | Verification performed                                                      | Result                     | Evidence / reference                                               |
| ---------------------------------- | --------------------------------------------------------------------------- | -------------------------- | --------------------------------------------------------------- |
| Valid point, line, and polygon KML | Parsed, validated, displayed, and fitted in the map | PENDING MANUAL QA | KML Viewer QA procedure |
| Boundary validation | Inside, outside, partial and boundary-touching features; named, unnamed, missing and unsupported geometries | COVERAGE RECORDED; QA PENDING | `tests/Unit/KmlViewerIntegrationTest.php` |
| Polygon summary                    | Polygon lookup and 100-polygon processing limit                             | COVERED BY AUTOMATED TESTS | `tests/Unit/KmlViewerIntegrationTest.php`                     |
| Excel summary report               | Five-sheet workbook and named polygon area output                           | COVERED BY AUTOMATED TESTS | `tests/Unit/KmlViewerIntegrationTest.php`                     |
| Build-Contain List                 | Polygon Name, BIN, and Containment ID columns                               | QA PROCEDURE DEFINED       | `documentations/code_documents/24 - KML Viewer QA Process.md` |
| Owner-field masking                | Sensitive owner fields remain masked in standard KML export                 | COVERED BY AUTOMATED TESTS | `tests/Unit/KmlViewerIntegrationTest.php`                     |
| Negative inputs                    | Non-KML, malformed, empty, oversized, outside, and invalid report data      | QA PROCEDURE DEFINED       |                                                                 |

### Manual smoke and acceptance checks

- Confirm authenticated Maps access and that **KML Viewer** opens the file picker.
- Verify valid point, line and polygon files display and the map fits to accepted features.
- Test empty, malformed, unsupported and more-than-1,000-feature files with appropriate warnings.
- Verify fully outside, partially intersecting and boundary-touching feature behavior against the intended intersection rule.
- Verify polygon building analysis, the limit of 100 valid polygons per request and report download.
- Confirm the **Build-Contain List** contains Polygon Name, BIN and Containment ID.
- Check existing owner-field masking in standard KML exports and unchanged map authorization.

- **Regression coverage:** Automated coverage exists for named and legacy geometry payloads, missing and unsupported geometry, polygon limits, report generation, output escaping, and owner-field masking.
- **Outstanding issues:** Production QA results, the approved release tag and release-owner sign-off must be completed before publication.
- **Release acceptance / approval:** Pending release-owner and QA approval.

## 9. Risks, Limitations and Known Issues

| Issue / Risk                                                  | Impact                                             | Mitigation / Workaround                                               | Owner / Follow-up  |
| ------------------------------------------------------------- | -------------------------------------------------- | --------------------------------------------------------------------- | ------------------ |
| Users expect the old drag-and-drop interaction                | User confusion                                     | Direct users to the KML Viewer file picker workflow                   | Product / QA       |
| KML contains more than 1,000 features                         | File is rejected or limited by the viewer workflow | Reduce the KML file to the required feature set before upload         | User / Support     |
| KML contains unsupported geometry types                       | Feature cannot be validated or analyzed            | Convert the source data to supported point, line, or polygon geometry | User / GIS owner   |
| KML has no feature intersecting the municipality              | No accepted map feature or reportable area         | Verify the source coordinates and municipality coverage               | GIS owner          |
| Polygon summary request contains more than 100 valid polygons | Summary processing is bounded                      | Split the KML into smaller analysis sets                              | User / Support     |
| GeoServer proxy or layer permission is unavailable            | Map display or related analysis fails              | Verify authenticated proxy settings and user permissions              | Deployment / Admin |

## 10. Supporting Files and References

- **Main release notes:** [RELEASE_NOTES.md](RELEASE_NOTES.md)
- **User manual:** [IMIS User Manual (PDF)](https://github.com/base-imis/user_manual/blob/master/User%20Manual/User%20Manual.pdf) — refer to the map tools; confirm that the KML Viewer updates are included in the published manual.
- **Deployment manual:** [IMIS Deployment Manual (Linux) v2](https://github.com/base-imis/deployment_documentation/blob/master/deployment_manual/IMIS%20Deployment%20Manual%20%28Linux%29_v2.md)
- **API documentation:** Section 4 of this document.
- **Code documentation:** [24 - KML Viewer](https://github.com/base-imis/web_app/blob/master/documentations/code_documents/24%20-%20KML%20Viewer.md)
- **QA procedure:** [24 - KML Viewer QA Process](https://github.com/base-imis/web_app/blob/master/documentations/code_documents/24%20-%20KML%20Viewer%20QA%20Process.md)
- **Data dictionary:** [IMIS Data Dictionary](https://github.com/base-imis/web_app/blob/master/documentations/data_dictionary/data_dictionary.md)

- **Source:** https://github.com/base-imis/web_app
- **Release tag:** v2.5.0 KML Viewer Workflow Update
- **Related PRs:** [PR #193](https://github.com/base-imis/web_app/pull/193), [PR #206](https://github.com/base-imis/web_app/pull/206)
- **Related commits:** [KML Viewer workflow update](https://github.com/base-imis/web_app/commit/a99521781dd29cf86efa3debaf78db2e27603d21), [76d55234](https://github.com/base-imis/web_app/commit/76d55234), [e025311c](https://github.com/base-imis/web_app/commit/e025311c)

### Implementation and QA references

- KML Viewer implementation: `resources/views/maps/index.blade.php`
- Controller implementation: `app/Http/Controllers/MapsController.php`
- Automated tests: `tests/Unit/KmlViewerIntegrationTest.php`

### Commit traceability

| Commit ID | Recorded contribution |
| --- | --- |
| [`a9952178`](https://github.com/base-imis/web_app/commit/a99521781dd29cf86efa3debaf78db2e27603d21) | KML Viewer workflow, named/legacy geometry validation, polygon analysis, reporting and export compatibility (as identified in the supplied summary). |
| [`76d55234`](https://github.com/base-imis/web_app/commit/76d55234) | Recorded in the supplied source as related to PR #193. |
| [`e025311c`](https://github.com/base-imis/web_app/commit/e025311c) | Recorded in the supplied source as related to PR #193. |

PR #206 contains the follow-up KML release integration, according to the supplied notes. Confirm the exact release branch, approved predecessor, comparison range and commit ancestry before publication.

## 11. Change History

| Document revision | Date       | Editor                          | Change                                                                                           |
| ----------------- | ---------- | ------------------------------- | ------------------------------------------------------------------------------------------------ |
| 1.0               | 2026-11-06 | **IMIS Development Team** | Initial detailed technical release notes for the KML Drag and Drop to KML Viewer workflow update |
| 1.1 | 2026-12-29 | **IMIS Development Team** | Updated release version and KML Viewer terminology, clarified boundary intersection, aligned supporting references and QA status, and retained recorded commit traceability. |
