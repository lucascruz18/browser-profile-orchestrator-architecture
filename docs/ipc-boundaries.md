# IPC Boundaries

IPC is the public API between the renderer and the local backend running inside Electron main.

Treating IPC as an API surface makes the app easier to reason about, test, and secure.

## Boundary Goals

- The renderer sends intent, not implementation instructions.
- The main process validates every payload.
- Every response uses a predictable envelope.
- Channels are centralized and named consistently.
- Event subscriptions are explicit and typed.
- Privileged capabilities stay behind preload.

## Contract Shape

A practical IPC contract contains:

- Channel constants.
- Request payload types.
- Response envelope types.
- Domain event names.
- Renderer-facing preload API shape.

Example shape:

```txt
contracts/
  channels
  request types
  response envelope
  event names
  renderer API interface
```

The important detail is not the file layout. The important detail is that both sides share the same contract vocabulary.

## Request Flow

```mermaid
sequenceDiagram
  participant UI as Renderer UI
  participant API as Preload API
  participant IPC as IPC Router
  participant Ctrl as Controller
  participant Service as Domain Service

  UI->>API: startProfile(profileId)
  API->>IPC: invoke(channel, payload)
  IPC->>IPC: validate payload
  IPC->>Ctrl: route request
  Ctrl->>Service: call use case
  Service-->>Ctrl: result
  Ctrl-->>IPC: response envelope
  IPC-->>API: success or error
  API-->>UI: typed result
```

## Response Envelope

Use a small, consistent envelope:

```txt
success:
  ok: true
  data: ...

failure:
  ok: false
  error:
    code
    message
    details?
```

This avoids one-off error handling across UI screens.

## Validation

Validate every renderer payload at the IPC boundary. Validation should happen before the request reaches domain services.

Common validations:

- Required IDs are present and well-formed.
- String lengths are bounded.
- Enum values are known.
- Optional fields are normalized.
- Unsupported fields are rejected or ignored deliberately.

The service layer can still enforce deeper business rules, but malformed renderer input should not reach it.

## Event Forwarding

Long-running operations should publish events:

- Session started.
- Session stopped.
- Session failed.
- Resource usage changed.
- Profile metadata changed.
- App startup status changed.

The renderer subscribes through preload and updates its store when events arrive.

```txt
main event bus -> preload onEvent -> renderer store -> UI
```

## Security Posture

Recommended Electron settings:

- Enable context isolation.
- Disable Node integration in renderer windows.
- Expose only a narrow preload API.
- Avoid forwarding arbitrary IPC channel names from renderer input.
- Avoid exposing raw filesystem, process, or database helpers.
- Keep browser session mutation in main.

## Anti-Pattern

Avoid this:

```txt
renderer -> ipc("run-any-command", arbitraryPayload)
```

Prefer this:

```txt
renderer -> api.sessions.start(profileId)
```

The second version is easier to validate, audit, and document.
