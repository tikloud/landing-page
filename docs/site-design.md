# Site design

## Scope

A single public discovery page for **Ti Kloud**, a managed PaaS cloud provider
based in La Réunion. It is planned for **`https://tikloud.org`** (domain
ownership to confirm). Content is defined in [`content.md`](content.md)
(English). Final public copy must be produced and reviewed in both French and
English before launch; this repository's design documentation stays in English.

The site has no authentication, dashboard, blog, pricing calculator, search or
customer data. The Console is a separate application at
`https://console.tikloud.org`.

Design must work equally well as:

- static HTML/CSS/JS hosted on GitHub Pages or another static host, or
- a Topcoat web application page.

Visual and structural choices should not depend on a framework.

## Information architecture and locales

French is the default. Every section exists in French and English with
equivalent meaning.

Proposed URL strategy (finalized with hosting):

- French canonical: `https://tikloud.org/fr/` (or French at `/` with
  redirects/`hreflang` from `/en/`; pick one and use consistently).
- English: `https://tikloud.org/en/`.
- Root `/` redirects/serves French default with a visible language switch.
- Language switch links to the **same section** in the other locale and updates
  `<html lang>`, canonical and `hreflang` links.

```text
/{locale}/ (single page)
├── Header
│   ├── Brand Ti Kloud → top
│   ├── Section links: Pourquoi · Offres/Plateforme · Console · Documentation
│   ├── Language switch FR|EN
│   └── CTA (launch list/contact or Open Console)
├── #hero + pre-launch status strip
├── #pourquoi / #why (four value cards)
├── #offres / #platform (planned capabilities + “being defined” notice)
├── #fonctionnement / #how (four steps)
├── #console (design-phase panel)
├── #documentation (docs/developer links)
├── #faq
├── #contact (real destination only; or contact email)
├── Footer legal/trademark
```

Anchor IDs should be stable and locale-appropriate or shared (e.g. section IDs
can use English keys internally while visible headings are localized). The
language switch must preserve the current section anchor.

## Text wireframe — desktop (French shown; English mirrors it)

```text
┌────────────────────────────────────────────────────────────────────────┐
│ Ti Kloud     Pourquoi  Offres  Console  Documentation   FR|EN  [CTA]   │
├────────────────────────────────────────────────────────────────────────┤
│  CLOUD PAAS · LA RÉUNION                                               │
│  Le cloud PaaS, pensé et opéré depuis La Réunion.      [abstract motif]│
│  Ti Kloud prépare une plateforme PaaS managée...                       │
│  [Rejoindre le lancement]  [Découvrir la plateforme]                   │
│  ⓘ Ti Kloud est en cours de préparation...                            │
├────────────────────────────────────────────────────────────────────────┤
│  Pourquoi Ti Kloud                                                     │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐  │
│  │ Basé à       │ │ PaaS managé  │ │ Français &   │ │ Opérations   │  │
│  │ La Réunion   │ │              │ │ anglais      │ │ lisibles     │  │
│  └──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘  │
├────────────────────────────────────────────────────────────────────────┤
│  Ce que Ti Kloud prépare        [Offres en cours de définition]        │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐  │
│  │ Applications │ │ Bases de     │ │ Organisations│ │ Console web  │  │
│  │ & conteneurs │ │ données      │ │ & projets    │ │              │  │
│  └──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘  │
├────────────────────────────────────────────────────────────────────────┤
│  Comment ça marche : 1 Compte → 2 Projet → 3 Déploiement → 4 Suivi     │
├────────────────────────────────────────────────────────────────────────┤
│  Console Ti Kloud   [Conception — pas encore disponible]               │
│  Copy + lien vers la conception ; CTA Console seulement une fois live │
├────────────────────────────────────────────────────────────────────────┤
│  Pour les équipes techniques — liens documentation                     │
├────────────────────────────────────────────────────────────────────────┤
│  Questions fréquentes                                                  │
├────────────────────────────────────────────────────────────────────────┤
│  Contact / liste de lancement (si destination réelle)                  │
├────────────────────────────────────────────────────────────────────────┤
│  © 2026 Ti Kloud · Indépendant · OpenStack marque déposée · Légal      │
└────────────────────────────────────────────────────────────────────────┘
```

## Visual direction

- **Mood:** regional, trustworthy, modern infrastructure; calm and concrete, not
  “crypto-sovereignty” or generic sci-fi.
- **Palette:** neutral surfaces + one distinctive primary accent (ocean/teal or
  lagoon blue suited to La Réunion), clear semantic colors for status/warnings.
  Verify contrast in both languages/components.
- **Typography:** high-quality sans-serif for headings/UI and optional
  monospace for technical labels. System fonts first; locally hosted subset
  fonts only if needed, avoiding third-party requests.
