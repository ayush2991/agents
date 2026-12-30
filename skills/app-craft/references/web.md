# Web Craft Reference (Stack-Agnostic)

Use alongside [SKILL.md](../SKILL.md) when building or reviewing web apps or
sites, regardless of stack (vanilla HTML/CSS/JS, React, Next.js, Vite, etc.).

## Lean Architecture

- **Choose the lightest stack that fits:** Match tooling to actual
  interactivity—don't introduce a heavy framework or build pipeline for a
  static or lightly interactive page, and keep component/state layers lean when
  a framework is warranted.
- **Decouple logic from rendering:** Keep formatting, filtering, calculations,
  and state transitions in pure modules separate from DOM or component code so
  core logic stays easy to test.

## Interaction, Layout & Styling Hygiene

- **Scannable hierarchy:** Give content breathing room, comfortable reading
  measures, and clear visual hierarchy. Use progressive disclosure (accordions,
  drawers, modals, filters) instead of cramming controls onto one screen.
- **Responsive across input modes:** Design for both pointer and touch—don't
  rely on hover-only affordances for essential actions.
- **Token-driven styling:** Centralize colors, spacing, typography, and radii
  in a single token file (e.g., CSS custom properties loaded first). Coordinate
  UI state through semantic classes or `data-*` attributes rather than inline
  style overrides.
- **Flash-free theming (when themed):** If supporting light/dark themes, apply
  the resolved theme synchronously before first paint and respect
  `prefers-color-scheme` by default.

## Pre-Ship & Accessibility Checklist

Best-effort polish pass before shipping (don't let this slow down early
drafts):

- **Semantic HTML:** Proper landmarks (`<header>`, `<nav>`, `<main>`,
  `<footer>`), logical heading order, and native `<button>`/`<a>` elements for
  actions and links (avoid clickable `<div>`s where a `<button>` works).
- **Keyboard & focus:** Visible `:focus-visible` indicator on interactive
  controls; modals and drawers trap focus, close on `Escape`, and restore focus
  to the trigger on close; add a skip-to-main-content link on multi-section
  pages.
- **ARIA & decorative icons:** Keep `aria-expanded`, `aria-controls`,
  `aria-modal`, and `aria-live` accurate where used, and mark decorative icons
  `aria-hidden="true"`.
- **Motion & touch safety:** Respect `@media (prefers-reduced-motion: reduce)`
  and guard hover-only styles with `@media (hover: hover)`.
- **Contrast & viewports:** Verify WCAG AA contrast (≥ 4.5:1) across themes and
  check layouts at mobile and desktop breakpoints without horizontal overflow.
