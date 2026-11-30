# Supabase Complete Backup — apple-trx

This repository is the reconstruction and backup target for Supabase project `apple-trx` (`kvqukqlyzhokwmkyntad`).

## Current status

**PARTIAL BACKUP — NOT A COMPLETE OR RESTORE-READY BACKUP.**

The three deployed Edge Function entrypoint sources have been exported. The database schema/data dump, Storage object bytes, full Auth export, project-level configuration, encryption package, and isolated restore test are not yet complete.

Do not use this repository as a disaster-recovery restore source until the status is changed to **VERIFIED COMPLETE** in [docs/BACKUP-STATUS.md](docs/BACKUP-STATUS.md).

## Safety

- The active Supabase project is the source only. This repository work must not modify it.
- Restore tests must target a separate Supabase project.
- Never commit database records, Storage files, Auth data, credentials, secrets, encryption keys, or plaintext sensitive backup artifacts.
- Sensitive backup payloads must be encrypted before being committed to this public repository.
- This repository is manually maintained. No scheduled backup or automatic synchronization is configured.

## Contents

- `supabase/functions/`: source files exported from the currently deployed Edge Functions.
- `docs/INVENTORY.md`: read-only inventory observations from the source project.
- `docs/BACKUP-STATUS.md`: current completion status and blockers.

## Source project

- Project name: `apple-trx`
- Project ref: `kvqukqlyzhokwmkyntad`
- PostgreSQL: 17
- Region: `ap-southeast-2`

See [Backup Status](docs/BACKUP-STATUS.md) before relying on this repository.
