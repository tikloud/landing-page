# ADR 0001: Landing page scope and documentation-first phase

- **Status:** Accepted
- **Date:** 2026-12-20

## Context

Tikloud needs a public landing page to introduce its Rust OpenStack clients,
shared foundation and planned console. Two technology paths are plausible:

1. a static site hosted on GitHub Pages, which has minimal operational cost;
2. a Topcoat + Axum Rust service, which matches the planned console stack but
   requires a server/domain and adds operational scope.

Topcoat is early-stage and does not currently provide static export (it is on
its roadmap). Choosing a stack before the content, accessibility, performance
and maintenance needs are written down would risk rework.

## Decision

1. Create `tikloud/landing-page` as a public Apache-2.0 repository.
2. In the first phase, include **documentation only**: content outline, site
   design, accessibility/performance requirements, hosting options, maintenance
   rules and this decision record.
3. Define the product as a **single public landing page** with no
   authentication, dynamic backend requirements, analytics or lead capture.
4. Leave the implementation stack and hosting decision explicitly open until
   the criteria in [`hosting.md`](../hosting.md) are reviewed.
5. Treat these sources as canonical:
   - versions and service metadata: `tikloud/openstack-rust`;
   - organization/architecture/service scope: `tikloud/tikloud`;
   - console status and design: `tikloud/console`.
6. Do not add site code, CI, Dependabot, Pages configuration or deployment
   artifacts in this phase.

## Consequences

- The content and requirements can be reviewed before committing to static or
  server-rendered tooling.
- The repository stays lightweight and has no runtime or dependency surface yet.
- Implementation is blocked on a hosting/stack decision; the next concrete step
  is to review the two options and, if Topcoat is desired, run a small spike.
- Facts on the future page may become stale between releases; the maintenance
  checklist defines the required synchronization points.
- If a static site is chosen, the page will not use Topcoat/Axum/Toasty despite
  the organization's broader Rust stack; this is an accepted trade-off for a
  single informational page.
- If Topcoat + Axum is chosen, the project takes on hosting/security/patching
  responsibilities and cannot be hosted directly on GitHub Pages.

## Follow-up decisions

- Static vs Topcoat + Axum implementation.
- Static generator/build tooling (if static).
- Hosting target and custom domain.
- Visual identity (logo/wordmark, palette, typography).
- CI, Dependabot and branch protection once implementation files exist.
