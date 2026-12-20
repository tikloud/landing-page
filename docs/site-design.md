# Site design

## Scope

A single public page for Tikloud. No authentication, dashboard, blog, search,
documentation rendering or interactive demo. Content is defined in
[`content.md`](content.md).

The design must work equally well as:

- static HTML/CSS/JS hosted on GitHub Pages, or
- a Topcoat + Axum-rendered page.

Visual and structural decisions should not depend on a particular framework.

## Information architecture

```text
/ (single page)
├── Header
│   ├── Brand → top
│   ├── Section links: Clients · Console · Docs
│   └── GitHub link
├── #top (Hero + status strip)
├── #why (four value cards)
├── #clients (14 service client cards/table + docs link)
├── #start (Cargo snippet + usage links)
├── #architecture (layer diagram + caption)
├── #console (design-phase teaser)
├── #docs (documentation link grid)
└── Footer (license, trademark, security link)
```

All section anchors are stable, lowercase and descriptive. External links open
in the same tab unless there is a strong reason otherwise; if a new tab is used,
the link must indicate it accessibly.

## Text wireframe — desktop

```text
┌────────────────────────────────────────────────────────────────────────┐
│ Tikloud        Why  Clients  Console  Docs                    GitHub ↗ │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  RUST FOR OPENSTACK                                                    │
│  OpenStack tooling, built in Rust.                  [abstract motif]   │
│  Typed Rust clients for the OpenStack APIs you run...                  │
│  [Explore clients]  [Read the documentation]  View on GitHub ↗         │
│                                                                        │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌───────────────┐  │
│  │ OpenStack    │ │ 14 service   │ │ openstack-   │ │ console       │  │
│  │ 2026.2       │ │ clients      │ │ core v2026.2 │ │ design phase  │  │
│  └──────────────┘ └──────────────┘ └──────────────┘ └───────────────┘  │
├────────────────────────────────────────────────────────────────────────┤
│  Why Tikloud                                                           │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐  │
│  │ Typed specs  │ │ Shared core  │ │ Maintenance  │ │ Tokio stack  │  │
│  └──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘  │
├────────────────────────────────────────────────────────────────────────┤
│  Clients for the services you run                                      │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐          │
│  │ Keystone   │ │ Glance     │ │ Nova       │ │ Placement  │   ...    │
│  │ v30.0.0    │ │ v33.0.0    │ │ v34.1.0    │ │ v16.0.0    │          │
│  └────────────┘ └────────────┘ └────────────┘ └────────────┘          │
├────────────────────────────────────────────────────────────────────────┤
│  Start with a session and a client                                     │
│  ┌────────────────────────────────────┐  links to auth/usage docs      │
│  │ Cargo.toml snippet        [Copy]   │                                │
│  └────────────────────────────────────┘                                │
├────────────────────────────────────────────────────────────────────────┤
│  Small core, focused clients, one shared session                       │
│  [Applications] → [Service clients] → [openstack-core] → [OpenStack]  │
├────────────────────────────────────────────────────────────────────────┤
│  A Rust-native console, in design       [Design phase badge]           │
│  Copy + links to console docs                                          │
├────────────────────────────────────────────────────────────────────────┤
│  Documentation                                                         │
│  [Main docs] [Repositories] [Support] [Architecture] [Console] ...     │
├────────────────────────────────────────────────────────────────────────┤
│  © 2026 Tikloud · Apache-2.0 · Independent project · Trademark notice  │
└────────────────────────────────────────────────────────────────────────┘
```

## Visual direction

- **Mood:** calm, technical, infrastructure-grade; clear hierarchy over
  decoration.
- **Palette:** a neutral dark/light surface system with one primary accent
  (suggested: a cool teal/blue) and semantic success/warning/neutral colors.
  Ensure status badges are distinguishable without color.
- **Typography:** one high-quality sans-serif for UI/headings and one monospace
  for code and version labels. Prefer locally hosted, subsetted fonts or system
  fonts; no blocking third-party font requests by default.
- **Code blocks:** dark surface independent of page theme, monospace, syntax
  highlighting optional and accessible, copy button with visible focus and
  live confirmation.
- **Cards:** subtle borders/surfaces, modest radius, no heavy shadows. Service
  cards carry name, crate, release tag and an external-link affordance.
