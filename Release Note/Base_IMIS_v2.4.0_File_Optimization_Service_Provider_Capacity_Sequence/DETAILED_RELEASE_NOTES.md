# Base IMIS v2.4.0 — File Optimization & Service Provider Capacity Sequence

## 1. Purpose and Scope

### Purpose

Base IMIS v2.4.0 incorporates improvements informed by the learnings and operational experiences gained during the customization and implementation of IMIS in **Birendranagar Municipality, Nepal**. These municipal implementation experiences helped identify practical needs in file processing, sanitation service allocation and service provider status management. The resulting improvements have been incorporated into Base IMIS for use across municipalities.

**Release branch:** `v2.4.0-serviceprovider-optimization`.

The release addresses the following areas:

1. **Multi-Tier File & Image Upload Optimization:** Modern smartphones capture 12MP–50MP images resulting in raw files between 8MB and 25MB. Field surveyors and emptying operators uploading over municipal 3G/4G networks experienced frequent upload timeouts, HTTP 413 (Payload Too Large) errors, and PHP memory exhaustion. This release establishes a dual-tier optimization engine: client-side pre-compression via HTML5 Canvas (actual reduction depends on the source image) and server-side processing via `ImageOptimizationHelper` with EXIF auto-rotation, aspect-ratio-constrained resizing, and a dynamic 256MB memory allocation buffer.
2. **KML Spatial File Validation:** Prevents server instability by validating KML structural integrity and enforcing strict 1MB size constraints with real-time UI feedback.
3. **Service Provider Sequence by Vehicle Capacity:** Replaces uncoordinated or manual assignment with a capacity-aware round-robin sequence engine (`fsm.service_provider_sequences`), supporting consistent, automated allocation across municipal service providers operating vehicles of matching tanker volume.
4. **Service Provider Status Governance & Active Work Protection:** Prohibits deactivating service providers that have ongoing, uncompleted applications or pending multi-trip cycles, preventing orphaned sanitation jobs. Cascades deactivation across linked employees, vacutugs, user accounts, and immediately purges active sessions and Sanctum API tokens.
5. **Real-Time UI Navigation Notifications:** Integrates a notification bell indicator in the application navigation header to keep municipal officers and operators informed of critical assignments.

### Affected Modules

- **Building Management:** `app/Http/Controllers/BuildingInfo/BuildingController.php`, `app/Services/BuildingInfo/BuildingStructureService.php`, `resources/views/building-info/buildings/`
- **FSM Emptying & Dispatch:** `app/Http/Controllers/Fsm/EmptyingController.php`, `app/Services/Fsm/EmptyingService.php`, `resources/views/fsm/emptying/`
- **FSM Service Provider Operations:** `app/Http/Controllers/Fsm/ServiceProviderController.php`, `app/Services/Fsm/ServiceProviderService.php`, `app/Models/Fsm/ServiceProvider.php`
- **FSM Application Intake:** `app/Http/Controllers/Fsm/ApplicationController.php`, `app/Services/Fsm/ApplicationService.php`
- **Core Assets & Storage:** `app/Helpers/ImageOptimizationHelper.php`, `public/js/building-file-upload.js`, `public/js/emptying-image-upload.js`, `public/.htaccess`, `public/.user.ini`
- **Notifications:** `app/Http/Controllers/NotificationController.php`, `resources/views/includes/header.blade.php`

## 2. Summary of Changes

