# Architecture cleanup, all repos (2026-12-04)

A `/improve-codebase-architecture` review across the monorepo, Free, Pro, electron and the terminal extensions, followed by one design pass per workstream. `review-report.html` is the review as presented; each `*.md` here is a workstream spec with verdicts, corrections to the review, ordered PR-sized slices and an implementer brief for slice 1. `00-design-brief.md` is the brief every design agent worked to.

Paul, 2026-12-04: *"Do as you recommend, but you should set sub-agents on all candidates including the ones worth exploring. You should be the project manager and judge on whether the fixes go in or not"*

The specs were written against read-only checkouts at `~/Projects/<repo>-worktrees/research-arch`; those paths are scratch and will not exist later. File and line references are against `origin/main` of 2026-12-04 (monorepo `42d02259b`, Free `bb7edbdc`, Pro `ac8d8f0`, electron `fb4bb5f`).

## Workstreams

| Spec | Go (narrowed where noted) | No-go | Slices | Added lines (est.) |
|---|---|---|---|---|
| `ci-workflows.md` | reusable extension conformance, strings/translations/roadmap workflows, extension release (5 repos), test matrix, deploy job; monorepo shell out of YAML, one workflow per PR | merge-gate, tests-php, Free/Pro release, dependency-review; moving the lane-coverage scanner (over the PR size limit) | 35 | ~3,300, mostly moved |
| `electron-seam.md` | mirror manifest, handlers as one typed map, translation pin to a data file, one chooser module | shared Electron test fake; the rxdb `EVENT_BULK_CACHE` hunk (left out on purpose) | 9 | ~740 |
| `shared-contracts.md` | thermal bounds, hash-checked write contract + money oracle in Free, payments vocabulary pinned by tests, Store record owns saving | renaming `policies_conditions`; settings "declared five times" | 13 | ~420 |
| `deletions-and-quick-wins.md` | dead guards and files in Pro, electron, monorepo; deprecated-alias callers in three extensions | Pro updaters before 1.8.14 and nine other items judged not dead | 11 | ~50 (−1,300) |
| `money-outcome-and-tender.md` | one outcome module for journaled money commands; one file per payment mode out of `runPress` | moving record/void/correct into the data layer | 13 | ~1,130 |
| `ledger-reads-and-verdicts.md` | `readOrderPayments` for the two repeated questions; delete core's second coupon classifier; move the legacy inventory | log-row "decided twice", four outboxes, `switchScope` extraction | 7 | ~455 |
| `register-and-session.md` | derived register state, per-store register binding, one `SiteTransport` type | store-fact setters, background-jobs module, capability "unknown" (decided on `next`) | 6 | ~620 |
| `free-order-reads-and-fiscal.md` | one forced order read; name three status sets | one lock module, till-session writers; fiscal write path on `main` (goes on `next` with #673) | 6 | ~120 |
| `free-pro-seam.md` | one bootstrap class, one upgrade runner, "refund these legs" in Free, register filters can refuse, Pro idempotency repository deleted, v1 checkout takes the order lock | panel event codes; v1 checkout onto money commands | 13 | ~565 (−1,330) |
| `terminal-extension-host.md` | one Pro step that completes an order once (SumUp, Stripe, Mollie); reader-settings writer | adoption driver, refund re-send, logging, bootstrap sharing | 8 | ~360 |
| `ui-library.md` | chip and friends on the pressable surface, overlay owns picker sizing, one field frame | overlay web/native file split | 6 | ~425 |
| `fences-and-actions.md` | shared fence walker, token-sheet reader, named lint rules, one record per action event | hooks-home move, lib → components fence | 6 | ~130 |

## Defects the review and design passes confirmed

Each is its own small slice with a failing test first.

- Pro's page-cache exclusion named the retired `wcpos-login` path (Pro #935); encoded home paths slip past the guard in both plugins (Free #2911, Pro #936).
- Manual review-gate dispatch could not start in three extensions (stripe #244, payarc #50, windcave #35 — merged).
- Electron main-process masking is behind the app's patterns; Electron lacks the rxdb-premium open-write-count patch; the Bluetooth chooser lacks the frame and origin rules serial and HID have.
- The app's thermal parser has no upper bound on feed lines and sizes.
- Money path, app: a void the store applied but the till could not save tells the cashier to refund; a never-sent command reads "unanswered"; Try again labels every store refusal a gateway refusal; a refused zero-balance close shows no sentence of its own; a corrected leg is counted three times in `paymentLegs`.
- Money path, plugins: a failed refund leg hides the legs after it (Pro `Refund_Processor`); a correction retry can duplicate a `late_sale` record and the print counter can read a cached count, both only with HPOS data-store caching on; Free's upgrade runner catches only `RuntimeException`.
- SumUp can complete an order twice in one narrow cron window; SumUp never sets itself as the order's payment method.
- CI: guard tests that never run on the PRs that can break them; a test-ID check that runs in no job; SumUp's POT names the wrong plugin; a failed SumUp release leaves a release with no zip; update-translations puts a dispatch payload into shell.

Refuted: Free's "two reopen rules" (no wrong record reachable), the order-pay refund allocator skipping effective rows, the cart/panel register disagreement, missing HPOS declarations (no effect), the template's `next` checkout (the branch exists again).

## Order

1. Confirmed defects, money path first.
2. `ci-workflows` and `electron-seam` (low risk; ends repeated N-repo fixes).
3. `money-outcome-and-tender` slices 1–4, then `ledger-reads-and-verdicts`, `register-and-session`, `free-order-reads-and-fiscal`.
4. `free-pro-seam`, `terminal-extension-host`, `shared-contracts`.
5. `ui-library`, `fences-and-actions`, `deletions-and-quick-wins`.

Held: the gateway, manual and zero-balance tender-mode slices wait until the coupons and store-credit release has shipped and `use-tender-flow.ts` has gone 14 days without a fix. The fiscal write path rides #673 on `next`.
