# Browser Profile Orchestrator Architecture

A sanitized architecture case study for building a desktop browser profile orchestrator with Electron, typed IPC, local persistence, session lifecycle control, process registries, resource monitoring, and optional native sidecars.

This repository does not contain product code. It documents the engineering shape of a system that coordinates isolated browser profiles from a desktop application while keeping privileged operations out of the renderer.

## Why This Exists

Desktop browser orchestration becomes hard when the app needs to manage multiple independent profiles, persistent sessions, runtime configuration, local storage, native process coordination, and real-time UI status.

The useful public lesson is not the private implementation. The useful lesson is the system boundary:

```txt
Renderer UI -> Preload API -> Typed IPC -> Main-process services -> Electron/browser/runtime resources
```

That boundary lets a team build a feature-rich desktop product without turning the renderer into a privileged backend.

## What This Covers

- Electron main, preload, and renderer responsibilities.
- Typed IPC contracts and validation boundaries.
- Session lifecycle orchestration for browser profiles.
- Local SQLite storage model for profile metadata and runtime configuration.
- In-memory process registry for active sessions.
- Resource monitoring from OS process information.
- High-level native sidecar orchestration.
- Security scope, exclusions, and trade-offs.

## What This Does Not Include

- No private product source code.
- No real customer data, logs, credentials, or endpoints.
- No implementation details for sensitive browser identity, proxy, licensing, updater, or authentication systems.
- No bypass logic, evasion logic, or vendor-specific runtime rules.
- No binaries or production configuration.

## Repository Map

```txt
.
├── docs/
│   ├── architecture.md
│   ├── ipc-boundaries.md
│   ├── session-lifecycle.md
│   ├── storage-model.md
│   ├── security-scope.md
│   └── trade-offs.md
└── diagrams/
    ├── session-lifecycle.mmd
    └── system-overview.mmd
```

## Recommended Reading Order

1. [Architecture](docs/architecture.md)
2. [IPC Boundaries](docs/ipc-boundaries.md)
3. [Session Lifecycle](docs/session-lifecycle.md)
4. [Storage Model](docs/storage-model.md)
5. [Security Scope](docs/security-scope.md)
6. [Trade-offs](docs/trade-offs.md)

## Core Idea

The main process acts as the local application backend. It owns filesystem access, database access, browser session configuration, OS process inspection, native sidecar lifecycle, and Electron window management.

The renderer acts as a UI client. It sends intent through a narrow preload API and receives typed events about session state, resource usage, and domain updates.

The preload layer is the public contract between both worlds.

## Reference Architecture

```mermaid
flowchart LR
  UI["Renderer UI<br/>React, state, views"] --> Preload["Preload API<br/>narrow typed surface"]
  Preload --> IPC["IPC Router<br/>channels, validation, envelopes"]
  IPC --> Controllers["Controllers<br/>request orchestration"]
  Controllers --> Services["Domain Services<br/>session, profile, settings"]
  Services --> Repos["Repositories<br/>SQLite access"]
  Services --> Electron["Electron Runtime<br/>sessions, windows, web contents"]
  Services --> Registry["Process Registry<br/>active sessions"]
  Services --> Sidecar["Native Sidecar<br/>optional local process"]
  Services --> Events["Event Bus<br/>domain status updates"]
  Events --> Preload
```

## Design Principles

- Keep privileged capabilities in the main process.
- Treat IPC as an API surface, not as random message passing.
- Validate renderer input at the process boundary.
- Store durable metadata in SQLite; store runtime handles in memory.
- Make session state observable through events.
- Make cleanup explicit and idempotent.
- Document what is intentionally omitted from public examples.

## Status

This is a documentation-first case study. It is intended for architecture review, portfolio signaling, and knowledge sharing.
