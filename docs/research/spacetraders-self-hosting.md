# SpaceTraders self-hosting and local test support

Research date: 2026-08-18

## Conclusion

The official SpaceTraders game server is **not currently published or
documented as open-source, self-hostable software**. Vibe Traders should treat
`https://api.spacetraders.io/v2` as the only supported game world unless
SpaceTraders publishes a new offering.

This conclusion is deliberately narrower than saying that no private server
source exists. The public evidence establishes that no official server source,
binary, container image, or self-hosting instructions are offered:

- The official OpenAPI contract declares one server, the hosted v2 endpoint,
  and no local or sandbox server. Its metadata also says `No Permission`, so a
  publicly readable API specification should not be mistaken for an
  open-source server license ([official OpenAPI source](https://github.com/SpaceTradersAPI/api-docs/blob/45fbb04130aca3fa0bd9a634ab77b35fa6c468ab/reference/SpaceTraders.json)).
- The official roadmap still lists private game worlds on separate servers as
  future work. It does not describe those worlds as user-hosted
  ([official roadmap](https://github.com/SpaceTradersAPI/api-docs/blob/45fbb04130aca3fa0bd9a634ab77b35fa6c468ab/README.md#L31-L42)).
- The official GitHub organization publishes API documentation, two generated
  client SDKs, project lists, and an issues repository, but no game-server
  repository ([official repositories](https://github.com/orgs/SpaceTradersAPI/repositories)).

Consequently, a hypothetical self-hosted SpaceTraders world is not a present
reason for Vibe Traders to support multiple SpaceTraders accounts or upstream
worlds. The current design can make account import an initial-setup operation
and enforce one SpaceTraders account per Vibe Traders installation. A future
official private-world product should be evaluated on its actual identity,
account, reset, and hosting contracts before changing that model.

## Official facilities that are available

### OpenAPI contract and schemas

SpaceTraders publishes an OpenAPI 3 contract in its official documentation
repository. The repository separates much of the model schema into JSON files,
and the documentation site provides a bundled document with references
resolved. The official API guide explains how to download that bundled
document and generate a client in many languages with OpenAPI Generator
([OpenAPI guide](https://docs.spacetraders.io/api-guide/open-api-spec),
[schema repository](https://github.com/SpaceTradersAPI/api-docs/tree/45fbb04130aca3fa0bd9a634ab77b35fa6c468ab/models)).

This is useful for request/response serialization, schema validation, generated
test data, and contract-shaped HTTP stubs. It is not a simulation of the game:
an OpenAPI mock cannot reproduce state transitions, cooldowns, market changes,
server resets, or interactions with other agents without project-owned
behavior layered on top.

### Interactive documentation and live quickstart

The official documentation can issue example requests from the browser, and
the quickstart walks through requests against the hosted service
([interactive OpenAPI documentation](https://docs.spacetraders.io/openapi),
[quickstart](https://docs.spacetraders.io/quickstart/new-game)). This is a live
API exploration facility, not an isolated test environment: it requires real
credentials for protected operations and acts on the shared game world.

### Generated SDKs

The official organization contains generated
[TypeScript](https://github.com/SpaceTradersAPI/se-typescript-sdk) and
[Unity/C#](https://github.com/SpaceTradersAPI/se-unity-sdk) SDK repositories.
Their generated clients permit overriding the server URL, which can be useful
when pointing a client at a project-owned stub. Both repositories' READMEs say
the SDKs are generated and not yet ready for production use; neither is an
official local game server or test harness.

There is no official Kotlin SDK in the organization. The documented path for
other languages is generation from the OpenAPI contract, so Kotlin generation
is possible through the general tooling described by the API guide rather than
through a SpaceTraders-maintained Kotlin library.

### What was not found

An audit of the official documentation, its source tree, and all public
repositories in the SpaceTraders GitHub organization found no official:

- local server or self-host distribution;
- sandbox or separate test API endpoint;
- stateful game simulator;
- mock server package;
- fixture corpus or testing guide.

Absence claims can become stale. The roadmap and organization repository list
are the quickest sources to recheck if SpaceTraders announces private worlds or
new testing support.

## Implications for Vibe Traders testing

Vibe Traders should own a narrow upstream test seam rather than model a second
game world in its product domain:

1. Make the SpaceTraders base URL or HTTP transport replaceable in test
   composition, while production configuration permits only the official host
   by default.
2. Use deterministic project-owned HTTP stubs for application tests. Validate
   fixture bodies against a pinned revision of the official OpenAPI contract.
3. Add explicit stateful fakes only for game behaviors a test needs; do not
   present them as a faithful SpaceTraders server.
4. Keep live-API checks opt-in and minimal because they consume real
   credentials, mutate shared-world state, and are sensitive to resets and
   changing game data.
5. Revisit the specification's `No Permission` metadata before redistributing
   a copied specification or generated SDK as part of a release.

These recommendations are project inferences from the official facilities
above, not testing guidance published by SpaceTraders.
