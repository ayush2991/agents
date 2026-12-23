---
name: design-system-audit
description: >-
  Audit an existing UI codebase to extract and standardize a code-first design
  system (colors, spacing, typography, radii, borders, icon/dot/control sizes,
  and layout tokens), refactor components and screens to eliminate eyeballed
  variations, and point AGENTS.md to the token file. Use when the user asks to
  define a palette or design system from the existing UI or standardize styling
  across an app.
---

# Design System Audit & Standardization

Formalize an app's visual language directly in code so every existing and future
UI element draws from predefined tokens instead of eyeballed values.

## Core Principles

- **Code is the single source of truth.** Do **not** create a separate
  `DESIGN_SYSTEM.md` (or similar standalone design-system doc). If one already
  exists, delete it once its tokens are migrated into code and `AGENTS.md` (or
  `GEMINI.md`) points to the token file. Keep tokens self-documenting in the
  theme module.
- **Derive from the existing UI.** Consolidate near-duplicate measurements into
  tight scales rather than inventing a brand-new visual identity. As a rule of
  thumb, snap eyeballed values within 1–2px to the nearest scale step; only add
  a new token when a step is intentionally distinct.
- **No ad-hoc offsets or inline overrides.** Eliminate static arithmetic offsets
  (`spacing.sm + 2`, `radius.md + 4`, `calc(var(--space-3) + 2px)`), inline
  `fontSize`/`lineHeight` or `style="..."` overrides, and raw hex/`rgba`/ad-hoc
  `color-mix()` values in UI files. Pure sign negation of a token (e.g.
  `calc(-1 * var(--space-3))` for negative-margin bleeds or upward hover lifts)
  and dynamic runtime layout math (e.g. `insets.top + layout.headerPaddingTop`)
  are fine as long as the constant side is a named token.

## Steps

### 1. Audit the Current UI
Inspect the existing theme/token file (if any), reusable components, and
screens. Catalog every hardcoded or inconsistent value across:
- **Colors:** Neutrals, surfaces, borders, text hierarchy, accents, danger/status
  states, pressed/disabled states, modal scrims/overlays, shadow colors,
  derived tints/gradients (`color-mix()`, `rgba()`), and domain palettes.
- **Spacing & Layout:** Base spacing scale (prefer a clean 4pt grid) plus
  semantic layout constants (screen padding, header safe-area offsets, section
  gaps, list gaps, column/menu widths).
- **Typography:** Tight set of named base roles (`display`, `title`, `heading`,
  `body`, `bodySm`, `caption`, `meta`, `micro`, `overline`, etc.) defining size,
  line-height, and tracking, paired with a small `fontWeight` token map rather
  than proliferating weight variants for every size.
- **Element Properties:** Border radii, border widths, control/button/input
  heights, icon sizes, indicator/dot sizes, touch target / hitSlop, opacity
  states, elevation/shadow presets, motion (durations/easings), and z-index
  layers.

Flag eyeballed drift (e.g. header buttons sized differently across screens,
three dot sizes 1px apart, duplicated shadow blocks, or eight slightly different
icon sizes) for consolidation.

### 2. Define Tokens in the Theme Module
Create or expand the project's single theme/token module (e.g. `src/theme.ts`,
`src/theme/tokens.ts`, `tokens.css`, or equivalent) with concise inline doc
comments on non-obvious tokens. Keep token groups typed (`as const` in
TypeScript) so consumers get autocomplete and type safety. If you create a new
token file, wire it into app entrypoints (load order before component styles)
and existing lint/format globs (e.g. `package.json` scripts).

- **Multi-theme apps (e.g. light/dark palettes or style × color-scheme matrices):**
  Keep **theme-variant tokens** (colors, scrims, shadow colors or combined CSS
  `box-shadow` tokens, derived tints/gradients, and typography/density tokens
  when themes switch visual styles) in the theme shape and implement every new
  token across *all* registered theme palettes/quadrants, while exporting
  **theme-invariant tokens** (spacing, layout, shared typography scales, radii,
  sizes, opacity, shadow geometry, motion, z-index) as shared constants.
- **Canvas, SVG & charting scripts (web):** If scripts draw to `<canvas>` or
  compute colors in JS, define semantic canvas tokens (e.g. `--canvas-grid`,
  `--canvas-axis`) in the CSS token file and read them at runtime via
  `getComputedStyle(document.documentElement)` instead of duplicating theme
  palettes or categorical hex arrays in JS.
- **Responsive apps (web):** Place breakpoint-driven token overrides (e.g.
  stepping down display/heading type sizes or layout gutters on tablet/mobile)
  inside the token module so components consume the same semantic token across
  viewports.

### 3. Refactor Components First, Then Screens
1. Update shared UI primitives first (buttons, rows, headers, dialogs, icons),
   removing ad-hoc size variants that only existed due to eyeballing.
2. Update every screen, markup file, and DOM-rendering script to replace raw
   numbers, spacing arithmetic, inline `style="..."` or imperative `el.style.*`
   styling, and hardcoded colors with tokens or semantic classes from the theme
   module.

### 4. Point `AGENTS.md` to the Theme Module
Add or update a brief section in `AGENTS.md` (or `CLAUDE.md` / `GEMINI.md`)
naming the theme file as the source of truth, listing the token groups, and
forbidding hardcoded colors, raw font overrides, inline styles, and static
spacing/radius offsets. Replace any contradicting legacy styling guidance in
that file, and delete any pre-existing standalone `DESIGN_SYSTEM.md` once its
tokens are migrated.

### 5. Verify
1. Run the project's type-check, lint, build, and test commands (e.g.
   `npx tsc --noEmit`, `npm test`) if applicable.
2. Search UI and markup files for leftover magic values outside the theme module:
   - **Static spacing/radius arithmetic:** `(spacing|radius)\.\w+\s*[+-]` (JS/TS)
     or `calc\(.*[+-]\s*\d` (CSS)
   - **Typography overrides:** `(fontSize|lineHeight):` (JS/TS) or raw
     `font-size:` / `line-height:` / `font-weight:` / `letter-spacing:` literals
     (CSS)
   - **Raw colors & shadows:** hex (`#[0-9A-Fa-f]{3,8}`), `rgb(`, `rgba(`,
     `hsl(`, `oklch(`, ad-hoc `color-mix(`, or inline `shadowColor` /
     `box-shadow:` blocks
   - **Raw dimensions, z-index & inline styles:** raw `borderRadius:` /
     `hitSlop={` / numeric icon `size={...}` props (JS/TS), raw `px` / `rem` /
     duration / `z-index:` literals outside `@media` queries (CSS), inline
     `style="..."` attributes (in HTML, JSX, or JS `innerHTML` templates),
     imperative `el.style.*` styling overrides (JS/TS), or hardcoded
     `<svg ... width="..." height="...">` attributes (HTML/JSX)
   - **Token integrity & theme parity (CSS):** verify every `var(--...)`
     reference is defined in the token module (undefined CSS variables fail
     silently), no newly defined tokens are unused, and theme-variant tokens
     stay in parity across all theme blocks (e.g. light, `[data-theme="dark"]`,
     and `@media (prefers-color-scheme: dark)`).
3. Visually verify affected screens/states across themes and breakpoints (or
   note if visual verification is left to the user) to catch subtle wrapping or
   clipping from consolidated measurements.
4. Summarize the standardized token groups and any visual consolidations made.
