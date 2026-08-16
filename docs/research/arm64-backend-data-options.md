# ARM64-friendly backend and data infrastructure options

## Question and constraints

This note compares FOSS infrastructure for an always-on, self-hosted Vibe Traders
backend: a modular monolith running on a modest ARM64 board, storing operational and
historical data, scheduling durable work, protecting multiple SpaceTraders tokens,
and producing email and PDF reports. It is research input, not a final architecture
decision. Resource claims should be validated on the actual board with a representative
workload; project documentation does not provide comparable idle-RAM benchmarks.

## Executive recommendation

Use **one backend process plus ordinary PostgreSQL in Docker Compose** as the default
candidate. PostgreSQL's official image publishes `arm64v8` builds alongside amd64
builds [Docker Official Image](https://hub.docker.com/_/postgres). Keep historical
storage in PostgreSQL initially, using time/epoch partitioned raw observations,
explicit rollup tables, and transactional pruning. This minimizes moving parts while
retaining mature migrations, concurrency, backup, and query tooling.

Shortlist the backend runtime rather than deciding it from infrastructure facts alone:

1. **Kotlin/JVM with Ktor (or Spring Boot)** if domain expressiveness, familiar DI,
   and the mature Quartz scheduler outweigh JVM idle memory. Ktor documents dependency
   injection support, including Koin integration
   ([Ktor DI](https://ktor.io/docs/server-dependency-injection.html)); Quartz supports
   a persistent JDBC job store and recovery/misfire behavior
   ([Quartz configuration](https://www.quartz-scheduler.org/documentation/2.3.1-SNAPSHOT/configuration.html)).
2. **Rust with Axum/Tokio** if low steady-state footprint, a small container, and reuse
   of Rust expertise with the TUI are primary. Axum is designed around Tokio/Tower
   ([Axum repository](https://github.com/tokio-rs/axum)); Rust officially supports the
   `aarch64-unknown-linux-gnu` and musl targets
   ([Rust platform support](https://doc.rust-lang.org/rustc/platform-support.html)).
   Durable scheduling is less standardized than Quartz, so model jobs and leases in
   application-owned PostgreSQL tables rather than making a cron crate the source of truth.
3. **Go with chi or the standard HTTP stack** if the priority is simple cross-compilation,
   low operations overhead, and small static deployments. Go lists `linux/arm64` as a
   supported target ([Go installation/source documentation](https://go.dev/doc/install/source)).
   Its ecosystem is intentionally less prescriptive about DI and modular structure, so
   those boundaries would need strong project conventions.

Python/Node are viable on ARM64 but offer no clear advantage for this long-lived,
strongly typed core. Spring Boot is viable but heavier than Ktor; its value rises if
Quartz, mature database integration, and framework conventions are prioritized. Compare
the three shortlisted stacks later with the same thin vertical prototype and measurements
on ARM64: idle RSS, startup time, container size, request throughput, database pool size,
cross-build friction, migrations, graceful shutdown, and scheduler recovery.

## Database comparison

### PostgreSQL: strongest default

- ARM64 is not an unofficial side path: the official container explicitly supports
  `arm64v8` [Docker Official Image](https://hub.docker.com/_/postgres).
- Declarative range partitioning can isolate observations by epoch and time; detaching or
  dropping old partitions is much cheaper operationally than row-by-row deletion
  ([PostgreSQL partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html)).
- Materialized views persist query results and can be refreshed, but refresh replaces
  their contents ([PostgreSQL materialized views](https://www.postgresql.org/docs/current/rules-materializedviews.html)).
  For durable multi-resolution history, explicit rollup tables with idempotent jobs are
  clearer than treating materialized views as an archive.
- PostgreSQL supports JSON alongside relational constraints, which fits retaining selected
  upstream payloads without making every API revision a schema migration
  ([JSON types](https://www.postgresql.org/docs/current/datatype-json.html)).
- `pg_dump` makes consistent exports while the database is in use, and PostgreSQL also
  documents filesystem/base backup and continuous archiving approaches
  ([backup and restore](https://www.postgresql.org/docs/current/backup.html)).

Costs: it is a second process, needs connection-pool and memory tuning on a small machine,
requires routine backup/restore testing, and major-version upgrades. Pin a major image
version and account for the official image's version-specific volume layout changes
([image documentation](https://hub.docker.com/_/postgres)).

### SQLite: credible minimal alternative, but a weaker system-of-record fit

SQLite is public-domain, serverless, and single-file. WAL mode permits readers and a
writer concurrently, but there is still only one writer at a time
([SQLite WAL](https://sqlite.org/wal.html)). SQLite itself recommends a client/server
database when many computers access the same database over a network or when there are
many concurrent writers ([appropriate uses](https://sqlite.org/whentouse.html)).

It could be excellent for a strictly single-process first release or local read-only
archives. It becomes less attractive once API writes, polling, rollups, reports, and
automation state contend, or if backend modules are later extracted into services.
Changing later is possible only if SQL and migration assumptions remain portable.

### DuckDB: analytics companion, not the operational database

DuckDB is an in-process analytical database and supports persistent database files
([DuckDB overview](https://duckdb.org/docs/stable/)). Its concurrency documentation says
multi-process writes are not automatically supported and describes bulk analytical use
rather than many small transactions
([DuckDB concurrency](https://duckdb.org/docs/stable/connect/concurrency)). It is useful
later for querying exported Parquet archives, not as the authority for commands,
schedules, and agent state.

### TimescaleDB and separate time-series databases

Timescale continuous aggregates plus retention policies directly implement downsampling:
raw chunks can be removed while summaries remain, provided refresh windows do not overlap
deleted raw data
([Timescale retention with continuous aggregates](https://docs.timescale.com/use-timescale/latest/data-retention/data-retention-with-continuous-aggregates/)).
However, this adds an extension/image compatibility and upgrade surface, and Timescale's
licensing distinguishes Apache-2 components from Timescale-licensed features
([Timescale license](https://docs.timescale.com/about/latest/timescaledb-editions/)).
For a strict-FOSS preference and modest polling volume, begin with PostgreSQL primitives.
Reconsider Timescale only after measured query/retention pain. InfluxDB or VictoriaMetrics
would add another database and are optimized around metrics workloads; game snapshots,
entities, epochs, commands, and audit trails remain naturally relational.

## Retention, rollups, epochs, and archives

Model retention as application policy rather than a database-specific feature:

- Partition raw observations by **game epoch** and time bucket. Store observation time,
  source agent, entity identity, and enough provenance to distinguish unknown from absent.
- Generate typed aggregates (last/min/max/sum/count or domain-specific values); an average
  is not meaningful for every snapshot. Make each rollup job idempotent and record its
  covered interval.
- Stagger polling and rollup jobs with jitter. Use a shared upstream rate-budget component,
  so each poller cannot independently consume the API allowance.
- Prune raw partitions only after required rollups and epoch reports succeed. Keep retention
  tiers configurable and expose projected/current disk usage.
- At epoch close, freeze automation, create a final report, then optionally export relational
  history to compressed `pg_dump` and analytical history to compressed Parquet. Record an
  archive manifest/checksum before detaching or deleting source partitions. DuckDB can query
  Parquet directly ([DuckDB Parquet](https://duckdb.org/docs/stable/data/parquet/overview)).
- Deletion should be explicit, auditable, and separate from archive creation. Test restore,
  not only backup creation.

## Durable scheduling and automation

The database should own job definitions and execution state even when a framework scheduler
calculates due times. Persist: schedule, enabled state, next attempt, lease owner/expiry,
attempt number, idempotency key, upstream preconditions, result, and `needs_attention` state.
Acquire work transactionally; leases make restart recovery explicit. A stale operation must
be revalidated against current game state instead of blindly replayed.

- On JVM, Quartz's JDBC job store is mature and supports persistence; clustering uses a
  shared database and locking. That is more machinery than a single-node deployment needs,
  but it provides defined misfire behavior and a path to failover
  ([Quartz configuration](https://www.quartz-scheduler.org/documentation/2.3.1-SNAPSHOT/configuration.html)).
- In Rust or Go, a small database-backed dispatcher is a better initial fit than introducing
  Redis/NATS solely for scheduling. OS cron is suitable for maintenance commands, not dynamic
  per-agent automations with audit and recovery semantics.

Keep the scheduler an adapter behind an application-owned automation interface. This prevents
Quartz/crate/library job serialization from becoming the domain model and preserves clean
module extraction boundaries.

## Token and deployment-secret storage

Encrypt each SpaceTraders token independently before storing it in the database with an
authenticated-encryption scheme (for example AES-GCM or XChaCha20-Poly1305), a fresh random
nonce, key version, and agent/token metadata as authenticated associated data. Keep the
master key **outside the database and its backups**. Application-layer encryption is portable
and avoids sending plaintext and keys into SQL. PostgreSQL's `pgcrypto` does provide PGP
encryption, but its documentation notes that data and passwords move between the client and
server in clear text unless local/SSL connections are used, and decryption occurs in the
server ([pgcrypto security limitations](https://www.postgresql.org/docs/current/pgcrypto.html)).

For Compose, mount the master key as a secret/file rather than putting it in the image or
repository. Compose grants a service access only to explicitly listed secrets and mounts them
under `/run/secrets/...` ([Docker Compose secrets](https://docs.docker.com/compose/how-tos/use-secrets/)).
Environment variables are a fallback for platforms without secret mounts, not the preferred
baseline. Restrict file permissions; redact tokens from logs, traces, exceptions, API DTOs,
and reports; never store a hash as a substitute because the upstream bearer token must be
recoverable. Design key rotation by retaining a key identifier and re-encrypting records.

This protects copied databases/backups and accidental disclosure. It cannot protect tokens
from an attacker controlling the running backend, because that process must decrypt them.

## Email and Typst reporting

Build reporting as a module with a renderer-neutral report model:

- Render **HTML email with an ordinary HTML template engine** and inline-compatible CSS.
  Do not depend on Typst HTML output: Typst marks HTML export experimental and incomplete
  ([Typst HTML documentation](https://typst.app/docs/reference/html/)).
- Render downloadable/attachable PDF from a versioned Typst template. PDF is Typst's default
  export and supports PDF/A and PDF/UA conformance choices
  ([Typst PDF documentation](https://typst.app/docs/reference/pdf/)). Invoke the CLI in a
  constrained worker with input/output/time limits, pinned fonts and compiler version; do
  not let report data supply arbitrary template source.
- Send through a configurable SMTP adapter. Queue delivery durably, record status/message ID,
  retry transient errors with limits, and keep report generation separate from delivery.
- Store the compact report input and template version so a report can be reproduced. Make
  generated PDFs configurable as ephemeral downloads or retained artifacts; attachments can
  multiply storage quickly.

Typst publishes Linux ARM64 release artifacts in its official releases
([Typst releases](https://github.com/typst/typst/releases)), so it does not require emulation
on the target board.

## Container and operational shape

Start with a two-service Compose deployment: backend and PostgreSQL, both built/pulled for
`linux/arm64`, plus a reverse proxy only if TLS/remote access is introduced. Docker supports
multi-platform images and BuildKit cross-platform builds
([Docker multi-platform builds](https://docs.docker.com/build/building/multi-platform/)).
Use health checks and graceful shutdown, read-only application filesystem where practical,
non-root users, explicit CPU/memory limits, a persistent database volume, and separately
mounted secrets/backups.

Do not add Redis, a message broker, a separate time-series service, or a scheduler service
until a measured need exists. Each increases idle memory, upgrades, backup scope, failure
modes, and ARM64 image verification. For a passively cooled board, bound database connections,
worker concurrency, report rendering concurrency, and polling bursts. Avoid Alpine images by
default when native dependencies make musl compatibility uncertain; the official PostgreSQL
image documents both Debian and Alpine variants and their differences
([PostgreSQL image variants](https://hub.docker.com/_/postgres)).

## Decisions this research enables

1. PostgreSQL is a supported and credible ARM64 baseline; SQLite is the only compelling
   simpler alternative, with clear concurrency/extraction tradeoffs.
2. Vanilla PostgreSQL should precede Timescale or a second analytical store. Application-owned
   rollups and partition lifecycle keep the FOSS and operational story simple.
3. Select Kotlin/Ktor, Rust/Axum, or Go only after a small ARM64 benchmark/prototype; infrastructure
   does not force a language. Kotlin has the strongest familiar DI/durable-scheduler story,
   Rust the strongest footprint/type-safety story, and Go the simplest deployment story.
4. Keep durable automation state and polling coordination in PostgreSQL regardless of scheduler
   library. This is essential for restart/outage behavior and clean module boundaries.
5. Encrypt tokens in the application with an externally mounted, rotatable master key.
6. Use dedicated HTML templates for email and Typst for PDF; do not rely on experimental Typst
   HTML export.
7. Archive by epoch only after final reports and rollups, with explicit verification and deletion.

## Follow-up measurements and decisions

- Record the board model, RAM/storage, OS, and desired maximum idle power/RSS.
- Prototype the same endpoint, PostgreSQL transaction, scheduled recovery, and PDF render in
  the shortlisted backend stacks; measure native ARM64 builds rather than extrapolating.
- Estimate observation cardinality and payload size from the SpaceTraders API research, then
  select default raw/hourly/daily retention periods.
- Decide migration tooling with the selected runtime (Flyway/Liquibase for JVM, sqlx/refinery
  for Rust, or goose/Atlas for Go), while keeping migrations plain SQL where practical.
- Threat-model token recovery, unattended startup, backups, and key rotation before fixing the
  encryption/key-delivery interface.
