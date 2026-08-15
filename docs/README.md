# Project documentation

This directory holds durable context about the project: what it is, how it is
designed, and why significant choices were made.

The project is still exploratory. Documents should distinguish settled
decisions from proposals and open questions.

## Contents

- [`architecture/`](architecture/README.md) describes the system and its
  intended boundaries as they become established.
- [`decisions/`](decisions/README.md) records significant decisions and their
  rationale.

## Project-specific documentation

Documentation that applies to one application or package should live beside
that project, for example:

```text
apps/server/docs/
apps/web/docs/
packages/contracts/docs/
```

The root `docs/` directory is for material that spans components or explains the
project as a whole. A component's own `docs/` directory is for its local design,
development, operation, and integration details. Component-level documentation
may link back here instead of duplicating shared context.

Create a project documentation directory when the project exists and has
something useful to document; empty placeholders are not required.

Add new sections only when the project has information that needs a durable
home. This index should remain a concise map to the documentation.
