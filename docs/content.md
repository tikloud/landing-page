# Landing page content

## Editorial rules

- Write for Rust developers and OpenStack operators: concrete, technical and
  concise.
- State what exists today separately from what is planned. The console is
  **design phase** and must never be presented as shipped.
- Do not claim production readiness, performance numbers, customer adoption or
  comprehensive conformance without evidence linked from the source
  repositories.
- Prefer links over duplicated prose. Service usage details belong in client
  READMEs; organization details belong in `tikloud/tikloud`.
- Check every version, link and status against its source of truth before
  publishing. The maintenance rules are in [`maintenance.md`](maintenance.md).
- Use sentence case for headings and buttons. Avoid hype and exclamation marks.
- Use "OpenStack" accurately: Tikloud is independent and not an official
  OpenStack project.

The copy below is a writing brief, not final verbatim HTML. Final wording should
be reviewed for rhythm and length while preserving the facts and link targets.

## Navigation

| Element | Label | Target |
|---|---|---|
| Brand | Tikloud | `/` or top of page |
| Section link | Clients | `#clients` |
| Section link | Console | `#console` |
| Section link | Docs | `#docs` |
| External action | GitHub | <https://github.com/tikloud> |

On narrow viewports these collapse into an accessible menu button. The page is
a single route; section links are in-page anchors except external links.

## 1. Hero

**Eyebrow:** `Rust for OpenStack`

**Primary heading:** `OpenStack tooling, built in Rust.`

**Supporting copy:**

> Typed Rust clients for the OpenStack APIs you run, a shared foundation for
> authentication and sessions, and the design of a Rust-native operations
> console.

**Primary CTA:** `Explore the clients` → `#clients`

**Secondary CTA:** `Read the documentation` →
<https://github.com/tikloud/tikloud#documentation>

**Tertiary text link:** `View Tikloud on GitHub` →
<https://github.com/tikloud>

**Status strip below the hero (verified facts):**

- OpenStack `2026.2` (Hibiscus) target
- `14` service clients released
- `openstack-core v2026.2.0`
- `tikloud/console`: design phase

Do not add a "trusted by" row or usage metrics until there is real, verifiable
evidence.

## 2. Why Tikloud

Four compact value cards. Each card has a short title, two or three lines of
copy and a relevant link.

### Typed clients from pinned specs

> Generated Rust models and operations come from vendored OpenAPI snapshots.
> The generator version, spec checksum and generated output are reproducible
> and checked in CI.

