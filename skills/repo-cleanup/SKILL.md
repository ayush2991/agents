---
name: repo-cleanup
description: >-
  Audit and restore the health of a repository bloated by AI-agent iteration:
  dead/stale code, duplication, over-abstraction, irrelevant artifacts, unused or
  duplicate dependencies, drifted configs/docs, tangled structure, and stale
  tests. Use when asked to clean up, simplify, declutter, prune, or restore
  maintainability to a repo.
---

# Repository Cleanup

Restore a repository's clarity, structure, and maintainability through focused,
behavior-preserving cleanup passes.

## Principles

- **Preserve behavior.** Change structure, not behavior—no unrequested features,
  redesigns, or formatting churn.
- **Delete, don't hoard.** Remove dead code, stale files, shims, and
  commented-out blocks outright (git keeps history). Prefer boring simplicity
  over speculative abstractions.
- **Respect dynamic boundaries.** Before deleting, check reflection,
  string-based imports, file-based routing, CLI/config entrypoints, CI
  workflows, build globs, tests, and docs.
- **Stay scoped.** Prioritize the highest-leverage debt (or the requested area)
  and stop at diminishing returns. Confirm before removing public APIs,
  ambiguous docs, or making broad structural moves.

## Health Audit

Reuse existing repo tooling and read-only checks (e.g. `tsc`, `eslint`, `ruff`,
`knip`, `vulture`, `cargo check`) without installing new dependencies.

- **Artifacts & VCS:** Leftover scratch/debug scripts, one-off migrations, logs,
  dumps, screenshots, orphaned assets/fixtures, stale planning docs (`PLAN.md`,
  `NOTES.md`, `SUMMARY.md`, `TODO.md`), and `.gitignore` gaps leaking generated
  files.
- **Dead & stale code:** Unreferenced files, exports, types, constants, styles,
  and CSS variables; side-by-side old/new implementations; unreachable branches,
  stale feature flags, unused re-exports, and commented-out code.
- **Duplication:** Copy-pasted helpers, validators, or constants; drifted
  parallel types/configs; repeated inline logic with an obvious shared home.
- **Complexity & verbosity:** Single-use wrappers, pass-through functions,
  premature generics/option bags, deep nesting reducible with early returns,
  speculative guards/swallowed errors, and comments that restate the code.
- **Dependencies & config:** Unused *or duplicate* dependencies doing the same
  job, stale scripts/env vars, redundant config files, and disabled lint/type
  suppressions left as workarounds.
- **Structure & boundaries:** Junk-drawer files (`utils`/`helpers`), fragmented
  single-file folders, misplaced files, inconsistent naming, and tangled or
  circular imports.
- **Tests:** Dead, flaky, or redundant tests, unused mocks/fixtures, and tests
  coupled to removed behavior.
- **Docs:** Stale references to deleted files/commands, and duplicated or
  drifted guidance between `AGENTS.md` and `README.md`.

## Workflow

1. **Baseline.** Inspect `git status`, repo layout, entrypoints, and manifests.
   Run existing type-check, lint, build, and test commands to record any
   pre-existing failures.
2. **Triage.** Group findings into *safe to clean* vs. *needs confirmation*.
   Pause for approval on risky, ambiguous, or broad changes; otherwise proceed
   with clearly safe cleanups and defer the rest.
3. **Execute in order.** Apply minimal, localized edits so each pass shrinks
   the next:
   1. Artifacts, `.gitignore`, and unused/duplicate deps (update lockfiles via
      the repo's package manager).
   2. Dead and stale code.
   3. Structure and duplication (consolidate into existing homes—don't add an
      abstraction just to deduplicate two trivial lines).
   4. Complexity and verbosity in place.
   5. Tests and docs.
4. **Verify & summarize.** Re-run checks, inspect `git diff --stat` to confirm
   no unintended behavior changes or stray references, and report: key changes
   by category, net file/line delta, deferred items, verification vs. baseline,
   and any small guardrail worth adding to prevent recurrence (e.g. a lint
   rule, `.gitignore` entry, or one-line `AGENTS.md` convention).
