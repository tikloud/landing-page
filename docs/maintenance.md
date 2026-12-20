# Maintenance

## Source-of-truth rules

The landing page reproduces a small amount of information from other
repositories. Never edit facts here first; update the source, then synchronize
the page.

| Landing-page fact | Source of truth | How to check |
|---|---|---|
| Current OpenStack series/codename | `tooling/openstack-release.json` in `tikloud/openstack-rust` | Read `series`, `codename` |
| Core version/tag | same file (`core_version`) | `core_version` plus `v` prefix |
| Service client versions | same file (`services`) | Per-service values; match release tags |
| Service/crate/repository list | `tooling/services.json` in `tikloud/openstack-rust` and `docs/repositories.md` in `tikloud/tikloud` | Compare count and names |
| Client status (released/CI green) | GitHub Releases and Actions in each repository | Check latest release tag and CI run |
| Console status | `tikloud/console` README and docs | Confirm whether still design-only or implemented |
| Documentation/repository links | Target repositories | Verify URL and anchor exist |
| Supported/unsupported OpenStack scope | `docs/openstack-support.md` in `tikloud/tikloud` | Read scope sections |
| License/trademark wording | `tikloud/tikloud` README/LICENSE and console docs | Use the approved footer copy |

As of 20 December 2026, the verified facts are:

- OpenStack `2026.2` (Hibiscus)
- 14 service clients released
- service tags: Keystone `v30.0.0`, Glance `v33.0.0`, Nova `v34.1.0`,
  Placement `v16.0.0`, Neutron `v29.0.0`, Cinder `v29.3.0`, Swift `v2.38.3`,
  Ironic `v39.1.0`, Octavia `v19.0.0`, Designate `v23.0.0`, Manila `v23.0.2`,
  Barbican `v23.0.0`, Magnum `v23.0.0`, Cyborg `v17.0.1`
- `openstack-core` `v2026.2.0`
- console: design documentation only

## Update triggers

### A service client release

Update:

- the service's version in the client grid/table in the page;
- any quick-start snippet that pins that service;
- the "14 service clients" count only if the number changed (not for a patch);
- any status strip or Open Graph/social copy that mentions a version.

Run the checklist below, then verify the target repository's release actually
exists with the new tag.

### A new OpenStack release series

Update all of:

- OpenStack series/codename and service versions;
- all 14+ client versions and the quick-start snippet;
- core version;
- links to organization support/versioning docs;
- console compatibility notes if the console declares an OpenStack series;
- page title/meta description if they carry the release.

This is a coordinated update across `openstack-rust` manifest, `tikloud/tikloud`
docs, client releases and this repository.

### A client-only revision (`+client.N`)

If the page displays only the upstream service version, decide whether the badge
shows the released tag (`v34.1.0+client.1`) or just the service version. Prefer
showing the actual tag if it is presented as a release; keep quick-start snippets
on the precise tag consumers should use.

### A new service client repository

Update:

- client count and cards/table;
- link grid/repository map references if present;
- any "missing services" wording if the new service was previously in the
  excluded list (the organization docs own that list; link rather than duplicate
  it here);
- ordering and accessibility grouping.

### Console status change

The console section and status strip must change together:

- while design-only: retain "Design phase — no application code yet", no
  screenshots or trial links;
- when implementation exists: update description, add tested links to the
  repository/docs, and avoid claiming deployed availability until a public URL
  exists;
- remove the "in design" badge only when the console repository says otherwise.

### Documentation or repository rename/move

Update every affected link and anchor, run a link checker, and verify external
links from the built page. Remember GitHub default-branch renames (`master` to
`main`) and README anchor changes.

### Copyright year

Update the footer year when appropriate; do not backdate content.

## Pre-release content checklist

Before publishing a change to the landing page:

- [ ] OpenStack release/codename matches `tooling/openstack-release.json`.
- [ ] Client count and ordering match `docs/repositories.md`.
- [ ] Each displayed client version has a matching GitHub Release tag.
- [ ] Quick-start tags all exist and point to tested commits.
- [ ] Core version/tag matches the support repository release.
- [ ] Console status matches `tikloud/console` documentation.
- [ ] All links resolve, including anchor fragments where checked.
- [ ] No "production-ready", "official OpenStack", or unimplemented claims.
- [ ] Footer includes independent-project and trademark notices.
- [ ] Accessibility and performance checks from
      [`accessibility-and-performance.md`](accessibility-and-performance.md)
      pass after any visual/template change.
- [ ] No analytics/tracking/third-party requests were introduced without review.
- [ ] Build source (if any) and published output are in sync.

## Link checker

For a static site, a CI link checker should crawl the built output and report
broken internal/external links without failing on transient host outages
(separate hard-fail internal links from advisory external checks).

For documentation-only changes now, at minimum verify links with a repository
link checker or a local script before committing.

## Ownership and cadence

- Content updates are required on every client release or status change, not on
  an arbitrary schedule.
- A monthly review checks external links, console status and the "as of" facts,
  even if no release occurred.
- The implementation/hosting owner (to be assigned when a stack is chosen) is
  responsible for uptime, TLS/domain renewal, dependency updates and deployment
  security.
- Until implementation starts, `tikloud/landing-page` is maintained by the
  organization maintainers as documentation.