- **Diagram:** simple inline SVG/HTML with text labels; never text baked into a
  raster image alone.
- **Motion:** minimal and functional (focus, menu, copy confirmation). Respect
  `prefers-reduced-motion`.
- **Icons:** optional, inline SVG with accessible names or hidden decoration.
  Avoid an icon library dependency for a handful of glyphs.

A small custom design token set (CSS custom properties) should keep colors,
spacing, radii and typography consistent across static and server-rendered
implementations.

## Layout and responsive behavior

| Viewport | Layout |
|---|---|
| Wide desktop (≥1200px) | Centered 1120–1200px content width; hero in two columns or single column with background motif; client grid 4 columns |
| Desktop/tablet (768–1199px) | Content gutters 24px; client grid 3 or 2 columns; navigation remains horizontal if it fits |
| Mobile (<768px) | Single column; 16–20px gutters; client cards 1 column; menu collapses behind a button; taps ≥44px |

Rules:

- No horizontal scrolling at 320px width.
- Text remains legible at 200% zoom without loss of content or function.
- The architecture diagram stacks vertically on narrow screens and has an
  equivalent ordered list.
- The hero's visual motif is decorative and hidden from assistive technology.

## Components

### Header/navigation

- Sticky header optional; if sticky, keep it compact and ensure anchor targets
  account for its height via `scroll-margin-top`.
- Brand text/logo links to top.
- Section links reflect the current section visually if scroll-spy is added; do
  not rely on color alone.
- Mobile menu button has `aria-expanded`, `aria-controls`, visible focus and
  Escape-to-close behavior; navigation remains usable without JavaScript via a
  simple details/fallback approach or visible links.

### Status strip

Four small fact blocks under the hero. Each displays a value and label; links
are optional. Values must match [`maintenance.md`](maintenance.md).

### Value cards

Icon/illustration optional, title, 2–3 lines, single link. Equal height in a
grid but content order defines DOM order.

### Client grid/table

- Each card links its heading to the GitHub repository; external-link
  indicator is visual and available to assistive tech.
- Version badge is text (`v34.1.0`), not color-only.
- Optional compact table on wide screens if it improves scanability; on mobile
  it becomes cards or a scrollable region with an accessible label.
- Keep the 14 clients in a deterministic order matching the organization docs.
- If filtering is added later, it must be keyboard operable and announce result
  counts; not required initially.

### Code block

- Copy button copies exactly the displayed Cargo snippet.
- After copying, announce `Copied` through an `aria-live="polite"` status for
  ~2 seconds; keyboard focus remains on the button.
- If JavaScript is unavailable, the snippet is still selectable text.
- Do not hardcode a syntax highlighter that hides raw text from copy.

### Architecture diagram

- Use semantic text or an inline SVG with `<title>`/`<desc>` and a textual
  caption/ordered list fallback.
- Not interactive in the first version.

### Console teaser

- Visually distinct panel/badge marking design phase.
- No disabled "Launch console" button that implies a product exists; use links
  to design docs instead.

### Footer

- Legal text, organization links and security link.
- No newsletter or chat integrations.

## Page states and behavior

- **JavaScript disabled:** all content, links, anchors and the code snippet
  remain usable. Only enhancements such as copy button feedback and an
  animated mobile menu may degrade.
- **Slow font/asset load:** system font fallback prevents invisible text
  (`font-display: swap` or equivalent).
- **Offline/error:** with static hosting there is no app-specific error state;
  server-rendered variant should provide a simple 404 page if routes can 404.
- **No dark-mode toggle required** initially, but tokens should be compatible
  with `prefers-color-scheme` if introduced; contrast must be verified for both
  themes.

## Privacy

- No analytics, advertising pixels, session recording, fingerprinting or
  third-party embeds in the initial site.
- No cookie banner is needed because no non-essential cookies are set.
- External links go directly to GitHub or documentation; no URL tracking
  parameters are added by the site.

## Open design questions

- Final logo/wordmark or text-only brand treatment.
- Palette and typeface choices after a visual design pass.
- Whether client section is cards or a table on desktop.
- Whether architecture diagram is inline HTML/CSS or SVG.
- Static export vs Topcoat server implementation; see [`hosting.md`](hosting.md).
