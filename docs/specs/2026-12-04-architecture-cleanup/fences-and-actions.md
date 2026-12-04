# Fences and action events

Repo: monorepo (`wcpos/monorepo`), checkout `monorepo-v2-worktrees/research-arch` at `42d02259b` (origin/main, 2026-12-04). Every slice targets `main`; `origin/next` (fetched 2026-11-30) has no diff in any path touched here (Observed, `git diff origin/main...origin/next`). Labels: **O** = Observed (file read / grep), **I** = Inferred.

## Verdicts

| Candidate | Verdict | Reason |
|---|---|---|
| (a) Source-text fences: one fence helper | **Go, narrowed** | One walker + one ratchet for the fences that walk trees (packages/eslint/tests + the three cross-package Jest fences). Package-local Jest/Vitest fences keep their 6-line walkers: Jest (ts-jest, CJS) cannot import an ESM helper, and a lane that already runs them gains nothing. The narrowing also fixes a real defect: three cross-package fences and the Maestro testID check do not run on the PRs that can break them. |
| (a) One token-sheet reader + one OKLCH module | **Go** | Three hand-written `@variant` parsers and two converters become one reader and one module. Moving the two Jest token tests into the Lint lane fixes a second lane defect: a PR that only changes `global.css` never runs them. |
| (a) Fences that become lint rules | **No-go for the test fences; Go for the existing selectors** | The regex fences (badge, till route, hand-built gate) cannot be shown equivalent as AST selectors: they match comments and differ on template literals. They stay as tests on the helper. The existing `no-restricted-syntax` selector groups become named `wcpos/*` rules. That removes four restated copies and the documented "silently stops applying" override hazard. |
| (a) Skin tests become rendered-class assertions | **Go, narrowed** | The positive class checks in 5 of the 7 `skin.test.ts` files become rendered assertions (test-only). Bans on constructs (`not.toContain('focus-visible'/'Platform')`) stay source-text. `calendar` and `form` stay: their checks are a style object and an animation config. |
| (a) 22 per-component "own source must not contain X" asserts | **No-go** | Each is 1–3 lines, kept next to the component it guards. Moving them into a central table fails the deletion test. |
| (a) check-*.mjs adopt the walker | **No-go** | Only 4 of the check scripts are source-text checks, and each walk is tuned (`git ls-files`, babel compile, an AST of dotted literals). These are CLI tools with exit-code contracts. A new non-check file under `scripts/` would also schedule full unit and web E2E on every PR that touches it (`scripts/ci-plan.mjs:337`). |
| (b) Action events declared once | **Go** | One `ACTION_EVENT_SPECS` record (budget, rewritable keys typed against the payload, required guards) that `dispatchAction` reads. The barrel exports stay as values derived from it. Money path. |
| (c) Two homes for hooks | **No-go** | A written rule exists (see Corrections) but is stale and broken both ways. Moving 106 entries changes no interface; the deletion test shows nothing is lost by leaving them. |
| (d) Lint fence forbidding `apps/main/lib` → `components` | **No-go** | There is one site (`apps/main/lib/sync-log-observer.ts:15`). Fix the site by moving the pure `performance-logic.ts` into `lib` (the observer workstream). A `no-restricted-imports` block for `lib/**` would also replace the shared reanimated/cva restriction for those files unless it is restated (the same flat-config override hazard). |

## Corrections

