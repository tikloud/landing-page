# landing-page

Public landing page for **Tikloud**: Rust software for working with OpenStack.

> **Status: design phase.** This repository contains documentation only. No
> site code, hosting configuration, build tooling or CI exists yet, and the
> stack/hosting choice is deliberately still open.

## Purpose

The landing page gives developers and operators a single place to:

- understand what Tikloud provides;
- find the Rust OpenStack clients and the shared foundation;
- copy a working dependency snippet;
- learn which OpenStack services are supported;
- discover the planned console and its design status;
- reach the organization documentation and source repositories.

It is a concise discovery page, not a documentation portal. Detailed content
stays in the source repositories and is linked rather than duplicated.

## Audience

- Rust developers integrating OpenStack APIs.
- Platform/operator teams evaluating a Rust-native OpenStack toolchain.
- Contributors looking for repositories, architecture and documentation.

## Planned page

A single responsive page with these sections:

1. Hero and primary calls to action
2. Why Tikloud
3. Supported clients and service versions
4. Quick-start dependency example
5. Architecture overview
6. Console design teaser
7. Documentation and community links
8. Legal and trademark footer

The page does not include analytics, tracking pixels or cookie banners by
default.

## Documentation

| Document | Contents |
|---|---|
| [`docs/content.md`](docs/content.md) | Section-by-section copy outline, calls to action and source-of-truth rules |
| [`docs/site-design.md`](docs/site-design.md) | Information architecture, wireframe, components, responsive behavior and visual direction |
| [`docs/accessibility-and-performance.md`](docs/accessibility-and-performance.md) | Accessibility, performance, SEO and social metadata requirements |
| [`docs/hosting.md`](docs/hosting.md) | Open hosting/stack decision: static GitHub Pages vs Topcoat + Axum server |
| [`docs/maintenance.md`](docs/maintenance.md) | What triggers content updates and where facts come from |
| [`docs/decisions/0001-landing-page-scope.md`](docs/decisions/0001-landing-page-scope.md) | Decision record for the documentation-only first phase |
| [`SECURITY.md`](SECURITY.md) | Vulnerability reporting |

## Relationship to other repositories

| Repository | Relationship |
|---|---|
| [`tikloud/tikloud`](https://github.com/tikloud/tikloud) | Main organization documentation: repository catalog, architecture, versions, automation and roadmap |
| [`tikloud/console`](https://github.com/tikloud/console) | Canonical console design documentation |
| [`tikloud/openstack-rust`](https://github.com/tikloud/openstack-rust) | Shared core, service/version manifests and generator tooling |
| `tikloud/openstack-*-rs` | Service client repositories linked from the supported-clients section |

The landing page links to these repositories. It does not become their source
of truth.

## Not included yet

- HTML, CSS, JavaScript or Rust site code
- Framework selection such as Topcoat or a static-site generator
- Images, fonts, logos or diagrams
- GitHub Pages, custom-domain or server deployment configuration
- GitHub Actions, Dependabot or branch-protection setup

Those follow once the [hosting decision](docs/hosting.md) is made.

## Suggested next step

Review the content and design documents, choose the static-vs-server hosting
path, then build the smallest accessible version of the single page and verify
its links and content against the maintenance checklist.

## License

Apache-2.0. OpenStack is a registered trademark of the OpenInfra Foundation.
Tikloud is an independent organization and is not an official OpenStack
project.
