# Landing page content — English

[Français](content.fr.md) | **English**

## Editorial rules

- French is the primary public language for La Réunion; every page/section has
  an equivalent English version.
- Talk to customers: applications, data, projects, teams and managed operations.
  Do not make OpenStack, Keystone, Nova or Rust clients the center of the public
  story.
- The product is **pre-launch**: never present the Console, offerings, pricing,
  SLAs, certifications or availability as live.
- PaaS capabilities are “planned / being defined” until the launch catalog is
  approved in global Ti Kloud docs.
- Do not claim latency, availability, sovereignty, cost savings or compliance
  without evidence/legal review.
- Calm, clear, concrete tone; no superlatives or marketing jargon.
- The copy below is a writing brief. Pre-launch/post-launch variants must be
  prepared and activated together in FR and EN.

## Navigation

| Element | Label EN | Target |
|---|---|---|
| Brand | Ti Kloud | top / home |
| Link | Why Ti Kloud | `#why` |
| Link | Platform | `#platform` (or “Services”) |
| Link | Console | `#console` |
| Link | Documentation | `#documentation` |
| Language | `FR | EN` | language switch preserving section |
| Action | `Join the launch list` / `Contact us` (pre-launch) · `Open the Console` (post-launch) | real configured destination; console.tikloud.org only once live |

On mobile, navigation sits behind an accessible menu button. Language switcher
stays visible in the header.

## 1. Hero

**Eyebrow:** `PaaS cloud · La Réunion`

**Primary heading:** `Managed PaaS cloud, built and operated from La Réunion.`

**Supporting copy:**

> Ti Kloud is building a managed PaaS platform to deploy and operate your
> applications and data close to home, with a French-first experience and local
> support.

**Calls to action:**

- Primary (pre-launch): `Join the launch list` → real contact/waitlist
  destination (configure; never show a fake form).
- Secondary: `Discover the platform` → `#platform`.
- Post-launch: `Open the Console` → `https://console.tikloud.org` and `Read the
  documentation` → Ti Kloud docs.

**Status strip (verified fact):**

`Ti Kloud is in preparation. The Console and service offerings are not yet
available.`

Do not show customer counts, logos or performance figures until real and
verified.

## 2. Why Ti Kloud

Four short cards.

### `Based in La Réunion`

> Ti Kloud is designed for organizations and developers in La Réunion and the
> Indian Ocean: same time zone, same language, a nearby team.

### `Managed PaaS, not raw infrastructure`

> Focus on your applications and data. Ti Kloud operates the managed platform
> underneath; you do not have to run OpenStack or raw cloud infrastructure.

### `French and English`

> The site, Console, emails and product documentation are designed in both
> languages, with French as the default.

### `Legible operations`

> Every deployment or action produces a followable operation and an
> understandable error with a request ID. Usage and quotas are visible in the
> Console.

Do not promise SLAs, numeric latency, certifications or fully local hosting
without validation in global docs.

## 3. Planned platform / services

**Heading:** `What Ti Kloud is building`

**Required notice:** `Offerings are being defined — catalog, limits and pricing
will be announced before launch.`

Cards (candidate capabilities, not commercial commitments):

- **Applications and containers** — “Deploy and operate your applications in a
  managed PaaS environment without managing underlying servers.”
- **Managed databases** — “Use databases provisioned and monitored by Ti Kloud,
  with connection information available in the Console.”
- **Organizations and projects** — “Work as a team, isolate environments and
  track quotas and usage.”
- **Web Console** — “Manage organizations, projects and resources from
  `console.tikloud.org`, in French or English.”

If a capability is dropped before launch, remove the card from both languages
and metadata. Do not show invented prices, plan names or “Try for free” buttons
without a product decision.

## 4. How it works

Four simple steps:

1. **Create your Ti Kloud account** and organization.
2. **Create a project** for your application or team.
3. **Deploy and configure** applications and databases from the Console.
4. **Track operations, quotas and usage** in one place.

Closing line: “Ti Kloud operates the infrastructure; you drive your product.”

## 5. Console

