# Storage and Migration Notes

WorldwideChat automatically normalizes external storage on startup for SQL, PostgreSQL, and MongoDB.

## What Changes

The migration updates WorldwideChat's storage shape so active translators, player records, and persistent cache entries use the current schema. When possible, duplicate legacy rows are deduplicated before unique keys are added.

This is an admin-facing migration. You do not need to run manual SQL or MongoDB commands for a normal upgrade.

## Before Upgrading

Back up your database before starting a production server on `1.50` or higher.

If WorldwideChat finds legacy rows with missing required identifiers, the migration may stop and ask you to repair or remove those rows before startup can complete. This is intentional; rows without primary identifiers cannot be migrated safely.

## Checking Migration Status

Use:

```text
/wwcd checkdb
```

This reports the latest SQL, PostgreSQL, or MongoDB migration status for the active storage backend.

If no external storage backend is enabled, local YAML storage is used and there is no external database migration to check.

## Storage Backends

WorldwideChat supports:

- Local YAML files
- SQL/MariaDB/MySQL
- PostgreSQL
- MongoDB

Only one external backend should be enabled at a time in `config.yml`.