Link: [openstack-rust](https://github.com/tikloud/openstack-rust)

### One shared foundation

> `openstack-core` provides sessions, token providers, Keystone catalog
> discovery, project-scoped endpoint handling and consistent OpenStack errors,
> so each service client stays small.

Link: [Architecture documentation](https://github.com/tikloud/tikloud/blob/main/docs/architecture.md)

### Built for maintenance

> Weekly spec refresh and core-update workflows open tested pull requests.
> Dependabot, regeneration drift checks and branch protection keep releases
> deliberate.

Link: [Automation documentation](https://github.com/tikloud/tikloud/blob/main/docs/automation.md)

### Designed for the Tokio stack

> The planned console composes the clients with Tokio, Axum, Topcoat and Toasty
> for server-rendered UI, typed persistence and background synchronization.

Link: [Console design](https://github.com/tikloud/console)

## 3. Supported clients

**Section heading:** `Clients for the services you run`

**Intro copy:**

> Fourteen clients target OpenStack 2026.2. Each release tracks the version of
> its upstream OpenStack service and is consumed from GitHub tags—not crates.io.

Present as a responsive card grid or table. Each entry shows the service name,
crate name, current release and a link to the repository.

| Service | Crate | Release | Repository |
|---|---|---|---|
| Keystone | `openstack-keystone` | `v30.0.0` | <https://github.com/tikloud/openstack-keystone-rs> |
| Glance | `openstack-glance` | `v33.0.0` | <https://github.com/tikloud/openstack-glance-rs> |
| Nova | `openstack-nova` | `v34.1.0` | <https://github.com/tikloud/openstack-nova-rs> |
| Placement | `openstack-placement` | `v16.0.0` | <https://github.com/tikloud/openstack-placement-rs> |
| Neutron | `openstack-neutron` | `v29.0.0` | <https://github.com/tikloud/openstack-neutron-rs> |
| Cinder | `openstack-cinder` | `v29.3.0` | <https://github.com/tikloud/openstack-cinder-rs> |
| Swift | `openstack-swift` | `v2.38.3` | <https://github.com/tikloud/openstack-swift-rs> |
| Ironic | `openstack-ironic` | `v39.1.0` | <https://github.com/tikloud/openstack-ironic-rs> |
| Octavia | `openstack-octavia` | `v19.0.0` | <https://github.com/tikloud/openstack-octavia-rs> |
| Designate | `openstack-designate` | `v23.0.0` | <https://github.com/tikloud/openstack-designate-rs> |
| Manila | `openstack-manila` | `v23.0.2` | <https://github.com/tikloud/openstack-manila-rs> |
| Barbican | `openstack-barbican` | `v23.0.0` | <https://github.com/tikloud/openstack-barbican-rs> |
| Magnum | `openstack-magnum` | `v23.0.0` | <https://github.com/tikloud/openstack-magnum-rs> |
| Cyborg | `openstack-cyborg` | `v17.0.1` | <https://github.com/tikloud/openstack-cyborg-rs> |

**Section footnote:**

> Looking for scope, version policy or the OpenStack support matrix?
> [Read the organization documentation](https://github.com/tikloud/tikloud#documentation).

If the grid is not data-driven at build time, the maintenance checklist in
[`maintenance.md`](maintenance.md) must run on every release.

## 4. Quick start

**Section heading:** `Start with a session and a client`

**Intro copy:**

> Add `openstack-core` and the clients you need using pinned GitHub tags. For
> example, Keystone authentication plus Nova and Glance:

```toml
[dependencies]
openstack-core = { git = "https://github.com/tikloud/openstack-rust", tag = "v2026.2.0" }
openstack-keystone = { git = "https://github.com/tikloud/openstack-keystone-rs", tag = "v30.0.0" }
openstack-nova = { git = "https://github.com/tikloud/openstack-nova-rs", tag = "v34.1.0" }
openstack-glance = { git = "https://github.com/tikloud/openstack-glance-rs", tag = "v33.0.0" }
```

**Optional code detail:** a short authenticated-client sketch may be shown only
after it is compiled as an example in a client repository or documentation test.
Until then, link to
[Keystone usage](https://github.com/tikloud/openstack-keystone-rs#authentication)
and [openstack-core](https://github.com/tikloud/openstack-rust).

**Supporting links:**

- `How authentication and sessions work` → organization architecture docs
- `Browse all repositories` → <https://github.com/tikloud>

## 5. Architecture overview

**Section heading:** `Small core, focused clients, one shared session`

A simple three-layer diagram with text equivalents:

1. **Applications** — your service or the planned Tikloud console
2. **Service clients** — Keystone, Nova, Glance, Neutron, Cinder and others
3. **`openstack-core`** — session, token provider, catalog, endpoints and errors
4. **OpenStack APIs** — reached over HTTPS

**Caption:**

> Service clients depend on `openstack-core`, not on each other. Applications
> can use Keystone authentication or bring their own token provider.

Link: [Architecture in detail](https://github.com/tikloud/tikloud/blob/main/docs/architecture.md)

The diagram must also exist as accessible text/HTML, not only as an image.

## 6. Console teaser

**Section heading:** `A Rust-native console, in design`

Use a clearly marked badge: `Design phase — no application code yet`.

**Copy:**

> The planned Tikloud console is a Horizon-style interface on top of the
> existing OpenStack APIs. It uses Topcoat for server-rendered pages, Axum for
> HTTP and JSON endpoints, Toasty for persistence, and the Tikloud clients for
> OpenStack access.
>
> Tokens stay server-side, OpenStack remains authoritative, and Toasty holds
> local state plus a refreshable inventory cache.

**Links:**

- `Read the console design` → <https://github.com/tikloud/console>
- `Architecture` → <https://github.com/tikloud/console/blob/main/docs/architecture.md>
- `Product scope` → <https://github.com/tikloud/console/blob/main/docs/product-scope.md>

Do not show screenshots, feature checkmarks or "coming soon" dates; none exist
yet. If status changes, update this section and the status strip together.

## 7. Documentation and links

A compact link grid:

| Link | Target |
|---|---|
| Main documentation | <https://github.com/tikloud/tikloud#documentation> |
| Repository catalog | <https://github.com/tikloud/tikloud/blob/main/docs/repositories.md> |
| OpenStack support | <https://github.com/tikloud/tikloud/blob/main/docs/openstack-support.md> |
| Architecture | <https://github.com/tikloud/tikloud/blob/main/docs/architecture.md> |
| Versioning and releases | <https://github.com/tikloud/tikloud/blob/main/docs/versioning.md> |
| Development guide | <https://github.com/tikloud/tikloud/blob/main/docs/development.md> |
| Console design | <https://github.com/tikloud/console#documentation> |
| All repositories | <https://github.com/tikloud> |

## 8. Footer

- `© 2026 Tikloud`
- `Apache-2.0 licensed`
- `Tikloud is an independent organization and is not an official OpenStack project.`
- `OpenStack is a registered trademark of the OpenInfra Foundation.`
- Optional: link to the selected repository's `SECURITY.md` and GitHub
  organization.

No newsletter signup, contact form or chat widget in the initial page unless a
real destination is configured.

## Metadata and social copy

- **Page title:** `Tikloud — Rust for OpenStack`
- **Meta description:** `Typed Rust clients, shared authentication and tooling
  for OpenStack 2026.2, plus the design of a Rust-native console.`
- **Open Graph title:** `Tikloud — Rust for OpenStack`
- **Open Graph description:** same as the meta description.
- **Social image:** to be designed; must not rely on text alone and must stay
  legible at small sizes.
- **Canonical URL:** final public origin plus `/`.

## Calls to action and conversion goals

The initial page has no lead capture. Success means a visitor can reach a
client repository, copy the dependency snippet and find the main documentation
in one or two clicks.

Primary actions, in priority order:

1. Explore the supported clients.
2. Open the documentation.
3. Visit the GitHub organization.

## Things not to say

- "Production-ready" or "battle-tested" without evidence.
- "Drop-in replacement" for Horizon, openstacksdk, python clients or any
  OpenStack service.
- "Supports every OpenStack API"—coverage is 14 specified services.
- "Official OpenStack project" or implying endorsement by the OpenInfra
  Foundation.
- That the console can be tried or downloaded today.
- Performance, security certification or compliance claims not backed by
  published tests.