| ID / Reference       | Area                      | Previous Behavior                                                                                                                  | New Behavior                                                                                                                                        | Impact                          |
| -------------------- | ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| **OPT-IMG-01** | Client Image Upload       | Raw camera photos (8MB–25MB) were uploaded directly; caused frequent network timeouts and browser hangs.                          | Client-side HTML5 Canvas compresses images >1MB down to $\le 1600\text{px}$ at 70% quality before upload (~300KB–800KB).                         | Network / UX                    |
| **OPT-IMG-02** | Server Image Processing   | Smartphone photos often uploaded with incorrect EXIF orientation (sideways/inverted); large files caused 128MB PHP memory crashes. | `ImageOptimizationHelper` automatically corrects EXIF rotation, dynamically allocates 256MB memory, and saves optimized `.jpg` images.          | Server Stability / Data Quality |
| **OPT-IMG-03** | Format & Normalization    | PNG uploads were either rejected or saved with inconsistent file extensions across building and emptying modules.                  | Accepted formats expanded to JPG, JPEG, and PNG. Server compresses and normalizes all saved files to `.jpg`.                                      | Storage Consistency             |
| **OPT-KML-01** | KML Upload Validation     | Missing client-side size validation; oversized KML files caused silent server failures.                                            | Strict 1MB client-side validation with real-time UI feedback badges (green/red) and disabled submit button during processing.                       | Validation / UX                 |
| **FSM-SEQ-01** | Service Provider Dispatch | Application service provider selection was static or manual; did not account for tanker capacity or fair rotation.                 | Implements capacity-aware round-robin sequence (`fsm.service_provider_sequences`). Endpoint `/sequence/by-capacity` returns next provider.      | Workflow / Fair Dispatch        |
| **FSM-SEQ-02** | Sequence Rotation         | No automated progression; single providers were repeatedly selected.                                                               | `rotateServiceProviderSequence($capacity)` cyclically advances the active pointer upon application confirmation.                                  | Automation                      |
| **FSM-GOV-01** | Status Governance         | A service provider could be set to inactive even if uncompleted emptying jobs were assigned, stranding jobs.                       | `hasActiveApplications()` throws a strict `DomainException` preventing deactivation while active applications or pending multi-trip logs exist. | Data Integrity / Process        |
| **FSM-GOV-02** | Cascading Deactivation    | Deactivating a provider left linked users, vacutugs, and mobile surveyor API tokens active.                                        | Deactivation cascades: inactivates employees, sets vacutugs to Not Operational, marks users inactive, and purges sessions/tokens.                   | Security & Access Control       |
| **SYS-NOT-01** | UI Notifications          | Users had no real-time indicator for system events without reloading dashboards.                                                   | Added notification bell icon with badge count and modal in the top header (`5d4fe36`).                                                            | User Interface                  |

---

## 3. Functional Changes

### 3.1 Dual-Tier File & Image Upload Optimization Engine

- **Background / requirement:** Raw mobile phone camera photos (ranging from 8MB to 25MB, 24MP–50MP) caused frequent browser freezes, network connection timeouts, and 128MB PHP fatal memory exhaustion crashes during building registration and emptying submissions. In addition, images taken with mobile devices frequently arrived inverted or rotated 90 degrees due to EXIF orientation metadata, and PNG image uploads lacked uniform handling across modules.
- **Affected pages or modules:**
  - Client Scripts: `public/js/building-file-upload.js`, `public/js/emptying-image-upload.js`
  - Server Helpers & Handlers: `app/Helpers/ImageOptimizationHelper.php`, `app/Services/BuildingInfo/BuildingStructureService.php`, `app/Services/Fsm/EmptyingService.php`
  - Requests: `app/Http/Requests/BuildingInfo/BuildingRequest.php`, `app/Http/Requests/Fsm/EmptyingRequest.php`
  - Views: `resources/views/building-info/building/create.blade.php`, `edit.blade.php`, `resources/views/fsm/emptying/create.blade.php`, `edit.blade.php`
- **Workflow:**
  1. User selects an image file (camera capture or gallery upload).
  2. Client-side script checks file size. If file size $> 1\text{MB}$, HTML5 Canvas draws the image scaled down to a max bounding dimension of 1600px maintaining aspect ratio.
  3. Canvas outputs a JPEG Blob at 70% quality (~300KB–800KB).
  4. Browser `DataTransfer` API injects the compressed Blob back into `input.files`.
  5. If the browser restricts `DataTransfer`, client gracefully falls back and transmits the uncompressed file.
  6. Submit button is locked during compression with `setFormBusy()` to prevent race conditions.
  7. Server receives file, where `ImageOptimizationHelper.php` checks memory limit and elevates to 256MB if needed (`@ini_set('memory_limit', '256M')`).
  8. Intervention Image automatically corrects EXIF rotation (`$image->orientate()`), constrains dimensions within 1600px without upscaling, and saves as optimized `.jpg`.
