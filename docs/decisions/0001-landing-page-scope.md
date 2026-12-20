# ADR 0001: Ti Kloud landing page scope

- **Status:** Accepted (supersedes earlier SDK-focused landing scope)
- **Date:** 2026-12-20

## Context

Ti Kloud is a managed **PaaS cloud provider based in La Réunion**. Its public
landing page should help prospective customers discover the project, understand
the planned PaaS offering and reach the Console, documentation or contact
channel. Earlier landing-page design was centered on the Rust OpenStack SDK
repositories; that is internal platform foundation, not the public product
story.

French is the primary language for the La Réunion audience, with English
available. The landing page is a separate repository from the Console
(`console.tikloud.org`) and global docs (`tikloud/tikloud`).

## Decision

1. Create `tikloud/landing-page` for the public discovery site, intended for
   `https://tikloud.org` (domain to confirm).
2. Target prospective Ti Kloud customers, not SDK consumers; position Ti Kloud
   as managed PaaS based in La Réunion.
3. Make the page **bilingual French/English with French default**, including
   content, metadata, FAQs, CTAs and legal notices.
4. Keep the first phase **design documentation only**: no site code, framework,
   images, CI or hosting configuration yet.
5. Treat the exact launch catalog, pricing, SLAs, certifications, legal entity
   and contact/waitlist destination as open decisions. Public copy must mark
   planned capabilities and pre-launch status honestly.
6. Leave static-vs-Topcoat hosting open until the criteria in
   [`hosting.md`](../hosting.md) are reviewed; choose URL/locale and domain
   strategy before implementation.
7. Source product facts from `tikloud/tikloud`, Console status from
   `tikloud/console`, and never publish unverified claims.

## Consequences

- Landing copy/design aligns with the managed PaaS product direction and
  La Réunion audience.
- Bilingual maintenance and claim verification become part of every public
  change.
- The site does not use Horizon/OpenStack terminology or SDK repository cards as
  its main story.
- Pre-launch CTA cannot go live until a real contact/waitlist destination (or
  live Console) exists; no fake forms.
- Implementation/hosting/domain ownership remain open and must be resolved
  before coding.

## Follow-up decisions

- Static vs Topcoat web application implementation and hosting provider.
- Domain/DNS/TLS ownership and apex/www + `/fr`/`/en` URL scheme.
- Final visual identity/logo/palette.
- Contact/waitlist backend or email address.
- Legal entity, legal notice and privacy policy before collecting data.
- Launch catalog/pricing content once approved globally.
