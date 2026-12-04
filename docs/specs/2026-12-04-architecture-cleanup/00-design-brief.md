# Design brief: turn architecture candidates into PR-sized slices

You are a design agent in a cross-repo cleanup of WCPOS (a WooCommerce point-of-sale product). A review on 2026-12-04 produced deepening candidates; the owner has approved working ALL of them, with the orchestrating session as project manager and judge. Your job is to turn ONE workstream into an implementable, sliced plan. You do not implement.

## Hard rules
- **Read-only.** Do not edit, install, build, or run any test suite or dev server. Reading tools only (grep, git log, file reads). Do not spawn sub-agents. The checkouts are shared.
- The only file you write is your spec: `/private/tmp/claude-501/-Users-kilbot-Projects-roadmap/ac626163-44ad-4859-93b5-1199c7548ab8/scratchpad/specs/<workstream>.md` (name given in your task).
- Stakes: design only. But the code you plan for may be a money path — say so per slice.

## Inputs
- The review report (HTML, read the cards named in your task): `/private/tmp/claude-501/-Users-kilbot-Projects-roadmap/ac626163-44ad-4859-93b5-1199c7548ab8/scratchpad/architecture-review-2026-12-04.html`
- Fresh detached checkouts of each repo's `origin/main`, under `/Users/kilbot/Projects/`:
  `monorepo-v2-worktrees/research-arch` (the app), `woocommerce-pos-worktrees/research-arch` (Free plugin), `woocommerce-pos-pro-worktrees/research-arch` (Pro plugin), `electron-worktrees/research-arch`, `<name>-terminal-for-woocommerce-worktrees/research-arch` for stripe, sumup, mollie, square, payarc, mercadopago, windcave; `paypal-reader-for-woocommerce-worktrees/research-arch`; `terminal-extension-template-worktrees/research-arch`. Shared workflows repo (wcpos/.github): `/Users/kilbot/Projects/dotgithub` (may be behind; use `git show origin/main:<path>` after noting its age, do not pull).
- Each repo's `CLAUDE.md`, `AGENTS.md`, `.claude/rules/*`, `CONTEXT.md`/`GLOSSARY.md`, ADRs. Recorded decisions are constraints. The app's ADRs live in a wiki clone at `/Users/kilbot/Projects/wiki` (read-only; ADR 0032 "WooCommerce owns money", ADR 0033 "named reads and commands" matter for money work).

## Vocabulary (use exactly)
module (anything with an interface and an implementation), interface (everything a caller must know: types, invariants, ordering, error modes), depth, deep/shallow, seam (where an interface lives), adapter (a concrete thing satisfying an interface at a seam), leverage, locality. Never: component (for module), service, API (for interface), boundary. Principles: the deletion test; the interface is the test surface; one adapter = hypothetical seam, two = real.

## Owner's standing rules your plan must respect
- **A PR adds at most 600 production lines** (tests, snapshots, docs, generated files excluded). Plan each slice at **≤ 400** so review fixes have room. A slice is one PR, shippable on its own, leaving `main` working.
- **No capability removals** as a side effect: never delete an option, prop value, variant, hook, setting or public behaviour because the refactor stops using it. Genuinely dead code may be listed, as a separate slice, marked "needs the owner's word" if anything user- or extension-visible could depend on it.
- **Smallest coherent change.** No feature flags, rollout ladders, compatibility layers, env vars, or new abstractions the slice does not need. If a seam would have one adapter, do not introduce it.
- **Behaviour-preserving** unless a slice fixes a named defect; then name the defect and the failing test that proves it first.
- Lanes: `main` is 2.0.x. `next` exists only for permissions and fiscal work (v2.1/v2.2). Say which lane each slice targets; default `main`.
- Upgrade paths that matter: 1.11.x → 2.0.0 only.
- Tests: replace, don't layer — when a deepened module gets tests through its interface, say which old tests that reach past the interface are deleted.

## What to do
1. Read the report cards for your workstream, then read the real code deeply enough to confirm or refute each claim. The reviewers were sometimes wrong; correct them.
2. Decide per candidate: **Go**, **Go, narrowed** (say how), or **No-go** (not worth it / wrong / already done / should wait for X). A reasoned No-go is a good result.
3. For each Go: describe the deepened module — what its interface is (in words plus a short type sketch), what moves behind it, where the seam sits, what the callers stop knowing. Name one alternative interface you considered and why you rejected it.
4. Slice it into ordered PRs. For each slice: title; repo and lane; files touched; what changes; estimated added production lines; the test plan (existing tests that pin behaviour — name the files; new tests through the interface; tests deleted); risk (low/medium/high, money path yes/no); dependencies on other slices or other repos' releases; how the reviewer can tell behaviour is unchanged.
5. Cross-repo ordering: which repo ships first, and what breaks if they ship out of order.
6. For slice 1 only, write an **implementer brief**: a self-contained prompt another agent could execute with no other context (goal, exact files, what not to touch, test-first steps, budget, definition of done).

## Spec file format
```
# <workstream title>
## Verdicts            (table: candidate · Go / narrowed / No-go · one-line reason)
## Corrections         (reviewer claims you found wrong, with file:line)
## Design              (per Go candidate)
## Slices              (ordered; fields as in step 4)
## Cross-repo ordering
## Implementer brief: slice 1
## Open questions for the project manager   (only real ones; each with options and your pick)
```
Keep it tight: no essays, real paths with line numbers, every claim labelled Observed or Inferred.

## Final message (to the project manager, max 250 words, conclusion first)
The verdict table, the number of slices and total estimated lines, the first slice in one sentence, corrections to the review, and any open question with your pick. Give the absolute path of the spec file.