- **Permissions / roles:** All authenticated roles uploading building or emptying records (`Municipality Help Desk`, `Municipality Sanitation Department`, `Field Surveyor`, `Service Provider Emptying Operator`, `IT Admin`).
- **Validation / edge cases:**
  - **Memory Limit Safety:** `ImageOptimizationHelper` checks current `memory_limit`; it elevates to 256MB only if the existing limit is $< 256\text{MB}$ and not unrestricted (`-1`), preventing overrides on high-capacity servers.
  - **Client Canvas Fallback:** If `DataTransfer` is unsupported or blocked by mobile webview restrictions, the original file is submitted intact; server-side optimization handles supported uploads, subject to server request-size and memory limits.
  - **MIME & Extension Normalization:** Accepts JPG, JPEG, and PNG. Server automatically converts and normalizes all saved files to `.jpg` format.
  - **KML File Constraint:** KML boundary files are strictly validated on the client side to $\le 1\text{MB}$ with instant green/red status indicator pills.
  - **Upscaling Prohibition:** Smaller images ($< 1600\text{px}$) are never upscaled (`$constraint->upsize()`), preserving clarity.
- **Screenshots or diagrams:**

```mermaid
flowchart TD
    A["User Selects Image File"] --> B{"Size > 1 MB?"}
    B -->|"No"| C["Validate Extension: JPG, JPEG, PNG"]
    B -->|"Yes"| D["Scale via HTML5 Canvas to max 1600px"]
    D --> E["Convert to JPEG Blob at 70% Quality"]
    E --> F{"Browser Supports DataTransfer?"}
    F -->|"Yes"| G["Replace input.files with Compressed File"]
    F -->|"No"| H["Retain Original File for Server Compression"]
    C --> I["Unlock Submit Button & Update Preview"]
    G --> I
    H --> I
```

---

### 3.2 Service Provider Sequence Round-Robin by Capacity

- **Background / requirement:** Sanitation service requests require varying vehicle tanker capacities (e.g., 3,000L, 5,000L, 8,000L). Operational learnings highlighted the need for consistent assignment among eligible service providers with matching vehicle capacity.
- **Affected pages or modules:**
  - Database Table: `fsm.service_provider_sequences`
  - Controllers: `app/Http/Controllers/Fsm/ApplicationController.php`
  - Services: `app/Services/Fsm/ApplicationService.php`
  - Routes: `routes/web.php` (`POST /sequence/by-capacity`)
  - Intake Views: `resources/views/fsm/applications/create.blade.php`, `edit.blade.php`
- **Workflow:**
  1. Intake operator selects desludging vehicle size on application registration form.
  2. Form sends AJAX request `POST /sequence/by-capacity` with `{ capacity: <volume> }`.
  3. `ApplicationService::getNextServiceProviderId($capacity)` queries `fsm.service_provider_sequences` for the provider having `current_sequence = true` for that capacity.
  4. Response returns next service provider ID and business name, auto-selecting the dropdown.
  5. Upon confirmation and saving of the application, `ApplicationService::rotateServiceProviderSequence($capacity)` sets the current provider's `current_sequence = false` and advances the pointer to the next active provider in sequential order `(currentIndex + 1) % totalCount`.
- **Permissions / roles:** `Municipality Help Desk`, `Municipality Sanitation Department`, `IT Admin`.
- **Validation / edge cases:**
  - **Strict Integer Validation:** `capacity` parameter must be an integer $\ge 0$. Invalid or missing capacity returns HTTP 422 Unprocessable Entity.
  - **Wrap-Around / Modulo Progression:** When the final provider in sequence order completes a rotation, the pointer wraps back to index 0.
  - **Single Active Pointer:** The intended behavior is one active pointer per capacity tier. Verify the service transaction, database constraints and concurrent rotation behavior against the final release; the supplied schema example does not demonstrate a unique active-pointer constraint.
  - **Single Provider Guard:** If only one service provider is registered for a given capacity, the pointer remains on that provider without error.
  - **Fallback on Missing Sequences:** If no sequence is defined for a capacity, system logs a warning and falls back to manual selection without blocking application intake.
- **Screenshots or diagrams:**

```mermaid
sequenceDiagram
    autonumber
    actor Operator as Helpdesk Operator
    participant UI as Application Form
    participant API as ApplicationController
    participant Svc as ApplicationService
    participant DB as PostgreSQL Database

    Operator->>UI: Select Desludging Vehicle Size (e.g. 5000L)
    UI->>API: POST /sequence/by-capacity with capacity 5000
    API->>Svc: getNextServiceProviderId(5000)
    Svc->>DB: Query fsm.service_provider_sequences WHERE capacity=5000 AND current_sequence=true
    DB-->>Svc: Service Provider A (ID: 3)
    Svc-->>API: Return Next Provider Name and ID
    API-->>UI: Auto-populate Service Provider Dropdown
    Operator->>UI: Submit and Confirm Application
    UI->>Svc: rotateServiceProviderSequence(5000)
    Svc->>DB: Set Provider A current_sequence=false and Provider B current_sequence=true
```

