# Ktor OpenAPI generation and contract validation

Researched 2026-08-17 for [Research Ktor OpenAPI generation and contract validation](https://github.com/jornedesmedt/vibe-traders/issues/21).

## Conclusion

Adopt Ktor's official OpenAPI compiler extension and runtime APIs, together with Ktor Resources and `kotlinx.serialization`, as the authoritative way to describe the Operator API. This is now a first-party Ktor capability and directly recognizes Resources routes. Do not adopt a third-party annotation framework or maintain a separate handwritten OpenAPI document.

Use inference to remove routine duplication, but do not treat inference as proof that the contract is complete. Require explicit route metadata for stable error responses, authentication and permissions, examples, non-obvious headers, and any response that inference cannot determine. Generate the OpenAPI document from a booted test application in CI, validate and normalize it, compare it with the checked-in document, and run representative contract tests against real routes. The generated document is the client-development artifact; the running application remains the behavioral authority.

Ktor's OpenAPI tooling is still experimental in important places, notably the runtime `.describe {}` API. Pin a current Ktor version and isolate explicit-description helpers behind a small Operator API documentation seam so upgrades do not spread experimental APIs through every Core module.

## Why the official Ktor path fits

Ktor's [OpenAPI specification generation documentation](https://ktor.io/docs/openapi-spec-generation.html) says its compiler plugin analyzes the routing DSL, merges nested routes, and supports the Resources routing API. With code inference enabled, it recognizes common `call.receive<T>()` and `call.respond<T>()` patterns plus parameters and response headers. This preserves the project's preferred `@Resource` endpoint definitions instead of introducing a parallel route model.

The same tooling supports three layers of metadata, in increasing precedence:

1. compiler-derived routing and handler inference;
2. comment-based route metadata for fields such as descriptions, parameters, bodies, responses, security, deprecation, and external documentation;
3. runtime `.describe {}` metadata, which maps to OpenAPI Operation fields and can express parameters, bodies, responses, security, callbacks, and extensions.

Ktor generates JSON Schemas from `kotlinx.serialization` descriptors and supports `@JsonSchema` refinements or explicit schemas. Its [type-safe routing documentation](https://ktor.io/docs/server-resources.html) confirms that serializable `@Resource` types model paths and query parameters and support reverse routing.

The official [OpenAPI server plugin](https://ktor.io/docs/server-openapi.html) and Swagger UI integration can serve a document assembled from the live routing tree. This fits the decision to expose an optionally enabled interactive API page while retaining separate authorization and production-default controls.

## Completeness boundaries

Ktor explicitly says route-tree analysis alone cannot inspect request handling inside route lambdas. Code inference recognizes documented patterns, not arbitrary control flow. Therefore:

- standardize typed `call.receive<T>()` and `call.respond<T>()` usage at the Operator API boundary;
- describe every supported status code, typed error envelope, security requirement, and meaningful header explicitly;
- use route comments for stable prose and metadata where they are sufficient;
- use `.describe {}` only when comments and inference cannot express the contract, and wrap it because Ktor marks this API experimental;
- fail review or CI when a public route is absent from the generated document or lacks its required success, error, and security descriptions.

OpenAPI should describe the SSE endpoint as an authenticated `text/event-stream` response, but it is not the sole contract for the event stream. Ktor's official [server SSE documentation](https://ktor.io/docs/server-server-sent-events.html) shows that the plugin serializes typed values into an event's `data` field, while the [SSE API](https://api.ktor.io/ktor-sse/io.ktor.sse/-server-sent-event/index.html) defines separate `data`, `event`, `id`, `retry`, and comment fields. Keep versioned JSON Schemas and examples for the stable SSE envelope and each event payload beside the OpenAPI artifact, generated from or checked against the same `kotlinx.serialization` models.

## CI and checked-in artifact

Since Ktor 3.4, OpenAPI metadata is assembled at runtime; Ktor's [3.4 release notes](https://ktor.io/docs/whats-new-340.html) say the former `buildOpenApi` task was removed. A suitable pipeline is:

1. Start the complete Operator API using Ktor's `testApplication` harness.
2. Fetch or directly serialize the generated OpenAPI JSON from the routing tree.
3. Normalize unstable formatting and ordering.
4. Run an OpenAPI syntax and reference validator.
5. Compare the result with the checked-in `openapi.json`; fail with a useful diff unless the artifact was deliberately regenerated.
6. Exercise representative success and failure requests against the real application and assert status, headers, and serialized response shapes.
7. Compile generated client models as an additional consumer check where they are used.

This catches documentation drift but does not prove full runtime conformance. Ktor's [request-validation plugin](https://ktor.io/docs/server-request-validation.html) validates application-defined input rules; it is not an OpenAPI runtime validator. Contract tests remain necessary, particularly for polymorphic command lifecycle states, errors, authentication failures, pagination, conditional requests, and SSE setup/recovery behavior.

The concrete external OpenAPI validator should be selected during implementation against the exact OpenAPI version emitted by the pinned Ktor release. It is a build tool, not the source of the contract, so JetBrains provenance is less important than standards support, deterministic output, active maintenance, and ARM64/JVM compatibility.

## Kotlin client generation

Ktor owns server metadata generation, serving, Swagger UI, HTTP clients, and SSE support; it does not provide a documented first-party generator that turns its emitted OpenAPI document into all required Operator client SDKs. [OpenAPI Generator's Kotlin client documentation](https://openapi-generator.tech/docs/generators/kotlin/) labels its Kotlin client generator stable and offers JVM and multiplatform targets, but its published feature matrix includes meaningful gaps and currently lists old Ktor/Kotlinx Serialization versions for those templates.

Therefore, treat the checked-in OpenAPI document as the stable input to client development, but evaluate generated client code before making it architectural infrastructure. Initially prefer generated transport models only where their output compiles cleanly and respects the agreed unknown-field and unknown-event behavior. Keep generated transport models separate from Operator-client UI and domain models, and never generate the backend from OpenAPI: Ktor Resources plus the implementation remain the server source.

## Development guidance enabled

After the backend structure exists, its nearest `AGENTS.md` should require each Operator API route change to:

- use a typed Ktor Resource;
- use serializable request, response, and error transport types;
- document every public outcome and security requirement through the official Ktor OpenAPI mechanism;
- update and validate the checked-in OpenAPI/SSE artifacts;
- add or update a representative contract test.

This is short, repeated local guidance. Create a reusable skill only if implementing several endpoints reveals a longer workflow, recurring tool choreography, or judgment that cannot fit clearly in that file and build tasks.

## Decision enabled

Choose the official Ktor OpenAPI compiler/runtime stack, Ktor Resources, and `kotlinx.serialization`; generate the document from the real routing tree and guard it with a checked-in-artifact diff plus contract tests. Use explicit metadata for errors, security, examples, and inference gaps; keep SSE payload schemas beside OpenAPI; and treat client generation as a separately validated consumer rather than a premise of the server design.
