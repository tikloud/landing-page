# Accessibility and performance

## Accessibility target

The Ti Kloud landing page must meet **WCAG 2.2 AA** in French and English,
whether implemented as a static site or a Topcoat web application. Accessibility is
part of done, not a later polish pass.

### Structure and semantics

- One `<h1>` in the hero; sections use `<h2>` and cards use `<h3>` logically.
- Landmarks: `header`, `nav`, `main`, sections with accessible names when
  needed, `footer`.
- `<html lang="fr">` or `lang="en"` matches the active locale. The language
  switch updates the language attribute and links to the equivalent section in
  the other language.
- Headings/links read naturally in both languages; external links that open a
  new tab must indicate it accessibly.
- Plans/offerings and status notices are text, not image-only.
- Decorative motifs/icons use `aria-hidden`; meaningful images have concise alt
  text.
- The language switch's active state is conveyed semantically (e.g.
  `aria-current`) and not by color alone.

### Keyboard and focus

- All links, menu controls, FAQ disclosures, language switch and contact form
  controls work by keyboard in logical order.
- Visible focus indicator with ≥3:1 contrast; no outline removal without
  equivalent replacement.
- Skip link to main content.
- Mobile menu exposes state (`aria-expanded`, `aria-controls`), closes with
  Escape and manages focus.
- Native `<details>/<summary>` for FAQ is preferred; custom accordions must be
  equally keyboard accessible.
- No keyboard traps or hover-only functionality.

### Color and contrast

- Normal text ≥4.5:1; large text ≥3:1; UI boundaries/focus indicators ≥3:1.
- Status/pre-launch notices use text/icon as well as color.
- Verify both themes if dark mode is offered.
- French/English text expansion must not clip at zoom.

### Motion, sizing, forms

- Respect `prefers-reduced-motion` for reveals, scrolling and transitions.
- No autoplaying media, carousels or time-limited interactions.
- Works at 320px width without horizontal scroll and at 200% zoom; text
  spacing overrides do not clip content.
- Contact/waitlist form (added later) has labels, instructions, localized error
  association, privacy consent and accessible success/error live region.
- Do not render a fake/disabled form before backend/privacy docs exist; publish
  a real email contact instead.

### Assistive-technology checks before release

- Keyboard-only traversal of nav, language switch, CTAs, FAQ and contact form.
- Screen reader spot-check in French and English (VoiceOver Safari or NVDA
  Firefox or equivalent).
- 200% zoom / 320px reflow / reduced motion / forced-colors for critical
  controls.
- Automated axe checks are supplementary, not a replacement.

## Performance

Content-first and fast on low-end mobile and slow connections in La Réunion.

### Budgets (targets before measurement)

| Resource | Target |
|---|---|
| Initial HTML | < 25 KB uncompressed per locale page |
| Critical CSS | < 15 KB uncompressed; render-blocking only for above-fold |
| JavaScript | 0–10 KB uncompressed for static version; no framework runtime |
| Fonts | System fonts preferred; if custom, ≤2 WOFF2 subsetted files, localized glyph coverage, `font-display: swap` |
| Images/illustrations | SVG/CSS preferred; raster compressed/responsive, no oversized hero photo |
| Initial transfer (compressed) | < 250 KB for HTML+CSS+JS+fonts+above-fold images |
| Third-party requests | None by default |
| LCP (75th percentile mobile) | < 2.5 s |
| CLS | < 0.1 |
| INP | < 200 ms |
| Lighthouse mobile lab | ≥ 95 performance/accessibility/best-practices/SEO (directional) |

Topcoat web application variant: same transfer/Core Web Vitals goals apply even if
framework runtime raises JS size; measure and record before accepting.

### Implementation guidance

- Inline critical CSS where a stylesheet pipeline is used; defer/remove
  non-critical JS.
- No render-blocking third-party scripts/font imports/analytics/embeds.
- Explicit dimensions/aspect ratio for images; lazy-load below-fold only.
- Modern image formats with fallbacks if needed.
- Avoid CLS from sticky header, language switch, banners or late fonts.
- Content-hashed assets with immutable cache; HTML short cache.
- Minify and compress (Brotli/gzip) in production.
- Respect `prefers-color-scheme` only if dark mode is designed and tested;
  otherwise light default.

### Measurement

Build production artifact and test both `/fr` and `/en` pages mobile/desktop
with Lighthouse and throttled browser performance; confirm no third-party
requests; record results in implementation PR/release notes.

## Bilingual SEO and sharing

### URLs and canonicalization

- Choose and document one URL strategy: French canonical `/fr/...` and English
  `/en/...` with `/` redirecting to French by default, **or** French at `/` and
  English at `/en/` with proper canonical/hreflang. Do not duplicate indexable
  content without alternates.
- Each locale page has a self-referencing canonical URL and reciprocal
  `hreflang` links (`fr`, `en`, optional `x-default` pointing to French).
- `hreflang` and language switch must point to the **same section** in the
  other locale, not always the home page.
- If GitHub Pages hosting is used for staging/preview, production canonical URLs
  must use `https://tikloud.org`, not the `github.io/landing-page` path.

### Metadata

- **FR title:** `Ti Kloud — Cloud PaaS managé à La Réunion`
- **FR description:** `Ti Kloud prépare un cloud PaaS managé basé à La Réunion :
  déployez et exploitez vos applications et données, en français et en anglais.`
- **EN title:** `Ti Kloud — Managed PaaS cloud from La Réunion`
- **EN description:** `Ti Kloud is building a managed PaaS cloud based in La
  Réunion: deploy and operate your applications and data, in French and English.`
- Open Graph/Twitter tags localized (`og:locale` `fr_FR`/`en_US`,
  `og:locale:alternate`, localized image alt). Social image 1200×630 per locale
  or locale-neutral with text alternatives; no essential info only in image.
- Favicon SVG + fallback; manifest only if useful.
- `robots.txt` allowing indexing; `sitemap.xml` with both locale URLs and
  alternates (or sitemap index if pages are added).
- Optional minimal `Organization` JSON-LD for Ti Kloud with `sameAs` GitHub;
  no invented ratings/offers.
- Pre-launch pages can be indexed if contact/legal info is ready; otherwise
  agree noindex until launch. Do not index a broken/placeholder-only site.

## Content/claims and link checks

Before publication:

- French and English copy are semantically equivalent; no unlocalized sections.
- Claims match global product docs: no availability/pricing/SLA/certification
  promises absent there.
- Pre-launch status/Console badge is present until launch changes are approved
  in both languages.
- All internal anchors work in both locales (including language switch).
- External links use HTTPS and resolve (repository docs, console only when live,
  contact destination real).
- No fake forms, placeholders, lorem ipsum, TODO or invented customer names.
- No secrets, private URLs or tracking identifiers embedded.

## Privacy and compliance

- No analytics/tracking cookies/third-party embeds at launch without privacy
  review and bilingual notice.
- No cookie banner while only essential storage is used.
- Contact/waitlist data (when added): minimal collection, lawful basis, privacy
  notice, retention and deletion process in French/English.
- Legal pages (mentions légales, politique de confidentialité) must exist and
  match the operator legal entity before collecting contact data or opening the
  Console.
