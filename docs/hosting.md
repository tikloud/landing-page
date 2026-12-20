# Hosting and implementation stack

## Status

**Undecided.** No hosting provider, framework, generator, CI, DNS or custom
domain is configured. The intended production address is **`https://tikloud.org`**
(domain ownership to confirm); the Console is a separate application at
`https://console.tikloud.org`.

## Production domain and URL strategy

- `tikloud.org` is the landing page origin. `www.tikloud.org` should redirect to
  the canonical host (choose apex or `www`, set redirect and HSTS/canonical
  consistently).
- `console.tikloud.org` is a separate application/repository. Its session
  cookie must not be readable by the landing page or other hosts; no wildcard
  cookies across `*.tikloud.org` by default.
- Bilingual URL strategy (decide before implementation):
  1. `/fr/...` and `/en/...` canonical paths, `/` redirects to French; or
  2. French at `/` and English at `/en/...`.
- Pick one, use it in canonicals, `hreflang`, language switch and sitemap. The
  language switch preserves the current section.
- DNS ownership, registrar, CDN/proxy and TLS renewal must be assigned to a
  named owner before launch.

## Option A: Static site on GitHub Pages (or other static host)

**Shape:** pre-built HTML/CSS/optional minimal JS served statically.

Possible build approaches:

- hand-written semantic HTML + small CSS system + minimal JS;
- a Rust static-site generator (Zola/Cobalt or a small script; not selected);
- a small build step producing `/fr` and `/en` pages with shared templates.

**Advantages:**

- Zero/minimal server cost and attack surface.
- Fast CDN delivery; no database/runtime secrets.
- Fits a discovery page that changes only on product/release updates.
- Static preview can be deployed from a branch while production uses
  `tikloud.org`.

**Limitations:**

- Topcoat has no current static export (planned on its roadmap), so this path
  does not use Topcoat or Toasty.
- GitHub Pages alone has limited custom-header/redirect control; a custom
  domain/CDN/proxy may be needed for strict security headers and apex/www
  redirects.
- Contact/waitlist forms require an external form/API service (privacy/security
  review required) or a mailto link.
- Base-path/redirect issues if a GitHub Pages project URL is used—production
  must canonicalize to `tikloud.org`.

## Option B: Topcoat web application server

**Shape:** small Rust binary serving the Ti Kloud landing page with **Topcoat**
on Tokio, deployed on a container/process host behind a TLS reverse proxy. No
Axum REST API is required for the landing page.

**Advantages:**

- Same **Topcoat** web-application framework as Ti Kloud's planned Console
  (which uses Topcoat for web and Axum separately for REST API services) and
  dogfoods Topcoat for a public web property.
- Full control of headers, redirects, localized routes and future dynamic
  features (real contact/waitlist endpoint, product status feed).
- Topcoat's asset pipeline/Tailwind without a Node runtime can simplify styling
  and content components.

**Limitations and risks:**

- Requires running/patching a server, domain/TLS/reverse-proxy setup,
  monitoring, deployment pipeline and security review for one page.
- Cannot be served directly by GitHub Pages.
- Topcoat is pre-1.0/experimental; upgrades need UI regression checks.
- Framework runtime raises JS/complexity budgets; must still meet performance
  and accessibility targets.
- Contact form adds backend data-protection responsibilities (also true for
  external form services).

## Comparison

| Criterion | Static site | Topcoat web application |
|---|---|---|
| Operations | Minimal (static host/CDN) | Server/container + TLS/domain + patching |
| Delivery performance | Excellent static CDN | Depends on host/rendering; can be fast |
| Uses Topcoat stack | No (unless static export becomes available) | Yes |
| Runtime attack surface | Minimal static files | HTTP app/runtime dependencies |
| Header/redirect control | Limited unless behind custom proxy/CDN | Full |
| Future dynamic features | Needs external API/form service | Can add server routes/forms |
| Bilingual routing | Build/generator handles | Router/Topcoat handles |
| Fits current scope | Strongly (single public page) | Yes, with more overhead |

## Decision criteria

Choose **static** when the site remains a single informational page without
dynamic backend needs and minimal operations/cost is the priority.

Choose the **Topcoat web application** when dogfooding the Rust/Topcoat stack is a goal,
future dynamic sections or shared layouts with the Console are likely, and the
organization is prepared to operate another service. A future Topcoat static
export could produce a hybrid static build if it exists and meets requirements.

## Future spike checklist

1. **Static:** base-path/root-domain routing, `/fr`/`/en` generation, apex→www
   (or inverse) redirects, security headers via host/CDN, 404 behavior,
   contact-form option.
2. **Topcoat:** pinned version, routing/assets/Tailwind build without Node,
   deployment target and health checks.
3. **DNS/TLS:** registrar access, DNS owner, certificate automation, HSTS,
   canonical host redirects.
4. **Forms/privacy:** if a launch-list form is desired, choose backend/service
   and privacy policy/data retention before collecting any email.
5. **CI/deploy:** build, link/i18n/accessibility/performance checks, preview
   and rollback process.
6. **Ownership:** named maintainer for domain, hosting account, deploy secrets
   and legal content.

## Deployment prerequisites

- Confirm operator legal entity, legal notice and privacy policy (bilingual).
- Define pre-launch vs post-launch CTA behavior and real destination (contact
  email or form) before publishing.
- Configure canonical URLs/hreflang and social preview image(s).
- Enable HTTPS/HSTS, security headers and caching in production.
- Set up CI/link/accessibility/performance checks once implementation exists;
  Dependabot/branch protection if build dependencies are added.
- Document rollback (redeploy previous artifact/image or revert commit).

## Explicitly not decided

- Static host vs server/container provider.
- Static-site generator or plain HTML.
- Whether Topcoat will be used for this site.
- Contact/waitlist provider or email address.
- Analytics/third-party services (none planned initially).
- Exact apex/www and `/fr`/`/en` URL scheme.
