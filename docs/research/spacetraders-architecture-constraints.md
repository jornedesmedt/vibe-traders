# SpaceTraders architecture constraints

Research date: 2026-08-16

This note answers the read-only research question in “Research SpaceTraders
constraints that shape the architecture.” It uses SpaceTraders' official v2.3.0
OpenAPI document, official documentation, and two unauthenticated `GET` requests
to the status and error-code endpoints. It did not register an agent or call any
state-changing endpoint.

## Conclusions

### Authentication and multiple agents

- Most agent-owned resources and every fleet mutation require an agent JWT bearer
  token. The token authorizes requests on behalf of its agent and is valid only
  for a specific reset. Registration instead requires an account token and
  returns a distinct agent token. The backend therefore needs separate account
  and agent credential concepts, and one encrypted credential record per locally
  managed agent—not one global SpaceTraders token.
- Agent tokens are high-value secrets: the official documentation says a holder
  can act as the agent until the reset. Do not expose them through ordinary client
  APIs, logs, reports, or generated command output.
- The current registration endpoint creates an agent tied to an account. Local
  “register agent” support should be modeled as an explicit, audited mutation and
  should not be conflated with importing an existing agent token.

Sources: [authorization guide](https://docs.spacetraders.io/api-guide/authorization),
[OpenAPI reference](https://docs.spacetraders.io/openapi).

### Galaxy and exploration visibility

- The high-level galaxy is public. `GET /systems`, individual systems, waypoint
  lists, and individual waypoints allow optional authentication. Systems expose
  galactic x/y coordinates, and the official guide explicitly recommends plotting
  all systems as a graph. The galaxy map does **not** need ships to discover the
  existence or coordinates of every system.
- Exploration still affects detail. An uncharted waypoint returns an `UNCHARTED`
  trait instead of its real traits. A submitted chart makes a system or waypoint
  visible to other agents. The map should distinguish public topology from
  charted/discovered metadata rather than adopt an all-or-nothing “known node”
  model.
- Economic and shipyard detail is location-gated. A market exposes its import,
  export, and exchange categories generally, but prices, trade-good detail, and
  recent transactions require a ship at that waypoint. Shipyard purchase detail
  is similarly hidden unless a ship is present. Historical observations therefore
  need `observed_at`, observing agent/ship (provenance), and completeness/freshness;
  absence of a gated field is not evidence that the thing does not exist.
- The API separates galactic system coordinates from waypoint coordinates local
  to a system, naturally supporting a galaxy-level graph plus system-level views.

Sources: [systems and waypoints](https://docs.spacetraders.io/game-concepts/systems-waypoints),
[markets](https://docs.spacetraders.io/game-concepts/markets),
[ship purchase and visibility](https://docs.spacetraders.io/quickstart/purchase-ship),
[OpenAPI reference](https://docs.spacetraders.io/openapi).

### Pagination and collection cost

- Collection endpoints use page-based pagination with a default of 10 and a
  maximum of 20 items per request. This applies to systems, waypoints, agents,
  factions, contracts, ships, and local factions in the v2.3.0 specification.
- On 2026-08-16, the public status endpoint reported 6,962 systems and 202,462
  waypoints. At the maximum page size, a complete fresh crawl would require about
  349 system-list requests plus more than 10,000 waypoint-list requests. Full
  recrawls must not be the normal polling strategy. Cache reset-static topology,
  fetch detail on demand or by bounded background jobs, and checkpoint paginated
  crawls.

Sources: [OpenAPI JSON](https://api.spacetraders.io/v2/documentation/json),
[status endpoint](https://api.spacetraders.io/v2).

### Rate limits and upstream scheduling

- Official limits are currently 2 requests/second by IP and 2 requests/second by
  account, each with a burst allowance of 30 requests over 60 seconds. A `429`
  from the application exposes `Retry-After` and `X-RateLimit-*` headers. Cloud
  infrastructure may also emit a `429` without those headers; repeated failures
  should use exponential backoff. `502` can indicate DDoS protection and should
  cause a pause of minutes rather than tight retries.
- The backend needs one centralized, rate-aware upstream dispatcher shared by
  manual commands, automations, crawlers, and all agents. It should stagger polls,
  apply priorities, honor server retry timing, add jitter/backoff, and avoid
  synchronized fan-out. Configurable intervals alone are insufficient.
- Cache reset-static reference/topology data separately from dynamic ship,
  contract, market, and event data. Poll mutable data based on its value and known
  next-change time. UI “live update” toggles should affect delivery/rendering, not
  create independent upstream polling loops.

Source: [rate-limit guide](https://docs.spacetraders.io/api-guide/rate-limits).

### Cooldowns, transit, and automation failure

- Ship actions are constrained by explicit state. Navigation creates a route with
  an arrival time, and most operations on a ship in transit fail. Reactor-heavy
  actions such as jumping, scanning, extracting, siphoning, and surveying create
  cooldowns with an absolute expiration and remaining seconds; `GET .../cooldown`
  returns `204` when no cooldown exists.
- The official error catalog contains domain-specific failures for transit,
  cooldown, location/orbit/docking, fuel, cargo capacity/content, missing mounts
  or modules, depleted/expired surveys, destabilized extraction sites, credits,
  market limits, contract deadlines/state, construction completion, and reset or
  token-version mismatch. An automation cannot treat every failure as retryable.
- Model jobs as durable state machines that wait until known arrival/cooldown
  timestamps, re-read preconditions before mutations, classify upstream error
  codes, retry only transient/rate/server failures, re-plan within configured
  bounds, and otherwise enter `needs_attention`. Do not blindly replay a timed-out
  mutation: a network timeout leaves the outcome uncertain, and the API contract
  does not advertise idempotency keys.
- Costly or irreversible actions include buying ships/cargo/fuel/repairs/modules/
  mounts, selling or jettisoning cargo, accepting contracts (including deadlines
  and possible advance-credit recovery), supplying construction, removing
  equipment, and scrapping ships. Manual interfaces should confirm high-impact
  actions; automations need explicit scopes and value/risk limits plus an audit
  trail.

Sources: [OpenAPI reference and error catalog](https://docs.spacetraders.io/openapi),
[mining/transit quickstart](https://docs.spacetraders.io/quickstart/mine-asteroids),
[contract quickstart](https://docs.spacetraders.io/quickstart/first-mission).

### Events do not replace polling

- v2.3.0 documents an authenticated Socket.IO/WebSocket-style endpoint,
  `GET /my/socket.io`, but its only documented subscription is ship departure for
  one specified system. It does not document market, arrival, cooldown, cargo,
  contract, or general agent-state streams, delivery guarantees, replay, or
  resume semantics.
- `GET /my/agent/events` returns recent events, but the contract does not specify
  pagination, retention, or comprehensive event types. The official changelog
  describes it as experimental and historically limited to about 60 seconds.
- Use departure events as optional hints that can trigger cache invalidation or a
  targeted refresh. Keep reconciliation polling as the source of correctness, and
  design client live updates against the local backend rather than promising that
  SpaceTraders itself supplies a complete real-time feed.

Sources: [OpenAPI reference](https://docs.spacetraders.io/openapi),
[official changelog](https://spacetraders.io/resources/changelog).

### Resets are hard epoch boundaries

- During alpha, resets wipe agents and game data, including systems, ships, cargo,
  and trades. Tokens become invalid and agents must be registered again. The
  public status response exposes the last `resetDate`, the next reset timestamp,
  and an announced frequency. On 2026-08-16 it reported weekly resets.
- The error catalog includes reset and token-reset-date mismatch errors. Detect an
  epoch primarily from the status endpoint's `resetDate`, with token errors as
  corroborating signals. Do not infer it only from missing local entities.
- Partition all upstream-derived entities, observations, automation executions,
  and reports by epoch. Before an announced reset, produce a best-effort final
  snapshot/report. After a changed reset date, atomically suspend old-epoch jobs,
  mark their tokens expired, start a new namespace, and require new agent
  registration/import. Never let identifiers from different epochs collide.
- Archived epochs can be compressed or deleted according to local policy, but
  preserve provenance and aggregation definitions in exported reports. A reset
  can also change universe generation and API/game rules, so old topology and
  optimization assumptions must not seed current automation as authoritative.

Sources: [server resets](https://docs.spacetraders.io/resources/server-resets),
[status endpoint](https://api.spacetraders.io/v2),
[OpenAPI reference](https://docs.spacetraders.io/openapi).

## Architecture decisions this research enables

1. Build the map from all public system topology, overlay chart/discovery status,
   and show location-gated market/shipyard facts with provenance and freshness.
2. Put every upstream request through a centralized, prioritized, rate-aware
   dispatcher; no client or module owns an independent poller.
3. Use reconciliation polling for correctness. Treat the narrow departure socket
   and recent-agent-events endpoint as accelerators only.
4. Make automations durable, precondition-driven state machines with explicit
   transient/permanent/uncertain failure handling and guarded costly operations.
5. Make the SpaceTraders reset date a first-class epoch key and support final
   reports, archival/compression, deletion, and clean re-registration at rollover.
6. Store credentials per account/agent and per validity epoch, encrypted at rest
   with key material outside the database.

## Local reproducibility

The reviewed OpenAPI document was cached outside version control at
`.cache/spacetraders/openapi.json`. It identifies itself as OpenAPI 3.0.1,
SpaceTraders API v2.3.0. Refresh it from the official
[JSON endpoint](https://api.spacetraders.io/v2/documentation/json) before making
implementation decisions because the game and API are under active development.
