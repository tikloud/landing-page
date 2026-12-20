# Accessibility and performance

## Accessibility target

The landing page must meet **WCAG 2.2 AA** in its static and server-rendered
forms. Accessibility is part of the definition of done, not a later polish
pass.

### Structure and semantics

- One `<h1>` in the hero; sections use `<h2>` and cards use `<h3>` in logical
  order.
- Header, navigation, main sections and footer use appropriate landmarks
  (`header`, `nav`, `main`, `section` with accessible names where needed,
  `footer`).
- Document language is declared (`lang="en"` unless localized).
- Links use descriptive text; avoid "click here", "learn more" without context
  and raw URLs as labels.
- External-link indication is available to assistive technology where it opens
  a new tab or leaves the site context.
- The client list is marked up as a list/table with proper headers; visual card
  layouts retain semantic grouping.
- Decorative hero motifs and icons use `aria-hidden="true"` or empty alt text;
  meaningful images have concise alt text.
- The architecture diagram has a text equivalent; text inside raster images is
  not the only source of information.

### Keyboard and focus

- Every interactive element is reachable and operable with keyboard only in a
  logical order.
- Visible focus indicator with at least 3:1 contrast against adjacent colors;
  never remove outlines without an equivalent replacement.
- Skip link jumps to main content.
- Mobile menu button exposes state (`aria-expanded`, `aria-controls`), closes
  with Escape and returns focus appropriately.
- No keyboard traps; no functionality requiring hover or precise pointer
  gestures.
- Anchor navigation moves focus/scroll to the target section and accounts for
  any sticky header.

### Color and contrast

- Normal text contrast ≥ 4.5:1; large text ≥ 3:1; UI component boundaries and
  focus indicators ≥ 3:1.
- Do not use color alone for status badges (for example "Design phase" or
  stale/current labels); include text and/or icon.
- Verify contrast in both light and dark schemes if both are offered.
- Selection highlight, disabled states and code syntax colors must remain
  readable.

### Motion and timing

- Honor `prefers-reduced-motion` for scrolling, reveal animations and
  transitions; essential content is never animation-dependent.
- No auto-playing media, carousels or time-limited interactions.
- Copy confirmation feedback is announced and does not steal focus.

### Text sizing and reflow

- Content works at 320 CSS pixels width without two-dimensional scrolling.
- Text can be zoomed to 200% without loss of content or functionality.
- Use relative units for type and spacing; avoid fixed-height text containers
  that clip when text grows.
- Text spacing overrides (line height 1.5, paragraph/letter/word spacing) do
  not clip content.

### Forms and dynamic feedback

The initial page has no forms except optional navigation/menu controls. Any
future filtering or forms must have labels, instructions, error association and
keyboard-accessible validation. The copy button uses a polite live region to
announce success/failure.

### Assistive-technology checks

Before release, manually test at least:

- keyboard-only navigation through all links and the copy button;
- VoiceOver on macOS/Safari or NVDA on Windows/Firefox (or equivalent);
- 200% browser zoom and reflow at 320px;
- reduced-motion mode;
- high-contrast/forced-colors mode for critical controls.

Automated checks (axe or equivalent) are useful but do not replace manual
testing.

## Performance

The landing page is content-first and should be fast on low-end mobile devices
and slow connections.

### Budgets (targets before measurement)

| Resource | Target |
|---|---|
| Initial HTML | < 25 KB uncompressed |
| Critical CSS | < 15 KB uncompressed, inlined or render-blocking only for above-the-fold styles |
| JavaScript | 0–10 KB uncompressed for the static version; no framework runtime for a single page |
| Fonts | Avoid custom fonts initially; if used, max 2 files, WOFF2, subsetted, `font-display: swap`, preload only the primary face |
| Images/illustrations | SVG/CSS preferred; raster images compressed and responsive, no oversized hero photo |
| Initial transfer (compressed HTML+CSS+JS+fonts+above-fold images) | < 250 KB |
| Total requests before first render | As few as practical; no third-party requests |
| Largest Contentful Paint (75th percentile, mobile) | < 2.5 s |
| Cumulative Layout Shift | < 0.1 |
| Interaction to Next Paint | < 200 ms |
| Lighthouse performance/accessibility/best-practices/SEO (mobile lab) | ≥ 95 each, understanding lab scores are directional |

For a Topcoat + Axum implementation, Topcoat's asset pipeline should produce
content-hashed, cacheable assets; the same total transfer and Core Web Vitals
goals apply even if framework runtime raises JS size. Measure before accepting.

### Implementation guidance

- Inline critical CSS if using a separate stylesheet pipeline; defer or remove
  non-critical JS.
- No render-blocking third-party scripts, font CSS imports, analytics or embeds.
- Use `loading="lazy"` and explicit `width`/`height` or `aspect-ratio` for
  below-the-fold images; do not lazy-load the hero.
- Use modern image formats when raster assets are necessary; provide fallbacks
  only if needed by the target audience.
- Avoid layout shift from sticky header, badge fonts, copy button state or
  diagram loading.
- Cache static assets immutably via content hashes at the host/CDN; HTML gets a
  short cache policy.
- Minify HTML/CSS/JS for production and compress with Brotli/gzip where the host
  supports it.
- Avoid web fonts entirely if system fonts deliver the intended design.

### Measurement

Before launch and after visual changes:

1. Build the production artifact.
2. Run Lighthouse (mobile and desktop) against a production-like server.
3. Check WebPageTest or browser performance panel on a throttled connection.
4. Verify no third-party network requests.
5. Record results in the implementation PR/release notes.

## SEO and sharing

- **Title:** `Tikloud — Rust for OpenStack` (unique, under ~60 characters).
- **Meta description:** ~150–160 characters as defined in
  [`content.md`](content.md#metadata-and-social-copy).
- **Canonical URL:** published origin + `/`; ensure GitHub Pages project-site
  base paths do not create duplicate canonical URLs.
- **Open Graph/Twitter metadata:** `og:title`, `og:description`, `og:type`,
  `og:url`, `og:image` (absolute URL), `twitter:card`, image alt text.
- **Social image:** 1200×630 with safe margins, contrast and a text alternative
  in metadata; do not rely on the image for essential information.
- **Favicon:** SVG favicon and fallback; include `site.webmanifest` only if it
  adds value.
- **Robots and sitemap:** `robots.txt` allowing indexing plus `sitemap.xml`
  listing the single URL (or a sitemap index if more pages are added later).
- **Structured data:** optional minimal `Organization` JSON-LD for Tikloud with
  `sameAs` links to GitHub; do not add ratings, product offers or claims that do
  not exist.
- **Heading and link text** carry the primary keywords ("Rust", "OpenStack",
  "clients", "console") naturally; no keyword stuffing.
- **404 behavior:** GitHub Pages uses a root 404 page if custom domains/paths
  require it; the single-page anchor links do not need server rewrites.

## Link and content checks

- Validate all internal anchors and external links before release and when
  documentation/repositories move.
- External links use HTTPS.
- Version/status values in the page match the maintenance checklist.
- No secrets, private URLs or analytics identifiers are embedded.

## Privacy and compliance

- No cookies, local storage or fingerprinting needed for core functionality.
  If local storage is used for a theme preference, disclose it and default to
  system preference.
- No consent banner is required while only essential storage is used; adding
  analytics later requires a privacy review and update to this document.
- License and trademark notices remain visible in the footer and repository.
