# Base IMIS v2.0.1 — ANF, Multi-Trip, Treatment Plant Capacity, Places & Integration Hardening

## 1. Purpose and Scope

### Purpose

This release incorporates improvements into Base IMIS based on the learnings and operational experiences gained during the customization and implementation of IMIS in **Birendranagar Municipality, Nepal**. The municipal experience informed changes that are now incorporated into Base IMIS for broader use across municipal deployments. The release covers five primary areas:

**Release branch:** `v2.1.0-anf-multitrip`. The source notes also reference historical development and integration branches; their commit references are retained for traceability, not as deployment targets.

1. **Address Not Found (ANF) Intake & Geolocation Workflow:** Extends sanitation service delivery to informal settlements, peri-urban clusters, and newly developed zones lacking formal Building Identification Numbers (BINs), pairing intake with on-site OpenLayers GIS geolocation and resolution.
2. **Multi-Trip Sludge Collection & Tipping Fee Logging:** Accommodates large commercial and institutional containment units requiring multiple tanker dispatches, logging each trip individually (`sludge_collections_log`), capturing tipping fees and municipal receipts, and orchestrating application progression.
3. **Treatment Plant Capacity Validation & Intake Monitoring:** Protects municipal Faecal Sludge Treatment Plants (FSTP / Co-treatment) from hydraulic and organic overloads by evaluating scheduled intake loads against physical daily plant capacities (`capacity_per_day`) prior to dispatch confirmation.
4. **Places Spatial Management Module:** Establishes a dedicated municipal spatial registry (`layer_info.places`) for landmarks, health facilities, academic institutions, and administrative assets with point geometry and unique reference tracking.
5. **Integration Hardening & Optimization (PR #213 & Integration Branch):** Resolves critical service provider assignment chains, stabilizes Mobile GIS WMS connections by appending authenticated access keys (`authkey`) and normalizing base URLs, optimizes photo uploads (PNG support and 256MB memory headroom for 24MP–50MP camera photos), refines map pop-up scrolling and resize responsiveness, and adds real-time UI notification badges.

### Systems and Modules Affected

- **FSM Application Management:** `fsm.applications` intake, ANF toggle, locality validation, vehicle size selection, trip scheduling.
- **FSM Emptying & Dispatch:** `fsm.emptyings`, interactive ANF geolocation modal (`#anf-map`), sequential trip status orchestration, service provider logic chains.
- **FSM Sludge Collection & Treatment Operations:** `fsm.sludge_collections`, `fsm.sludge_collections_log`, tipping fee amount and receipt tracking, treatment plant daily capacity verification (`/capacity-by-date`).
- **Spatial Infrastructure:** `layer_info.places` CRUD, OpenLayers map coordinate picker, GeoServer WMS/WFS integrations for mobile and web.
- **Mobile APIs:** `BuildingSurveyController`, `SewerConnectionController`, `BuildingApiController`, and surveyor ANF resolution hooks.
- **Core Presentation:** Navigation notification indicators and map usability improvements.

## 2. Summary of Changes

| ID / Reference        | Area                       | Previous Behavior                                                                                        | New Behavior                                                                                                                                                                 | Impact                        |
| --------------------- | -------------------------- | -------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| **FSM-ANF-01**  | FSM Application            | Required formal `bin` and street code; residents in unnumbered/informal settlements could not apply.   | Operators can toggle **Address Not Found (ANF)** (`#anf_checkbox`), disabling BIN requirements and capturing Ward, Locality, and Landmark.                           | Application Intake / Database |
| **FSM-ANF-02**  | FSM Emptying               | Emptying operators had no spatial mechanism to bind unnumbered properties to municipal records.          | Emptying screen provides **"Locate Building"** OpenLayers map modal. Selecting mapped building links BIN and containment via `PATCH /applications/{id}/resolve-anf`. | Operational / GIS Map         |
| **FSM-ANF-03**  | FSM Workflow Rule          | Unresolved applications had ambiguous execution paths.                                                   | Strict blocker: `EmptyingService::storeEmptying()` prohibits submitting emptying records while `is_anf == true`.                                                         | System Integrity / Process    |
| **FSM-TRIP-01** | FSM Application & Dispatch | Single containment assumed one vehicle trip; excess sludge volume was unrecorded or lost.                | Introduces `desludging_vehicle_size` and `trip_count`. Dispatches are tracked incrementally.                                                                             | Database / Scheduling         |
| **FSM-TRIP-02** | Sludge Collection          | Single disposal entry in `fsm.sludge_collections`; no individual trip timestamps or receipt records.   | Introduces `fsm.sludge_collections_log` recording `trip_no`, entry/exit times, vehicle ID, volume, tipping fee, and receipt number per trip.                             | Treatment Plant / Audit Trail |
| **FSM-TRIP-03** | FSM Lifecycle              | Status jumped immediately to Completed upon first emptying entry.                                        | Application and Emptying stay in progress (*Trip X of Y*) until final trip is logged; customer feedback unlocks only after completion.                                     | User Workflow / Enums         |
| **FSM-CAP-01**  | Treatment Plant            | Scheduling did not check plant intake limits; tankers could exceed daily plant design capacity.          | Scheduling queries `GET /capacity-by-date/{app}`. Warns and blocks booking if proposed volume exceeds remaining daily capacity.                                            | Environmental Safety / UI     |
| **FSM-CAP-02**  | Treatment Operations       | Plant operators lacked visibility into scheduled daily arrivals across facilities.                       | Dedicated modal and endpoint (`GET /treatment-plant`) displaying real-time daily capacity, booked volume, and remaining capacity.                                          | Municipal Operations          |
| **GIS-PLC-01**  | Spatial Layers             | Places/landmarks were managed through raw GIS shapefiles outside the web application.                    | Full **Places Module** (`/places`) with Yajra DataTables, coordinate pinning map, Excel/CSV export, and role permissions.                                            | Municipal GIS / Admin         |
| **INT-API-01**  | Mobile WMS API             | Mobile map tiles failed to load when GeoServer required authentication or trailing slashes were missing. | `BuildingSurveyController` and `SewerConnectionController` normalize `baseUrl` and dynamically append authenticated `authkey` parameters.                            | Mobile Surveyor App           |
| **INT-IMG-01**  | Image Processing           | High-resolution smartphone camera photos (24MP–50MP) caused PHP memory exhaustion; PNGs were rejected.  | `ImageOptimizationHelper` elevates memory limit to 256MB; requests and upload scripts allow PNGs with client-side canvas optimization to JPEG.                             | File Upload / Storage         |
| **INT-MAP-01**  | Map Viewer                 | GIS map information popups were clipped and difficult to scroll or resize on smaller displays.           | Fixed OpenLayers map pop-up modal styling with flexible scrolling and dynamic resizing (`eeed12b`).                                                                        | UI / UX Usability             |
| **INT-NOT-01**  | UI Notifications           | Users had to refresh or check dashboards manually to see pending tasks.                                  | Added global notification bell indicator in the application navigation header (`5d4fe36`).                                                                                 | User Interface                |

---

## 3. Functional Changes

### 3.1 Address Not Found (ANF) Intake & Geolocation Resolution

- **Background / requirement:** Experiences during the Birendranagar customization highlighted the need to accept sanitation requests for properties without a formal Building Identification Number (BIN), while linking the correct building and containment before emptying completion.
- **Affected pages or modules:**
  - Application Intake: `resources/views/fsm/applications/create.blade.php`, `edit.blade.php`, `index.blade.php`
  - Emptying Dispatch: `resources/views/fsm/emptying/create.blade.php`, `edit.blade.php`
  - Controllers & Services: `app/Http/Controllers/Fsm/ApplicationController.php`, `app/Services/Fsm/ApplicationService.php`, `app/Services/Fsm/EmptyingService.php`
  - Mobile APIs: `app/Http/Controllers/Api/BuildingApiController.php`
- **Workflow:**
  1. Municipal helpdesk toggles **Address Not Found (ANF)** (`#anf_checkbox`) on the intake form.
  2. The form hides formal BIN and owner search cards; dynamically activates and requires **Ward (`anf_ward`)**, **Locality (`anf_locality`)**, and **Nearest Landmark (`anf_nearest_locality`)**.
  3. The application is saved with `is_anf = true`, `bin = null`.
  4. Emptying operator opens the emptying dispatch screen. The system blocks standard completion and displays the **"Locate Building"** modal (`#anf-map`).
  5. The operator locates the property on the OpenLayers map layer and clicks the building polygon.
  6. If a containment structure is registered, clicking **"✔ Select This Building"** triggers `PATCH /applications/{id}/resolve-anf`, setting `is_anf = false` and binding the verified `bin` and `containment_id`.
  7. If containment does not exist, the operator is prompted to "Add Containment" first.
- **Permissions / roles:** `Municipality Help Desk`, `Municipality Sanitation Department`, `ServiceProviderAdmin`, `ServiceProviderEmptyingOperator`. Operators can resolve ANF records only for applications assigned to their own designated service provider company.
- **Validation / edge cases:**
  - **Execution Blocker:** `EmptyingService::storeEmptying()` throws a database transaction rollback exception if an operator attempts to complete emptying on an unresolved ANF record (`is_anf == true`).
  - **Dynamic Requirement Shift:** When `is_anf = true`, validation rules bypass `bin` and street code, but enforce `anf_ward`, `anf_locality`, and `anf_nearest_locality`.
  - **Duplicate Containment Guard:** Binding a containment already tied to another active in-progress application triggers a validation error to prevent double-booking.
  - **Mobile Survey Resolution:** When municipal field surveyors map the building and containment via mobile surveyor API with `application_id`, backend auto-resolves ANF status without requiring manual web modal interaction.
- **Screenshots or diagrams:**

```mermaid
sequenceDiagram
    autonumber
    actor Helpdesk as Municipal Helpdesk
    actor Operator as Desludging Operator
    participant App as IMIS Application
    participant Geo as GeoServer / OpenLayers
    participant DB as PostgreSQL Database

    Helpdesk->>App: Toggle Address Not Found (#anf_checkbox)
    App->>App: Hide BIN and owner lookup, require Ward, Locality, Landmark
    Helpdesk->>DB: Save Application (is_anf = true, bin = null)
    Operator->>App: Open Emptying Screen (Unresolved ANF)
    App-->>Operator: Block emptying form, display Locate Building modal
    Operator->>Geo: Open map (#anf-map) and click building polygon
    Geo-->>Operator: Show building details and containment status
    Operator->>App: Click Select This Building
    App->>DB: PATCH /applications/{id}/resolve-anf
    DB-->>App: is_anf = false, bind bin and containment_id
    App-->>Operator: Unlock full emptying submission form
```

---

### 3.2 Multi-Trip Sludge Collection & Tipping Fee Management

- **Background / requirement:** Operational experiences from Birendranagar highlighted the need to handle containments requiring more than one tanker trip, record each disposal event and maintain tipping fee and receipt information for operational and financial tracking.
- **Affected pages or modules:**
  - Application Assessment: `resources/views/fsm/applications/create.blade.php`, `edit.blade.php`
  - Emptying Dispatch: `resources/views/fsm/emptying/create.blade.php`, `edit.blade.php`
  - Sludge Collection: `resources/views/fsm/sludge-collection/create.blade.php`, `edit.blade.php`, `partial-form.blade.php`, `show.blade.php`
  - Controllers & Services: `app/Http/Controllers/Fsm/SludgeCollectionController.php`, `app/Models/Fsm/SludgeCollectionLog.php`, `app/Services/Fsm/EmptyingService.php`
- **Workflow:**
  1. Operator/helpdesk assesses containment volume, selecting **Desludging Vehicle Size** and planned **Trip Count (`trip_count`)** (e.g., 3 trips).
  2. First desludging tanker completes Trip 1 and arrives at the treatment plant.
  3. Treatment plant operator records disposal in `fsm.sludge_collections_log` (`trip_no = 1`, entry/exit times, vehicle ID, volume collected, tipping fee, and receipt number).
  4. System updates application status to in-progress multi-trip (*Trip 1 of 3*).
  5. The application UI presents **"Create Log"** for subsequent trips (`trip_no = 2`, `trip_no = 3`).
  6. Upon logging the final trip (`trip_no == trip_count`), status transitions to `Completed`, unlocking the Customer Feedback module.
- **Permissions / roles:** `Treatment Plant Admin`, `Service Provider Admin`, `Service Provider Emptying Operator`, `Municipality Sanitation Department`.
- **Validation / edge cases:**
  - **Sequential Trip Enforcement:** `trip_no` must increment sequentially; the system rejects attempts to log Trip 3 before Trip 2 is recorded.
  - **Trip Count Ceiling:** `trip_no` cannot exceed configured `trip_count`. If actual containment volume requires additional trips, `trip_count` must be explicitly adjusted by an authorized operator.
  - **Mandatory Tipping Fee Audit:** Every trip log must capture `tipping_fee_amount` and non-empty `tipping_fee_receipt_no` corresponding to physical municipal cash collection receipts.
  - **Feedback Lockout:** Customer feedback creation is strictly blocked (`FeedbackStatus::Inactive`) until the final trip is logged and verified at the disposal site.
  - **Concurrent Entry Guard:** Prevents duplicate log creation for the same trip number on an active application.
- **Screenshots or diagrams:**

```mermaid
flowchart TD
    A["Intake: Set Vehicle Size & Trip Count (e.g. 3)"] --> B["Tanker Completes Trip 1"]
    B --> C["Plant Operator Logs Trip 1: Volume, Times, Tipping Receipt"]
    C --> D{"Trip No equals Trip Count?"}
    D -->|"No: More trips remain"| E["Application: Emptying In Progress"]
    E --> F["Tanker Completes Next Trip & Logs at Plant"]
    F --> D
    D -->|"Yes: Final trip logged"| G["Application & Emptying Status: Completed"]
    G --> H["Customer Feedback Form Unlocked"]
```

---

### 3.3 Treatment Plant Capacity Validation & Scheduling

- **Background / requirement:** Operational learnings highlighted the need to check available treatment plant intake capacity before accepting proposed emptying dates, supporting better scheduling and facility workload management.
- **Affected pages or modules:**
  - Scheduling UI: `resources/views/fsm/applications/index.blade.php`, `resources/views/fsm/emptying-scheduling/edit.blade.php`, `partial-form.blade.php`
  - Controllers: `app/Http/Controllers/Fsm/ApplicationController.php`
  - Models: `app/Models/Fsm/TreatmentPlant.php`, `app/Models/Fsm/Application.php`
- **Workflow:**
  1. Scheduler selects a proposed emptying date on the application schedule view.
  2. UI sends asynchronous check: `GET /capacity-by-date/{application}?proposed_emptying_date=YYYY-MM-DD`.
  3. Server computes total plant design capacity minus all volumes already scheduled or dumped for that date.
  4. If requested tanker volume $\le$ available capacity, the date is marked valid and schedule can be saved.
  5. If requested volume exceeds available capacity, the UI triggers an over-capacity warning modal, flags `blocked: true`, and disables schedule confirmation.
- **Permissions / roles:** `Municipality Help Desk`, `Municipality Sanitation Department`, `Service Provider Admin`, `IT Admin`.
- **Validation / edge cases:**
  - **Past Date Rejection:** Proposed emptying date must be greater than or equal to today (`after_or_equal:today`); retroactive date scheduling is rejected (`583f9a5`).
  - **Overload Blocking:** If $\text{Scheduled Volume} + \text{Vehicle Size} > \text{Total Plant Capacity}$, `is_feasible = false` and `blocked = true`.
  - **Zero / Inactive Plant Guard:** If no treatment plant has active status (`status = true`) or design capacity is zero, system halts auto-scheduling with an administrative alert.
  - **Multi-Plant Aggregation:** Computes aggregate capacity across active FSTPs (`type = 1/3`) and Co-treatment facilities (`type = 2/4`).
- **Screenshots or diagrams:**

```mermaid
flowchart TD
    A["Operator Selects Proposed Emptying Date"] --> B["GET /capacity-by-date/{app}"]
    B --> C["Compute Daily Capacity = Sum of Treatment Plants capacity_per_day"]
    C --> D["Compute Already Booked Volume for Date"]
    D --> E["Available Capacity = Total Capacity - Booked Volume"]
    E --> F{"Vehicle Volume ≤ Available Capacity?"}
    F -->|"Yes"| G["Available: Allow Schedule Confirmation"]
    F -->|"No"| H["Blocked: Red Warning Modal, Disable Confirmation"]
```

---

### 3.4 Places Spatial Layer Management Module

- **Background / requirement:** Municipal implementation experience highlighted the need for a standardized spatial register of public institutions, health facilities, schools, landmarks and infrastructure points.
- **Affected pages or modules:**
  - Places Dashboard & Forms: `resources/views/places/index.blade.php`, `create.blade.php`, `edit.blade.php`, `partial-form.blade.php`, `show.blade.php`
  - Sidebar: `resources/views/includes/sidebar.blade.php`
  - Controllers & Models: `app/Http/Controllers/PlacesController.php`, `app/Models/Places.php`
- **Workflow:**
  1. Authorized user navigates to **Places** in the sidebar.
  2. Clicks **Add Place**; fills in Name, Category Type, Ward, and Locality.
  3. Clicks on the interactive OpenLayers point map to pin exact coordinates (Latitude/Longitude).
  4. On form submission, coordinates are converted to PostGIS geometry (`ST_SetSRID(ST_Point(...), 4326)`).
  5. The place appears on the interactive map layer and Yajra DataTable with search, filter, and export capabilities.
- **Permissions / roles:** Role-based access controlled by `List Places` and `Delete Places` permissions under group `Places`.
- **Validation / edge cases:**
  - **Optional Type:** Category type is optional (`bcadc34`), allowing creation even if categorizing type is omitted.
  - **Unique Reference ID:** `unique_reference_id` must be unique across all active places.
  - **Coordinate Bounds Validation:** Latitude and longitude must fall within municipal bounding box limits (`GEOSERVER_BBOX`).
  - **Soft Deletion:** Soft deletes preserve historical spatial point references.
- **Screenshots or diagrams:**

```text
[Places Management Interface]
├── Top Action: Add Place | Export Excel | Export CSV
├── DataTable: ID | Name | Type | Ward | Locality | Coordinates | Actions
└── Form View: Name, Ward, Locality, Type, Ref ID + [OpenLayers Coordinate Pinning Tool]
```

---

### 3.5 Integration Enhancements & Stability Hardening (PR #213)

- **Background / requirement:** Mobile surveyor apps experienced tile loading failures due to unauthenticated GeoServer proxy calls, while high-resolution smartphone uploads (24MP–50MP) caused PHP memory exhaustion and browser timeouts.
- **Affected pages or modules:**
  - Mobile APIs: `app/Http/Controllers/Api/BuildingSurveyController.php`, `SewerConnectionController.php`
  - Image Pipeline: `app/Helpers/ImageOptimizationHelper.php`, `public/js/building-file-upload.js`, `public/js/emptying-image-upload.js`
  - GIS Map View: `public/css/maps.css`, `resources/views/layouts/maps.blade.php`, `resources/views/maps/index.blade.php`
  - Navigation: `resources/views/includes/header.blade.php`
- **Workflow:**
  1. Mobile app requests layer URLs via `/api/survey/buildings`; server appends authenticated `authkey` and normalizes trailing slashes.
  2. Users uploading camera photos trigger client-side canvas pre-compression before upload.
  3. Server dynamically elevates PHP memory limit to 256MB during image processing and normalizes saved files to `.jpg`.
  4. Map pop-up modals dynamically adjust height with native scrollbars.
  5. Header navigation renders real-time notification alerts.
- **Permissions / roles:** All authenticated municipal and service provider roles.
- **Validation / edge cases:**
  - **AuthKey Injection:** If GeoServer authentication is configured, `authkey` query parameter is appended only if not already present in the link.
  - **Memory Limit Safety:** `ImageOptimizationHelper` elevates memory to 256MB dynamically only if current limit is $< 256\text{MB}$ and not `-1`.
- **Screenshots or diagrams:**

```mermaid
flowchart LR
    A["Mobile Surveyor App"] -->|"GET /api/survey/buildings"| B["Base IMIS API"]
    B -->|"Bind authkey & trailing slash"| C["GeoServer WMS Tile Service"]
    C -->|"Authenticated Map Tiles"| A
```

---

## 4. API and Integration Changes

The following routes and payloads are documented in the supplied release notes. Example payloads are illustrative; confirm exact response contracts against the approved release branch during API QA.

### 4.1 Address Not Found Resolution API

| Field | Detail |
|---|---|
| Method and Route | `PATCH /applications/{id}/resolve-anf` and `PATCH /api/applications/{id}/resolve-anf` |
| Authentication / Authorization | Bearer token or web session; Service Provider Admin, Service Provider Emptying Operator, or Municipal Sanitation roles |
| Backward Compatibility | Standard applications with `is_anf = false` do not require ANF resolution |

**Example request**

```json
{
  "bin": "10402001",
  "containment_id": 142
}
```

**Example response**

```json
{
  "success": true,
  "message": "ANF resolved successfully and building linked.",
  "data": {
    "application_id": 1052,
    "bin": "10402001",
    "is_anf": false,
    "containment_id": 142
  }
}
```

### 4.2 Treatment Plant Capacity Verification API

| Field | Detail |
|---|---|
| Method and Route | `GET /capacity-by-date/{application}?proposed_emptying_date=YYYY-MM-DD` |
| Authentication / Authorization | Authenticated user with application scheduling permission |
| Error Conditions | The source notes describe `blocked: true` and HTTP 422 when the requested volume exceeds available capacity; verify the exact status during API QA. |

**Example response**

```json
{
  "status": "success",
  "date": "2026-11-10",
  "total_capacity": 50000,
  "already_booked": 38000,
  "available_capacity": 12000,
  "requested_volume": 4000,
  "is_feasible": true,
  "blocked": false
}
```

### 4.3 Sludge Collection Log Recording API

| Field | Detail |
|---|---|
| Method and Route | `POST /sludge-collection-log` |
| Authentication / Authorization | Treatment Plant Admin, Service Provider Admin |
| Response | HTTP 201 Created with logged trip details and updated cumulative volume, as documented in the supplied notes |

**Example request**

```json
{
  "application_id": 1052,
  "treatment_plant_id": 2,
  "desludging_vehicle_id": 5,
  "trip_no": 2,
  "volume_of_sludge": 3000,
  "date": "2026-11-05",
  "entry_time": "10:15:00",
  "exit_time": "10:45:00",
  "tipping_fee_amount": 500.0,
  "tipping_fee_receipt_no": "TP-REC-2026-8812"
}
```

### 4.4 Mobile Surveyor WMS Layer Link API

| Field | Detail |
|---|---|
| Method and Route | `GET /api/survey/wms-link/{layer}` and `GET /api/sewer-survey/wms-link/{layer}` |
| Authentication / Authorization | API bearer token |
| Integration Impact | Appends the configured authentication key to mobile map links and normalizes URLs |

**Example response (illustrative GeoServer URL and placeholder authentication key)**

```json
{
  "success": true,
  "baseUrl": "https://geoserver.example.org/geoserver/municipality/",
  "data": {
    "buildings": "https://geoserver.example.org/geoserver/municipality/wms?service=WMS&version=1.1.0&request=GetMap&layers=buildings&authkey=SECURE_GEO_KEY"
  },
  "bbox": [
    81.55,
    28.55,
    81.68,
    28.65
  ],
  "width": 256,
  "height": 256
}
```

---

## 5. Database Changes

### 5.1 Release Migrations

| Migration File | Affected Table | Purpose | Order & Execution Risk |
|---|---|---|---|
| `database/migrations/2026_09_22_000000_add_type_and_unique_reference_id_to_places_table.php` | `layer_info.places` | Adds `type` varchar(255) and `unique_reference_id` varchar(255) UNIQUE. | Low risk; non-destructive column addition. |
| `database/migrations/fsm/2026_09_22_000001_add_columns_to_applications_table.php` | `fsm.applications` | Adds `is_anf`, `anf_locality`, `anf_nearest_locality`, `desludging_vehicle_size`, `trip_count`, `emptying_status`, `feedback_status`, `sludge_collection_status`. | Medium risk; alters core application table. Uses `DEFAULT false` and `DEFAULT 0`. |
| `database/migrations/fsm/2026_09_22_000002_add_columns_to_sludge_collections_table.php` | `fsm.sludge_collections` | Adds `trip_no`, `tipping_fee_amount`, `tipping_fee_receipt_no`, `total_time`. | Low risk; backward compatible. |
| `database/migrations/fsm/2026_09_22_000003_create_sludge_collection_logs_table.php` | `fsm.sludge_collections_log` | Creates permanent audit log table for individual multi-trip collections with soft deletes. | Low risk; creates new table. |
| `database/migrations/fsm/2026_10_08_000002_create_service_provider_sequence_table.php` | `fsm.service_provider_sequences` | Creates table to track round-robin assignment sequences by vehicle capacity. | Low risk; creates new table. |
| `database/migrations/fsm/2026_10_14_155002_add_columns_to_emptyings_table.php` | `fsm.emptyings` | Adds `trip_no` and `total_time` columns. | Low risk. |

### 5.2 Status Enum Integer Conversion
Existing application, emptying, and feedback statuses are converted to integer enums. The following SQL is an illustrative source reference, not an additional deployment command; verify actual legacy values and approved migration behavior before running any conversion.
```sql
ALTER TABLE fsm.applications ALTER COLUMN emptying_status TYPE integer USING (emptying_status::integer);
ALTER TABLE fsm.applications ALTER COLUMN feedback_status TYPE integer USING (feedback_status::integer);
ALTER TABLE fsm.applications ALTER COLUMN sludge_collection_status TYPE integer USING (sludge_collection_status::integer);
```

### 5.3 Seeders and Permissions

New permission entries added under group `Places`:

- `List Places`
- `Delete Places`

Updated Seeders:

- `database/seeders/PermissionsSeeder.php`
- `database/seeders/RolePermissions/MunicipalitySanitationDepartmentSeeder.php`
- `database/seeders/RolePermissions/MunicipalityHelpDeskSeeder.php`
- `database/seeders/RolePermissions/MunicipalityITAdminSeeder.php`
- `database/seeders/RolePermissions/MunicipalityExecutiveSeeder.php`
- `database/seeders/RolePermissions/MunicipalityBuildingPermitDepartmentSeeder.php`
- `database/seeders/RolePermissions/MunicipalityInfrastructureDepartmentSeeder.php`
- `database/seeders/RolePermissions/ServiceProviderAdminSeeder.php`
- `database/seeders/RolePermissions/ServiceProviderEmptyingOperatorSeeder.php`
- `database/seeders/RolePermissions/TreatmentPlantAdminSeeder.php`
- `database/seeders/RolePermissions/GuestSeeder.php`

---

## 6. Configuration, Infrastructure and Dependencies

| Item                                  | Old Behavior                                       | New Requirement                                                  | Operator Action                                                                                                  |
| ------------------------------------- | -------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `GEOSERVER_AUTH_KEY` / `AUTH_KEY` | Plain unauthenticated WMS proxy routes.            | Require authenticated key for mobile surveyor tile fetching.     | Ensure `AUTH_KEY` or `GEOSERVER_AUTH_KEY` is defined in `.env`.                                            |
| `GEOSERVER_URL`                     | Hardcoded or proxy-dependent.                      | Support internal and external GeoServer URLs.                    | Set `GEOSERVER_URL` and `GEOSERVER_INTERNAL_URL` in `.env`.                                                |
| PHP Memory Limit                      | Default 128M caused crashes on 50MP camera photos. | Minimum 256M required during image optimization.                 | Handled dynamically in code; verify `memory_limit >= 256M` in `php.ini` for high concurrency.                |
| Plant Capacity Configuration          | `capacity_per_day` was nullable or omitted.      | Mandatory integer/numeric value per operational treatment plant. | Run SQL check: `SELECT id, name, capacity_per_day FROM fsm.treatment_plants;` and populate missing capacities. |

---

## 7. Deployment and Rollback Runbook

### Preconditions

- [ ] Confirm the approved upgrade baseline, normally the preceding v2.0.0 release, and check the existing migration state.
- [ ] Full database snapshot created: `pg_dump -Fc base_imis > base_imis_pre_v201.dump`.
- [ ] Verify the target municipality’s Places and Buildings GeoServer layers are active; workspace and layer names vary by deployment.
- [ ] Confirm the maintenance window and rollback approach for the target environment.

### Deployment Procedure

#### Step 1: Code Checkout

```bash
git fetch origin v2.1.0-anf-multitrip
git checkout v2.1.0-anf-multitrip
# Confirm the checked-out SHA matches the approved release commit.
```

#### Step 2: Database Schema Migrations

Review `php artisan migrate:status` and apply only the migrations approved for the target database.

```bash
# Plain PHP / Artisan
php artisan migrate --path=database/migrations/2026_09_22_000000_add_type_and_unique_reference_id_to_places_table.php
php artisan migrate --path=database/migrations/fsm/2026_09_22_000001_add_columns_to_applications_table.php
php artisan migrate --path=database/migrations/fsm/2026_09_22_000002_add_columns_to_sludge_collections_table.php
php artisan migrate --path=database/migrations/fsm/2026_09_22_000003_create_sludge_collection_logs_table.php
php artisan migrate --path=database/migrations/fsm/2026_10_08_000002_create_service_provider_sequence_table.php
php artisan migrate --path=database/migrations/fsm/2026_10_14_155002_add_columns_to_emptyings_table.php
```

#### Step 3: Run Seeders

```bash
php artisan db:seed --class="Database\\Seeders\\PermissionsSeeder"
php artisan db:seed --class="Database\\Seeders\\RolePermissions\\GuestSeeder"
php artisan db:seed --class="Database\\Seeders\\RolePermissions\\MunicipalityExecutiveSeeder"
php artisan db:seed --class="Database\\Seeders\\RolePermissions\\MunicipalityITAdminSeeder"
php artisan db:seed --class="Database\\Seeders\\RolePermissions\\MunicipalitySanitationDepartmentSeeder"
php artisan db:seed --class="Database\\Seeders\\RolePermissions\\MunicipalityInfrastructureDepartmentSeeder"
php artisan db:seed --class="Database\\Seeders\\RolePermissions\\MunicipalityHelpDeskSeeder"
php artisan db:seed --class="Database\\Seeders\\RolePermissions\\MunicipalityBuildingPermitDepartmentSeeder"
php artisan db:seed --class="Database\\Seeders\\RolePermissions\\ServiceProviderAdminSeeder"
php artisan db:seed --class="Database\\Seeders\\RolePermissions\\ServiceProviderEmptyingOperatorSeeder"
php artisan db:seed --class="Database\\Seeders\\RolePermissions\\TreatmentPlantAdminSeeder"
```

#### Step 4: Cache Rebuild & Asset Optimization

```bash
php artisan optimize:clear
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

#### Docker Compose Equivalent

```bash
docker compose run --rm artisan migrate --path=database/migrations/2026_09_22_000000_add_type_and_unique_reference_id_to_places_table.php
docker compose run --rm artisan migrate --path=database/migrations/fsm/2026_09_22_000001_add_columns_to_applications_table.php
docker compose run --rm artisan migrate --path=database/migrations/fsm/2026_09_22_000002_add_columns_to_sludge_collections_table.php
docker compose run --rm artisan migrate --path=database/migrations/fsm/2026_09_22_000003_create_sludge_collection_logs_table.php
docker compose run --rm artisan migrate --path=database/migrations/fsm/2026_10_08_000002_create_service_provider_sequence_table.php
docker compose run --rm artisan migrate --path=database/migrations/fsm/2026_10_14_155002_add_columns_to_emptyings_table.php
docker compose run --rm artisan db:seed --class="Database\\Seeders\\PermissionsSeeder"
docker compose run --rm artisan optimize:clear
```

### Rollback / Recovery Plan

If a critical blocking issue is detected:

1. Restore the recorded pre-upgrade application artifact/commit (normally the approved v2.0.0 baseline); confirm schema compatibility before restoring service.
2. Clear Laravel caches: `php artisan optimize:clear`.
3. Prefer the approved database-backup recovery procedure when data must be restored. If individual migration rollback is specifically approved and verified, review the following reverse-order paths; a rollback may remove data or affect unrelated migrations.
   ```bash
   php artisan migrate:rollback --path=database/migrations/fsm/2026_10_14_155002_add_columns_to_emptyings_table.php
   php artisan migrate:rollback --path=database/migrations/fsm/2026_10_08_000002_create_service_provider_sequence_table.php
   php artisan migrate:rollback --path=database/migrations/fsm/2026_09_22_000003_create_sludge_collection_logs_table.php
   php artisan migrate:rollback --path=database/migrations/fsm/2026_09_22_000002_add_columns_to_sludge_collections_table.php
   php artisan migrate:rollback --path=database/migrations/fsm/2026_09_22_000001_add_columns_to_applications_table.php
   php artisan migrate:rollback --path=database/migrations/2026_09_22_000000_add_type_and_unique_reference_id_to_places_table.php
   ```
4. Note on Data Loss: Any multi-trip logs recorded in `fsm.sludge_collections_log` during the deployment window will be dropped if the table is rolled back. Ensure table dump is taken prior to rollback.

---

## 8. QA and Acceptance Summary

The results below are retained from the supplied release notes; this document revision did not execute tests or independently verify the results. Confirm QA environment, date, evidence and release approval before sign-off.

| Test Area                     | Verification Performed                                                                                                         | Result         | Evidence / Reference                          |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | -------------- | --------------------------------------------- |
| ANF Intake                    | Toggle ANF checkbox; confirm BIN field hidden; submit application with Ward & Locality.                                        | **PASS** | `ApplicationControllerTest`                 |
| ANF Geolocation Modal         | Open Emptying creation; verify OpenLayers `#anf-map` loads building footprints; select building; verify `is_anf` resolves. | **PASS** | Manual UI & Integration Test                  |
| ANF Execution Blocker         | Attempt to submit emptying record for unresolved ANF application; confirm validation error and transaction abort.              | **PASS** | `EmptyingService` Exception Test            |
| Multi-Trip Logging            | Submit 3 sequential trips via `/sludge-collection/create-log/{id}`; verify trip increments; log tipping fees and receipts.   | **PASS** | `SludgeCollectionControllerTest`            |
| Multi-Trip Status Progression | Verify application remains `Emptying In Progress` until trip 3; verify feedback unlocks only after completion.               | **PASS** | `ServiceChainCoverageTest`                  |
| Plant Capacity Check          | Query `/capacity-by-date` with volume exceeding daily threshold; confirm overload alert and booking block.                   | **PASS** | `ApplicationControllerTest`                 |
| Places Management             | Add new Place with OpenLayers map pin; verify coordinates saved to PostGIS `geom`; export CSV/Excel.                         | **PASS** | `PlacesControllerTest`, `PlacesBladeTest` |
| Mobile WMS Route              | Fetch layer links via `/api/survey/wms-link/buildings`; verify `authkey` appended and trailing slashes normalized.         | **PASS** | `MobileWmsRouteTest` (5 passed)             |
| High-Res Image Upload         | Upload 24MP–50MP JPG and PNG images; verify 256MB memory handling; verify compressed `.jpg` saved to disk.                  | **PASS** | `ImageOptimizationHelperTest`               |
| Map Popup Resizing            | Open GIS Map Viewer on mobile and desktop; click dense building; verify popup is scrollable without layout break.              | **PASS** | Manual UI Test (`eeed12b`)                  |

---

## 9. Risks, Limitations and Known Issues

| Issue / Risk                      | Impact                                                                                                            | Mitigation / Workaround                                                                                   | Owner                 |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------- |
| **GeoServer Connectivity**  | If GeoServer is unreachable, the ANF resolution map and Places coordinate picker will fail to render base layers. | Ensure GeoServer service health checks are included in monitoring; fallback error toast alerts operator.  | DevOps / GIS Team     |
| **Strict ANF Blocker**      | Operators cannot submit an emptying record until the building is formally located on the map.                     | If a building polygon is genuinely missing from GIS, surveyor must capture building via mobile app first. | Sanitation Dept       |
| **Manual Tipping Receipts** | Tipping fee receipts are entered manually from paper tickets; risk of typographical errors.                       | Add unique validation and reconcile receipt sequences against municipal treasury logs weekly.             | Finance / Plant Admin |
| **Integer Status Values**   | External reporting scripts expecting string status values (`'Completed'`) will fail.                            | Update external ETL queries to use integer enum values (`EmptyingStatus::COMPLETED = 1`).               | Data Engineering      |

---

## 10. Supporting Files and References

- **Main release notes:** [RELEASE_NOTES.md](RELEASE_NOTES.md)
- **User manual:** [IMIS User Manual (PDF)](https://github.com/base-imis/user_manual/blob/master/User%20Manual/User%20Manual.pdf)
- **Deployment manual:** [IMIS Deployment Manual (Linux) v2](https://github.com/base-imis/deployment_documentation/blob/master/deployment_manual/IMIS%20Deployment%20Manual%20%28Linux%29_v2.md)
- **API documentation:** Section 4 of this document.
- **Code documentation:** [05 - Fecal Sludge IMS](https://github.com/base-imis/web_app/blob/master/documentations/code_documents/05%20-%20Fecal%20Sludge%20IMS.md)
- **Data dictionary:** [IMIS Data Dictionary](https://github.com/base-imis/web_app/blob/master/documentations/data_dictionary/data_dictionary.md)
- **Places Module PHPUnit Guide:** `documentations/testing/places-module-phpunit.md`
- **Deployment commands and rollback:** Section 7 of this document.

- **Source:** https://github.com/base-imis/web_app
- **Release branch:** [v2.1.0-anf-multitrip](https://github.com/base-imis/web_app/tree/v2.1.0-anf-multitrip)
- **Release tag:** v2.0.1 ANF MultiTrip
- **Comparison:** [v2.0.0...v2.1.0-anf-multitrip](https://github.com/base-imis/web_app/compare/v2.0.0...v2.1.0-anf-multitrip) — confirm the approved base/tag and release branch head.
- **Related commits:** [ANF](https://github.com/base-imis/web_app/commit/f554bde), [Multi-Trip](https://github.com/base-imis/web_app/commit/77b585f), [Sludge Collection Log](https://github.com/base-imis/web_app/commit/0cfc988), [Places](https://github.com/base-imis/web_app/commit/d5e8b4b), [Treatment Plant Capacity](https://github.com/base-imis/web_app/commit/f78d32a), [API changes](https://github.com/base-imis/web_app/commit/f91d73f), [Feature tests](https://github.com/base-imis/web_app/commit/fc370e0)
- **Related PRs:** [PR #166](https://github.com/base-imis/web_app/pull/166), [PR #178](https://github.com/base-imis/web_app/pull/178), [PR #185](https://github.com/base-imis/web_app/pull/185), [PR #196](https://github.com/base-imis/web_app/pull/196), [PR #207](https://github.com/base-imis/web_app/pull/207), [PR #213](https://github.com/base-imis/web_app/pull/213)
- **Technical reference commits:** `b2fb25f` through `eeed12b` (recorded integration history, not independently verified as current release branch ancestry).

### 10.1 Git Commit Traceability

**Release branch:** `v2.1.0-anf-multitrip`  
**Historical reference branches:** `new_anf`, `integration`  
**Recorded integration head:** `eeed12b` — not independently verified as the current release-branch head. Confirm commit ancestry, approved SHAs and target release tag before publication.

| Commit ID   | Date       | Commit Summary                                                                                             | Affected Area                                                                          |
| ----------- | ---------- | ---------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| [`eeed12b`](https://github.com/base-imis/web_app/commit/eeed12b) | 2026-11-05 | `feat(map): Fix map pop-up not being proper scrollable and resize`                                       | GIS Map UI (`maps.css`, `maps/index.blade.php`)                                    |
| [`f688a10`](https://github.com/base-imis/web_app/commit/f688a10) | 2026-11-05 | `fix(api): fix map not showing in map`                                                                   | Mobile WMS Link Route (`BuildingSurveyController`, `SewerConnectionController`)    |
| [`e492457`](https://github.com/base-imis/web_app/commit/e492457) | 2026-11-02 | `fix(image): Image preview not showing fix`                                                              | Frontend Thumbnail Preview (`building-file-upload.js`, `emptying-image-upload.js`) |
| [`9347d35`](https://github.com/base-imis/web_app/commit/9347d35) | 2026-11-02 | `fix(sludge): Fix Service Provider Chain issues`                                                         | Service Provider & Emptying Logic Chains (`EmptyingService`, `ApplicationService`) |
| [`ac3c1c7`](https://github.com/base-imis/web_app/commit/ac3c1c7) | 2026-11-02 | `fix(api): Fix Map not loading in API`                                                                   | Mobile GIS WMS Base URL Normalization                                                  |
| [`9588d97`](https://github.com/base-imis/web_app/commit/9588d97) | 2026-11-02 | `fix(application): Remove html validation`                                                               | Application Request Validation Alignment                                               |
| [`c41fa24`](https://github.com/base-imis/web_app/commit/c41fa24) | 2026-11-01 | `fix(places): Places map showing wrong place map`                                                        | Places Module Map Centering & Coordinate Pinning                                       |
| [`fa90ba7`](https://github.com/base-imis/web_app/commit/fa90ba7) | 2026-11-01 | `fix(anf): FIxed anf pop-up not showing`                                                                 | ANF Building Selection OpenLayers Modal                                                |
| [`5d4fe36`](https://github.com/base-imis/web_app/commit/5d4fe36) | 2026-10-28 | `feat(notification): Added Notification in UI`                                                           | Navigation Header Notification Indicator                                               |
| [`583f9a5`](https://github.com/base-imis/web_app/commit/583f9a5) | 2026-10-28 | `feat(fix): Proposed emptying date in desludging schedule cannot enter old date`                         | Date Validation in Emptying Scheduling                                                 |
| [`5f3e305`](https://github.com/base-imis/web_app/commit/5f3e305) | 2026-10-28 | `feat(fix): Update image saving error`                                                                   | File Storage & Image Optimization Helper                                               |
| [`3b66224`](https://github.com/base-imis/web_app/commit/3b66224) | 2026-10-28 | `feat(optimize): Optimized image and kml upload`                                                         | Client/Server KML & Image Upload Pipeline                                              |
| [`77b808a`](https://github.com/base-imis/web_app/commit/77b808a) | 2026-10-28 | `feat(fix): Service Provider Logic fix`                                                                  | Sequence Assignment & Capacity Matching                                                |
| [`b58b964`](https://github.com/base-imis/web_app/commit/b58b964) | 2026-10-28 | `feat(fix): Fixed the Feedback status not being acive`                                                   | Multi-Trip Feedback Status Trigger                                                     |
| [`bcadc34`](https://github.com/base-imis/web_app/commit/bcadc34) | 2026-10-27 | `feat(fix): Places can be added even if type is empty`                                                   | Places Module Validation Relaxation                                                    |
| [`cfe3d2f`](https://github.com/base-imis/web_app/commit/cfe3d2f) | 2026-10-27 | `feat(xss): Added xss remediation`                                                                       | XSS Remediation & Input Sanitization                                                   |
| [`1993a74`](https://github.com/base-imis/web_app/commit/1993a74) | 2026-10-15 | `feat(fix): added missing migration column and files`                                                    | Database Schema Alignments                                                             |
| [`05f821d`](https://github.com/base-imis/web_app/commit/05f821d) | 2026-10-15 | `feat(fix): Removed datatable proposed emptying date`                                                    | Application DataTable Layout Fix                                                       |
| [`37ab0ea`](https://github.com/base-imis/web_app/commit/37ab0ea) | 2026-10-14 | `feat(fix): Emptying Edit and Request fix`                                                               | Emptying Request Validation & Edit View                                                |
| [`45fd65a`](https://github.com/base-imis/web_app/commit/45fd65a) | 2026-10-14 | `feat(fix): Permission fix for treatment plant`                                                          | Treatment Plant Access Permissions                                                     |
| [`c50279a`](https://github.com/base-imis/web_app/commit/c50279a) | 2026-10-14 | `feat(fix): Added missing dependency`                                                                    | Composer / Dependency Updates                                                          |
| [`36612c3`](https://github.com/base-imis/web_app/commit/36612c3) | 2026-10-14 | `feat(fix): API problem fixes`                                                                           | Mobile Surveyor API Endpoint Fixes                                                     |
| [`71d7cd3`](https://github.com/base-imis/web_app/commit/71d7cd3) | 2026-10-14 | `feat(fix): Change emptying status to int`                                                               | Status Enum Integer Migration                                                          |
| [`c33d6f9`](https://github.com/base-imis/web_app/commit/c33d6f9) | 2026-10-14 | `feat(fix): Fix Dashboard viewing issue`                                                                 | FSM Dashboard Metric Rendering                                                         |
| [`95b5d98`](https://github.com/base-imis/web_app/commit/95b5d98) | 2026-10-14 | `fit(fix): Removed unwanted text`                                                                        | UI Text Cleanups                                                                       |
| [`0b0a566`](https://github.com/base-imis/web_app/commit/0b0a566) | 2026-10-14 | `feat(fix): Fix error of show and edit page showing wrong info`                                          | Application Show & Edit View Bugfixes                                                  |
| [`0a7288a`](https://github.com/base-imis/web_app/commit/0a7288a) | 2026-10-14 | `feat(fix): Missing Request file`                                                                        | Request Classes for FSM Workflow                                                       |
| [`fd90f2c`](https://github.com/base-imis/web_app/commit/fd90f2c) | 2026-10-14 | `feat(fix): Fixed Application page State viewing fix`                                                    | Application Lifecycle State Display                                                    |
| [`822787c`](https://github.com/base-imis/web_app/commit/822787c) | 2026-10-14 | `feat(loader): Added loader in FSM and Public health modules`                                            | UI Loading Spinners                                                                    |
| [`5f2e5d8`](https://github.com/base-imis/web_app/commit/5f2e5d8) | 2026-10-14 | `feat(fix): Owner Undefined FIx`                                                                         | ANF Owner Undefined JS Error Fix                                                       |
| [`fa83242`](https://github.com/base-imis/web_app/commit/fa83242) | 2026-10-14 | `feat(fix): Remove supervisory_assessment_date`                                                          | Deprecated Field Removal                                                               |
| [`f70a545`](https://github.com/base-imis/web_app/commit/f70a545) | 2026-10-14 | `Reapply "feat(fix): Fix sludge and emptying trip count error"`                                          | Multi-Trip Trip Counting Logic                                                         |
| [`7fe80de`](https://github.com/base-imis/web_app/commit/7fe80de) | 2026-10-14 | `feat(fix): Adding the missing code`                                                                     | FSM Code Restorations                                                                  |
| [`f91d73f`](https://github.com/base-imis/web_app/commit/f91d73f) | 2026-10-14 | `feat(API): Emptying and ANF APIS`                                                                       | API Routes for ANF & Emptying                                                          |
| [`fc370e0`](https://github.com/base-imis/web_app/commit/fc370e0) | 2026-10-14 | `feat(test): Added the Test files`                                                                       | PHPUnit Test Suites for ANF & Places                                                   |
| [`8dce77f`](https://github.com/base-imis/web_app/commit/8dce77f) | 2026-10-14 | `feat(migration): Necessary migration files`                                                             | FSM Migrations for ANF & Logs                                                          |
| [`d5e8b4b`](https://github.com/base-imis/web_app/commit/d5e8b4b) | 2026-10-14 | `feat(places): Added Places Module`                                                                      | Core Places Module Implementation                                                      |
| [`0cfc988`](https://github.com/base-imis/web_app/commit/0cfc988) | 2026-10-14 | `feat(sludge-log): Added Sludge Collection Log`                                                          | `sludge_collections_log` Schema & Logic                                              |
| [`77b585f`](https://github.com/base-imis/web_app/commit/77b585f) | 2026-10-14 | `feat(multi-trip): Added Multi Trip Feature`                                                             | Multi-Trip Collection Architecture                                                     |
| [`f554bde`](https://github.com/base-imis/web_app/commit/f554bde) | 2026-10-14 | `feat(anf): Added ANF feature`                                                                           | Initial ANF Workflow Architecture                                                      |
| [`f78d32a`](https://github.com/base-imis/web_app/commit/f78d32a) | 2026-10-08 | `BNM-124: Added Button to check treatment plant capacity and minor text changes in map and landing page` | Treatment Plant Capacity UI & Calculation                                              |
| [`9420d2e`](https://github.com/base-imis/web_app/commit/9420d2e) | 2026-09-22 | `Places Module`                                                                                          | Places DB Schema & Layer Registration                                                  |
| [`9b5fe7b`](https://github.com/base-imis/web_app/commit/9b5fe7b) | 2026-09-22 | `Added export kml permission`                                                                            | Permission Seeders for Spatial Export                                                  |
| [`bd129da`](https://github.com/base-imis/web_app/commit/bd129da) | 2026-09-22 | `Made road auto-select when bin is selected`                                                             | Application Intake Road Auto-population                                                |
| [`33240bf`](https://github.com/base-imis/web_app/commit/33240bf) | 2026-09-22 | `Added road code in map`                                                                                 | GIS Road Overlay Integration                                                           |
| [`2d7bb56`](https://github.com/base-imis/web_app/commit/2d7bb56) | 2026-09-22 | `Application Changes`                                                                                    | Application Form Enhancements                                                          |
| [`ff69fb5`](https://github.com/base-imis/web_app/commit/ff69fb5) | 2026-09-22 | `Fix Validation For map`                                                                                 | Map Coordinate Validation                                                              |

---

## 11. Change History

| Document Revision | Date       | Description of Change                                                                                                                                                 |
| ----------------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1.0               | 2026-11-05 | Consolidated technical release notes covering ANF, Multi-Trip, Treatment Plant Capacity, Places Module, and integration hardening references up to the recorded integration head `eeed12b`. |
| 1.1 | 2026-12-29 | Applied lead feedback: clarified municipality implementation learnings, release branch and scope, corrected API JSON formatting and aligned deployment references. |
| 1.2 | 2026-12-29 | Added supplied user manual, deployment manual, code documentation and data dictionary links; aligned release references with the corrected branch. |
