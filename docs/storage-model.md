# Storage Model

This document describes a local SQLite storage model for profile orchestration metadata.

The goal is to persist durable configuration while keeping live process handles in memory.

## Storage Responsibilities

SQLite is a good fit for a local desktop app when the product needs:

- Fast local reads.
- Portable single-user state.
- Durable profile metadata.
- Migrations.
- Foreign key integrity.
- Offline-first behavior.

The database should not store active Electron window handles, OS process IDs as durable truth, sidecar process handles, or other runtime-only references.

## Suggested Tables

| Table | Purpose |
| --- | --- |
| `folders` | User-defined grouping for profiles |
| `profiles` | Profile metadata, status, and references to optional configuration |
| `proxies` | Saved network configuration metadata |
| `runtime_configs` | Browser/runtime policy settings at a product level |
| `app_settings` | Application preferences and defaults |

The exact schema depends on the product, but the relationship shape is stable.

## Relationship Shape

```mermaid
erDiagram
  FOLDERS ||--o{ PROFILES : contains
  PROXIES ||--o{ PROFILES : assigned_to
  RUNTIME_CONFIGS ||--o{ PROFILES : applied_to
  APP_SETTINGS ||--o{ RUNTIME_CONFIGS : defaults_for
```

## Profile Record

A profile record typically contains:

- Display name.
- Folder reference.
- Optional network configuration reference.
- Optional runtime configuration reference.
- Last known status.
- Creation and update timestamps.

Avoid mixing runtime handles into the profile record. A profile may be marked as `running` for UI continuity, but the source of truth for a live session is still the in-memory registry.

## Runtime Config Record

Runtime configuration should be modeled as policy-level data:

- Locale and language preferences.
- Window or screen preferences.
- Browser feature toggles.
- Product-level privacy options.
- Extra launch parameters that are safe to expose.

Sensitive implementation details should remain outside public documentation and should be hidden behind domain services in a real product.

## Database Location

In an Electron app, local data usually lives under the app user data directory:

```txt
userData/
  data/
    app.db
```

The app should create the directory on startup and run migrations before services begin handling requests.

## SQLite Pragmas

Common pragmas:

```txt
journal_mode = WAL
foreign_keys = ON
```

WAL improves local write behavior. Foreign keys help keep profile references consistent.

## Repository Pattern

Repositories keep SQL details away from services:

```txt
Session Orchestrator
  -> Profile Repository
  -> Runtime Config Repository
  -> Proxy Repository
```

Services should ask for domain data, not SQL rows. Repositories can map database rows to domain objects and normalize nullable fields.

## Startup Recovery

On startup, the app should assume no old runtime handle is alive.

Recommended recovery behavior:

1. Open the database.
2. Run migrations.
3. Normalize profiles that were previously marked as running.
4. Emit app status events for startup progress.
5. Allow the user to restart sessions explicitly.

This prevents stale UI state from pretending that old Electron windows or sidecars still exist.
