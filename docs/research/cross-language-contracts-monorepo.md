# Cross-language contracts and monorepo tooling

## Decision summary

Use a versioned HTTP/JSON API described by **OpenAPI 3.1** as the first-party
client contract. Use ordinary request/response resources for queries and
commands, and **Server-Sent Events (SSE)** for best-effort server-to-client
notifications. Notifications tell a client that locally cached state changed;
the HTTP API remains authoritative and supports reconnection/resynchronization.

Keep the OpenAPI document in the repository and generate (or validate) clients
for TypeScript, Kotlin Multiplatform, and Rust in CI. Begin with OpenAPI as the
source of truth. Consider authoring it in TypeSpec only after a small codegen
spike proves that the extra compiler layer improves readability without losing
needed OpenAPI details.

Use each ecosystem's native workspace/build system—pnpm workspace for web,
Gradle multi-project build for KMP, and one Cargo workspace for Rust CLI/TUI
(and the backend if it is Rust)—with a small root command layer (`just` or
equivalent scripts) for `bootstrap`, `generate`, `check`, `test`, and `build`.
Do not adopt Bazel, Nx, or another repository-wide build graph initially.

For CLI automation, make human-readable text the default and provide
`--output json` with a documented, versioned JSON envelope. Reserve CSV for
explicit tabular exports. Send diagnostics to stderr, data to stdout, disable
colour when stdout is not a terminal, and give failures stable non-zero exit
codes.

## Why OpenAPI is the best initial contract

