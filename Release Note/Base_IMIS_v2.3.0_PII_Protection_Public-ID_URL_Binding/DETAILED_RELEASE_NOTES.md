# Base IMIS v2.3.0 — PII Protection and Public-ID URL Binding

## 1. Purpose and Scope

This release protects personally identifiable information (PII) stored and displayed by the Building, Application and Property Tax modules. Sensitive fields are encrypted at rest, masked by default in the user interface, temporarily revealed only after authorization and password confirmation, and included in controlled exports only when the user is authorized. Reveal, export and encryption-key backup activity is audited. PII responses are marked as non-cacheable.

The release also replaces exposed numeric database identifiers in selected Building and Containment web URLs with UUID-based public identifiers. Existing records receive unique public IDs during migration, new records receive them automatically, and invalid UUID route values resolve to HTTP 404 instead of causing database errors.

The feature range contains 137 changed files, with 12,673 additions and 1,291 deletions. It includes application code, database migrations, permission seeders, Artisan migration/backfill/verification commands, user-interface changes, export templates and automated tests.

### In-scope PII fields

| Module       | Table                            | Protected fields                                             |
| ------------ | -------------------------------- | ------------------------------------------------------------ |
| Building     | `building_info.owners`         | `owner_name`, `owner_gender`, `owner_contact`, `nid` |
| Application  | `fsm.applications`             | `customer_name`, `customer_gender`, `customer_contact` |
| Property Tax | `taxpayment_info.tax_payments` | `owner_name`, `owner_contact`                            |

### Out of scope

- Automatic key rotation and bulk re-encryption from one key version to another.
- Recovery of encrypted data when the matching encryption key has been lost.
- A general replacement of every numeric identifier in every API or module.
- Automatic secure storage of downloaded CSV exports or raw key-backup files.

## 2. Summary of Changes

