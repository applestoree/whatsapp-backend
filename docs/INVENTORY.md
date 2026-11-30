# Source Project Inventory

Read-only observations for Supabase project `apple-trx` (`kvqukqlyzhokwmkyntad`).

Audit date: 2026-12-01

## Project

- Status at audit: `ACTIVE_HEALTHY`
- Region: `ap-southeast-2`
- PostgreSQL engine: 17
- Project changes performed by this backup workflow: none

## Public application tables

The following row counts are PostgreSQL planner/statistics estimates from `pg_stat_user_tables`, not exact record counts.

| Table | Estimated live rows |
|---|---:|
| api_requests | 28 |
| my_env | 5 |
| whatsapp_contact | 1 |
| whatsapp_interactive_presets | 0 |
| whatsapp_message_interactions | 0 |
| whatsapp_message_status_events | 11 |
| whatsapp_messages | 7 |

These estimates are inventory hints only. They are not a backup manifest and must not be used as a restore acceptance count.

## Migration history

Six migration records were previously observed:

1. `create_api_requests_jsonb_table`
2. `create_whatsapp_public_backend_v1`
3. `whatsapp_backend_v1_status_reconciliation_and_idempotency`
4. `enable_public_crud_for_whatsapp_tables`
5. `create_whatsapp_interactive_schema_v1`
6. `restrict_interactive_tables_to_public_crud`

Migration SQL bodies have not yet been exported. Do not fabricate historical migration contents.

## Extensions observed

- `pg_stat_statements` 1.11
- `pgcrypto` 1.3
- `plpgsql` 1.0
- `supabase_vault` 0.3.2
- `uuid-ossp` 1.1

## Edge Functions exported

| Function | Deployed version | JWT verification |
|---|---:|---|
| whatsapp-webhook | 10 | false |
| whatsapp-messages | 9 | false |
| whatsapp-api-request-mcp | 9 | false |

The source entrypoints are stored under `supabase/functions/`. Exported source was scanned for common private-key, token-literal, credential-URL, email, and phone-number patterns; no matches were detected by those limited checks. This is not a guarantee that source is free of all sensitive information.

## Storage

- Bucket: `images`
- Public: `true`
- Object count observed: 1
- Aggregate object size metadata: 192,072 bytes
- File size limit: not configured/returned
- Allowed MIME types: not configured/returned
- Storage policies: no rows returned by the inspected `pg_policies` query

The physical object bytes have not been exported.

## Realtime

Publication observed: `supabase_realtime`

Tables included:
- `public.whatsapp_contact`
- `public.whatsapp_messages`
- `public.whatsapp_message_status_events`

## Auth

The `auth` schema contains Supabase-managed tables. Estimated live row statistics observed were zero for the inspected Auth tables other than `auth.schema_migrations` (85). This is not an exact export or proof that every Auth-related configuration is empty. Auth configuration and project-level settings still require a supported export/reconstruction path.

## Custom database function

A custom function was observed:

- `public.rls_auto_enable()`
- Return type: event_trigger
- SECURITY DEFINER: true

Its definition and dependent event-trigger configuration must be inspected and backed up as part of the database schema export. No change was made to it.

## Important limitations

This inventory is partial. It does not contain complete DDL, all database records, full Auth configuration, physical Storage objects, secret values, or a restore-tested manifest.
