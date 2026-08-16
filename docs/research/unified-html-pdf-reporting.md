# Unified HTML email and PDF report rendering

Researched 2026-08-16 for [Research unified HTML and PDF report rendering](https://github.com/jornedesmedt/vibe-traders/issues/18).

## Conclusion

No current production-ready tool turns one freely styled template into both robust HTML email and high-quality PDF without preserving format-specific presentation logic somewhere. Email favors conservative tables, inline CSS, system fonts, remote/CID images, and narrow client compatibility; print favors pagination, embedded fonts, vector graphics, running headers, tagged structure, and archival/accessibility standards.

The useful unification boundary is therefore **content and structure, not final markup**:

1. Build a small typed `ReportDocument` model in Kotlin from the authoritative report data.
2. Render that model through an email view and a PDF view.
3. If Operator customization must define a report once, expose a constrained declarative report definition—sections, text, metrics, tables, charts, visibility, and theme tokens—that produces `ReportDocument`. Do not expose arbitrary server-side code or raw filesystem/network-capable templates.
4. Render email as conservative HTML, optionally using an MJML-authored shell compiled at build time. Render PDF with a pinned ARM64 Typst binary in a constrained subprocess.

This preserves one report definition and one semantic document while honestly allowing two presentation adapters. If the initial report set is small, two explicit templates over the same typed data may be simpler than inventing a report DSL; introduce the shared document model only when structural duplication appears.

## Options compared

| Approach | Email | PDF | Kotlin/ARM64 and footprint | Verdict |
| --- | --- | --- | --- | --- |
| Typed shared document model → conservative HTML + Typst | Purpose-built, testable email markup | Excellent typesetting, tagged PDF, PDF/A and PDF/UA-1 options | Kotlin model plus one small native ARM64 CLI subprocess | Recommended balance; truly unifies semantics, not incompatible styling |
| One XHTML template → email + OpenHTMLtoPDF | Possible if deliberately conservative and CSS is inlined for mail | Good for modest reports; older CSS/layout ceiling | In-process JVM library, architecture-neutral; LGPL | Best one-template prototype, but validate quality before committing |
| One HTML template → email + WeasyPrint | Same source is possible, but separate email and print CSS remain | Strong paged CSS, SVG, links, bookmarks, PDF/A/UA support | Python plus Pango/Harfbuzz and native dependencies; BSD | Strong HTML-to-PDF fallback; larger deployment and sandbox surface |
| MJML → email HTML → HTML-to-PDF | Excellent email output | Table-heavy email HTML is a poor print source | Node/MJML plus a PDF renderer unless compiled at build time | Optimizes email but does not yield a high-quality unified source |
| Markdown/AsciiDoc/Pandoc intermediate | Semantic prose converts well to multiple formats | Many good engines including Typst and WeasyPrint | Extra CLI/runtime and template layer | Useful for prose-heavy authored reports, not a solution to email presentation |
| AsciidoctorJ HTML + Asciidoctor PDF | Mature semantic source and JVM integration | Separate PDF backend/themes | JRuby/Prawn stack; multiple renderers remain | Suitable for manuals, not compelling for dashboard-style reports |
| Typst direct PDF + HTML | Excellent PDF | HTML export exists but is explicitly experimental and incomplete | Fast native ARM64 binary, Apache-2.0 | Not production-ready for email or direct dual output |
| Headless Chromium HTML-to-PDF | Browser HTML itself | High visual CSS fidelity | Largest runtime and sandbox footprint on a 2 GiB board | Unjustified unless browser-exact rendering is a requirement |

## Recommended architecture

### Shared report definition and model

The authoritative report input should be distinct from either renderer. A compact Kotlin model can contain semantic primitives such as:

- document metadata and language;
- headings and paragraphs;
- metric groups;
- tabular data with column semantics;
- chart/image references plus accessible alternatives;
- alerts and callouts;
- explicit page-break hints that email may ignore;
- theme tokens rather than arbitrary CSS or Typst code.

An Operator-customizable YAML/JSON definition can select data fields, ordering, grouping, labels, conditional visibility, and approved theme tokens. Parse and validate it into this model. This is safer and more portable than executing a general template language, and both renderers consume exactly the same resolved structure. Format-specific snapshot tests ensure that semantic changes appear in both outputs.

This abstraction is worthwhile only when reports share enough primitives. If customization initially means colors, logo, title, and a fixed set of sections, a versioned configuration object plus two small templates is a deeper and simpler module than a generic document language.

### HTML email renderer

[MJML](https://documentation.mjml.io/) is maintained, MIT-licensed, and specifically converts semantic components into responsive, table-based email HTML. It handles the compatibility work that ordinary browser HTML does not. To avoid a Node runtime on the board, compile stable MJML layout shells during the application build while preserving escaped application placeholders, then populate them in Kotlin. If report structure is highly dynamic, generate a deliberately small subset of HTML directly from the typed model and inline its CSS.

Email output should use system font stacks, absolute HTTPS or CID image references, meaningful alternative text, and a multipart `text/plain` alternative. Never rely on scripts, web fonts, external stylesheets, SVG support, or print CSS in mail clients. Operator-provided strings must be escaped by construction.

MJML is not a PDF source. Its output intentionally contains nested tables and client-specific compatibility markup; feeding that output into a PDF renderer creates print layout debt rather than eliminating a template.

### Typst PDF renderer

Typst is actively maintained under Apache-2.0 and its official release workflow builds a static `aarch64-unknown-linux-musl` CLI. Typst's [PDF documentation](https://typst.app/docs/reference/pdf/) provides PDF/A variants and PDF/UA-1 output; tagged PDF is enabled by default. Its [accessibility guide](https://typst.app/docs/guides/accessibility/) still requires authors to supply sound document structure, language, alternatives, and independent validation.

The Kotlin adapter can use `ProcessBuilder` to create a fresh temporary render root containing only a generated Typst document, approved assets, exact font files, and resolved report data. Invoke a pinned binary with a timeout, memory/process limits, a restricted user, no network, and `--root` set to that directory. Capture bounded diagnostics and return the PDF bytes. Vendor fonts and approved packages with their licenses rather than resolving them over the network at render time.

Typst's own [HTML documentation](https://typst.app/docs/reference/html/) says HTML export remains incomplete, experimental, feature-gated, and unsuitable for production. It aims for semantic web HTML rather than reproducing paged layout and does not target email-client compatibility. A future mature export could consume the same semantic model, but it is not a baseline today.

## Credible one-template fallback

If “the Operator edits exactly one familiar template” outweighs maximum PDF fidelity, use one constrained XHTML template, one semantic content tree, and two CSS profiles:

- inline a conservative email profile into the HTML sent by SMTP;
- add a paged print profile when rendering the same XHTML with OpenHTMLtoPDF or WeasyPrint.

OpenHTMLtoPDF is now maintained in the [`openhtmltopdf/openhtmltopdf`](https://github.com/openhtmltopdf/openhtmltopdf) repository, is PDFBox-based, runs directly on the JVM, and supports SVG plus PDF/A/PDF/UA-oriented output. Its layout model is intentionally limited: XHTML and a CSS 2.1-like subset, without JavaScript or modern browser layout. Fonts require careful registration and its [font documentation](https://github-wiki-see.page/m/openhtmltopdf/openhtmltopdf/wiki/Fonts) notes TrueType support and OpenType limitations. The LGPL licensing choice needs normal dependency/license review.

This limitation is partly beneficial for deterministic, sandboxed reports and overlaps with email's conservative layout. It may be entirely adequate for headings, metric cards expressed as tables, tabular history, charts as SVG/raster images, and simple pagination. Prototype representative long tables, page breaks, charts, non-Latin text, font weights, and PDF/UA validation before choosing it over Typst.

[WeasyPrint](https://doc.courtbouillon.org/weasyprint/stable/) is the stronger HTML/CSS renderer and is actively maintained under a BSD license. It supports paged media, vector SVG, embedded fonts, links, bookmarks, forms, attachments, and PDF/A/PDF/UA options. Its documentation cautions that conformance is not guaranteed and must be validated. It brings Python and native text/layout libraries to the ARM64 image, and its [security guidance](https://doc.courtbouillon.org/weasyprint/latest/common_use_cases.html) warns that untrusted HTML/CSS can cause resource exhaustion or local-file/network disclosure. A deployment must replace or constrain the URL fetcher, deny arbitrary protocols and remote resources, and enforce process limits.

One HTML template still needs separate email-inline and print-paged CSS. It removes structural template duplication, not the genuine styling difference.

## Conversion-language paths

[Pandoc](https://pandoc.org/demo/example2.html) can represent a document as an AST and produce HTML, Typst, and other formats; it can use Typst or WeasyPrint as a PDF engine. Its templates are output-format-specific, so it does not remove the two-view issue. It is valuable if Operator-authored Markdown, citations, or many additional formats become requirements. Otherwise a domain-specific Kotlin model is smaller, safer, and easier to validate.

AsciiDoc with Asciidoctor has the same tradeoff. [AsciidoctorJ](https://docs.asciidoctor.org/asciidoctorj/latest/converting-documents/) integrates with the JVM, and Asciidoctor PDF provides themes and fonts, but HTML and PDF use distinct backends. The ecosystem is excellent for prose/manual documents; it adds JRuby/Prawn complexity without solving email-client markup for these reports.

## Determinism, security, and acceptance

- Pin renderer binaries/libraries, templates, report schema, locale, timezone, and exact fonts.
- Resolve timestamps and all upstream data before rendering; renderers receive no ambient clock or network dependency.
- Treat arbitrary templates as untrusted input. Prefer a validated declarative definition; otherwise sandbox subprocess renderers and allowlist all assets and protocols.
- Record the report-input hash, template/schema version, renderer version, and font/assets version with each delivery.
- Keep generated PDF and intermediate HTML ephemeral unless retention is explicitly required; retain enough versioned input to reproduce them.
- Test email fixtures as snapshots and in representative real clients; include plain text.
- Golden-render PDF fixtures, visually diff pages, extract text, and independently validate requested PDF/A or PDF/UA conformance.
- Budget CPU/memory/time and cap input size, table rows, image dimensions, recursion/nesting, and generated page count.
- Audit template/package/font licenses separately from renderer licenses.

## Decision enabled

Adopt **one typed semantic report definition with two renderers**, not one universal presentation template. Use conservative HTML/MJML for email and pinned native Typst for PDF. Keep the single-XHTML plus OpenHTMLtoPDF route as a focused prototype if exact one-template Operator editing is a stronger requirement than advanced print layout. Do not rely on Typst HTML export, MJML-to-PDF, or a general Pandoc pipeline for the initial production design.