- **"Four mechanisms" — there are five.** The fifth is ratcheting AST scanners with JSON allowlists, run by node:test in Lint: `packages/eslint/tests/{uniwind,orders-write,text-ladder,i18n-literal}-scanner.mjs` with `packages/eslint/{uniwind,orders-write}-allowlist.json` and `tests/i18n-literal-allowlist.json` (O). `packages/eslint/index.js:409` holds selectors and has no allowlist (O).
- **"9 check scripts walk the tree":** 7 check scripts list files, but only 4 are source-text checks: `check-event-labels`, `check-maestro-testids`, `check-react-compiler-smells`, and `check-docs-links` (which uses `git ls-files`). The other three walk workflows (`check-ci-test-matrix`), `node_modules` `.aar` files (`check-android-aar-compile-sdk`) or pack output (`check-sync-packages-publish`) (O).
- **"62 Jest tests read source files":** 63 test files read files with fs: 59 Jest and 4 Vitest (`sync-engine`: platform-seam, rxdb-upgrade-protocol-3-parking, scheduler/package-seam, write-path/order-revision). About 19 of them read non-source files: fixtures, generated outputs, dependency or patch files, workflow YAML, `CONTEXT.md` (O; list in the inventory).
- **"Two OKLCH→RGB converters":** these are two different algorithms. `scripts/theme-token-contract.test.mjs:338` does CSS Color 4 binary-search gamut mapping, pinned to Chromium pixels at `:433`. `packages/components/src/gate-screen/pre-theme-colours.test.ts:28` does a hard clip. One algorithm for both is not behaviour-neutral, so one module exports both (O). The two agree on today's 13 pre-theme tokens: `warningText` `#915200` equals the measured Chromium `[145,82,0]` (I, since both suites are green).
- **"Four tests slicing global.css":** three slice theme blocks (`theme-token-contract.test.mjs:7`, `lib/tone.test.ts:90`, `gate-screen/pre-theme-colours.test.ts:7`). One reads `--animate-*` (`packages/eslint/tests/uniwind-scanner.mjs:54`). `scripts/ci-plan-gallery.test.mjs:8` only names the path (O).
- **"Action/hook contract is a ruled public surface for third-party extensions":** roadmap `docs/specs/2026-10-09-action-event-contract-spec.md` §4 says *"Status: internal, reachable only at `@wcpos/core/extensions/actions` … API pinned for the dogfood period"*, and §10 puts the third-party API out of scope (v2+, #226) (O). No other repo imports it: grep of Free, Pro, Electron, the extension template and the Stripe terminal found nothing (O). The barrel is still treated as pinned and its exports stay.
- **"Required guards passed by 2 of 7 callers":** correct (`checkout/commit-sale.ts:122`, `hooks/use-void-order.ts:162`) (O). Those two are the only dispatchers of their events (`checkout.tender.commit`, `cart.order.void`), so enforcing the guards from a record changes no production run. It does change three test fixtures that dispatch the tender commit without the four guards (`dispatch.test.ts:622`, `cash-rounding-hook.test.ts:75`, see slice 3) (O).
- **`ACTION_EVENTS` and `ACTION_EVENTS_COMPLETE` have no reader** anywhere in the monorepo (O). They are barrel exports, so they stay.
- **Hooks homes:** a rule *is* written: `packages/core/README.md` "Structure" puts shared hooks in `src/hooks` and screen-scoped hooks in `screens/<screen>/hooks`. The README is stale (it names the `wcpos/core` repo and yarn), and both trees break the rule. Six `src/hooks` modules are used only under `screens/main` (`relative-time`, `use-relative-time`, `use-roomy`, `use-store-day-label`, `use-plugin-compat-check`, `use-access-token-refresher`). At least 10 importers outside `screens/main` reach into `screens/main/hooks`: `src/hooks/use-user-validation.ts`, `services/register*`, and five `apps/main/app/**/_layout.tsx` (O).
- **Not in the review: two lane defects.** (1) `ci-plan` narrows the unit job to the changed package and its dependants (`scripts/ci-plan.mjs:160-171,283-297`). As a result, `packages/components/src/icon/count-fence.test.ts` (scans core + apps/main) and `lib/tone.test.ts` (scans core) never run on a core-only or app-only PR, `packages/core/.../till-route.ratchet.test.ts` (scans apps/main) never runs on an app-only PR, and `pre-theme-colours.test.ts` / `tone.test.ts` theme checks never run on a `global.css`-only PR (`global.css` → `app-src` → unit `main`, `:88`). These fences bite only on the push to main ("the push to main is the everything plan", `:284-291`), after the merge (O for routing, I for effect). (2) The Maestro testID drift check `scripts/check-maestro-testids.mjs` runs in no workflow and is not in `test:scripts` (`package.json:17`), yet `apps/main/.maestro/README.md:370` says `pnpm test:scripts` "runs all of the above" (O).

### Inventory (one line per mechanism or group; CI = where it runs)

| Name | Mechanism | Rule protected | CI |
|---|---|---|---|
| `designSystemOwnershipSelectors`, `tintedAlertSelector`, `gateScreenSelector` (`packages/eslint/index.js:385-487`); server-delete selector (`packages/core/eslint.config.mjs:31`, `packages/query/eslint.config.mjs:9`); e2e text-locator selectors (`index.js:710`) | `no-restricted-syntax`, restated in 4 blocks | footer slots, Notice not tinted box, Form* wrappers, variant/size own colour+height, GateScreen, #1093 server delete, E2E testIDs | Lint: `pnpm lint` (turbo, per package) |
| `wcpos/no-dollar-getter-…`, `no-live-seed-…`, `no-rx-in-context-value` (`index.js:668`) | custom ESLint rules | observable-hook hygiene | Lint |
| `no-restricted-imports` (`index.js:594`; `order-math/eslint.config.mjs`) | ESLint | reanimated v4 imports, cva only in components, order-math pure | Lint |
| `uniwind-contract`, `orders-write-fence`, `text-ladder-fence`, `i18n-literal-fence` (`packages/eslint/tests`) | node:test, AST scanner, own walker, JSON allowlist ratcheted against PR base | Uniwind-safe classes / raw pressables / hex; order writes only via bottom handlers (#421); type ladder; literal `t()` keys | Lint: `test:scripts` → `@wcpos/eslint-config test` |
| `design-system-ownership`, `e2e-testid-selectors`, `incompatible-library`, rule tests (`packages/eslint/tests`) | node:test linting fixtures through the real configs | the lint rules above bite | Lint |
| `check-event-labels`, `check-sync-event-types`, `check-react-compiler-smells`, `check-docs-links` | node CLI in `test:scripts` | registered log labels; `SyncEventType` total; compiler skips; docs links resolve | Lint |
| `check-maestro-testids` | node CLI, own walker | every Maestro `id:` exists as a testID | **none** (defect) |
| `check-ci-test-matrix`, `check-test-removal`, `check-workspace-tasks`, `check-dep-duplicates`, `check-expo-alignment`, `check-android-aar-compile-sdk`, `check-sync-packages-publish` | node CLI | not source-text (CI matrix, test deletions, turbo tasks, deps, publish) | Lint / test.yml:542 / publish workflow |
| `theme-token-contract.test.mjs` | node:test, sheet parser + gamut converter + own walker (retired tokens) | token sheet shape, contrast, no retired token read | Lint |
| `motion-token-contract.test.mjs`, `react-namespace-imports.test.mjs`, other `scripts/*.test.mjs` | node:test | generated motion tokens; namespace React imports | Lint |
| `icon/count-fence.test.ts` | Jest, own walker, regex | a count on a glyph is `Icon count` | Unit `components` only — **misses core/app PRs** |
| `lib/tone.test.ts` | Jest, own walker + sheet parser | destructive red only in action files; `--bad` = `--destructive` per theme | Unit `components` — **misses core and global.css PRs** |
| `gate-screen/pre-theme-colours.test.ts` | Jest, sheet slice + clip converter | pre-theme hex = light tokens | Unit `components` — **misses global.css PRs** |
| `checkout/till-route.ratchet.test.ts` | Jest, own walker, regex | till entered only via `openTill()` | Unit `core` — **misses app PRs** |
| `apps/main/components/gate-screens.test.ts` | Jest, own walker, regex + registry | whole-app screens are the gate family | Unit `main` (core is a dependency, runs) |
| `core/src/seam.test.ts` (ADR 0033), `query/tests/records/no-raw-upsert.test.ts`, `checkout/sale-completion.test.ts:658`, Vitest `scheduler/package-seam.test.ts`, `write-path/order-revision.test.ts:376`, `database/.../schema-reset.test.ts` | own package walker, AST or regex | named reads/commands; no raw upsert; completion helpers private; scheduler index; one writer of sync facts; schema pins | own package lane (sound) |
| 7 `skin.test.ts` (calendar, form, icon-button, label, radio-group, slider, switch) | Jest `toContain` on own source | controls-tier skin | Unit `components` |
| 22 component tests with a source assert (alert-dialog, avatar, badge, breadcrumb, button/variants, chip, dialog, docs-link, dropdown-menu, empty-state, gate-screen, list-item, loader, notice, page-bar, panels, progress, skeleton, sort-icon, status-badge, table, tabs) | Jest, own source | bans on constructs (Platform, durations, numberOfLines, retired variants) | Unit `components` |
| core/query per-file source asserts: `tax-id/labels`, `form-errors`, `filter-bar/loading-localization`, `settings/printing/utils`, `edit-cart-customer`, `query/tests/engine-monitor-reads` | Jest, named file | literal `t()` keys, `useFormState`, testIDs, documented reads | own lane |
| Structure/registry readers: `gallery-registry`, `gallery/inventory`, `navigation-background-source`, `settings-health-routes`, `storage-worker-bootstrap`, `ota-updates-config`, `fault-counter-families` (CONTEXT.md) | Jest | route/registry/workflow structure | Unit `main` / `core` |
| Not source: `store-url`, `drawer-layout-overlay-patch`, `camera-decoder.web.pairing`, `first-frame`, `closure-document`, `error-registry`, `event-registry`, `query/package-exports`, Vitest `platform-seam`, `rxdb-upgrade-protocol-3-parking` | dependency, patch, fixture or generated-output reads | — | own lane |

## Design

### A. Fence helper (`packages/eslint/tests/fence.mjs`)

**Why this location:** `packages/eslint` is a leaf package. A change there plans Lint only (`ci-plan.mjs:63`), and Lint runs on every non-docs PR (`:268`). A new `scripts/fence.mjs` would plan the full unit job and full web E2E on every PR that touches it (`:337`). The existing scanners already import from `scripts/check-test-removal.mjs` (`readBlob`, `prContext`, `readEvent`), so tests importing helpers across directories is already the house pattern.

**Interface (slice 1 adds the first two functions; slice 4 adds the rest):**
```js
export const ROOT;                                   // repo root, from import.meta.url
/** Repo-relative files under `trees`, sorted. A directory whose name matches skipDirs is not entered. */
export function sourceFiles(trees, { ext = /\.tsx?$/, skipDirs = /^node_modules$/, skip = /\.(?:test|spec)\./ } = {}): string[];
/** The files whose text matches `pattern`. */
export function filesMatching(files, pattern): string[];
/** slice 4: sites `path:line:col:construct` from a per-file scanSource. */
export function scanFiles(files, scanSource): string[];
/** slice 4: ratchetErrors + countSites/countByPath + the PR-base baseline bootstrap, moved from uniwind-scanner.mjs and the four fence files. */
export function ratchetAgainstBase({ allowlistPath, sites, rescan, shape: 'by-construct' | 'by-path' }): string[];
```
**What callers stop knowing:** directory recursion and skip rules; how the PR base is found and how the allowlist baseline is bootstrapped. Today the baseline logic is four copies, at `orders-write-fence.test.mjs:24-35`, `uniwind-contract.test.mjs:15-45`, `i18n-literal-fence.test.mjs:17-31` and the text-ladder fence. Each fence file keeps its own pattern, its exempt list, its reasoning comment and its seeded-violation test, so each fence still documents itself.

**Alternative rejected:** a declarative `defineFence({ trees, pattern, allow, seeded })` registry with one runner. Fence-specific reasoning would leave the file it explains. The AST scanners do not fit a `pattern` field. A single runner file would also report a failure less legibly.

**Equivalence rule, binding on every fence slice:**
1. The pattern constant is copied verbatim.
2. The existing "bites on the old shape" test moves with the fence. A fence that has no such test gains one built from a real past offender.
3. The walker options reproduce the old walker's file set exactly. The implementer prints the sorted old and new lists on base and records the count plus an empty diff in the PR body.
4. A sentinel assertion pins a known file inside the walk, so an empty or moved tree fails instead of passing vacuously.
5. On a scratch commit, one seeded violation per fence fails the new fence (and failed the old one on base). The scratch commit is then dropped.

### B. Token sheet (`packages/eslint/tests/token-sheet.mjs`, `oklch.mjs`)

```js
export function readTokenSheet(path = 'apps/main/global.css'): {
  css: string;                                 // comments stripped
  themes: { name: string; body: string }[];    // every `@variant <name> { … }`, sheet order
  token(theme: string, name: `--${string}`): string; // follows var(--x) to a literal
};
// oklch.mjs
export function oklchToLinearRgb(value): [number, number, number];   // unclamped
export function gamutMapToSrgb(value): [number, number, number];     // CSS Color 4 binsearch (moved from theme-token-contract)
export function clipToSrgb(rgb): [number, number, number];
export function encodeSrgb(c): number;
export function toHex(rgb): string;
```
**Callers:** `theme-token-contract.test.mjs` (stays in `scripts/`, imports these); a new `packages/eslint/tests/theme-sheet.test.mjs` that takes over pre-theme's 13 hex checks plus the radius check, and tone's "bad = destructive per theme" and "nine themes, no warn token" checks; `uniwind-scanner.animationTokens` for the `global.css` part. `tone.test.ts` keeps only the `TONE` map equality, which is a real unit test.

**One requirement on Node:** importing `pre-theme-colours.ts` from node:test needs type stripping. I believe CI's Node 22.22.2 has it on by default (the default changed in 22.18, from memory, not checked). The implementer verifies with `node -p process.features.typescript` and stops if it is unavailable.

**Alternative rejected:** a single converter (gamut mapping) for both callers. That would change which algorithm pins the pre-theme palette. The values agree today (I), but the swap is a behaviour change that needs its own word.

### C. Lint selector groups as named rules (`packages/eslint/index.js`)

A 20-line factory `selectorRule(entries)` returns a rule whose `create()` maps each selector to `context.report({ node, message })`. The selector arrays become rules `wcpos/tinted-alert`, `wcpos/design-system-ownership`, `wcpos/gate-screen`, `wcpos/server-delete`, `wcpos/e2e-testid`, each enabled by its own key in the blocks that use it. Flat config merges distinct keys, so the four restatements go: `index.js:654,663`, `core/eslint.config.mjs:35-37`, `query/eslint.config.mjs:11`. So do the three "must restate or it silently stops applying" comments. Messages stay byte-identical.

The components block that sets `no-restricted-syntax: 'off'` (`index.js:683`) instead switches off the named rules that covered it. The exported arrays (`designSystemOwnershipSelectors`, `gateScreenSelector`, `tintedAlertSelector`) stay exported, so no capability is removed.

**Alternative rejected:** keep `no-restricted-syntax` and add a test asserting each package's resolved config contains every selector. That polices the hazard instead of removing it.

### D. Action events declared once (`packages/core/src/extensions/actions/types.ts`)

```ts
type ActionEventSpec<E extends ActionEvent> = {
  /** One budget per tier; after-work gets the same again (dispatch.ts). */
  readonly budgetMs: number;
  /** Payload keys a hook may rewrite; the dispatcher restores every other key. */
  readonly rewritable: readonly (keyof ActionContracts[E]['payload'] & string)[];
  /** Guard ids that must be registered as guards, else `actions.guard_missing`. */
  readonly requiredGuards: readonly string[];
};
export const ACTION_EVENT_SPECS = {
  'cart.line.add': { budgetMs: 1_500, rewritable: ['line'], requiredGuards: [] },
  // …one entry per event, values moved verbatim from registry.ts:6-18 and types.ts:203-225…
  [TENDER_COMMIT_EVENT]: { budgetMs: 5_000, rewritable: ['amountMinor', 'balanceMinor', 'roundingMinor', 'registerId', 'sessionId'],
    requiredGuards: ['register.gate', 'session.gate', 'conditions.gate', 'store-credit.gate'] },
  [ORDER_VOID_EVENT]: { budgetMs: 1_500, rewritable: [], requiredGuards: ['payments.gate'] },
} as const satisfies { readonly [E in ActionEvent]: ActionEventSpec<E> };
// Barrel unchanged, values derived:
export const TENDER_GUARD_IDS = ACTION_EVENT_SPECS[TENDER_COMMIT_EVENT].requiredGuards;   // same literal tuple type
export const ORDER_VOID_GUARD_IDS = ACTION_EVENT_SPECS[ORDER_VOID_EVENT].requiredGuards;
export const REWRITABLE_PAYLOAD_KEYS = /* mapped from the record */;
// registry.ts: export const ACTION_BUDGET_MS = /* mapped from the record */;
```

**`dispatchAction`** reads `ACTION_EVENT_SPECS[event]` for the budget, the rewritable keys and the required guards. The required guards are the record's list unioned with the caller's optional `requiredGuards`, which stays in the signature because `dispatch.test.ts:551` uses it for an arbitrary event. `commit-sale.ts:122` and `use-void-order.ts:162` drop the argument.

**What callers stop knowing:** that a money event needs its guards passed in. A new dispatcher of the tender commit can no longer run it unguarded by forgetting the list.

**New type check:** a rewritable key that is not in the event's payload is a compile error. Today it is `readonly string[]`, so a typo compiles and is silently ignored at runtime.

**Left unchanged:** `ActionContracts` stays the type half, since a payload type cannot live in a value record without a phantom. `dispatch.ts` logic beyond the three reads stays as it is.

**Alternative rejected:** a runtime `defineActionEvent(name, spec)`. R1 rules the list closed as a const union, and a runtime registration seam would open it.

## Slices

Ordered by guard value. Sizes are added lines. "Test-support" means modules under `packages/eslint/tests/` used only by tests. The implementer confirms the size hook's path rules treat them as test code; if not, the numbers in brackets apply.

### Slice 1: Every source fence runs on the PRs that can break it
- **Repo/lane:** monorepo `main`.
- **Files:**
  - add `packages/eslint/tests/fence.mjs` (`sourceFiles`, `filesMatching`)
  - add `packages/eslint/tests/icon-count-fence.test.mjs`, `till-route-fence.test.mjs`, `action-red-fence.test.mjs`
  - delete `packages/components/src/icon/count-fence.test.ts` and `packages/core/src/screens/main/pos/checkout/till-route.ratchet.test.ts`
  - edit `packages/components/src/lib/tone.test.ts` (remove the action-red `it` and `ACTION_FILES`)
  - edit `scripts/check-maestro-testids.test.mjs` (one test that runs the real check)
  - edit `apps/main/.maestro/README.md:370` only if the wording must change
- **Change:** the three cross-package fences move verbatim into the Lint lane on one walker. The Maestro drift check runs on the real repo inside `test:scripts` through a test case, not a `package.json` edit, which would plan root-deps → all + native rebuild (`ci-plan.mjs:316-318`).
- **Defect fixed:** the two lane defects in Corrections (proof below).
- **Lines:** production 0; test-support ~40 [40].
- **Tests:** pinned by the moved fences' seeded tests. New: a sentinel per fence; `fence.mjs` unit cases (skipDirs, ext, sorted output). Deleted: `count-fence.test.ts` and `till-route.ratchet.test.ts` (moved), and tone's action-red `it`. `check-test-removal` needs `Test-Removal:` in the PR body (`scripts/check-test-removal.mjs:67`).
- **Risk:** low. Not a money path; the till-route fence guards navigation into checkout.
- **Depends on:** nothing.
- **Unchanged-behaviour proof:** equivalence rule A1–A5. The defect proof is `node -e "import('./scripts/ci-plan.mjs').then(m=>console.log(m.planFor(['packages/core/src/screens/main/pos/x.tsx']).unit))"` on base: it shows no `components`, and `lint` is true. The output goes in the PR body.

### Slice 2: One token-sheet reader and one OKLCH module; token tests join the Lint lane
- **Repo/lane:** monorepo `main`.
- **Files:**
  - add `packages/eslint/tests/token-sheet.mjs`, `oklch.mjs`, `theme-sheet.test.mjs`
  - edit `scripts/theme-token-contract.test.mjs` (drop its parser and converter, import them)
  - edit `packages/components/src/lib/tone.test.ts` (keep the `TONE` map test only)
  - delete `packages/components/src/gate-screen/pre-theme-colours.test.ts`
  - edit `packages/eslint/tests/uniwind-scanner.mjs` (`animationTokens` reads `global.css` through the reader)
  - edit `gate-screen/LEDGER.md:24` and the `pre-theme-colours.ts:1-8` comment to name the new test path
- **Defect fixed:** `global.css`-only PRs skip the pre-theme and tone theme checks.
- **Lines:** production ~2 (the comment edit); test-support ~110 [110]; `theme-token-contract` shrinks by ~90.
- **Tests:** pinned by `theme-token-contract.test.mjs` unchanged, including the Chromium-pixel test at `:433`, plus pre-theme's 13 + 1 and tone's 9-theme assertions moved verbatim. `Test-Removal:` ack needed.
- **Coverage:** check whether `pre-theme-colours.ts` loses Jest coverage (`coverage-baseline.json` ratchet). If it does, keep a 1-line Jest import test or update the baseline, and say which in the PR.
- **Risk:** low. Not a money path.
- **Depends on:** nothing (same directory as slice 1, no code dependency).
- **Unchanged-behaviour proof:** every moved assertion passes unchanged. On a scratch commit, a 0.01 lightness change to light `--warning-text` fails `theme-sheet.test.mjs` and failed `pre-theme-colours.test.ts` on base.

### Slice 3: Action events declared once
- **Repo/lane:** monorepo `main`.
- **Files:**
  - `packages/core/src/extensions/actions/types.ts`, `registry.ts`, `dispatch.ts`, `README.md` (§Required guards, `ACTION_BUDGET_MS` line), `LEDGER.md` (append one line)
  - `packages/core/src/screens/main/pos/checkout/commit-sale.ts:122`, `pos/hooks/use-void-order.ts:162`
  - tests: `extensions/actions/dispatch.test.ts`, `registry.test.ts`, `checkout/cash-rounding-hook.test.ts`, `commit-sale.test.ts`, `tender/tender-guards.test.ts`, `cart/void-guards.test.ts`
- **Change:** as Design D.
- **Lines:** production ~60.
- **Tests:** pinned by `dispatch.test.ts` (budget, tiers, strikes, guard_missing at `:550`), `tender-guards.test.ts:160-209`, `void-guards.test.ts:103`, and `commit-sale.test.ts:309` (`getActionHooks` ids equal `TENDER_GUARD_IDS`).
- **New tests through the interface:**
  - "a tender commit dispatched with no `requiredGuards` argument refuses `actions.guard_missing` when `register.gate` is unregistered"
  - "a void dispatched with no argument refuses without `payments.gate`"
  - "`ACTION_EVENT_SPECS` budgets equal the old table" (literal values)
  - a `// @ts-expect-error` fixture: a rewritable key outside the payload
- **Changed fixtures:** `dispatch.test.ts:622` and `cash-rounding-hook.test.ts:75` register stub guards for the four tender ids (or the test uses `resetActionRegistry` plus a 4-line stub helper in the test file).
- **Deleted:** none.
- **Risk:** medium. **Money path: yes** (tender commit, void).
- **Depends on:** nothing. **Docs:** a roadmap PR amends spec §2 ("a money path passes `requiredGuards`") and §4 (the `registry.ts` row), after the monorepo merge.
- **Unchanged-behaviour proof:**
  - the three derived exports deep-equal their old literals (asserted in the test)
  - production dispatchers of these events are exactly the two edited callers (`grep -rn "dispatchAction(" packages/core/src --include=*.ts | grep -v test`)
  - `check-event-labels` stays green (the record lives in `extensions/actions`, outside its roots)

### Slice 4: Lint selector groups become named rules
- **Repo/lane:** monorepo `main`.
- **Files:**
  - `packages/eslint/index.js`, `packages/core/eslint.config.mjs`, `packages/query/eslint.config.mjs`
  - three disable directives: `core/.../cart/cells/line-strip.tsx:601,629` and `edit-cart-item-button.tsx:34` change from `no-restricted-syntax` to the new rule id
  - `packages/eslint/tests/design-system-ownership.test.mjs` and `e2e-testid-selectors.test.mjs` (ruleId assertions)
  - `CODING_STANDARDS.md:373` if it names the rule
- **Lines:** production ~70 added, ~80 removed.
- **Tests:** pinned by `design-system-ownership.test.mjs`, which lints fixtures through the real core, main and components configs. Each existing case keeps its fixture and changes only the expected ruleId.
- **New tests:**
  - per rule × scope (core `src/screens`, core outside screens, apps/main `app/`, apps/main components, query, e2e, `packages/components`): one fixture that fails where the rule is enabled, and one that passes where it is not. Not every rule is enabled everywhere today: the gate-screen selector sits only in the `gateScreenFiles` block and core `src/screens`, the server-delete selector only in core `src/screens` and query, the e2e selectors only under `e2e/`, and `packages/components` has `no-restricted-syntax: 'off'` (`index.js:643-725`, `core/eslint.config.mjs`, `query/eslint.config.mjs`; Observed). Under Design C every named rule is off in `packages/components`, so each gets a passing fixture there. The implementer reads each cell's enabled/disabled state from base's resolved config (`eslint --print-config <file>`) and asserts the same on head.
  - a server-delete fixture under core `src/screens` that also fails the ownership rule (the case the restating existed for)
- **Risk:** low to medium. Not a money path, but a mistake silently unenforces a rule, which is why the full matrix is required.
- **Depends on:** nothing.
- **Unchanged-behaviour proof:** `pnpm lint` stays green on base and on head. Messages are identical. The matrix above passes. The PR body counts unused-disable-directive warnings before and after (should be 0 → 0).

### Slice 5: Ratchet scanners share the walker and the PR-base ratchet
- **Repo/lane:** monorepo `main`.
- **Files:**
  - `packages/eslint/tests/fence.mjs` (add `scanFiles`, `ratchetAgainstBase`)
  - the four `*-scanner.mjs` (`scanRepository` → `sourceFiles(...)` with options reproducing each walk: uniwind and text-ladder skip `__tests__|__mocks__|fixtures`; i18n skips `SKIP_DIRS` and dot-dirs; orders-write is `.tsx?` with no dir skip)
  - the four `*-fence.test.mjs` and `uniwind-contract.test.mjs` (baseline bootstrap → `ratchetAgainstBase`)
  - `scripts/theme-token-contract.test.mjs:280-298` (retired-token walk)
- **Lines:** production 0; test-support +60, −130 [60].
- **Tests:** pinned by each fence's "match the shrinking allowlist exactly" test, which already fails on any dropped site (stale entry) or added site (new violation) for the non-empty allowlists, plus the existing `uniwind-contract` ratchet cases (`:51-248`). For text-ladder and i18n (empty baselines) the A3 file-list diff is mandatory.
- **Deleted:** none.
- **Risk:** low. Not a money path (orders-write is a fence around money writers; its allowlist must stay byte-identical).
- **Depends on:** slice 1 (`fence.mjs`).
- **Unchanged-behaviour proof:** A3 for all five walks. All allowlist JSON files are unchanged in the diff.

### Slice 6: Skin tests assert rendered classes
- **Repo/lane:** monorepo `main`.
- **Files:** `packages/components/src/{icon-button,label,radio-group,slider,switch}/skin.test.ts`.
- **Change:** positive `toContain(class)` becomes a render with primitives mocked to `div`s exposing `className`, the pattern already in `switch/web.test.tsx:14-27`, `icon-button/bare.test.tsx:16-33` and `radio-group/state.test.tsx:11-38`. `not.toContain(...)` bans stay as source asserts in the same file.
- **Lines:** production 0; tests ~120.
- **Tests:** each converted case must fail when the class is removed from the component on a scratch commit (A5).
- **Deleted:** the five positive source asserts, replaced in place. The count drop stays ≤ 3 per file, else the PR needs the `Test-Removal:` ack.
- **Risk:** low. Not a money path.
- **Depends on:** nothing.

**Totals:** 6 slices; ~130 added production lines (slices 3 and 4, plus a 2-line comment) and ~330 test-support lines, with test-support net about −100 after slices 2 and 5. No slice comes near 400.

## Cross-repo ordering

Monorepo only. The one follow-up is a roadmap docs PR amending the action-event spec (§2 required guards, §4 `registry.ts` row) after slice 3 merges. Shipping it early only makes the spec describe code that is not yet on `main`, and nothing breaks either way. No plugin, Electron or extension repo reads any file touched here (O, grep).

## Implementer brief: slice 1

> **Goal.** Three source fences live in Jest packages that CI does not run on the PRs that can break them. Move them into the Lint lane on one shared walker, and make the Maestro testID drift check run on the real repo in CI. The defect: `scripts/ci-plan.mjs` narrows the unit job to the changed package and its dependants (`:160-171`, `:283-297`). So `packages/components/src/icon/count-fence.test.ts` (scans core and apps/main) and the action-red test in `packages/components/src/lib/tone.test.ts` (scans core) skip core-only and app-only PRs, and `packages/core/src/screens/main/pos/checkout/till-route.ratchet.test.ts` (scans apps/main) skips app-only PRs. They bite only after merge, on main's everything plan. `scripts/check-maestro-testids.mjs` runs nowhere in CI, although `apps/main/.maestro/README.md:370` says `pnpm test:scripts` runs it. Lint runs on every non-docs PR (`ci-plan.mjs:268`) and runs `pnpm test:scripts`, which runs `packages/eslint/tests/*.test.mjs`.
>
> **Setup.** Worktree from a fresh `origin/main` (`git pull origin main` first). Read `CLAUDE.md`, `AGENTS.md`, `CODING_STANDARDS.md` and `.claude/rules/*`. Stakes: tooling only, not a money path.
>
> **Files you may touch:**
> - add `packages/eslint/tests/fence.mjs`, `fence.test.mjs`, `icon-count-fence.test.mjs`, `till-route-fence.test.mjs`, `action-red-fence.test.mjs`
> - delete `packages/components/src/icon/count-fence.test.ts` and `packages/core/src/screens/main/pos/checkout/till-route.ratchet.test.ts`
> - edit `packages/components/src/lib/tone.test.ts`: remove `ACTION_FILES`, `ACTION_RED`, `filesUsingActionRed`, the `readdirSync` import, and the `it('paints no state in the action red…')` case. Keep everything else.
> - edit `scripts/check-maestro-testids.test.mjs`
>
> **Do not touch:** root `package.json`, `apps/main/package.json`, anything under `scripts/` except that one test file (a new `scripts/*.mjs` plans full unit + web E2E; a root manifest plans a native rebuild), any ESLint config, any production source, any allowlist JSON.
>
> **`fence.mjs` interface (nothing more):**
> - `ROOT`, the repo root from `import.meta.url`
> - `sourceFiles(trees, { ext = /\.tsx?$/, skipDirs = /^node_modules$/, skip = /\.(?:test|spec)\./ } = {})`: repo-relative POSIX paths, sorted, never entering a directory whose name matches `skipDirs`
> - `filesMatching(files, pattern)`
>
> Use `readdirSync(..., { withFileTypes: true })`. No globbing library.
>
> **Steps (test-first):**
> 1. On base, record each old walker's file list and match result in a throwaway script outside the repo. The walkers are `count-fence.test.ts:17-24`, `till-route.ratchet.test.ts:6-13` and `tone.test.ts:83-88`; note the last one uses `recursive: true` and excludes `__tests__` by path. Keep the sorted lists.
> 2. Write `fence.test.mjs` (skipDirs honoured, ext filter, test files skipped, sorted output) and watch it fail. Then write `fence.mjs`.
> 3. Port each fence into its `*-fence.test.mjs`. Copy the regex constants (`HAND_PLACED`, the two till-route regexes, `ACTION_RED`, `ACTION_FILES`), the exempt files (`HOME`, `gallery.tsx`, `till-route.ts`), the seeded tests (`OLD_BELL`, `OLD_LOGS_BADGE`) and the error messages verbatim. Pass walker options that reproduce step 1's lists exactly: count-fence scans `apps/main` whole and skips only `node_modules`; check whether that walk covers dot-dirs and `e2e/`, and reproduce it. Add one sentinel per fence: count-fence's existing `HOME` match; till-route asserts `packages/core/src/screens/main/pos/checkout/till-route.ts` is in the walk; action-red asserts every `ACTION_FILES` entry is in the walk.
> 4. In `check-maestro-testids.test.mjs`, add `test('the real flows reference only testIDs that exist', …)`. It runs `execFileSync(process.execPath, ['scripts/check-maestro-testids.mjs'], { cwd: ROOT })` and expects exit 0. Run the script on base first. **If it is red, stop:** report the missing ids, because they are either app drift or flow drift and need a decision.
> 5. Equivalence: on a scratch commit that you then drop, seed one violation per fence:
>    - a `<View className="absolute -top-1"><Badge …/></View>` in an `apps/main/components` file
>    - `router.push('/cart')` in an `apps/main/app` file
>    - `text-destructive` in a non-listed `packages/core/src` file
>
>    Show each fails the new node test, and the old Jest fence on base. Put the commands and outcomes in the PR body.
> 6. Run `cd packages/eslint && node --test --test-concurrency=2 tests/*.test.mjs` and `node --test scripts/check-maestro-testids.test.mjs`. Run Jest only for `packages/components/src/lib/tone.test.ts` with `--maxWorkers=2`. Run one suite at a time.
>
> **PR body:**
> - a `Test-Removal: moved count-fence and till-route ratchet into packages/eslint/tests (Lint lane); action-red check moved out of tone.test.ts` line (`scripts/check-test-removal.mjs:67`)
> - the `planFor` output proving the lane miss on base
> - the step-1 list diffs (empty)
> - the step-5 seeded results
>
> **Budget:** 0 production lines; `fence.mjs` ≤ 40 lines. Ceiling 150 added non-test lines. Stop at the ceiling and report; do not raise it.
>
> **Done when:** the new fences, fence unit tests and Maestro test pass locally. `tone.test.ts` passes. The diff touches only the listed files. The equivalence evidence is in the PR body. The PR targets `main` and is ready for review.

## Open questions for the project manager

1. **Slice 3: should required guards come from the event's record, or keep being passed by the caller?** The roadmap spec §2 amendment reads "a money path passes `requiredGuards` to `dispatchAction`". It was added on review of slice 2, not by one of Paul's R-rows (O, spec line 64). Enforcing from the record changes no production run (the two callers are each event's only dispatcher), but two test fixtures must then register stub guards.
   - Options:
     - (A) the record declares them and the dispatch enforces them for every dispatch; the caller argument stays as an extra; amend the spec line
     - (B) keep the caller passing them; the record holds budget and rewritable keys only
   - **Pick: A.** It is the only option that removes the "new dispatcher forgets the guards" hole on a money path.
