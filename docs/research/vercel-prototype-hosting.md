# Vercel and frontend-first prototype hosting

Researched 2026-08-16 for [Evaluate Vercel and frontend-first prototype hosting](https://github.com/jornedesmedt/vibe-traders/issues/15).

## Conclusion

**Vercel Hobby fits the compiled TypeScript SPA, but it does not fit the Kotlin/JVM Ktor backend.** If used, Vercel should host only static frontend builds and previews while Ktor and PostgreSQL remain together on the board or an always-on VM. It is not a replacement for the board.

That split is optional rather than the baseline recommendation. Serving the SPA from Ktor keeps one origin, one deployment, and no browser-visible backend URL configuration. Vercel adds value when globally cached assets and per-commit frontend previews outweigh the added CORS, routing, and multi-provider operations.

Cloudflare Pages and Netlify have essentially the same architectural role. GitHub Pages is an even narrower static-only option. None can host the existing Ktor monolith without a rewrite or a separate backend host.

## Fit by concern

| Concern | Vercel Hobby finding | Consequence for Vibe Traders |
| --- | --- | --- |
| Static Vite frontend | First-class static/Vite deployments, previews, HTTPS, and CDN delivery; Hobby allows 100 MB static uploads and documents 100 GB Fast Data Transfer | Good frontend-only fit |
| Ktor/JVM | Java and Kotlin are absent from the official Function runtimes; supported runtimes include Node.js, Bun, Python, Rust, Go, Ruby, Wasm, and Edge | The backend cannot be deployed as-is; a community runtime or handler rewrite would be an unsupported architectural detour |
| Process model | Functions start on requests, have bounded execution, and do not provide a persistent application process | In-process schedulers, database pools, and the authoritative modular monolith do not map cleanly |
| Memory and duration | Hobby Fluid Compute documents 2 GB/1 vCPU and a 300-second maximum; older Hobby overview material still shows 10-second default/60-second maximum when Fluid Compute is disabled | Memory is not the principal blocker; execution semantics and runtime support are |
| SSE/live updates | Streaming is bounded by Function duration; it cannot continue indefinitely | A frontend hosted on Vercel can connect directly to SSE on the external Ktor backend; do not proxy the event stream through a Vercel Function |
| Scheduled polling | Hobby cron runs at most once daily with timing somewhere in the selected hour and simply invokes a bounded Function | Unsuitable for frequent SpaceTraders polling or durable work |
| PostgreSQL | Vercel Postgres is discontinued; Marketplace integrations provision external providers such as Neon and Supabase and inject credentials | No local durable database; serverless connection pooling and another provider become necessary if backend logic moves there |
| Files | Function filesystem is not durable; writes should use external storage | No application history or report retention on local Function storage |
| Secrets | Runtime environment variables and Sensitive Environment Variables are available, with a 64 KB deployment total | Adequate for a frontend build-time public API base URL and server-side secrets, but browser-exposed `VITE_*` values are never secret |
| Fair use | Hobby is restricted to non-commercial personal use; over-limit features generally wait for allowance reset | Acceptable for a personal game interface prototype, but commercial use requires Pro or Enterprise |
| Repository integration | Hobby projects cannot connect to Git repositories owned by Git organizations | Verify repository ownership; deploy through CI/CLI if this later becomes an organization-owned repository |

## Why the whole application does not fit

Vercel's [official runtime list](https://vercel.com/docs/functions/runtimes) does not include Java or Kotlin. Community runtimes and the Build Output API exist, but packaging Ktor—a persistent HTTP server—as bounded Vercel request handlers would change the backend architecture and its support surface. It would not be a normal Ktor container deployment.

Even a rewrite into a supported runtime would not preserve the intended behavior. Vercel's [cron limits](https://vercel.com/docs/cron-jobs/usage-and-pricing) restrict Hobby jobs to once daily, with hourly rather than minute precision. The cron service sends an HTTP request to a Function and does not retry failed invocations. That cannot drive frequent, durable SpaceTraders synchronization.

The current [Function limits](https://vercel.com/docs/functions/limitations) give Hobby Fluid Compute 2 GB memory, 1 vCPU, and at most 300 seconds per invocation. Vercel's runtime documentation explicitly says streaming cannot be indefinite because Function duration still applies. A Vercel-hosted SPA may consume SSE directly from Ktor elsewhere, but routing SSE through a Function would add a forced reconnection boundary and consume provisioned-memory duration.

Vercel is also not the persistence layer. Its [PostgreSQL documentation](https://vercel.com/docs/postgres) says Vercel Postgres was retired and new projects use external Marketplace integrations. The [Marketplace storage documentation](https://vercel.com/docs/marketplace-storage) lists Neon, Supabase, and other PostgreSQL providers, injects their credentials as environment variables, and recommends pooled connections for serverless functions. This is technically workable, but it splits the monolith and adopts serverless database-connection behavior for no domain benefit.

## Frontend-only deployment

Vercel's [Vite documentation](https://vercel.com/docs/frameworks/frontend/vite) and [Hobby plan](https://vercel.com/docs/plans/hobby) make a compiled SPA straightforward to build, preview, and serve. This deployment contains no JVM and no Node process at runtime: it is static HTML, JavaScript, CSS, and assets.

The SPA would need a build-time or runtime configuration value naming the external Ktor API origin. That backend must allow the Vercel production and preview origins through CORS and must remain directly reachable by the Operator's browser. Preview URLs are numerous and dynamic, so unrestricted wildcard CORS would be a poor shortcut; preview access should use an explicit policy or a proxy intended only for non-sensitive development data.

SSE should connect browser-to-Ktor. This avoids Vercel's Function duration limit and leaves reconnect semantics under the application protocol. TLS also matters: a Vercel HTTPS page cannot safely call a plain-HTTP backend because browsers block mixed content. A board reachable only on the private LAN therefore needs local HTTPS, a trusted tunnel/reverse proxy, or no Vercel production frontend at all.

Vercel's [environment-variable documentation](https://vercel.com/docs/environment-variables) supports deployment-scoped values and documents a 64 KB total. Any `VITE_*` value is compiled into browser code and must be treated as public. SpaceTraders agent tokens remain exclusively on Ktor.

The [Fair Use Guidelines](https://vercel.com/docs/limits/fair-use-guidelines) allow static sites, SPAs, and functions that query APIs, but restrict Hobby to non-commercial personal use. Vibe Traders as the Operator's personal game interface fits that stated category; paid, sponsored, or business use would require re-evaluation.

## Comparable frontend-first tiers

| Provider | Static SPA fit | Backend fit | Notable free-tier facts |
| --- | --- | --- | --- |
| Cloudflare Pages | Strong | No Ktor/JVM process | [Pages limits](https://developers.cloudflare.com/pages/platform/limits/) list 500 builds/month, 20,000 files, and 25 MiB per file. Workers Free is isolate/Wasm-shaped, not a JVM host, with [128 MB memory and 10 ms CPU/request](https://developers.cloudflare.com/workers/platform/limits/). |
| Netlify | Strong | No Ktor/JVM process | [Scheduled Functions](https://docs.netlify.com/build/functions/scheduled-functions/) are serverless handlers and have bounded execution; this does not replace continuous polling. |
| GitHub Pages | Adequate for a simple static SPA | None | [Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits) describe static publishing limits and prohibit using Pages as free hosting for commercial/SaaS activity. |

These providers were not excluded as frontend hosts; they belong to a different category from complete-stack fallbacks. Cloudflare Pages is the most credible Vercel alternative for static delivery. The choice between them can remain a later frontend delivery decision because it does not affect the system architecture.

## Portability and recommendation

- Keep the frontend a conventional Vite static build with no Vercel-specific runtime code.
- Configure only a public backend base URL in frontend builds; keep credentials and SpaceTraders tokens on Ktor.
- Keep Ktor, polling, scheduling, report generation, and authoritative state on the board or an always-on container VM.
- Keep PostgreSQL accessed through ordinary JDBC and portable migrations/backups; do not make a Vercel Marketplace integration part of the domain design.
- Use direct browser-to-Ktor SSE, with reconnect behavior in the client protocol.
- Prefer Ktor-served static assets for the initial private-board deployment. Add Vercel or Cloudflare Pages for previews or public frontend delivery only when HTTPS reachability and CORS are deliberately solved.

**Decision enabled:** Vercel should host **only the frontend, and only optionally**. It should host neither the Ktor backend nor the polling/scheduling workload. Frontend-first free tiers supplement an always-on backend host; they are not cloud fallbacks for the complete Vibe Traders deployment.
