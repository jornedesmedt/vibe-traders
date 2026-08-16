# Free and low-cost prototype hosting fallbacks

Researched 2026-08-16 for [Research free and low-cost prototype hosting fallbacks](https://github.com/jornedesmedt/vibe-traders/issues/14).

## Conclusion

Cloud hosting is a credible fallback and does not require changing the proposed Ktor, PostgreSQL, and static-SPA architecture. Keep the deployable unit as a provider-neutral OCI container, keep persistence behind a standard PostgreSQL connection, and keep backups exportable with ordinary PostgreSQL tools.

Two fallback shapes are worth retaining:

1. **Render plus Neon for the quickest disposable prototype.** Render can run a containerized Ktor web service and Neon supplies durable PostgreSQL without coupling the application to a proprietary database API. This is the lowest-friction experiment, but Render's 512 MB/0.1 CPU free instance and both services' scale-to-zero behavior make it unsuitable for judging always-on scheduling without a focused prototype.
2. **Oracle Cloud Infrastructure (OCI) Always Free for an always-on, board-like deployment.** An Ampere A1 VM has enough allowance for Ktor, PostgreSQL, and the static frontend together and preserves the Docker/self-hosting deployment shape. Capacity, signup friction, and possible idle-instance reclamation make it a fallback rather than a dependency.

If paying a small predictable amount is preferable to free-tier uncertainty, a small Hetzner VM is the cleanest comparison point: it provides substantially more headroom while retaining the same VM/container operating model.

## Comparison

| Option | Relevant current allowance | Fit | Material constraints |
| --- | --- | --- | --- |
| OCI Always Free Ampere A1 VM | Always Free accounts receive the equivalent of 2 OCPUs and 12 GB memory; 200 GB combined boot/block storage and five volume backups are included | Best complete $0 stack; run Docker, Ktor, PostgreSQL, and static assets together | Home-region-only resources; A1 capacity may be unavailable; card verification; idle/abandoned accounts or compute can be reclaimed |
| Render web service + Neon PostgreSQL | Render: 512 MB, 0.1 CPU, 750 free instance-hours/month. Neon: 0.5 GB storage and 100 CU-hours/project/month | Easiest managed prototype; standard container and PostgreSQL boundaries | Render sleeps after 15 minutes and takes about a minute to wake; Neon scales compute to zero; Ktor needs a tightly limited JVM; not appropriate for uninterrupted polling without validation |
| Koyeb + external PostgreSQL | One free web service with 512 MB, 0.1 vCPU, 2 GB SSD | Similar to Render and deployable from a container | Sleeps after one hour; no persistent volume; free Koyeb PostgreSQL has only five active hours/month; payment-card validation is required |
| Supabase free PostgreSQL | 500 MB database, shared CPU/500 MB RAM, 5 GB egress | Possible standard PostgreSQL substitute for Neon | Free projects may pause for low activity; no automatic backups; bundled platform features are unnecessary here |
| Google Cloud Run + Neon | Monthly request/CPU/RAM allowance; scales to zero | Viable for request-driven API experiments | Background polling and in-process scheduling do not fit request-based scale-to-zero cleanly; billing account required; no ongoing free Cloud SQL tier |
| Hetzner small VM | Current entry-level EU shared VM offerings start around EUR 5.49/month excluding VAT after the June 2026 adjustment; ARM CAX11 is EUR 5.99/month excluding VAT | Best predictable low-cost escape hatch; conventional Docker host | Not free; operator owns patching, PostgreSQL operations, backups, and secrets just as on the board |

## Provider details

### OCI Always Free

OCI's [Always Free resource documentation](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm) lists the Ampere A1 compute allowance, notes that allocation can fail because of host-capacity shortages, and includes 200 GB total boot/block storage plus five volume backups. Oracle's [Free Tier FAQ](https://www.oracle.com/apac/cloud/free/faq/) documents payment-card verification and warns that accounts idle for 30 days or more may be treated as abandoned. These operational caveats matter more than language support: a normal ARM64 Linux VM can run the same Java container and official ARM64 PostgreSQL image intended for the board.

This is the only evaluated $0 option that naturally supports an always-running scheduler, meaningful memory headroom, persistent storage, Docker Compose, ordinary mounted/environment secrets, and VM-level migration. PostgreSQL logical dumps remain necessary; included volume backups are useful disaster-recovery layers, not a portable backup format.

### Render plus Neon

Render's [free instance documentation](https://render.com/docs/free) specifies 750 instance-hours per workspace, sleeping after 15 minutes without inbound traffic, roughly one-minute wake-up, an ephemeral filesystem, no persistent disk, and blocked outbound SMTP ports 25, 465, and 587. Its [instance table](https://render.com/docs/compute-plans) gives the free web service 512 MB RAM and 0.1 CPU. A container deployment can run Ktor and serve the built SPA, and Render supports environment-based secrets, but JVM heap and native memory must fit inside that limit.

Render's own free PostgreSQL is a poor durable choice: it has 1 GB storage, expires after 30 days, and has no backups. Neon is the stronger complement. Neon's [pricing and free-plan limits](https://neon.com/pricing) provide standard PostgreSQL, 0.5 GB storage per project, 100 CU-hours, scale-to-zero, and stated free-plan backup/restore retention. Cold database compute plus a cold JVM can amplify first-request latency.

Most importantly, Vibe Traders expects authoritative background polling and scheduling. Render only treats inbound traffic as activity, so outbound SpaceTraders polling does not provide a sound documented keep-awake mechanism. Use this pair for API/UI and persistence experiments, or prototype a cloud-specific scheduling split before treating it as an operational deployment.

### Secondary managed options

Koyeb's [instance reference](https://www.koyeb.com/docs/reference/instances) gives one free web instance 512 MB RAM, 0.1 vCPU, and 2 GB SSD, without volume support, and scales it to zero after an hour. Its [pricing FAQ](https://www.koyeb.com/docs/faqs/pricing) says card validation is required and the free database allowance is only five active hours and 1 GB storage. This offers no decisive advantage over Render plus Neon.

Supabase's [pricing](https://supabase.com/pricing) gives free PostgreSQL 500 MB database space, shared CPU/500 MB RAM, and 5 GB egress. Its [pausing documentation](https://supabase.com/docs/guides/platform/free-project-pausing) says low-activity free projects can pause, while its [backup documentation](https://supabase.com/docs/guides/platform/backups) recommends that free users make off-site logical dumps because automatic backups are paid-plan features. It remains portable PostgreSQL, but its additional authentication, storage, and realtime platform features are unnecessary for the baseline.

Google [Cloud Run pricing](https://cloud.google.com/run/pricing) includes useful monthly compute allowances and supports container images, but its default request-based billing and scale-to-zero model do not naturally host a continuously authoritative scheduler. Keeping a minimum instance or using instance-based billing consumes allowance and can incur charges. Pairing it with Neon is technically possible, but it adds Google billing and scheduler design friction without improving this prototype's core fit.

### Options that are not meaningfully free

Fly.io states plainly in its [cost-management documentation](https://fly.io/docs/about/cost-management/) that there is no free account or free tier for new users; its trial is only for evaluation and persistent resources are billed. It is therefore a paid hosting option, not a free prototype fallback.

Railway's current [pricing](https://railway.com/pricing) is trial/usage-credit based rather than a durable free complete-stack allowance. It may be convenient, but should be compared as paid infrastructure.

Hetzner's [June 2026 price adjustment](https://docs.hetzner.com/general/infrastructure-and-availability/price-adjustment/) lists the current entry EU VM prices. A small VM is operationally closest to both the board and OCI: Docker Compose, standard PostgreSQL, filesystem backups, and provider-neutral secrets all transfer directly. That makes it a more credible low-cost fallback than redesigning continuous work around a serverless free tier.

## Architecture implications

- Do not choose a backend language or framework around a provider free tier. Ktor runs in any ordinary JVM container, and the SPA should remain static production assets served by Ktor.
- Make the backend container respect an explicit memory ceiling. A 512 MB managed instance is a useful stress target, not a promised production envelope.
- Keep scheduled SpaceTraders polling inside the monolith for the board/VM baseline. Treat scale-to-zero hosting as a separate deployment experiment because it can require external scheduling or a worker split.
- Use JDBC with a standard PostgreSQL connection string and ordinary migrations. Avoid provider-only database APIs.
- Store no authoritative data in a web container filesystem. Generate reports ephemerally or send them to explicit durable storage.
- Keep provider secrets out of images and repository files. Every candidate supports runtime configuration, but the exact secret mechanism remains deployment-specific.
- Automate portable `pg_dump` exports to storage outside the chosen provider. Free database tiers generally omit strong backups, and provider snapshots do not replace logical exports.
- Prefer a single ARM64-compatible multi-platform image so the same artifact can run on the industrial board, OCI A1, Hetzner ARM, or an x86 managed platform.

## Decision enabled

The board does not need a premature cloud replacement. Preserve **Render plus Neon** as the quickest managed prototype fallback and **OCI Always Free** as the $0 always-on VM fallback. If free-tier reliability becomes a distraction, use a small paid VM such as Hetzner and preserve the exact self-hosted deployment model. Before selecting any one option, benchmark the Ktor container under a 512 MB limit and estimate the historical PostgreSQL growth rate against the 0.5 GB managed-free database ceiling.