---

### 3.3 Service Provider Status Governance & Safety Guards

- **Background / requirement:** Administrators could previously toggle a service provider company to inactive while ongoing emptying jobs, uncompleted multi-trip sludge logs, or pending feedback assignments were still assigned to them, stranding applications and leaving field operators unable to access or complete work.
- **Affected pages or modules:**
  - Controllers: `app/Http/Controllers/Fsm/ServiceProviderController.php`
  - Services: `app/Services/Fsm/ServiceProviderService.php`
  - Models: `app/Models/Fsm/ServiceProvider.php`, `app/Models/Fsm/Application.php`
  - Views: `resources/views/fsm/service-providers/edit.blade.php`, `index.blade.php`
- **Workflow:**
  1. Administrator attempts to update Service Provider status from Active (`status = true`) to Inactive (`status = false`).
  2. `ServiceProviderService::storeOrUpdate()` acquires an exclusive row lock (`lockForUpdate()`) inside a database transaction.
  3. `hasActiveApplications($serviceProviderId)` counts applications currently assigned to the provider where emptying is incomplete or multi-trip logs are pending.
  4. If active applications $> 0$, the system halts transaction, reverts changes, and throws a domain validation exception: *"The Service Provider cannot be made inactive while it has active or ongoing applications."*
  5. If active applications $== 0$, provider status is set to Inactive, and cascading inactivation takes effect.
- **Permissions / roles:** `Municipality Sanitation Department`, `Municipality IT Admin`, `Super Admin`.
- **Validation / edge cases:**
  - **Incomplete Work Detection:** Applications are considered active if `emptying_status != Completed` OR `completed_trips < trip_count`.
  - **Concurrency & Race Condition Guard:** Updates execute inside `DB::transaction()` with `lockForUpdate()` to prevent race conditions during concurrent job assignments.
  - **Cascading Security Inactivation:** When inactivated, associated employees are set to `status = Inactive`, vacuum tankers are marked `status = NotOperational`, user accounts are marked `status = Inactive`, and active sessions/Sanctum tokens are purged immediately.
  - **Safe Reactivation Scoping:** Re-activating a service provider company only restores users with the `Service Provider - Admin` role; field operator accounts remain locked until explicitly audited by company administrators.
- **Screenshots or diagrams:**

```mermaid
flowchart TD
    A["Admin Toggles Service Provider to Inactive"] --> B["Begin DB Transaction with lockForUpdate"]
    B --> C{"hasActiveApplications?"}
    C -->|"Yes: Count > 0"| D["Abort Transaction & Throw DomainException"]
    D --> E["Display UI Warning: Active Applications Exist"]
    C -->|"No: Count == 0"| F["Update Service Provider status = Inactive"]
    F --> G["Cascade: Employees Inactive, Vacutugs Not Operational"]
    G --> H["Cascade: Inactivate Users & Purge Active Sessions/Tokens"]
    H --> I["Commit Transaction & Update UI"]
```

---

## 4. API and Integration Changes

### 4.1 Service Provider Capacity Sequence API

| Field | Detail |
| --- | --- |
| Method and Route | `POST /sequence/by-capacity` |
| Route Name | `sequence.byCapacity` |
| Authentication | Web session; Helpdesk, Sanitation Department, IT Admin |
| Validation | `capacity`: required, integer, minimum 0 |

**Example request**

```json
{
  "capacity": 5000
}
```

**Example response (illustrative)**

```json
{
  "next_id": 4,
  "next_name": "Example Service Provider",
  "sequence": 5000
}
```

Verify the exact response and authorization contract against the approved release branch.

### 4.2 Notification Management APIs

| Method | Route | Purpose | Access |
|---|---|---|---|
| `GET` | `/notifications` | Returns JSON list of active notifications and unread count | Authenticated users |
| `POST` | `/notifications/{id}/read` | Marks a specific notification as read | Notification owner |
| `POST` | `/notifications/clear-all` | Clears all notifications for the authenticated user | Authenticated users |

---

## 5. Database Changes

### 5.1 Migration File

| Migration File | Affected Table | Purpose |
|---|---|---|
| `database/migrations/fsm/2026_10_08_000002_create_service_provider_sequence_table.php` | `fsm.service_provider_sequences` | Manages round-robin rotation state per vehicle capacity. |

