# Ti Kloud landing page

Public discovery website for **Ti Kloud**, a managed PaaS cloud provider based
in La Réunion. The site introduces Ti Kloud to prospective customers and routes
them to the Console, documentation or a real contact/waitlist destination.

> **Status: design phase.** This repository contains documentation only. No
> site code, framework, hosting configuration, domain, CI or deployment exists
> yet. The static-vs-Topcoat hosting decision remains open.

## Purpose

- Explain Ti Kloud in customer language: managed PaaS, based in La Réunion,
  French-first and bilingual.
- Present the planned customer benefits and PaaS experience without making
  unverified product, pricing, SLA, certification or availability claims.
- Provide a clear, honest call to action for the current launch stage:
  - before launch: contact / join launch list (only once a real destination
    exists);
  - after launch: open `console.tikloud.org` and/or documentation.
- Offer full **French** and **English** experiences on the implemented site,
  with French as the default for the La Réunion audience.
- Keep this repository's design documentation in English; the French public copy
  is produced and reviewed alongside the English copy before launch.

## What it is not

- It is not a developer SDK page: the Rust OpenStack clients are internal
  platform foundation, not the Ti Kloud product story.
- It is not the Console and does not require login.
- It does not expose customer data, platform internals or unverified claims.
- It does not claim official OpenStack affiliation.

## Documentation

| Document | Contents |
|---|---|
| [`docs/content.md`](docs/content.md) | English customer-facing copy brief; final public copy must also be produced in French |
| [`docs/site-design.md`](docs/site-design.md) | Page structure, wireframe, bilingual behavior, components, responsive/visual direction and privacy |
| [`docs/accessibility-and-performance.md`](docs/accessibility-and-performance.md) | WCAG 2.2 AA, performance budgets, bilingual SEO/hreflang, social metadata and link checks |
| [`docs/hosting.md`](docs/hosting.md) | Open hosting/stack decision: static site vs Topcoat web application, domain `tikloud.org`, bilingual URL strategy |
| [`docs/maintenance.md`](docs/maintenance.md) | Sources of truth, update triggers and pre-publication checklist |
| [`docs/decisions/0001-landing-page-scope.md`](docs/decisions/0001-landing-page-scope.md) | Decision record for Ti Kloud's discovery site |
| [`SECURITY.md`](SECURITY.md) | Vulnerability reporting |

## Related repositories

| Repository | Relationship |
|---|---|
| [`tikloud/tikloud`](https://github.com/tikloud/tikloud) | Global Ti Kloud product/platform/tenancy/security docs and source of truth for public product facts |
| [`tikloud/console`](https://github.com/tikloud/console) | Canonical design for the customer Console at `console.tikloud.org` |
| [`tikloud/openstack-*`](https://github.com/tikloud) | Internal Rust OpenStack client foundation; technical docs, linked from developer docs rather than sold as the product |

## Not included yet

- HTML, CSS, JavaScript or Rust site code
- Logos, images, fonts or illustrations
- Domain/DNS, GitHub Pages or server deployment configuration
- Contact/waitlist endpoint, analytics or email provider
- CI, Dependabot or branch protection

Those follow after product facts, copy and the [hosting decision](docs/hosting.md)
are approved.

## License

Apache-2.0. OpenStack is a registered trademark of the OpenInfra Foundation.
Ti Kloud is an independent project and is not an official OpenStack project.
