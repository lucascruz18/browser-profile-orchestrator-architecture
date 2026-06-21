# Security Scope

This repository is intentionally scoped to public architecture knowledge.

It does not publish private source code, production configuration, credentials, runtime rules, or sensitive implementation details.

## Publicly Safe Topics

The following topics are safe to describe at an architecture level:

- Electron process separation.
- Context isolation and preload boundaries.
- IPC contract design.
- Input validation at process boundaries.
- Local SQLite persistence.
- In-memory runtime registries.
- Session lifecycle state machines.
- High-level sidecar start and stop behavior.
- Resource monitoring as UI telemetry.

## Intentionally Excluded

The following topics are out of scope:

- Private product source code.
- Authentication and licensing implementation.
- Updater implementation.
- Production endpoints.
- Credentials, tokens, secrets, or `.env` files.
- Real user data, customer data, logs, screenshots, or analytics.
- Browser identity internals.
- Proxy internals.
- TLS interception details.
- Evasion, bypass, or abuse-enabling techniques.
- Vendor-specific runtime rules.

## Electron Security Baseline

Recommended baseline:

- `contextIsolation: true`
- `nodeIntegration: false`
- No remote module exposure.
- Narrow preload API.
- No arbitrary IPC channel forwarding.
- Payload validation before domain service calls.
- Main process owns filesystem, database, browser session, OS process, and sidecar access.

## Public Documentation Boundary

A good public case study says:

```txt
The orchestrator can start an optional local sidecar and wait for readiness.
```

It should not say:

```txt
Here is the production sidecar protocol, certificate behavior, network routing,
vendor-specific runtime configuration, and exact failure handling.
```

The first statement teaches architecture. The second statement exposes implementation.

## Data Hygiene Checklist

Before publishing:

- Search for `token`, `secret`, `password`, `credential`, `.env`, `private`, and `customer`.
- Search for real endpoint domains and internal product names.
- Confirm all examples are fictional.
- Confirm diagrams use generic labels.
- Confirm no binaries or generated private artifacts are included.
- Confirm no stack traces or logs expose local usernames, paths, or service URLs.

## Threat Model For The Boundary

The main risk in Electron apps is accidentally granting renderer code broad local power.

The architecture reduces that risk by:

- Keeping privileged operations in main.
- Exposing explicit API methods instead of generic bridges.
- Validating inputs before use.
- Publishing events through controlled channels.
- Avoiding direct renderer access to Node, SQLite, or OS process APIs.

This does not make the application automatically secure. It creates a defensible boundary that can be reviewed.
