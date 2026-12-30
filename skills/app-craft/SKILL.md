---
name: app-craft
description: >-
  Guides building intuitive, minimal, well-organized mobile (Expo/React Native)
  and web apps across the full lifecycle: scaffolding new apps, designing and
  implementing screens or features, and running pre-ship craft and
  accessibility reviews. Use when starting a new app, adding screens or UI
  flows, or polishing an existing app for clarity, simplicity, and clean
  architecture.
---

# App Craft

Build apps that feel calm, intuitive, and effortlessly organized—without visual
or architectural bloat. Keep aesthetic direction (colors, typography, mood) and
product/data choices (local-first, sync, auth, privacy) tailored to each app;
apply these principles consistently to UX, microcopy, structure, and polish.

## Product & UX Principles

- **Every control earns its place.** Cut redundant chrome, filler copy,
  gratuitous settings, and speculative features. Prefer progressive disclosure
  over dense screens.
- **Navigation matches complexity.** Don't default to a 4–5 tab bar if a single
  flow, stack, or 2-view switch is cleaner. Use modals or sheets for focused
  secondary tasks (create, edit, inspect, confirm).
- **Frictionless entry.** Drop users straight into the core experience. Only
  add onboarding when first-run setup is genuinely needed, and keep it brief
  and skippable.
- **Direct, human microcopy.** Use short, calm, plain-language labels, titles,
  and empty states. Avoid exclamation-mark cheerleading, marketing hype, and
  corporate jargon.
- **Complete states by default.** Every list or async view should handle empty,
  loading, and error states cleanly with a clear next action. Destructive
  actions need a clear, cohesive confirmation.
- **Cohesive styling without prescribed aesthetics.** Keep colors, spacing,
  typography, and radii consistent through a single code-first token module
  (no separate `DESIGN_SYSTEM.md`). To formalize or refactor tokens on an
  existing UI, use the `design-system-audit` skill.

## Lean Architecture & Code Organization

- **Separate pure domain logic from UI and I/O.** Put calculations, state
  derivations, filters, merges, and formatting in pure modules (`src/lib/`,
  `src/domain/`, etc.) with thin persistence/API adapters so core behavior is
  easy to reason about and test.
- **Keep dependencies lean.** Prefer platform primitives over heavy UI kits or
  over-engineered state libraries. Pick the lightest state management that fits
  the app's actual complexity.
- **Organize predictably.** Keep clear boundaries between routes/screens (thin
  composition), reusable UI primitives, domain logic, persistence/services, and
  theme tokens.
- **Test what matters.** Prioritize fast unit tests on pure domain logic, edge
  cases, and data invariants over brittle UI snapshot tests.

## Lifecycle Workflow

### 1. Scaffolding a New App
1. Choose the simplest navigation shape that fits the core user journey.
2. Establish a clean folder structure separating screens/routes, shared UI
   primitives, pure domain logic, storage/services, and a single theme/token
   module.
3. Read the matching platform reference before writing UI:
   - Mobile (Expo / React Native): [mobile-expo.md](./references/mobile-expo.md)
   - Web (stack-agnostic): [web.md](./references/web.md)

### 2. Building Features & Screens
1. Implement or extend pure domain logic first, then wire thin UI around it.
2. Reuse shared primitives and theme tokens instead of ad-hoc one-off styles.
3. Keep copy concise, handle empty/loading/error states, and verify the happy
   path plus obvious edge cases.
4. Keep initial builds fast and uncluttered—avoid heavy accessibility
   boilerplate upfront, and run the pre-ship checklist when polishing.

### 3. Pre-Ship Craft & Accessibility Review
Before shipping (or when asked to polish/review an app), run through:
- **Clarity & minimalism:** Can any label, control, setting, or step be
  shortened or removed without losing capability?
- **State coverage:** Are empty, loading, error, and destructive-confirmation
  states calm, accurate, and actionable?
- **Code hygiene:** Is domain logic decoupled from UI? Are there unused files,
  dead code, or avoidable dependencies?
- **Platform & accessibility pass:** Run the best-effort checklist in
  [mobile-expo.md](./references/mobile-expo.md#pre-ship--accessibility-checklist)
  or [web.md](./references/web.md#pre-ship--accessibility-checklist).
