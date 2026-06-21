# Session Lifecycle

This document describes a high-level lifecycle for starting and stopping isolated browser profile sessions.

It intentionally omits private implementation details for browser identity, proxy behavior, authentication, licensing, and production policy.

## Lifecycle States

A minimal state model:

```txt
idle -> starting -> running -> stopping -> idle
                 \-> error
```

State transitions should be explicit, observable, and reversible where possible.

## Start Flow

```mermaid
sequenceDiagram
  participant UI as Renderer
  participant IPC as IPC Controller
  participant Orch as Session Orchestrator
  participant DB as Repositories
  participant Runtime as Electron Runtime
  participant Registry as Process Registry
  participant Events as Event Bus

  UI->>IPC: start profile
  IPC->>Orch: start(profileId)
  Orch->>Registry: reject duplicate active session
  Orch->>DB: load profile, runtime config, network metadata
  Orch->>Runtime: create persistent session partition
  Orch->>Runtime: reset mutable session state
  Orch->>Runtime: apply allowed runtime configuration
  Orch->>Runtime: create browser window and web contents
  Orch->>Registry: register active session
  Orch->>Events: emit running state
  Orch-->>IPC: return session summary
  IPC-->>UI: success
```

## Start Responsibilities

The orchestrator coordinates these steps:

1. Check whether the profile already has an active session.
2. Load durable profile metadata and runtime configuration.
3. Create or reuse a persistent browser session partition for that profile.
4. Clear mutable session state that should not leak across starts.
5. Apply safe runtime configuration through Electron APIs.
6. Optionally start a local native sidecar at a boundary level.
7. Create the browser window or embedded web contents.
8. Register runtime handles in memory.
9. Emit state changes and resource events.
10. Update durable status fields if needed.

The app should treat each step as a cleanup boundary. If a later step fails, earlier runtime resources should be released.

## Persistent Partitions

Electron session partitions allow profile data to be isolated:

```txt
persist:profile_a
persist:profile_b
persist:profile_c
```

The exact partition naming scheme is an implementation detail, but it should be deterministic and scoped to a profile identifier.

## Process Registry

The process registry is an in-memory index of active sessions.

It stores runtime-only handles:

- Profile ID.
- Window or web contents references.
- Current lifecycle state.
- Start time.
- Optional local sidecar handle.
- Cleanup metadata.

The registry should not replace the database. It represents what is alive right now.

## Stop Flow

```mermaid
sequenceDiagram
  participant UI as Renderer
  participant IPC as IPC Controller
  participant Orch as Session Orchestrator
  participant Runtime as Electron Runtime
  participant Sidecar as Native Sidecar
  participant Registry as Process Registry
  participant Events as Event Bus

  UI->>IPC: stop profile
  IPC->>Orch: stop(profileId)
  Orch->>Registry: find active session
  Orch->>Events: emit stopping state
  Orch->>Runtime: remove runtime hooks
  Orch->>Sidecar: terminate if active
  Orch->>Runtime: close window and web contents
  Orch->>Registry: unregister session
  Orch->>Events: emit idle state
  Orch-->>IPC: return stopped
```

## Cleanup Rules

Cleanup should be explicit:

- Remove event listeners.
- Remove request/header hooks.
- Stop local sidecars.
- Close windows and web contents.
- Clear registry entries.
- Mark durable profile status as idle or error.
- Emit final state.

Cleanup should also be idempotent. A close button, a stop command, and an error path may all converge on the same cleanup code.

## Resource Monitoring

Resource monitoring should read active sessions from the registry and inspect the associated OS processes.

Typical event:

```txt
resource:update
  profileId
  cpuPercent
  memoryBytes
  sampledAt
```

The renderer should display this data as status, not as an authority for session lifecycle.