#### Schema Definition: `fsm.service_provider_sequences`

Illustrative schema from the supplied technical note; verify the actual migration. Do not execute this SQL separately as a deployment instruction.
```sql
CREATE TABLE fsm.service_provider_sequences (
    id BIGSERIAL PRIMARY KEY,
    service_provider_id BIGINT NOT NULL REFERENCES fsm.service_providers(id) ON DELETE CASCADE,
    desludging_vehicle_size INTEGER NOT NULL,
    sequence_order INTEGER NOT NULL DEFAULT 1,
    current_sequence BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMP NULL,
    updated_at TIMESTAMP NULL
);

CREATE INDEX idx_sp_seq_capacity ON fsm.service_provider_sequences(desludging_vehicle_size);
CREATE INDEX idx_sp_seq_current ON fsm.service_provider_sequences(current_sequence);
```

### 5.2 Service Area Mapping Table (Existing Related Schema)

The service-area mapping maintains normalized ward coverage alongside legacy CSV coverage. It was introduced in the earlier Scheduled Desludging work; it is not presented here as a new v2.4.0 migration. The following schema is illustrative, not a deployment command:

```sql
CREATE TABLE fsm.service_provider_wards (
    id BIGSERIAL PRIMARY KEY,
    service_provider_id BIGINT NOT NULL REFERENCES fsm.service_providers(id) ON DELETE CASCADE,
    ward INTEGER NOT NULL
);
```

---

## 6. Configuration, Infrastructure and Dependencies

### 6.1 Server Upload & Memory Limits

Review the effective PHP and web-server upload settings. The supplied detailed note contains the following example settings for `public/.htaccess` and `public/.user.ini`. Confirm the approved values and server configuration; a 10 MB upload limit may reject an uncompressed larger image if the client fallback is used.

```ini
; public/.user.ini and PHP configuration
upload_max_filesize = 10M
post_max_size = 12M
memory_limit = 256M
max_execution_time = 120
```

```apache
# public/.htaccess
<IfModule mod_php7.c>
    php_value upload_max_filesize 10M
    php_value post_max_size 12M
    php_value memory_limit 256M
</IfModule>
<IfModule mod_php.c>
    php_value upload_max_filesize 10M
    php_value post_max_size 12M
    php_value memory_limit 256M
</IfModule>
```

### 6.2 Third-Party Library Integration

- **Intervention Image (`intervention/image`):** Utilized for GD/Imagick manipulation, orientation normalization, and JPEG quality compression.

---

## 7. Deployment and Rollback Runbook

### Preconditions

- [ ] Confirm the approved predecessor, source branch/commit and current migration state.
- [ ] Database backup completed: `pg_dump -Fc base_imis > base_imis_pre_v240.dump`.
- [ ] PHP GD or Imagick extension enabled: `php -m | grep -E 'gd|imagick'`.
- [ ] Write permissions confirmed on `storage/app/public/` and `public/images/`.

### Deployment Procedure

#### Step 1: Checkout Release Code

