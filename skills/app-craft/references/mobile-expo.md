# Mobile Craft Reference (Expo / React Native)

Use alongside [SKILL.md](../SKILL.md) when building or reviewing Expo / React
Native apps.

## Navigation & Modals

- **Right-size the shell:** Use a stack-only flow or simple screen switch for
  single-purpose utilities; reserve tab bars for apps with genuinely distinct
  top-level modes, paired with modal stack routes or sheets for focused tasks.
- **Cohesive confirmations:** Prefer a lightweight, theme-matched confirm
  dialog or bottom sheet over jarring native `Alert.alert` popups.

## Lean Dependencies & Primitives

- **Avoid heavy UI kits** (e.g., Tamagui, NativeWind, RN Paper, Gluestack)
  unless the project explicitly calls for them. Build a small set of clean,
  reusable primitives on top of React Native's built-in `View`, `Text`,
  `Pressable`, `StyleSheet`, and `Modal`.
- **Keep motion and haptics subtle:** Favor crisp, zero-bounce transitions over
  flashy animations. When adding haptics (`expo-haptics`), keep them light and
  guard calls with `.catch(() => undefined)` so unsupported devices never fail.
- **Use built-in responders when simple:** Don't pull in heavy gesture or
  animation libraries for a single swipe or scrub interaction if `PanResponder`
  or responder props handle it cleanly.

## State, Storage & Architecture

- **Lightest state tool that fits:** React Context for modest app state,
  Zustand for compact shared stores, or TanStack Query when caching async
  server/API data. Avoid heavy boilerplate.
- **Injectable persistence boundaries:** Wrap SQLite/AsyncStorage behind thin
  repository interfaces (`src/db/` or `src/storage/`) so pure domain logic and
  data queries can be unit-tested with an in-memory or `node:sqlite` adapter.
- **Theme tokens:** Keep tokens in one typed `as const` module (e.g.
  `src/theme.ts` or `src/theme/tokens.ts`). When an app supports multiple
  themes, default to `system` with a persisted `light | dark | system`
  override, and memoize theme-dependent stylesheets (`useMemo`).

## Pre-Ship & Accessibility Checklist

Best-effort polish pass before shipping (don't let this slow down early
drafts):

- **Touch targets:** Interactive controls are at least 44×44pt, with `hitSlop`
  on compact icon buttons and close icons.
- **Screen-reader semantics:** Custom interactive elements have
  `accessibilityRole`, descriptive `accessibilityLabel`, and
  `accessibilityState` where relevant; dialogs set `accessibilityViewIsModal`.
- **Contrast & legibility:** Text and interactive states meet WCAG AA
  contrast (≥ 4.5:1) across all supported themes, and layouts degrade cleanly
  under larger system font sizes.
- **Resilience & ergonomics:** Root `ErrorBoundary` in place, safe-area insets
  respected on notched devices, and forms handle keyboard avoidance cleanly.