| ID / PR                                              | Area                             | Previous behavior                                                                                                              | New behavior                                                                                                                                          | Impact                                              |
| ---------------------------------------------------- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| [#188](https://github.com/base-imis/web_app/pull/188) | PII and URL binding foundation   | Sensitive owner/customer values could be stored and returned as plaintext; Building and Containment URLs exposed internal IDs. | Adds PII encryption services, access controls, masking, audit support and UUID public-ID route binding.                                               | Security, database, routes, UI and deployment.      |
| [#195](https://github.com/base-imis/web_app/pull/195) | Integration and compatibility    | Initial feature work required compatibility updates with the active v2.0.3 code line.                                          | Integrates the security feature with the release branch and restores affected module behavior.                                                        | Application, FSM and module integration.            |
| [#204](https://github.com/base-imis/web_app/pull/204) | Migration operations             | Feature migrations had to be identified and run manually.                                                                      | Adds dedicated `migrate:pii` and `migrate:url-binding` commands with dependency checks and `--pretend` support.                                 | Deployment and rollback planning.                   |
| [#239](https://github.com/base-imis/web_app/pull/239) | PII export and release hardening | Export behavior and optional-schema handling were inconsistent across modules.                                                 | Adds scoped PII exports, revealed standard exports, export limits, validation and a safe no-op when the optional desludging schedule table is absent. | Security, CSV workflows and deployment reliability. |

### Security behavior at a glance

- PII is encrypted using versioned AES-256-GCM ciphertext with the `enc:` prefix (for example, `enc:v1:...`).
- The encryption key is loaded from an external file; key material is not stored in the database.
- PII is displayed as `********` while locked.
- Authorized users re-enter their current password to reveal PII for five minutes.
- Reveal and export operations are rate-limited, audited and sent with no-cache protections.
- The system rejects new plaintext PII after legacy compatibility is disabled.
- Dedicated exports can be restricted by uploaded BIN-list CSV files.
- Standard module exports include decrypted PII only while the user's reveal session and export authorization are valid.
- Raw key backup is limited to approved key-custodian roles and records metadata only; the key itself is not stored in the audit table.

## 3. Functional Changes

### 3.1 Building owner PII

- Owner name, gender, contact number and NID are encrypted before persistence.
- Building lists, details, edit forms and history views use masked or decrypted presentations rather than exposing ciphertext.
- Authorized reveal access lasts five minutes and can be locked manually before expiry.
- Dedicated owner PII export supports all authorized owners or a CSV-provided BIN list.
- Building standard CSV export includes decrypted owner fields only when reveal mode and export authorization are active.
- Sample selection file: `public/templates/building-owner-pii-bin-sample.csv`.

### 3.2 Application customer PII

- Customer name, gender and contact number are encrypted before persistence.
- Application list, view and edit flows mask PII while locked and reveal it only during an authorized session.
- Dedicated customer PII export supports all authorized records or a CSV-provided BIN list.
- Application standard CSV export includes decrypted customer fields only during a valid reveal session with export authorization.
- Sample selection file: `public/templates/application-customer-pii-bin-sample.csv`.

### 3.3 Property Tax owner PII

- Property Tax owner name and contact number are stored in `taxpayment_info.tax_payments` as encrypted values.
- The Property Tax list masks owner data by default and supports the same password-confirmed temporary reveal model.
- Dedicated export supports all authorized owners or a CSV-provided BIN list.
- Property Tax standard export includes decrypted owner fields only during a valid reveal session with export authorization.
- Sample selection file: `public/templates/property-tax-owner-pii-bin-sample.csv`.

### 3.4 Permissions and authorization

Dedicated permissions are created by the three PII permission seeders:

| Module       | Permissions                                                                                                 |
| ------------ | ----------------------------------------------------------------------------------------------------------- |
| Building     | `View Owner PII`, `Unlock Owner PII`, `Export Owner PII`                                              |
| Application  | `View Application Customer PII`, `Unlock Application Customer PII`, `Export Application Customer PII` |
| Property Tax | `View Property Tax Owner PII`, `Unlock Property Tax Owner PII`, `Export Property Tax Owner PII`       |

The release also derives eligibility from existing module permissions without recursively calling Laravel's Gate:

| PII module   | Existing base permission that grants the PII abilities |
| ------------ | ------------------------------------------------------ |
| Building     | `Add Building Structure`                             |
| Application  | `Add Application`                                    |
| Property Tax | `Import Property Tax Collection From CSV`            |

`Super Admin` retains the existing system-wide authorization override. Controllers continue to enforce list access, current-password confirmation, temporary sessions, auditing and any full-dataset restrictions; the base-permission mapping does not bypass those controls.

### 3.5 Encryption-key backup reminder

- The active raw Base64 key can be downloaded only by `Super Admin` or `Municipality - IT Admin` in this release snapshot.
- `Municipality - Super Admin` is explicitly not included in this version.
- The default backup interval is 60 days, with a warning beginning five days before the due date.
- Download requires current-password verification and acknowledgement that the file is raw key material.
- `auth.pii_key_backup_downloads` stores the user, key version and timestamp only. It never stores the encryption key or downloaded file.
- The downloaded key must be moved immediately to approved encrypted offline storage and removed from the Downloads folder. It must never be committed or sent through ordinary messaging channels.

### 3.6 Building and Containment public-ID URL binding

- `building_info.buildings` and `fsm.containments` receive UUID `public_id` columns.
- Existing rows are backfilled with unique UUIDs; new rows receive a UUID automatically through `App\Models\Concerns\HasPublicId`.
- Selected Building and Containment web routes bind `{building:public_id}` and `{containment:public_id}`.
- The model route key is `public_id`; malformed UUIDs fail route resolution and return 404.
- Internal primary keys remain in the database for relationships. The public ID is an external route identifier, not a replacement foreign key.

## 4. API and Integration Changes

### 4.1 PII web endpoints

| Module       | Operation                  | Method and route                              | Protection                                                                                                    |
| ------------ | -------------------------- | --------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Building     | Reveal list PII            | `POST owner-pii/unlock-list`                | Authentication, authorization, password confirmation, 5 requests/minute                                       |
| Building     | Export PII                 | `POST owner-pii/export`                     | Authentication, authorization, password confirmation, 5 requests/minute                                       |
| Building     | Lock PII                   | `POST owner-pii/lock`                       | Authenticated session                                                                                         |
| Application  | Reveal list PII            | `POST application/customer-pii/unlock-list` | Authentication, authorization, password confirmation, 5 requests/minute                                       |
| Application  | Export PII                 | `POST application/customer-pii/export`      | Authentication, authorization, password confirmation, 5 requests/minute                                       |
| Application  | Lock PII                   | `POST application/customer-pii/lock`        | Authenticated session                                                                                         |
| Property Tax | Reveal list PII            | `POST tax-payment/owner-pii/unlock`         | Authentication, authorization, password confirmation, 5 requests/minute                                       |
| Property Tax | Export PII                 | `POST tax-payment/owner-pii/export`         | Authentication, authorization, password confirmation, 5 requests/minute and PII no-cache middleware           |
| Property Tax | Lock PII                   | `POST tax-payment/owner-pii/lock`           | Authenticated session                                                                                         |
| Security     | Download active key backup | `POST security/pii-key-backup`              | Approved role, password confirmation, risk acknowledgement, 3 requests/60 minutes and PII no-cache middleware |

### 4.2 Integration impact

- Consumers must not render database ciphertext beginning with `enc:`. Web responses must use the provided PII presenter/service layer.
- Integrations that construct Building or Containment web links using numeric IDs must switch to `public_id` for the converted routes.
- The release does not document a new public mobile decryption contract. Encryption keys must not be distributed to browser or mobile clients.
- Existing internal database relations continue to use their original primary and foreign keys.
- CSV selection imports in this release use a `bin` header and one BIN per row. File-size and identifier-count limits are enforced.

## 5. Database Changes

### 5.1 PII migration set

The `php artisan migrate:pii` command validates and runs the following migrations in dependency order:

1. `2026_08_31_000001_revoke_guest_access_to_emptyings.php`
2. `2026_09_07_000001_add_pii_pin_hash_to_auth_users.php`
3. `2026_09_08_000001_create_owner_pii_audit_logs_table.php`
4. `2026_09_08_000002_drop_pii_pin_hash_from_auth_users.php`
5. `2026_09_29_000001_change_building_owner_pii_columns_to_text.php`
6. `2026_09_30_000001_change_application_customer_pii_columns_to_text.php`
7. `2026_10_01_000001_change_property_tax_owner_pii_columns_to_text.php`
8. `2026_10_09_000001_create_pii_key_backup_downloads_table.php`
9. `2026_10_12_000001_remove_pii_from_desludging_schedule_temp.php`

The temporary `pii_pin_hash` migration is retained for migration-history compatibility but the following migration removes the column; it is not part of the final schema. The desludging cleanup migration drops duplicated PII columns only when the optional table exists, so deployments without `fsm.desludging_schedule_temp` safely skip that cleanup.

### 5.2 New audit and backup metadata tables

`auth.owner_pii_audit_logs` records:

- optional user and Building public ID;
- event name and success state;
- authentication method, IP address and user agent;
- JSON context and timestamp;
- indexes for user/time, Building/time and event/time investigations.

`auth.pii_key_backup_downloads` records:

- downloading user;
- key version;
- download timestamp;
- an index supporting latest-backup reminder lookup.

No encryption key bytes are stored in either table.

### 5.3 Public-ID migration

`2026_08_12_000001_add_public_ids_to_buildings_and_containments.php`:

- adds nullable UUID `public_id` columns to Buildings and Containments;
- backfills existing rows using PostgreSQL `gen_random_uuid()`;
- temporarily disables two containment summary triggers during backfill;
- applies `NOT NULL` and unique constraints after backfill;
- uses a 15-second local lock timeout to avoid waiting indefinitely for locks.

The database user therefore needs the privileges required to alter these tables and manage the affected triggers. PostgreSQL must provide `gen_random_uuid()`.

### 5.4 Data backfill

Schema migration does not encrypt pre-existing plaintext. The three module-specific backfill commands must be run after the correct key is installed. Each command supports `--dry-run` and `--chunk=100` (default).

## 6. Configuration, Infrastructure and Dependencies

### 6.1 Environment variables

```dotenv
PII_KEY_PROVIDER=file
PII_ACTIVE_KEY_VERSION=v1
PII_KEY_V1_FILE=/absolute/path/outside/the/repository/pii-v1.key
PII_KEY_V2_FILE=
PII_ALLOW_LEGACY_PLAINTEXT=true
PII_AUDIT_ENABLED=true
PII_KEY_BACKUP_INTERVAL_DAYS=60
PII_KEY_BACKUP_WARNING_DAYS=5
PII_EXPORT_MAX_BINS=5000
PII_EXPORT_MAX_APPLICATION_IDS=5000
PII_EXPORT_MAX_TAX_CODES=5000
PII_EXPORT_MAX_FILE_KB=2048
```

The key file must contain the Base64 representation of exactly 32 random bytes, be readable by the PHP runtime and be inaccessible from the public web root. Never commit the key or place its value directly in release notes, tickets or logs. Every application instance serving the same database must use the same active key.

No environment variable is required for public-ID URL binding. Confirm whether the final release configuration requires a separate `PII_ENABLED` flag; do not assume that a flag exists or that its default is enabled without checking `config/pii.php` in the approved release.

### 6.2 Configuration validation

```bash
php artisan pii:check-configuration
```

The command performs an encryption/decryption round trip without displaying key material. Its optional `--production` mode additionally requires `APP_DEBUG=false`, auditing enabled and legacy plaintext disabled, and it rejects the file provider as unapproved. A production deployment using file-mounted secrets must resolve that policy decision with the security/release owner before release approval. Do not bypass the production validation or treat the ordinary configuration round trip as equivalent to production approval.

### 6.3 Runtime and database dependencies

- Laravel application runtime capable of AES-256-GCM operations.
- PostgreSQL with `gen_random_uuid()` available.
- A durable secret mount or approved key-management mechanism accessible to every application container/host.
- Sufficient database privileges and a maintenance window for column changes, UUID backfill, constraints and trigger handling.

## 7. Deployment and Rollback Runbook

### 7.1 Pre-deployment checklist

Use the [IMIS Deployment Manual (Linux) v2](<https://github.com/base-imis/deployment_documentation/blob/master/deployment_manual/IMIS%20Deployment%20Manual%20%28Linux%29_v2.md>) for the standard Base IMIS deployment procedure. The steps below cover release-specific PII and public-ID changes.

1. Take and verify a restorable database backup.
2. Record the current application commit and deployment configuration.
3. Create or obtain the approved v1 PII key. If the database already contains `enc:v1:` values, use the exact key that encrypted them; generating a new key will not decrypt existing data.
4. Place the key outside the repository and web root, set least-privilege file permissions and mount the same key into every application instance.
5. Configure the PII environment variables. Keep `PII_ALLOW_LEGACY_PLAINTEXT=true` only for the controlled migration/backfill window.
6. Confirm PostgreSQL provides `gen_random_uuid()` and the deployment user can alter the target tables.
7. Schedule a maintenance window for production data backfill and public-ID migration.
8. Confirm the approved release branch/commit, key-provider production policy, supported configuration flags and key-custodian role assignments against the final release source.

### 7.2 Deploy application, validate configuration and inspect migrations

Deploy the approved v2.3.0 artifact and install its locked dependencies according to the approved environment procedure. Confirm the runtime can access the correct key file before performing any migration or backfill.

```bash
php artisan optimize:clear
php artisan pii:check-configuration
php artisan migrate:pii --pretend
php artisan migrate:url-binding --pretend
```

Stop if configuration validation fails. Review the SQL and dependencies before removing `--pretend`. The round trip establishes that the configured key is usable, not that it matches any pre-existing ciphertext; where encrypted records already exist, verify the original key against representative existing records before proceeding.

### 7.3 Apply schema migrations

```bash
php artisan migrate:pii --force
php artisan migrate:url-binding --force
```

For non-production environments, omit `--force` if Laravel does not require it.

### 7.4 Create PII permissions

```bash
php artisan db:seed --class="Database\\Seeders\\OwnerPiiPermissionsSeeder"
php artisan db:seed --class="Database\\Seeders\\ApplicationPiiPermissionsSeeder"
php artisan db:seed --class="Database\\Seeders\\PropertyTaxPiiPermissionsSeeder"
```

Confirm the intended roles have the required module permissions or explicit PII permissions before enabling the feature for users.

### 7.5 Backfill existing plaintext PII

Recheck the encryption configuration immediately before encrypting existing records. Stop if validation fails or the key does not match any existing encrypted records.

```bash
php artisan pii:check-configuration
```

Run dry-runs first:

```bash
php artisan pii:encrypt-existing-owners --dry-run
php artisan pii:encrypt-existing-applications --dry-run
php artisan pii:encrypt-existing-property-tax --dry-run
```

Run the encryption backfills:

```bash
php artisan pii:encrypt-existing-owners
php artisan pii:encrypt-existing-applications
php artisan pii:encrypt-existing-property-tax
```

Verify every protected module:

```bash
php artisan pii:verify-owner-encryption
php artisan pii:verify-application-encryption
php artisan pii:verify-property-tax-encryption
```

Only after all verification commands succeed and the QA/deployment owner confirms that existing protected records decrypt correctly, set:

```dotenv
PII_ALLOW_LEGACY_PLAINTEXT=false
```

Then clear cached configuration and validate again (apply the setting consistently to every application instance):

```bash
php artisan optimize:clear
php artisan pii:check-configuration
```

Before production approval, run the production configuration validation against the approved provider and final settings. Resolve any failed production-policy check with the release and security owners.

```bash
php artisan pii:check-configuration --production
```

### 7.6 Post-deployment smoke tests

1. Open Building, Application and Property Tax lists and confirm protected fields are masked.
2. Confirm an unauthorized user cannot reveal or export PII.
3. Confirm an authorized user can re-enter the current password, reveal PII for five minutes and lock it early.
4. Confirm an incorrect or empty password produces validation feedback.
5. Test dedicated full and selection-list CSV exports for all three modules.
6. Confirm standard exports contain decrypted PII only during a valid reveal session.
7. Confirm reveal/export actions create audit records and PII responses are not cached.
8. Open Building and Containment links and confirm UUID public IDs appear in converted URLs.
9. Confirm an invalid public UUID returns 404.
10. Verify that only the key-custodian roles approved for the final release can download the key backup; compare against the two roles recorded in Section 3.5.

### 7.7 Rollback guidance

Application rollback after PII backfill is not a simple code-only rollback: older code may display ciphertext or fail to process encrypted fields. Do not delete or replace the active key. Preserve the database backup, deployed key, release artifact and configuration before attempting rollback.

If rollback is required:

1. Stop writes and capture a new database snapshot.
2. Restore the pre-deployment application and matching pre-deployment database backup as a coordinated pair.
3. If retaining the migrated database, use only application code that understands the encrypted format and public-ID routes.
4. Do not run migration `down()` operations on encrypted production data without an approved recovery plan. Reverting column definitions does not decrypt ciphertext.
5. Validate Building/Containment links and integrations after any public-ID rollback.

### 7.8 Docker Compose deployment commands

For containerized installations that define an `artisan` service, use the following equivalents instead of the plain PHP Artisan commands in Sections 7.2–7.5. Confirm the service runs the approved release image and configuration, connects to the intended database, and can read the correct key mount. The Compose service definition and deployment environment must be verified before execution. Run the steps in order, stop on any failure, and do not run both command sets.

**A. Validate configuration and preview migrations**

```bash
docker compose run --rm artisan optimize:clear
docker compose run --rm artisan pii:check-configuration
docker compose run --rm artisan migrate:pii --pretend
docker compose run --rm artisan migrate:url-binding --pretend
```

**B. Apply approved schema migrations**

```bash
docker compose run --rm artisan migrate:pii --force
docker compose run --rm artisan migrate:url-binding --force
```

Review the target and migration status first. Omit `--force` in environments where it is not required.

**C. Seed PII permissions**

```bash
docker compose run --rm artisan db:seed --class="Database\Seeders\OwnerPiiPermissionsSeeder"
docker compose run --rm artisan db:seed --class="Database\Seeders\ApplicationPiiPermissionsSeeder"
docker compose run --rm artisan db:seed --class="Database\Seeders\PropertyTaxPiiPermissionsSeeder"
```

**D. Validate and preview plaintext backfill**

```bash
docker compose run --rm artisan pii:check-configuration
docker compose run --rm artisan pii:encrypt-existing-owners --dry-run
docker compose run --rm artisan pii:encrypt-existing-applications --dry-run
docker compose run --rm artisan pii:encrypt-existing-property-tax --dry-run
```

**E. Backfill and verify encryption**

```bash
docker compose run --rm artisan pii:encrypt-existing-owners
docker compose run --rm artisan pii:encrypt-existing-applications
docker compose run --rm artisan pii:encrypt-existing-property-tax

docker compose run --rm artisan pii:verify-owner-encryption
docker compose run --rm artisan pii:verify-application-encryption
docker compose run --rm artisan pii:verify-property-tax-encryption
```

**F. Disable legacy plaintext compatibility and revalidate**

After successful encryption verification, and only after the existing encrypted values have been checked, set `PII_ALLOW_LEGACY_PLAINTEXT=false` in the approved deployment configuration. Apply the updated configuration consistently across the application services.

```bash
docker compose run --rm artisan optimize:clear
docker compose run --rm artisan pii:check-configuration
```

Before production approval, confirm provider compliance and run:

```bash
docker compose run --rm artisan pii:check-configuration --production
```

Complete the post-deployment smoke tests in Section 7.6. If verification fails, stop release acceptance and follow the approved recovery plan in Section 7.7.

## 8. QA and Acceptance Summary

The branch contains automated coverage for encryption, masking, password re-entry, access expiry, authorization, audit logging, no-cache responses, scoped exports, standard exports, optional migrations and public-ID binding.

Representative tests include:

- `tests/Feature/PublicIdUrlBindingTest.php`
- `tests/Feature/Fsm/DownstreamPiiIsolationTest.php`
- `tests/Unit/PiiEncryptionServiceTest.php`
- `tests/Unit/PiiAccessServiceTest.php`
- `tests/Unit/PiiBasePermissionGateTest.php`
- `tests/Unit/OwnerPiiPasswordReentryTest.php`
- `tests/Unit/OwnerPiiAuditServiceTest.php`
- `tests/Unit/PreventPiiResponseCachingTest.php`
- `tests/Unit/PiiKeyBackupControllerTest.php`
- `tests/Unit/PiiKeyBackupServiceTest.php`
- Building, Application and Property Tax export/controller/service tests.

Suggested release verification command (run only in a dedicated isolated QA database; do not run automated feature tests against production data):

```bash
php artisan test \
  tests/Feature/PublicIdUrlBindingTest.php \
  tests/Feature/Fsm/DownstreamPiiIsolationTest.php \
  tests/Unit/PiiEncryptionServiceTest.php \
  tests/Unit/PiiAccessServiceTest.php \
  tests/Unit/PiiBasePermissionGateTest.php \
  tests/Unit/OwnerPiiPasswordReentryTest.php \
  tests/Unit/OwnerPiiAuditServiceTest.php \
  tests/Unit/PreventPiiResponseCachingTest.php \
  tests/Unit/PiiKeyBackupControllerTest.php \
  tests/Unit/PiiKeyBackupServiceTest.php \
  tests/Unit/OwnerPiiExportControllerTest.php \
  tests/Unit/ApplicationCustomerPiiExportControllerTest.php \
  tests/Unit/PropertyTaxPiiTest.php \
  tests/Unit/PropertyTaxPiiUnlockValidationTest.php
```

> **Evidence status:** Automated tests are present in the reviewed branch. They were not independently executed against a clean checkout while preparing this document, so the release owner must attach CI or deployment test results before approval.

### Acceptance criteria

- [ ] All protected legacy values pass the three encryption verification commands.
- [ ] Plaintext compatibility is disabled after verified backfill.
- [ ] Authorized reveal, lock and export workflows pass in all three modules.
- [ ] Unauthorized and expired-session access is denied.
- [ ] Audit and no-cache controls are verified.
- [ ] Building and Containment public-ID URLs work for existing and new records.
- [ ] Invalid public IDs return 404.
- [ ] Key backup is restricted to approved custodians and the downloaded file is stored securely.
- [ ] CI and production smoke-test evidence is attached to the release record.

## 9. Risks, Limitations and Known Issues

| Risk / limitation                           | Impact                                                              | Mitigation                                                                                                                                    |
| ------------------------------------------- | ------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Missing or incorrect PII key                | Encrypted values cannot be decrypted; reveal and export fail.       | Keep tested offline backups, use the same key on every instance and verify an encryption round trip before backfill.                          |
| Replacing a key without rotation            | Existing `enc:v1:` data becomes unreadable.                       | Do not overwrite v1. Add a versioned rotation workflow before changing active keys.                                                           |
| Raw key-backup download                     | Anyone who obtains the file can decrypt protected data.             | Restrict roles, require password/risk acknowledgement, move immediately to encrypted offline custody and audit downloads.                     |
| Legacy plaintext compatibility left enabled | Plaintext may continue to be accepted after migration.              | Run all verification commands, set `PII_ALLOW_LEGACY_PLAINTEXT=false`, clear configuration and revalidate.                                  |
| Decrypted CSV files                         | Exported PII exists outside application controls.                   | Limit exports, use approved encrypted storage, apply retention/deletion policy and never email or commit files.                               |
| Public-ID route conversion                  | Saved numeric-ID links or integrations may stop resolving.          | Update affected consumers to use `public_id` and test representative links before release.                                                  |
| UUID backfill locks/trigger privileges      | Migration can fail or interrupt writes on large/active tables.      | Use `--pretend`, validate privileges, back up the database and deploy in a maintenance window.                                              |
| File key provider production policy         | `pii:check-configuration --production` rejects the file provider. | Resolve the provider policy with the security and release owners; a failed production check remains a release gate until explicitly resolved. |
| No complete key-rotation workflow           | Key compromise or scheduled rotation requires manual engineering.   | Track key rotation/re-encryption as required follow-up work before activating a new version.                                                  |
| Optional FSM schedule table                 | Some installations do not contain the cleanup target.               | The release fix skips the cleanup safely when the table is absent.                                                                            |

## 10. Supporting Files and References

### Supporting documentation

- **Main release notes:** [RELEASE_NOTES.md](RELEASE_NOTES.md)
- **User manual:** [IMIS User Manual (PDF)](<https://github.com/base-imis/user_manual/blob/master/User%20Manual/User%20Manual.pdf>)
- **Deployment manual:** [IMIS Deployment Manual (Linux) v2](<https://github.com/base-imis/deployment_documentation/blob/master/deployment_manual/IMIS%20Deployment%20Manual%20%28Linux%29_v2.md>)
- **API documentation:** Section 4 of this document.
- **Code documentation:** [Base IMIS code documentation](https://github.com/base-imis/web_app/tree/master/documentations/code_documents)
  - [04 - Buildings](<https://github.com/base-imis/web_app/blob/master/documentations/code_documents/04%20-%20Buildings%20.md>)
  - [05 - Fecal Sludge IMS](<https://github.com/base-imis/web_app/blob/master/documentations/code_documents/05%20-%20Fecal%20Sludge%20IMS.md>)
- **Data dictionary:** [IMIS Data Dictionary](https://github.com/base-imis/web_app/blob/master/documentations/data_dictionary/data_dictionary.md)

### Source and traceability

- **Source:** https://github.com/base-imis/web_app
- **Release tag:** v2.3.0 PII Protection and Public-ID URL Binding
- **Release branch:** `v2.3.0-pii-url-binding` — confirm the final branch against the approved release.
- [Historical reviewed source branch](https://github.com/base-imis/web_app/tree/v2.0.3-pii-url-binding-release)
- **Reviewed historical head:** [`d5be5377`](https://github.com/base-imis/web_app/commit/d5be5377cb5fb62f87033ea2724d720c555a6ed6)
- [Feature comparison](https://github.com/base-imis/web_app/compare/7dbe0853...03e95fcf)
- [PR #188](https://github.com/base-imis/web_app/pull/188)
- [PR #195](https://github.com/base-imis/web_app/pull/195)
- [PR #204](https://github.com/base-imis/web_app/pull/204)
- [PR #239](https://github.com/base-imis/web_app/pull/239)

### Important implementation paths

- `config/pii.php`
- `.env.example`
- `app/Services/PiiEncryptionService.php`
- `app/Services/PiiAccessService.php`
- `app/Services/PiiKeyBackupService.php`
- `app/Models/Concerns/HasPublicId.php`
- `app/Http/Middleware/PreventPiiResponseCaching.php`
- `app/Console/Commands/MigratePiiFeature.php`
- `app/Console/Commands/MigrateUrlBindingFeature.php`
- `database/migrations/2026_08_12_000001_add_public_ids_to_buildings_and_containments.php`
- `database/migrations/2026_09_08_000001_create_owner_pii_audit_logs_table.php`
- `database/migrations/2026_10_09_000001_create_pii_key_backup_downloads_table.php`
- `database/seeders/OwnerPiiPermissionsSeeder.php`
- `database/seeders/ApplicationPiiPermissionsSeeder.php`
- `database/seeders/PropertyTaxPiiPermissionsSeeder.php`

## 11. Change History

| Revision | Date       | Author                     | Description                                                                                                                                                                                                 |
| -------- | ---------- | -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1.0      | 2026-11-09 | Base IMIS development team | Initial detailed release-note draft generated from the official skeleton and `v2.0.3-pii-url-binding-release` source history.                                                                             |
| 1.1      | 2026-12-29 | Base IMIS development team | Aligned the release version with v2.3.0, retained historical source traceability, clarified pre-backfill validation and production approval, added Docker Compose equivalents and supporting documentation. |
