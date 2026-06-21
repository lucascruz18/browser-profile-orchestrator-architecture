# Architecture

This document describes a desktop architecture for orchestrating browser profiles without exposing privileged capabilities to the renderer.

## Problem

A browser profile orchestrator needs to coordinate several kinds of state at the same time:

- Durable profile metadata.
- Runtime profile configuration.
- Browser session partitions.
- Open windows and embedded web contents.
- Optional native sidecar processes.
- Resource usage and session status events.
- User-facing UI state.

The design challenge is to keep that complexity organized without letting UI code become the system backend.

## Process Split

| Layer | Responsibility | Should Not Own |
| --- | --- | --- |
| Renderer | Views, forms, tables, local UI state, optimistic feedback | Filesystem, database, OS processes, browser session mutation |
| Preload | Narrow API exposed through context isolation | Business logic, persistence, broad Node access |
| IPC Router | Channel registration, validation, response envelope | Domain decisions |
| Controllers | Request-level orchestration and mapping | Durable state rules |
| Services | Domain behavior and lifecycle coordination | UI rendering |
| Repositories | SQLite reads and writes | Electron windows or runtime handles |
| Runtime Adapters | Electron sessions, windows, OS metrics, sidecars | Product workflow policy |

## System View

```mermaid
flowchart TD
  Renderer["Renderer<br/>React UI and client state"] --> Preload["Preload<br/>context-isolated API"]
  Preload --> Router["IPC Router<br/>channels and validation"]
  Router --> Controllers["IPC Controllers"]
  Controllers --> ProfileService["Profile Service"]
  Controllers --> SessionService["Session Orchestrator"]
  Controllers --> SettingsService["Settings Service"]
  ProfileService --> ProfileRepo["Profile Repository"]
  SettingsService --> SettingsRepo["Settings Repository"]
  SessionService --> ProfileRepo
  SessionService --> RuntimeRepo["Runtime Config Repository"]
  SessionService --> Registry["Process Registry"]
  SessionService --> BrowserRuntime["Electron Browser Runtime"]
  SessionService --> SidecarRuntime["Native Sidecar Runtime"]
  ResourceMonitor["Resource Monitor"] --> Registry
  ResourceMonitor --> EventBus["Event Bus"]
  SessionService --> EventBus
  EventBus --> Preload
```

## Main Process As Local Backend

The main process owns privileged operations:

- Opening and closing Electron windows.
- Creating persistent browser session partitions.
- Applying runtime configuration to a session.
- Reading and writing the local database.
- Starting and stopping native sidecars.
- Inspecting OS process metrics.
- Publishing domain events to the renderer.

This mirrors a backend service boundary, even though everything runs locally.

## Renderer As Client

The renderer should behave like a frontend client:

- Render profile lists, status, forms, and browser controls.
- Call methods exposed by preload.
- Subscribe to domain events.
- Keep local UI state separate from durable state.
- Avoid direct filesystem, database, process, or Node access.

This keeps UI code testable and reduces the blast radius of renderer bugs.

## Domain Modules

A practical modular split:

| Module | Owns |
| --- | --- |
| Profiles | Profile metadata, folder assignment, status fields |
| Runtime Configs | User agent, locale, screen, privacy and browser-related settings at a policy level |
| Proxies | Saved network configuration metadata and credential references |
| Sessions | Start, stop, lifecycle transitions, cleanup, runtime registration |
| Resources | CPU and memory reporting for active sessions |
| Settings | Application-wide preferences |
| Bootstrap | Startup gates, environment readiness, app health |

The public architecture keeps sensitive implementation details out of these modules and focuses on boundaries.

## Durable State Vs Runtime State

Durable state belongs in SQLite:

- Profiles.
- Folders.
- Saved proxy metadata.
- Runtime configuration.
- Settings.
- Last known profile status.

Runtime state belongs in memory:

- Window handles.
- Web contents references.
- Active sidecar process handles.
- Current lifecycle state machine.
- Start timestamps.
- Cleanup hooks.

Persisting runtime handles is not useful. The app should reconstruct active state at startup from durable metadata and treat old runtime handles as gone.

## Event Flow

State changes should be emitted from the main process through an event bus and forwarded through preload:

```txt
service transition -> event bus -> preload subscription -> renderer store -> UI update
```

This makes long-running lifecycle changes observable without polling every screen.