**Badge:** `Design phase — not available yet`

**Heading:** `Your Ti Kloud workspace`

**Copy:**

> The Ti Kloud Console (`console.tikloud.org`) will bring together management of
> your organizations, members, projects and PaaS resources. It will be available
> in French and English, with team-oriented flows and clear operation tracking.

**Links (design phase):**

- `Explore the Console design` → <https://github.com/tikloud/console>
- Only once `console.tikloud.org` is live: primary `Open the Console` button.

Do not show invented screenshots or a “Sign in” button to an unavailable
Console.

## 6. Developers and documentation

**Heading:** `For technical teams`

**Copy:**

> The Ti Kloud platform is built on open engineering components with OpenStack
> underneath. Global documentation describes the product, platform, security
> and technical repositories.

**Links:**

- `Ti Kloud documentation` → <https://github.com/tikloud/tikloud#documentation>
- `Platform architecture` → <https://github.com/tikloud/tikloud/blob/main/docs/architecture.md>
- Optional `Ti Kloud on GitHub` → <https://github.com/tikloud>

Do not present the Rust OpenStack clients as the product sold to customers.

## 7. FAQ

- **Where is Ti Kloud based?** In La Réunion. Hosting, backup and data-location
  details will be published before launch.
- **Is this OpenStack?** Ti Kloud uses OpenStack internally, but you use a
  managed PaaS platform: you do not manage OpenStack or its credentials.
- **What services will be available at launch?** The catalog is being defined;
  offerings, limits and terms will be announced before opening.
- **What does it cost?** No pricing is announced yet. Console billing is planned
  for a later phase.
- **Which languages are supported?** The site and Console are planned in French
  (default) and English.
- **How can I be notified at launch?** Join the launch list / contact us through
  the destination published on this page once available.

Every answer must remain true after launch; review the FAQ alongside global docs.

## 8. Contact / launch list

- Form: email (+ privacy-policy consent, optional needs/use case) — **only**
  after the backend and privacy policy exist.
- Alternative: published contact email address.
- Bilingual success message and confirmation email.
- No fake contact database or dummy form.

## 9. Footer

- `© 2026 Ti Kloud`
- `Ti Kloud is an independent project and is not an official OpenStack project.`
- `OpenStack is a registered trademark of the OpenInfra Foundation.`
- Links: legal notice, privacy policy, contact, documentation (published before
  going live).
- No third-party newsletter/chat/widget at launch.

## Metadata and social sharing

- **FR title:** `Ti Kloud — Cloud PaaS managé à La Réunion`
- **FR meta description:** `Ti Kloud prépare un cloud PaaS managé basé à La
  Réunion : déployez et exploitez vos applications et données, en français et en
  anglais.`
- **EN title:** `Ti Kloud — Managed PaaS cloud from La Réunion`
- **EN meta description:** `Ti Kloud is building a managed PaaS cloud based in
  La Réunion: deploy and operate your applications and data, in French and
  English.`
- **Open Graph:** localized title/description, 1200×630 social image with
  legible text and alternative, localized canonical URLs and FR/EN `hreflang`.

## Pre-launch / post-launch variants

| Element | Pre-launch | Post-launch |
|---|---|---|
| Primary CTA | `Join the launch list` (only with real destination) | `Open the Console` → `https://console.tikloud.org` |
| Status strip | “in preparation” | Remove or state actual availability |
| Console section | Design badge + docs link | Console link + actually available features |
| Offerings | “being defined” | Real catalog/limits, pricing if announced |
| Pricing FAQ | “no pricing announced” | Answer aligned with actual offer |

## Do not write

- “Certified sovereign cloud”, “100% sovereign” or unsupported sovereignty
  claims.
- “GDPR certified”, “ISO 27001”, “HDS”, “SOC 2” without real certification.
- “Official Horizon alternative”, “official OpenStack project”.
- “Free”, “unlimited”, “99.99% SLA” or multi-region availability.
- “OpenStack-compatible API” for the customer offering (the PaaS hides
  OpenStack).
- Fictional customer names, testimonials or logos.
