# GMVPN Backend Runner

Public GitHub Actions runner for the GMVPN backend.

## Current stage: connection smoke test only

This repository intentionally contains no scheduled production workflow yet. The existing production workflows in `gmvpn/gmvpn-backend` remain untouched and continue to own scheduling and Probe wake-ups during the migration.

The manual workflow `.github/workflows/connection-smoke-test.yml` verifies that this public runner can:

1. Check out the backend source repository.
2. Check out the Telegram discovery scraper.
3. Check out the persistent SQLite data repository.
4. Validate the SQLite database and compile the backend Python source.

It does **not** run the backend, write to the database, create Probe jobs, publish a subscription, or alter any production schedule.

## Required repository secrets

Configure these under **Settings → Secrets and variables → Actions → Repository secrets**:

- `BACKEND_SOURCE_TOKEN`: Fine-grained PAT with **Contents: Read-only** access to `gmvpn/gmvpn-backend`.
- `DATA_REPO_TOKEN`: Fine-grained PAT with **Contents: Read-only** access to `gmvpn/gmvpn-backend-data`.

The tokens must be authorized for the account and repositories. Do not put token values in workflow files, commits, issues, or chat messages.

The Telegram scraper is currently public and is checked out without a token.

## Migration safety

Do not make `gmvpn/gmvpn-backend` private or remove/disable any existing workflow until this smoke test succeeds with the required credentials and the production runner migration has been separately reviewed.

The eventual production runner must preserve the existing one-hour cooldown, five-minute due checks, concurrency serialization, SQLite checkpointing, Xray pinning, Telegram discovery, Probe queue handling, scheduler-status publication, and subscription publishing. Production scheduling and Probe wake-up triggers must not be enabled here until duplicate execution and event-routing behavior have been resolved.