Refer to the [IMIS Deployment Manual (Linux) v2](https://github.com/base-imis/deployment_documentation/blob/master/deployment_manual/IMIS%20Deployment%20Manual%20%28Linux%29_v2.md) for the standard environment procedure.

```bash
git fetch origin v2.4.0-serviceprovider-optimization
git checkout v2.4.0-serviceprovider-optimization
# Confirm the checked-out commit matches the approved release.
```

#### Step 2: Run Database Migration

Check migration status and run the approved migration only if it is required and not already applied. Use one deployment method only, and verify the Compose service and database before using Docker commands.

```bash
# Plain PHP / Artisan
php artisan migrate:status
php artisan migrate --path=database/migrations/fsm/2026_10_08_000002_create_service_provider_sequence_table.php

# Docker Compose Equivalent
docker compose run --rm artisan migrate:status
docker compose run --rm artisan migrate --path=database/migrations/fsm/2026_10_08_000002_create_service_provider_sequence_table.php
```

#### Step 3: Rebuild Application Caches & Assets

Install locked dependencies and build assets as applicable using the approved environment procedure. Clear and rebuild caches as follows.

```bash
php artisan optimize:clear
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

Docker Compose equivalents for a verified `artisan` service:

```bash
docker compose run --rm artisan optimize:clear
docker compose run --rm artisan config:cache
docker compose run --rm artisan route:cache
docker compose run --rm artisan view:cache
```

### Rollback Procedure

Restore the recorded pre-upgrade application artifact and confirm database compatibility before restarting services. Clear caches, restore locked dependencies as applicable and verify provider assignment and file uploads. Prefer the approved database-backup recovery procedure if schema or data must be reversed. Do not indiscriminately roll back the sequence-table migration: it may already belong to a preceding release, and dropping it can remove operational data. Back up the affected database and uploads before any approved recovery.

---

## 8. QA and Acceptance Summary

The test results below are retained from the supplied technical note. No tests were rerun in this documentation revision; confirm the final release branch, test output and acceptance before approval.

| Test Area                            | Verification Performed                                                                                    | Result         | Evidence / Test Class                  |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------- | -------------- | -------------------------------------- |
| **Client Image Compression**   | Upload 15MB 48MP smartphone photo; verify canvas downsamples to <800KB before submission.                 | **PASS** | `BuildingFileUploadOptimizationTest` |
| **EXIF Orientation**           | Upload portrait smartphone photo with EXIF rotation tag; verify saved image is upright.                   | **PASS** | `ImageOptimizationHelperTest`        |
| **PNG File Upload**            | Upload house and emptying receipt photos in PNG format; verify proper conversion and `.jpg` storage.    | **PASS** | `ImageOptimizationHelperTest`        |
| **Memory Limit Elevation**     | Simulate processing on low-memory PHP thread; verify temporary elevation to 256MB without crash.          | **PASS** | `ImageOptimizationHelperTest`        |
| **KML File Validation**        | Upload 3MB invalid KML; confirm client rejection with red badge; upload valid 500KB KML; confirm success. | **PASS** | `BuildingFileUploadOptimizationTest` |
| **Active Application Guard**   | Attempt to inactivate service provider with assigned pending applications; confirm `DomainException`.   | **PASS** | `ServiceProviderStatusTest`          |
| **Cascading Deactivation**     | Inactivate provider with 0 active jobs; verify users, employees, vacutugs inactivated and tokens purged.  | **PASS** | `ServiceProviderStatusTest`          |
| **Capacity Sequence Rotation** | Query `/sequence/by-capacity` across multiple submissions; confirm round-robin alternation.             | **PASS** | `ServiceChainCoverageTest`           |
| **Case-Insensitive Login**     | Authenticate service provider admin using mixed-case email; verify successful login.                      | **PASS** | `CaseInsensitiveLoginTest`           |

---

## 9. Risks, Limitations and Known Issues

| Issue / Risk                          | Impact                                                                                                  | Mitigation / Workaround                                                                | Owner             |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | ----------------- |
| **Legacy Mobile Browsers**      | Very old Android browsers (Android < 5.0) may lack `DataTransfer` or HTML5 Canvas support.            | Fallback logic allows raw file upload directly to backend `ImageOptimizationHelper`. | IT / Development  |
| **Sequence Starvation**         | If all providers configured for a specific vehicle capacity are set inactive, sequence returns null.    | System falls back to showing all active providers alphabetically in dropdown.          | Helpdesk / Admin  |
| **Memory Spike on Concurrency** | Multiple simultaneous 50MP photo uploads could pressure server RAM if worker threads exceed RAM limits. | Configure PHP-FPM `pm.max_children` according to server RAM sizing guidelines.       | DevOps / Sysadmin |

---

## 10. Supporting Files and References

- **Main release notes:** [RELEASE_NOTES.md](RELEASE_NOTES.md)
- **User manual:** [IMIS User Manual (PDF)](https://github.com/base-imis/user_manual/blob/master/User%20Manual/User%20Manual.pdf)
- **Deployment manual:** [IMIS Deployment Manual (Linux) v2](https://github.com/base-imis/deployment_documentation/blob/master/deployment_manual/IMIS%20Deployment%20Manual%20%28Linux%29_v2.md)
- **API documentation:** Section 4 of this document.
- **Code documentation:** [04 - Buildings](https://github.com/base-imis/web_app/blob/master/documentations/code_documents/04%20-%20Buildings%20.md), [05 - Fecal Sludge IMS](https://github.com/base-imis/web_app/blob/master/documentations/code_documents/05%20-%20Fecal%20Sludge%20IMS.md)
- **Data dictionary:** [IMIS Data Dictionary](https://github.com/base-imis/web_app/blob/master/documentations/data_dictionary/data_dictionary.md)

- **Source:** https://github.com/base-imis/web_app
- **Release branch:** [v2.4.0-serviceprovider-optimization](https://github.com/base-imis/web_app/tree/v2.4.0-serviceprovider-optimization)
- **Release tag:** v2.4.0 File Optimization & Service Provider Capacity Sequence
- **Comparison:** [v2.3.0...v2.4.0-serviceprovider-optimization](https://github.com/base-imis/web_app/compare/v2.3.0...v2.4.0-serviceprovider-optimization) — confirm the approved predecessor and release head.
- **Related commits:** [Image and KML optimization](https://github.com/base-imis/web_app/commit/3b66224), [Service Provider logic](https://github.com/base-imis/web_app/commit/77b808a), [Image saving fix](https://github.com/base-imis/web_app/commit/5f3e305), [Release integration](https://github.com/base-imis/web_app/commit/95742a2)
- **Related PRs:** [PR #186](https://github.com/base-imis/web_app/pull/186), [PR #189](https://github.com/base-imis/web_app/pull/189), [PR #213](https://github.com/base-imis/web_app/pull/213)

### Implementation references

- [Image Optimization Helper](https://github.com/base-imis/web_app/blob/v2.4.0-serviceprovider-optimization/app/Helpers/ImageOptimizationHelper.php)
- [Service Provider Service](https://github.com/base-imis/web_app/blob/v2.4.0-serviceprovider-optimization/app/Services/Fsm/ServiceProviderService.php)
- [Building Upload JS](https://github.com/base-imis/web_app/blob/v2.4.0-serviceprovider-optimization/public/js/building-file-upload.js)
- [Emptying Upload JS](https://github.com/base-imis/web_app/blob/v2.4.0-serviceprovider-optimization/public/js/emptying-image-upload.js)

### 10.1 Git Commit Traceability

**Release branch:** `v2.4.0-serviceprovider-optimization`

**Historical reference branches:** `v2.0.4-file-serviceprovider-optimization`, `v2.0.4-serviceprovider-optimization-release`, `integration`. Retained for source traceability; verify the recorded commit ancestry against the final release branch.

| Commit ID | Date | Commit Summary | Area |
| --- | --- | --- | --- |
| [`95742a2`](https://github.com/base-imis/web_app/commit/95742a2) | 2026-10-30 | `feat(release): integrate service-provider and upload improvements` | Release Integration Merge                |
| [`3b66224`](https://github.com/base-imis/web_app/commit/3b66224) | 2026-10-28 | `feat(optimize): Optimized image and kml upload`                    | Core Upload & Canvas Optimization        |
| [`77b808a`](https://github.com/base-imis/web_app/commit/77b808a) | 2026-10-28 | `feat(fix): Service Provider Logic fix`                             | Service Provider Sequence & Active Guard |
| [`5f3e305`](https://github.com/base-imis/web_app/commit/5f3e305) | 2026-10-28 | `feat(fix): Update image saving error`                              | Storage Path & Extension Normalization   |
| [`b14741c`](https://github.com/base-imis/web_app/commit/b14741c) | 2026-10-28 | `feat(fix): Update image saving error`                              | Emptying Image Upload & .user.ini Limits |
| [`74e2687`](https://github.com/base-imis/web_app/commit/74e2687) | 2026-10-16 | `feat(optimize): Optimized image and kml upload`                    | Initial Client Canvas Optimization       |
| [`fdd2a83`](https://github.com/base-imis/web_app/commit/fdd2a83) | 2026-10-16 | `feat(fix): Service Provider Logic fix`                             | Status Guard, Cascade & Sequence Table   |
| [`8dce77f`](https://github.com/base-imis/web_app/commit/8dce77f) | 2026-10-14 | `feat(migration): Necessary migration files`                        | Service Provider Sequence Migration      |

---

## 11. Change History

| Document Revision | Date       | Author / Editor                 | Description of Change                                                                                    |
| ----------------- | ---------- | ------------------------------- | -------------------------------------------------------------------------------------------------------- |
| 1.0               | 2026-10-30 | **IMIS Development Team** | Initial detailed technical release notes for File Upload Optimization and Service Provider Sequence Fix. |
| 1.1 | 2026-12-29 | **IMIS Development Team** | Aligned the v2.4.0 release version and branch, clarified municipal implementation learnings, corrected API formatting and documentation links, and reconciled deployment and migration references. |