- **Imagery:** abstract topographic/ocean/network motifs in CSS/SVG rather than
  stock photos of servers or fake dashboards. No fake Console screenshots.
- **Cards:** simple borders/surfaces, generous spacing, clear hierarchy. Mark
  planned capabilities with text, not color alone.
- **Language switch:** compact `FR | EN` treatment; active locale indicated
  semantically (`aria-current`) and visually not by color alone.
- **Motion:** minimal; respect `prefers-reduced-motion`.
- **Icons:** small inline SVG, decorative or accessibly labeled; avoid an icon
  font/library dependency.

CSS custom properties define colors, spacing, radii, typography and max widths
for consistency across static or Topcoat implementations.

## Layout and responsive behavior

| Viewport | Layout |
|---|---|
| Wide desktop (≥1200px) | Content width 1120–1200px; hero two-column or centered with decorative motif; value/offer cards 4 columns |
| Desktop/tablet (768–1199px) | 24px gutters; cards 2–3 columns; header may compress |
| Mobile (<768px) | Single column; 16–20px gutters; cards 1 column; menu button; language switch visible; taps ≥44px |

Rules:

- No horizontal scrolling at 320px.
- Content usable at 200% zoom without loss.
- French text expansion (typically longer than English) must fit buttons, nav
  and cards without truncating meaning.
- The hero motif is decorative (`aria-hidden`) and hidden on narrow screens if
  it harms readability.
- Sticky header optional; account for anchor offset via `scroll-margin-top`.

## Components

### Header/navigation

- Brand links to top/home in current locale.
- Section links; mobile menu toggles with `aria-expanded`/`aria-controls`,
  Escape-to-close, focus management and a no-JS fallback.
- Language switch preserves current section and query/fragment where possible.
- Primary CTA changes by launch stage; pre-launch CTA only appears when a real
  contact/waitlist destination exists. After launch, `Ouvrir la console` /
  `Open the Console` goes to `https://console.tikloud.org`.

### Hero and status strip

- Clear eyebrow (`Cloud PaaS · La Réunion`), H1, concise supporting paragraph,
  two CTAs.
- Pre-launch status banner is persistent, text-based, localized and not
  dismissible into invisibility across sessions unless product decides.
- No fake metrics/social proof.

### Value cards and planned offerings

- Text labels + short copy, equal-height grid with DOM order matching reading
  order.
- Offerings section carries the localized “being defined” notice adjacent to
  cards, not hidden in a footnote.
- No pricing cards/amounts until pricing is approved and published in global
  docs.

### Steps/how it works

Ordered list with semantic `<ol>`, concise steps, works without CSS/JS.

### Console panel

- Clearly marked design phase (`Conception — pas encore disponible` /
  `Design phase — not available yet`) until Console is live.
- Links to Console design docs; no disabled fake “Sign in” button.

### FAQ

Native `<details>/<summary>` or accessible accordion; content readable without
JS if details are used; FAQ copy mirrors global docs/claims.

### Contact / launch list

- Do not render the form until backend endpoint, spam protection, privacy
  notice/consent and data retention exist.
- If only a contact email is available, show it (mailto with obfuscation
  balanced against accessibility) instead of a form.
- Success/error messages localized and accessible (`aria-live`).

### Footer

- Copyright, independence/trademark notice, legal/privacy links (real pages or
  sections published before go-live), docs link.
- No newsletter/chat widgets/third-party trackers initially.

## Page states and behavior

- **JavaScript disabled:** content, anchors, language switch and FAQ remain
  usable; only mobile menu enhancement/copy feedback may degrade.
- **Fonts/assets slow:** system fallback prevents invisible text.
- **Pre-launch vs post-launch:** content and CTA variants deployed together in
  both languages; no stale CTA after Console opens.
- **Error/404:** static host default/404 page acceptable; server variant
  provides localized 404 if routes can fail.
- **Theme:** light mode default; dark mode optional later via tokens and
  `prefers-color-scheme`, contrast verified both.

## Privacy

- No analytics, advertising pixels, session recording, fingerprinting or
  third-party embeds initially.
- No non-essential cookies; no cookie banner needed while only essential
  storage is used.
- Contact/list form (when added) collects minimal data with bilingual privacy
  notice and documented retention.
- External links go directly to GitHub/Console/docs without tracking parameters.

## Open design questions

- Logo/wordmark and final palette/typography.
- URL strategy for French/English (`/fr`, `/en` vs root default).
- Contact/waitlist backend and legal documents before launch.
- Static vs Topcoat web application implementation; see [`hosting.md`](hosting.md).
- Whether the launch-page includes a short product-availability table/roadmap.
