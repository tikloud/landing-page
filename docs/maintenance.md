# Maintenance

## Source-of-truth rules

The landing page is a public summary. Update facts in the source repositories
first, then synchronize both French and English copy.

| Landing-page fact | Source of truth | How to check |
|---|---|---|
| Ti Kloud positioning, mission, target customers | `docs/product.md` in `tikloud/tikloud` | Read current approved product docs |
| Launch status / public claims | `tikloud/tikloud` roadmap/status and product docs | Confirm product approval for any availability statement |
| Planned services / launch catalog | `tikloud/tikloud` product docs (must list approved catalog/limits/status) | Do not invent offers/prices |
| Pricing, plans, trials | Global product/billing docs when decided | Until then: “not announced” |
| Console availability/features/status | `tikloud/console` docs and actual deployment at `console.tikloud.org` | Do not link as available until live and approved |
| Console URL | `<https://console.tikloud.org>` | Confirm DNS/TLS/app live before primary CTA |
| Documentation links | `tikloud/tikloud` and target repositories | Verify URLs and anchors |
| Contact/waitlist destination | Global product/legal decision | Must be real, monitored and privacy-reviewed |
| Legal entity/notices/privacy | Approved legal documents | Publish bilingual pages before collecting data |
| Language strings FR/EN | English brief in `docs/content.md` + product docs | Produce and review equivalent French public copy before launch |

As of 20 December 2026, verified facts for landing copy:

- Ti Kloud is a managed PaaS cloud provider based in La Réunion (planned
  positioning).
- Product status: **pre-launch**; Console and service offerings are not yet
  available.
- Planned capabilities: applications/containers and managed databases under
  consideration; exact catalog/pricing/SLAs/certifications not announced.
- Billing in the Console is a later phase.
- Languages: French default, English available (planned).
- Console is design-only in `tikloud/console`; no public Console website exists.

## Update triggers

### Product direction or launch stage changes

Update in both languages and across all metadata/FAQ/CTA variants:

- pre-launch status banner and CTA (launch list/contact vs Open Console);
- offerings cards and “being defined” notice;
- Console section badge/link;
- FAQ answers (availability, pricing, services, languages, hosting);
- hero/supporting copy and Open Graph/Twitter/meta descriptions;
- legal/footer links if entity/policies change.

Only remove the pre-launch banner/design badge when global product docs and the
Console deployment confirm the new state, and when a real CTA destination
exists.

### A launch service/catalog/pricing decision

Update:

- planned-offering cards and labels in FR and EN;
- terms/limits statements and any pricing/FAQ answers once approved;
- any “being defined” notice if catalog is finalized;
- documentation links.

Do not publish a service, price, trial or SLA before it is approved in global
docs and legal review where needed.

### Console becomes available

Update both languages together:

- Console section badge/description and docs links;
- primary CTA to `https://console.tikloud.org` (verified live);
- status banner/launch-stage content;
- FAQ about Console availability;
- header/nav CTA on all pages.

### Contact/waitlist or privacy/legal changes

Update forms/email links, consent text, privacy policy links, confirmation
messages, data retention documentation and both languages. Never launch a form
without a working endpoint, spam protection and a published privacy notice.

### Domain, locale URL or hosting change

Update:

- canonical URLs, `hreflang`, language switch and sitemap;
- CTA/console/docs links that rely on the public origin;
- social image URLs/OG metadata;
- redirects (apex/www and `/` default locale).

### Documentation/repository moves

Run a full link check and update both language docs; remember anchors and
default branches (`main`).

## Pre-publication checklist

Before deploying landing-page changes:

- [ ] Product status and claims match `tikloud/tikloud` product/roadmap docs.
- [ ] No pricing, availability, SLA, certification or customer claims without
      approval/evidence.
- [ ] Console CTA/link only points to a live Console when status says available.
- [ ] Offerings are marked as being defined while catalog is open.
- [ ] French and English sections are semantically equivalent and complete.
- [ ] Language switch works and preserves the section; `<html lang>` is correct.
- [ ] Canonical URLs and reciprocal `hreflang` are correct for `tikloud.org`.
- [ ] Contact/waitlist destination is real, monitored and privacy-reviewed.
- [ ] Legal notice/privacy links/consent are present and bilingual.
- [ ] All internal anchors and external links resolve; HTTPS used.
- [ ] No lorem ipsum/TODO/placeholder text or fake screenshots/logos.
- [ ] Accessibility checks (keyboard, contrast, zoom, FR/EN text expansion)
      pass.
- [ ] Performance budgets pass on mobile/desktop for both locales.
- [ ] No analytics/trackers/third-party requests added without privacy review.
- [ ] Source/build and published artifact are in sync.

## Link and translation checks

- CI/routine should check internal links/anchors, external links (advisory for
  transient failures), missing FR/EN keys/sections and unintended English-only
  content.
- Review translation parity at least at each release/status change; machine
  translation is not published without human review.
- Run Lighthouse/accessibility checks for both `/fr` and `/en` after visual or
  route changes.

## Cadence and ownership

- Content updates are required on every launch-stage, catalog, pricing, Console
  or legal status change; no arbitrary release schedule is required.
- Monthly review checks external links, product status, contact destination and
  “as of” facts.
- Once implementation/hosting is chosen, assign an owner for domain/DNS, TLS,
  hosting account, CI/deploy secrets, accessibility/performance checks and legal
  content updates.
- Until implementation, `tikloud/landing-page` is maintained by Ti Kloud
  maintainers as documentation.
