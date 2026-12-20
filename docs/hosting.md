# Hosting and implementation stack

## Status

**Undecided.** No hosting provider, framework, generator, CI or custom domain
is configured. This document records the two candidate paths and the criteria
for choosing between them.

## Options

### Option A: Static site on GitHub Pages

**Shape:** Pre-built HTML, CSS and optional minimal JavaScript served by GitHub
Pages, either from a build artifact workflow or a dedicated Pages branch.

**Possible build approaches:**

- hand-written semantic HTML with a small CSS system and minimal JS;
- a Rust static-site generator such as Zola or Cobalt (not yet selected);
- a small Rust build script producing static HTML from shared templates.

**Deployment shape (if chosen):**

- Public GitHub Pages project site, by default
  `https://tikloud.github.io/landing-page/`, unless a custom domain is added.
- Pages URL/base path affects asset URLs, canonical URLs and internal links; the
  build must parameterize the base path rather than hardcode root-relative
  paths.
- Deploy from a GitHub Actions build artifact or a `gh-pages` branch, with the
  source on `main`.
- No application server, database, container host or runtime patching.

**Advantages:**

- Zero server cost and minimal operational surface.
- Fast global static delivery with HTTPS and CDN fronting.
- No runtime secrets, no server-side attack surface, no database.
- Fits a single informational page that changes only with releases or docs.
- Can use zero JavaScript and meet strict performance budgets easily.

**Limitations and risks:**

- Topcoat does not currently offer static export (it is on Topcoat's roadmap),
  so this path does not use Topcoat/Axum/Toasty.
- Static hosts offer limited control over response headers, redirects and server
  error pages; a custom domain/proxy is needed for strict CSP headers if meta
  tags are insufficient.
- Base-path handling for a project page must be tested; broken absolute asset
  paths are a common failure.
- Build tooling still needs a CI workflow and dependency updates (unless plain
  HTML/CSS/JS is used).
- No server-side form handling; the initial page has no forms or lead capture,
  so this is acceptable.

### Option B: Topcoat + Axum service

**Shape:** A small Rust binary serving the landing page through Topcoat, with
Axum for the HTTP layer, health endpoints and any future JSON interactions.
Deployment requires a container/process host and a domain/reverse proxy.

**Advantages:**

- Consistent with the organization's stated stack (Tokio, Axum, Topcoat) and
  dogfoods the console's planned web technologies.
- Topcoat's component/view model and asset pipeline (including Tailwind without
  Node, per its documentation) can build the page.
- Server control over headers, status codes, redirects and future dynamic
  content (for example a real contact endpoint or release feed).
- Could share layouts/components with the future console if that becomes useful
  (without coupling the repos' release cycles prematurely).

**Limitations and risks:**

- Requires a running host, TLS/domain, deployment automation, monitoring,
  patching and a server-side security review—significant overhead for one page.
- Cannot be hosted directly on GitHub Pages as a Rust server.
- Topcoat is pre-1.0/experimental; breaking changes and build-tool constraints
  must be absorbed.
- Higher cold-start/complexity risk and a larger dependency/update surface.
- A server-rendered single page still needs the same accessibility/performance
  budgets; framework runtime is not an excuse for a slower page.

## Comparison

| Criterion | Static on GitHub Pages | Topcoat + Axum service |
|---|---|---|
| Operational cost | Minimal | Server/container/domain maintenance |
| Delivery performance | Excellent with static assets | Depends on host and rendering; can be fast |
| Use of Topcoat stack | No (unless static export becomes viable) | Yes |
| Runtime attack surface | Minimal static files | HTTP app, runtime dependencies |
| Header/redirect control | Limited | Full |
| Future dynamic features | Needs external service/API | Can add server routes |
| CI/complexity | Static build/check only (or none for plain files) | Build, test, image deploy, runtime health |
| Custom domain | Supported | Supported |
| Fits current content scope | Strongly | Yes, but heavier than needed |

## Decision criteria

Choose **static GitHub Pages** when:

- the page remains a single informational page without server-side forms,
  personalization or dynamic data;
- minimal operations and maximum simplicity are the priority;
- using Topcoat is not a requirement for this particular repository.

Choose **Topcoat + Axum** when:

- dogfooding the Topcoat stack on a real public property is a goal;
- future dynamic features or shared console layouts are likely;
- the organization is prepared to host, monitor and patch another Rust service;
- the compatibility spike confirms the pinned Topcoat version's routing,
  asset pipeline and deployment constraints.

If Topcoat adds reliable static export before implementation, a hybrid path
(Topcoat-built static output on GitHub Pages) can be evaluated—but it must
still meet the accessibility/performance requirements without a Node toolchain
unless explicitly accepted.

## What the future spike must verify

1. **Static option:** confirm build tool (if any), base-path handling for the
   GitHub Pages project URL, 404/redirect behavior and custom-domain plan.
2. **Topcoat option:** confirm pinned Topcoat version, Axum composition, asset
   pipeline/Tailwind build without unnecessary Node dependency, and a concrete
   hosting target (container host, Fly.io, Railway, VPS, Kubernetes, etc.).
3. **Headers:** confirm how CSP, HSTS, clickjacking and other headers can be set
   on the chosen host.
4. **CI/deploy:** decide workflow, required checks, preview strategy and
   rollback.
5. **Ownership:** identify who maintains the domain, DNS, hosting account and
   deployment secrets.

## Deployment prerequisites once decided

Regardless of option:

- decide whether a custom domain is used; if so, configure DNS and HTTPS and
  make it the canonical URL;
- add CI checks (link checking, HTML/accessibility/performance checks as
  appropriate);
- enable Dependabot and branch protection if the implementation introduces
  dependencies/build tooling;
- document rollback (revert commit/redeploy previous artifact/image);
- keep secrets out of the repository; no analytics identifiers by default.

## Explicitly not decided yet

- Hosting provider or GitHub Pages vs server.
- Static-site generator or plain HTML.
- Custom domain name and DNS owner.
- Analytics or any third-party service (none planned).
- Whether the landing page will later include dynamic content.
