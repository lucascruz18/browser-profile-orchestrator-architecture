# Trade-offs

Architecture is a set of constraints. This document lists the practical trade-offs behind the browser profile orchestrator shape.

## Electron Main As Local Backend

Using the Electron main process as the local backend keeps deployment simple.

Benefits:

- One desktop app package.
- Direct access to Electron session and window APIs.
- No separate local server required for core behavior.
- Easy event forwarding to renderer windows.

Costs:

- Main process can become too large without clear modules.
- Long-running work can hurt responsiveness if not isolated.
- Service boundaries need discipline because everything is in one app.

Mitigation:

- Use controllers, services, repositories, adapters, and event boundaries.
- Move CPU-heavy or platform-specific work into native sidecars when justified.

## Typed IPC Contracts

Typed IPC makes process communication explicit.

Benefits:

- Safer refactors.
- Easier validation.
- Clear preload API.
- Better renderer developer experience.

Costs:

- More upfront structure.
- Shared contracts need versioning discipline.
- Over-modeling small features can slow iteration.

Mitigation:

- Centralize channel names and response envelopes.
- Keep contracts boring and stable.

## SQLite For Local State

SQLite is strong for local desktop metadata.

Benefits:

- Simple deployment.
- Fast local reads.
- Durable offline state.
- Mature migration story.
- Works well with repository boundaries.

Costs:

- Sync and multi-device behavior require separate design.
- Corruption and migration failures need recovery paths.
- Large analytical workloads may outgrow the local database.

Mitigation:

- Keep SQLite as local truth for desktop metadata.
- Treat server sync as a separate concern if the product needs it.

## In-Memory Process Registry

A registry makes active sessions easy to find and monitor.

Benefits:

- Fast lookup by profile ID.
- Clear ownership of runtime handles.
- Natural integration with resource monitoring.
- Prevents duplicate active sessions.

Costs:

- Registry is lost on app restart.
- Stale entries can happen if cleanup is inconsistent.
- It can become a hidden global if not wrapped carefully.

Mitigation:

- Keep registry API small.
- Make cleanup idempotent.
- Reconcile durable status at startup.

## Native Sidecars

Native sidecars are useful when a task does not belong in JavaScript or Electron.

Benefits:

- Better fit for platform-specific or network-heavy behavior.
- Independent crash boundaries.
- Smaller main-process responsibility.
- Language choice can match the subsystem.

Costs:

- Packaging and code signing complexity.
- Cross-platform build matrix.
- Process lifecycle handling.
- Logging, health checks, and readiness protocols.

Mitigation:

- Use a small, explicit readiness protocol.
- Keep sidecar responsibilities narrow.
- Own start, health, logs, and termination from main.

## Resource Monitoring

Resource monitoring helps users understand active sessions.

Benefits:

- Better operational visibility.
- Easier debugging.
- Enables UI indicators and limits.

Costs:

- OS metrics can be inconsistent across platforms.
- Sampling too often can create overhead.
- Process trees are not always simple.

Mitigation:

- Sample at a modest interval.
- Treat metrics as telemetry, not lifecycle truth.
- Fail softly when a metric cannot be read.

## What Could Be Improved

Future evolutions could include:

- A formal state machine library for session transitions.
- Contract tests between preload and main handlers.
- Structured event replay for debugging.
- A migration health screen.
- Better crash recovery for sidecars.
- A public runnable demo that keeps sensitive parts mocked.