OpenAPI is a language-neutral description of HTTP APIs, designed for discovery
by humans and tooling. Version 3.1 aligns its Schema Object with the JSON Schema
2020-12 vocabulary, which makes JSON validation and schema reuse substantially
less surprising than in OpenAPI 3.0. The format naturally describes the
backend's resource queries and explicit commands, works through browsers and
ordinary reverse proxies, and remains inspectable with curl and developer
tools. [OpenAPI 3.1 specification](https://spec.openapis.org/oas/v3.1.0.html)

OpenAPI Generator provides a stable Kotlin client generator with multiple HTTP
libraries and a Rust client generator, while TypeScript has several generator
choices. Generator feature matrices are not identical: nullability, unions,
dates, authentication hooks, and KMP targets must be tested against the actual
schema. Therefore generated code is a build artifact, never hand-edited, and a
small contract fixture should compile in all three clients in CI.
[Kotlin generator](https://openapi-generator.tech/docs/generators/kotlin/)
[Rust generator](https://openapi-generator.tech/docs/generators/rust/)
[TypeScript Fetch generator](https://openapi-generator.tech/docs/generators/typescript-fetch/)

OpenAPI does not by itself provide a mature, portable streaming RPC model for
this client set. SSE is a separate, simple HTTP event stream supported by the
browser `EventSource` API. It is one-way, which matches dashboard invalidation
and progress notifications; commands continue over authenticated HTTP.
[HTML Living Standard: server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html)

Recommended compatibility rules:

- Put the public contract under an explicit major namespace such as `/api/v1`.
- Prefer additive optional fields and endpoints. Do not change field meaning or
  reuse enum values silently.
- Give every operation a stable `operationId`; lint the schema and compare it
  with the main branch in CI using an OpenAPI breaking-change checker.
- Model commands explicitly rather than mirroring SpaceTraders endpoints. This
  keeps credentials, scheduling, rate limits, retries, and audit behaviour
  behind the backend boundary.
- Treat SSE events as hints with IDs and a resumable cursor where practical.
  On a missed cursor or incompatible event version, refetch authoritative state.

## Alternatives considered

### Protobuf, gRPC, and Connect

Protobuf has the strongest binary compatibility discipline in the set. Unknown
fields survive binary parsing, additive fields are generally safe, and removed
field numbers and names can be reserved. Buf adds schema linting, generation,
and mechanical breaking-change checks suitable for CI.
[Proto3 evolution rules](https://protobuf.dev/programming-guides/proto3/#updating)
[Buf breaking-change detection](https://buf.build/docs/breaking/)

Connect makes Protobuf services callable from browsers over HTTP and supports
unary and streaming transports in its web tooling. It is compelling when a
team needs high-volume binary RPC, strict generated service interfaces, or
bidirectional streaming. [Connect protocol](https://connectrpc.com/docs/protocol/)
[Connect-Web](https://connectrpc.com/docs/web/getting-started/)

It is not the best baseline here. The system is a small self-hosted product,
most calls are coarse game commands/queries, JSON is valuable for diagnostics
and CLI use, and first-class support across browser, Rust, and *Kotlin
Multiplatform* is less uniform than plain HTTP. gRPC-Web also cannot expose the
full native gRPC transport model directly in browsers. Selecting it would make
transport libraries and generated runtime types part of every client before
the workload demonstrates that benefit. Reconsider it for a future internal
high-throughput boundary, not the initial public client API.

### GraphQL

GraphQL provides a strongly typed, introspectable schema and lets a client ask
for selected fields. Its specification defines queries and mutations; the
subscription operation is stateful and its transport is deliberately outside
the core execution model. [GraphQL specification](https://spec.graphql.org/)

It fits flexible, graph-shaped read views, including a galaxy, but adds query
cost controls, caching complexity, resolver/data-loader design, and another
model beside explicit automation commands. The clients do not yet have enough
independent read-shape pressure to justify it. A purpose-built REST projection
can return the galaxy graph. GraphQL can be reconsidered if real dashboards
later suffer persistent over-fetching or endpoint proliferation.

### TypeSpec and JSON Schema

TypeSpec is an API-description language whose standard emitters include
OpenAPI, JSON Schema, and Protobuf. Its OpenAPI emitter supports 3.0 and 3.1 and
maps reusable models, unions, validation constraints, authentication, and
operations to OpenAPI. It can make a large hand-written YAML contract easier to
maintain. [TypeSpec emitters](https://typespec.io/docs/extending-typespec/emitters-basics/)
[OpenAPI emitter](https://typespec.io/docs/emitters/openapi3/reference/)

It is an authoring layer, not a client transport or a replacement for testing
generated clients. It also introduces Node tooling and another abstraction
whose emitted details sometimes need tuning. Adopt it only after the OpenAPI
contract becomes cumbersome and a spike verifies stable output.

JSON Schema is useful for validating configuration, structured CLI envelopes,
automation parameters, and event payload fixtures. It describes data, not HTTP
operations, authentication, or streaming, so it complements OpenAPI rather
than replacing it. OpenAPI 3.1 already uses the JSON Schema 2020-12 vocabulary.
[JSON Schema 2020-12](https://json-schema.org/draft/2020-12)

## Live-update contract

Expose a small SSE feed scoped by the authenticated Operator/selected agent.
Events should contain an event ID, event type, schema version, occurrence time,
agent/epoch identifiers, and either a compact payload or identifiers to refetch.
Useful categories include state changed, automation execution changed, command
completed, and collection health changed. Heartbeats keep intermediaries from
silently timing out. Clients may pause consuming/rendering the stream without
altering backend SpaceTraders polling.

SSE is intentionally not durable automation delivery. Durable work and audit
records live in the database; reconnecting clients query them. If experience
later requires bidirectional low-latency messages, reassess WebSocket or
Connect streaming with measured requirements.

## Repository and generation workflow

The repository is polyglot but small enough that one universal build system
would cost more than it saves. Cargo workspaces share a lockfile, output
directory, dependency declarations, and commands across Rust packages.
[Cargo workspaces](https://doc.rust-lang.org/cargo/reference/workspaces.html)
Gradle multi-project builds keep KMP modules logically isolated while sharing
build logic and ordering project dependencies.
[Gradle multi-project builds](https://docs.gradle.org/current/userguide/multi_project_builds.html)
pnpm workspaces provide one JavaScript dependency graph and a workspace
protocol for local packages. [pnpm workspaces](https://pnpm.io/workspaces)

Suggested top-level boundaries (names are illustrative, not a final layout):

```text
apps/        backend, web, mobile, cli, tui
contracts/   versioned OpenAPI source, examples, compatibility fixtures
crates/      Rust libraries shared by CLI/TUI/backend where applicable
docs/        architecture and research
tools/       thin generation and CI scripts
```

The root command layer should only orchestrate native tools and expose a small,
memorable interface. Pin tool versions, commit all source schemas and lockfiles,
and either commit generated clients or reproduce them exactly in CI; decide
that policy during implementation based on generator stability. A CI contract
job should lint, detect incompatible changes, regenerate into a clean tree,
compile every generated client, and run request/response fixture tests.

This workflow is agent-friendly because the canonical contract and commands
are local, deterministic, and discoverable. Keep root commands documented in
`README.md`, make checks independently runnable, avoid hidden network work, and
ensure generated-file headers point back to the source and generation command.

Nx/Turborepo can add affected-task calculation and remote caching, while Bazel
can provide a hermetic multi-language graph. Those benefits become material at
larger scale; initially they add configuration, plugins, and a second model over
Cargo, Gradle, and pnpm. Add a repository-wide graph only after CI duration or
cross-project dependency mistakes become observed problems.

## Questions to validate during implementation

1. Spike the chosen OpenAPI generator/version against representative sealed
   unions, nullable values, timestamps, pagination, errors, and authentication
   for browser TypeScript, KMP Android, and Rust.
2. Decide whether the backend framework emits OpenAPI reliably or whether the
   checked-in contract should drive server validation. Avoid two competing
   sources of truth.
3. Select and pin an OpenAPI linter and breaking-change checker after testing
   its OpenAPI 3.1 coverage.
4. Test SSE authentication, reconnect behaviour, reverse-proxy buffering, and
   Android lifecycle handling in a thin vertical slice.
5. Choose `just` versus equally thin repository scripts based on contributor
   installation friction; do not let the root runner absorb language-specific
   build logic.

