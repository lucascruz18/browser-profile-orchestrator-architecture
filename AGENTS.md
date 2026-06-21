# Repository Instructions

This repository is a sanitized public architecture case study.

## Safety Rules

- Do not copy private product source code into this repository.
- Do not add real logs, credentials, customer data, tokens, secrets, endpoint URLs, screenshots, binaries, or production configuration.
- Keep all examples fictional and implementation-agnostic.
- Sensitive systems may be described at the boundary level only.
- Prefer diagrams, tables, and architecture notes over runnable code.

## Writing Rules

- Use English for public-facing docs.
- Keep the docs concrete, but avoid product-specific internals.
- When adding a new document, state both what is in scope and what is out of scope.
- Use Mermaid diagrams when a flow is easier to understand visually.

## Quality Gate

Before publishing changes:

- Search for sensitive words such as `token`, `secret`, `password`, `credential`, `.env`, `private`, `customer`, and internal endpoint names.
- Confirm examples are fictional.
- Confirm docs do not reveal sensitive implementation details.
- Run a whitespace check with `git diff --check`.
