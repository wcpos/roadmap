# Ledger reads and money verdicts (money path, read side)

Read from `monorepo-v2-worktrees/research-arch` at `42d02259b` (origin/main, 2026-12-04). Nothing built or run. Labels: **O** = Observed (file read / git output), **I** = Inferred.

## Verdicts

| Candidate | Verdict | One-line reason |
|---|---|---|
| 6 · One read module for an order's payments | **Go, narrowed** | Most of the 47 call sites ask *different* questions (writes, id lookups, offline device tracking, drawer terms that deliberately count correction rows). Two questions really are repeated: "what does this order's payment view say?" (readLedger + derive, 11 sites) and "which legs took money?" (effective ∩ settled, 4 sites, 1 disagreeing). Deepen those two in `@wcpos/order-math`; leave the rest. |
| 7 · Decide a money verdict once (coupon divergence) | **Go, narrowed** | Delete core's re-classifier; the engine's ack verdict (#3930) is the verdict. Keep both money parsers (different failure semantics). The type-list "two ways" collapses by itself. |
| 7b · Sync event → log row decided twice | **No-go** | Not one verdict made twice: the engine's dedupe feeds `sync-status.ts:90`, the observer's table decides the durable row. The observer is a per-event conformance table, which is the deep module here. |
| (i) Four outboxes, one shared claim/retry | **No-go** | The narrow shared piece already exists (`@wcpos/utils/outbox-backoff`, used by both queues). The rest is domain claims. ADR 0033 item 6: write paths are documented, not redesigned. |
| (ii) `createRxdbSyncEngine` / extract `switchScope` | **No-go** | `switchScope` is ~90 lines and closes over ~12 engine locals. Extracting it gives a shallow module with a 12-field deps bag. The function is already a composition root over planes. |
| (iii) `create-app-engine.ts` legacy-generation inventory | **Go, narrowed** | A pure move into its own file, so the 1.11→2.0 upgrade code becomes one file that can be deleted whole. No interface change. Lowest priority. |

## Corrections

1. **"each caller does readLedger → effectiveRows → own status predicate → derive (e.g. use-record-manual-payment.ts:101-117)"**: wrong. That example does readLedger → find-by-id → derive, with no effectiveRows and no predicate (O, `use-record-manual-payment.ts:103-106`). The full four-step recipe appears once, in `receipt-stage.tsx:198-202` (O). `effectiveRows` has 5 non-test call sites in all (O).
2. **"52× in 36 files"**: the real count is 47 calls in 36 files outside order-math, plus 4 inside order-math and the definition (O, grep).
3. **"Tender correction needed fixes in ~12 files"**: f18151022 and c7c79d725 touched 10 production files (O). Of those:
   - 4 are the drawer and closure views (`register-panel.tsx`, `closure-body.tsx`, `till-strip.tsx`, `query/src/register-session/expected.ts`). These deliberately count both halves of a correction as a signed `cashCorrections` term (O, `expected.ts:183-190`). A read module must not absorb them.
   - `derive.ts` and `use-correct-tender.ts` are not readers.
   - Only 4 were the "legs that took money" question: receipt-stage, aggregate, customer-display `ledger.ts`, and cancel-payment-view.
4. **"Three money-string parsers"**: there are two.
   - `micro` / `gap` (`store-calculated-coupons.ts:24-37`) are a 10-line scaler on top of `moneyString` / `decimalsOf` (`order-money-divergence.ts:225,238`). Together they form one exact BigInt parser where malformed input gives `null`, which means "raw divergence".
   - order-math `toMinor` (`payments/money.ts:9`) is float-based, and garbage gives `0`.
   - They must not be merged: the engine's fail-loud `null` is load-bearing (O).
5. **"the engine dedupes severity, a 1,178-line observer re-decides it"**: only partly right. `rowLevel` (`sync-log-observer.ts:966-974`) uses the table's level when the row has one, otherwise the emitter's.
   - For `signal.tick.error` the table levels by streak (`:270`), so the engine's downgrade (`create-rxdb-sync-engine.ts:776`) has no effect on that log row.
   - For `engine.lane.tick` the row has no level (`:289-296`), so the engine's downgrade stands.
   - The engine's level is also read by `apps/main/lib/sync-status.ts:90`.
   - So these are two consumers asking different questions (O). Whether repeated warn rows collapse downstream is Not evaluated.
6. **"switchScope 1489-1769"**: `switchScope` is lines 1489-~1580. Lines 1583-1769 build the lanes and planes. `createRxdbSyncEngine` spans 754-2516, about 1,760 lines (O).
7. **Outboxes**: `register-session/queue.ts:18` and `receipt-email-queue/queue.ts` already share `backoffMs` / `MAX_SEND_ATTEMPTS` from `packages/utils/src/outbox-backoff.ts` (O).

### Why there are two coupon classifiers (candidate 7; read from both PRs)

- **#3912 (4eba5024e, 2026-11-29 11:11).** Contract T5 / ruling R6, in core's divergence provider: a divergence that only the declared coupon lines explain is quiet. It keys on `coupon_lines[<uuid>]` fields plus aggregate totals, and reads the resident order and the coupon catalogue (O, `expected-divergence.ts`).
- **#3930 (a80feac2b, 19:50 the same day), "store credit run 3".** Its PR body says that after #3912 *"every correct Smart Coupons sale showed the money-divergence banner and logged CHECKOUT401 at error… the store answers with its own amount (and a re-created line with a new uuid)"*. So #3912's uuid-keyed rule missed the real case.
  - #3930 moved the rule to the ack, with line-level guards and the ruling "No new tolerance (desk ruling)".
  - It also deliberately stopped the hint/ownership side effect ("Why the hint is not written…").
  - It did not remove #3912's path (O).
- **What core's rule still catches.** Since #3930, core's rule runs only on divergences the engine refused to call expected:
  - (b) no `coupon_info` (SC10);
  - (c) an ambiguous code (SC12);
  - (d) core's one-unit-at-the-coarsest-width tolerance (`expected-divergence.ts:34`), wider than the engine's exact residual.
- These are exactly the cases the desk ruled should banner. Ruling Q2, quoted at `expected-divergence.ts:9`: *"a silenced overrule is worse than a bannered sale"*. So the second classifier is a latent defect, not a deliberate safety net (I, from the two PR texts plus the code).

## Design

### 6 · `readOrderPayments` in `@wcpos/order-math`

**Where.** `packages/order-math/src/payments/order-payments.ts`, exported from `payments/index.ts` and the root `index.ts`.
- It is pure: plain `{ total, meta_data }` in, no RxDB. That respects the package's "No React, no RxDB, no IO".
- Not `./internal`: that export is the cart-math inventory for core.
- ADR 0033 item 8 already makes order-math the one home for payment predicates. ADR 0032 holds because `derive` already mirrors the server's `Ledger`, and this only composes it.

**Interface.**
```ts
export interface OrderPayments extends DerivedOrderView {
  /** Every ledger row, ledger order — for writes and id lookups. */
  rows: PaymentRow[];
  /** Legs that took money: effective rows (no R-, no row an R- reversed, #3647) that are settled
   *  (captured, or an offline device authorization). NOT the same set as `paid`: paid is captured only
   *  (ADR 0040 D6) and nets R-/R+ over every counting row. */
  taken: PaymentRow[];
  paidMinor: number;    // in options.dp
  balanceMinor: number; // in options.dp
}
export function readOrderPayments(
  order: { total?: string | number | null; meta_data?: readonly MetaDataEntry[] | null },
  options?: { dp?: number; methods?: readonly PaymentMethodDescriptor[] | Readonly<Record<string, PaymentMethodDescriptor>> }
): OrderPayments;
```

**What callers stop knowing.**
- The `_wcpos_payments` meta key.
- That `derive` needs `readLedger` first, and `derive`'s positional arguments.
- The `toMinor(view.balance, dp)` round-trip.
- Which pair of predicates means "took money".

**What stays outside, on purpose.**
- `derive(rows)` over a hypothetical ledger: `record-manual-payment.ts:152-156` and `split-module.ts:148-151, 254-276`.
- Raw-row writes: `money-answer.ts:128`, `split-module.ts:128, 242`.
- Id lookups: `use-record-manual-payment.ts:92`, `use-reopen-order.ts:92`.
- Offline device tracking: `use-terminal-payments-service.ts:169`, `use-resume-terminal-legs.ts:29`.
- Stage resolution, which takes rows: `checkout-mode.ts:368`, `tabs.tsx:569`.
- Every `query/src/register-session/*` read. These mirror the server's session terms and count correction halves deliberately.
- Plan position: `countedLegs` in `split-view.ts`, `tender-figures.ts`, `tender-pane.tsx`.
- `cancel-payment-view.tsx:28`, which asks a different question (live legs to hand back, pending included).

**Alternative rejected.** A lazy object covering all 47 sites (`hasCaptured()`, `hasLive()`, `legsSince(plan)`, `refundable(refunds)`, `sessionRows(id)`…). Its interface would be about the size of the existing predicate list (shallow), and it would pull the drawer's deliberately different row set behind a seam that then needs a flag. Rejected.

**Call-site classification** (47 calls outside order-math; O unless marked):

| Site | Question | Predicate | Fate |
|---|---|---|---|
| `checkout/commit-sale.ts:99` | balance | derive | S2 |
| `checkout/payments/record-manual-payment.ts:190` | balance | derive | S2 |
| `record-manual-payment.ts:152` | status over ledger + new row | derive(upsert) | stays |
| `payments/use-record-manual-payment.ts:92` | is the sent row in the ledger | id | stays |
| `use-record-manual-payment.ts:103` | row + summary (paid, balance, method) | derive | S2 |
| `provenance/command-provenance.ts:39` | row amount ≥ balance | derive | S2 |
| `commands/paid-balance-boundary.ts:20` | net paid | derive.paid − captured refunded | S2 |
| `paid-balance-boundary.ts:89` | any settled leg | isSettled (no effective) | stays: `.some` is equal either way, since R+ is captured |
| `tender/use-ledger-view.ts:49` | rows + view | derive | S3 |
| `tender/use-tender-flow.ts:350` | rows + view | derive | S3 |
| `use-tender-flow.ts:1160, 1352` | any live leg (latest) | isLive | stays |
| `cart/tab-chip.tsx:51` | stage, balance, any captured | derive + captured | S3 (balance) |
| `receipt-stage/receipt-stage.tsx:198` | view + methods that took money | derive + effective∩settled | S1 |
| `reports/cards/aggregate.ts:154` | tenders | effective∩settled | S1 |
| `orders/paid-sale.ts:21` | any money taken | effective∩settled | S1 |
| `checkout/sale-completion.ts:526` | `paymentLegs` count (extension-visible action event) | settled, **no effective** | **S4 defect** |
| `sale-completion.ts:112` | any captured (session restamp) | captured | stays |
| `orders/order-actions.tsx:43` | refundable? | hasRefundableMoney && netRefundable | S5 |
| `orders/edit/form.tsx:232, 245`, `cart/buttons/edit-order-meta/form.tsx:206, 349` | allowed statuses | `allowedOrderStatuses({…, rows})` | S5 |
| `orders/refund/form.tsx:189, 280` | unverified money, max refundable | own order-math fns | stays |
| `hooks/use-void-order.ts:130` | live / captured / device counts | literal status counts | stays: "captured" is literal by name, and `void-guards.ts:18` tests only > 0 |
| `customer-display/use-display-snapshot.ts:43` → `services/customer-display/ledger.ts:50-56` | display legs, change | derive + effective; change from `row.change` | stays: same as derive's `tendered − amount` for minted rows (`ledger.ts:236-237`) (I) |
| `rounding-sweep.ts:25` | non-failed ids | !failed | stays |
| `settlement-coordinator.ts:133` | guard cache key | authorized ∣ captured | stays |
| `provenance/stamp-completion.ts:36` | last captured leg's session (fallback) | captured | stays: R+ would name the correction's session, but only when no session is known (I, edge) |
| `query-state/query-state-translator.ts:62` | sale-day fallback | captured | stays: only without `date_paid_gmt` or sale-day meta (I, edge; Not evaluated whether reachable) |
| `cart/tray-exceptions.ts:25`, `hooks/cart-restart.ts:35` | server leg in motion / any row | own | stays |
| `query/src/mutations/money-answer.ts:128`, `query/src/register-session/{reads:246, session-store:512,520,526,655, baseline:51,63, drawer-rules:80, drawer:87}` | writes; session attribution / drawer | captured incl. corrections | stays (deliberate, c7c79d725) |
| ledger-pane (not a readLedger site) `tender/ledger-pane.tsx:164` | "paid in full at" = last settled row's time | settled, no effective | Not evaluated whether a corrected order ever reaches this pane (corrections happen in `orders/view/sections/change-tender.tsx`) |

**Disagreement found.** `sale-completion.ts:526` counts `readLedger().filter(isSettledPaymentRow)`. `aggregate.ts:155-161` states the intended parity: *"Money taken is what the sale completion counts"*, and applies `effectiveRows`.
- On a sale whose leg was corrected (#3647), then re-opened and completed again, `paymentLegs` reports 3 (original + R- + R+) instead of 1 (I: correction via `change-tender.tsx` and re-open via `use-reopen-order.ts` both exist).
- `paymentLegs` reaches extensions (`extensions/actions/types.ts:71`) and the audit hook (`checkout/audit-hook.ts:25`).

### 7 · Engine ack verdict is final

**Interface (unchanged).** `compareOrderMoneyAtAck` → `clean | store-calculated | divergence` (`store-calculated-coupons.ts:19-22`). Core renders the `order-money-divergence` event it receives and never re-classifies it.

**What moves.**
- `expected-divergence.ts` is deleted whole.
- The async classify chain in `order-money-divergence/index.tsx:298-320` (`inFlight`, `generation`, `declaredLineCandidates`, `readDeclaredCouponLineUuids`) collapses to `apply(renameOnly)`.
- The `extraDataRef` / `ExtraDataContext` / `storeCalculatedCouponTypes` imports (`index.tsx:5-7, 198-204`) go too. That leaves the engine's getter (`apps/main/lib/store-calculated-coupon-types.ts`, set by `StoreCalculatedCouponTypesBridge` in `apps/main/app/(app)/_layout.tsx:83-90`) as the single route for the type list.
- Ownership (`serverOwnedOrderIds`) is untouched: it is taken on every divergence event today, quiet or not (O, `index.tsx:280-297`).

**Alternative rejected.** Moving core's extra cases (b–d) into the engine. That re-silences what the desk ruled must banner, and adds tolerance the ruling forbids ("No new tolerance").

### (iii) Legacy inventory move
- Move `create-app-engine.ts:180-372` (the legacy inventory state, `clearLegacyHistory`, `reportLegacyDrain`, `inventoryLegacyScopeDatabases`, `runLegacyInventory`, `failLegacyInventory`) and `:474-583` (`logLegacyDrainOutcome`, `releaseLegacyDrainMark`, `stillLoggingFor`, `drainLegacyScopeOnce`) into `apps/main/lib/legacy-scope-inventory.ts`.
- Signatures stay as they are. `create-app-engine.ts` imports them, and `legacyPurgeStarted` stays with the engine.
- It sits next to the existing `legacy-scope-history.ts` and `legacy-scope-registry.ts`.

## Slices

All slices: repo `wcpos/monorepo`, lane **`main`** (2.0.x). There is no plugin dependency.

**S1 · order-math `readOrderPayments`; receipt, reports and paid-sale read "taken" legs through it**
- Files:
  - `packages/order-math/src/payments/order-payments.ts` (new);
  - `payments/index.ts`, `src/index.ts`, `src/index.test.ts` (surface list);
  - `core/.../receipt-stage/receipt-stage.tsx:198-209`;
  - `core/.../reports/cards/aggregate.ts:154-161`;
  - `core/.../orders/paid-sale.ts`.
- Change: the new function; the 3 callers use `.taken` (receipt-stage also uses the view).
- Lines: ~55 added.
- Tests:
  - New: `order-payments.test.ts`, through the interface only.
  - Pinning: `receipt-stage.test.tsx` (B4, line 304), `aggregate.test.ts` (B2, line 343), `paid-sale.test.ts`, `standalone-dialogs.test.tsx`.
  - Deleted: none (the caller tests pin screen output).
- Risk: low. Money path: yes, read-only display.
- Behaviour unchanged when: the pinning tests pass untouched, and the diff swaps call expressions only.

**S2 · checkout money-command reads**
- Files: `commit-sale.ts:97-101`, `record-manual-payment.ts:190`, `use-record-manual-payment.ts:103-117`, `command-provenance.ts:39-46`, `paid-balance-boundary.ts:19-29`.
- Change: `readOrderPayments(order, { dp, methods })`, using `.balanceMinor`, `.paid` and `.rows`.
- Lines: ~30 added (net ≈ −10).
- Tests:
  - Pinning: `commit-sale.test.ts`, `record-manual-payment.test.ts`, `use-record-manual-payment.test.tsx`, `command-provenance.test.ts`, `paid-balance-boundary.test.ts`, plus every importer's tests (per the jest-importers rule).
  - New / deleted: none.
- Risk: **medium. Money path: yes** (balance gate before a money command; paid-balance boundary).
- Depends on S1.
- Behaviour unchanged when: tests are untouched, and `methods` and `dp` are passed exactly as before at each site. `derive` gets `[method]` at `record-manual-payment.ts:190` and `[]` at `commit-sale`, `command-provenance` and `paid-balance-boundary`.

**S3 · tender and cart display reads**
- Files: `tender/use-ledger-view.ts:49-50`, `tender/use-tender-flow.ts:350-356`, `cart/tab-chip.tsx:51-57`.
- Lines: ~25 added.
- Tests:
  - Pinning: `use-tender-flow.test.tsx`, `ledger-pane.test.tsx` (it consumes `LedgerView`), `tab-chip.test.tsx`, and the tender-pane tests.
  - New / deleted: none.
- Risk: low–medium. Money path: yes (balance shown at tender).
- Depends on S1.
- Behaviour unchanged when: `useMemo` dependencies keep the same inputs (`payload.total`, `payload.meta_data`, `methods`, `dp`).

**S4 · defect: `paymentLegs` counts a corrected leg three times**
- Files: `checkout/sale-completion.ts:526`, which becomes `readOrderPayments(latest).taken.length`.
- Lines: ~3.
- Tests (written first, must fail before the fix): in `sale-completion.test.ts`, a completed sale whose ledger holds the original, an R- (`reverses`) and an R+ (`corrects`), all captured, gives `summary.paymentLegs === 1`.
- Risk: low. Money path: no (a count). **The number is extension-visible** (`extensions/actions/types.ts:71`); name that in the PR.
- Depends on S1.

**S5 · orders: the "refundable?" question once**
- Files:
  - `order-math/src/payments/derive.ts:113-127`: `allowedOrderStatuses` takes `{ total, refunds, meta_data }`, and a new `hasRefundableBalance(order)` holds the predicate now at `:124-125`.
  - `orders/order-actions.tsx:43-49`, `orders/edit/form.tsx:229-247`, `cart/buttons/edit-order-meta/form.tsx:203-210, 345-352`.
  - `src/index.test.ts`.
- Lines: ~25.
- Tests:
  - Pinning: `derive.test.ts` (allowedOrderStatuses cases, updated to the new argument shape; test-only), `order-actions.test.tsx`, and the edit-form tests.
  - New: `hasRefundableBalance` through the interface.
  - Deleted: none.
- Risk: low. Money path: yes (Cancelled offered or hidden; Refund action shown).
- Independent of S1–S4.

**S6 · core renders the engine's divergence verdict; delete the re-classifier**
- Files:
  - Delete `core/.../order-money-divergence/expected-divergence.ts` and `expected-divergence.test.ts`.
  - Edit `index.tsx:5-7, 196-204, 298-320`.
  - Edit `index.test.tsx` (its 3 declared-quiet cases).
- Lines: ~5 added, about −130 production.
- Tests:
  - Written first, must fail before the fix: in `index.test.tsx`, a divergence event whose fields are one declared coupon line's `discount` plus `total`, on a resident order holding two declared lines with the same code (the engine's SC12 refuses this). Today it is quiet; it must banner and count.
  - Pinning: `packages/sync-engine/src/write-path/store-calculated-coupons.test.ts` (SC1–SC18, untouched) and `create-rxdb-sync-engine.money-divergence.test.ts`.
  - Deleted: `expected-divergence.test.ts` and the quiet-path cases in `index.test.tsx`.
- Risk: **medium. Money path: yes** (divergence banner and escalation count).
- Behaviour change, named: cases (b–d) above banner and count instead of staying quiet. The owner's word is needed per the open question below.
- Independent.

**S7 · move the legacy-generation inventory out of `create-app-engine.ts`**
- Files: `apps/main/lib/legacy-scope-inventory.ts` (new), `create-app-engine.ts`, and `create-app-engine.test.ts` imports.
- Lines: ~310 moved, which counts as added (the hook counts the new file).
- Tests: `create-app-engine.test.ts` (legacy inventory cases), `legacy-scope-history.test.ts`, `legacy-scope-registry.test.ts`, all untouched apart from import paths.
- Risk: low. Money path: no.
- Behaviour unchanged when: `git diff --color-moved` shows only moved blocks plus imports.
- Independent; do it last.

Totals: 7 slices, about 455 added production lines (S7's ~310 are moved lines). Net production lines are negative after S6.

## Cross-repo ordering

None. Every slice is app-only on `main`; there is no plugin, extension or Electron change, and no wire or contract shape changes. The order within the monorepo: S1 → (S2, S3, S4 in any order). S5, S6 and S7 are independent. If S2–S4 land before S1 they fail to compile, which is caught in CI.

## Implementer brief: slice 1

> **Goal.** Add one pure read to `@wcpos/order-math`, `readOrderPayments`, that answers "what did this order's payments come to, and which legs took money?". Move three existing readers onto it with no behaviour change. Repo: `wcpos/monorepo`, lane `main`.
>
> **Setup.**
> - Worktree from fresh `origin/main` (`git pull origin main` first). Branch `refactor/order-payments-read`.
> - Read `packages/order-math/src/payments/{ledger.ts,derive.ts,types.ts,index.ts}` and `packages/order-math/src/index.ts` / `index.test.ts`.
>
> **Interface (exact).** In the new file `packages/order-math/src/payments/order-payments.ts`:
> ```ts
> export interface OrderPayments extends DerivedOrderView { rows: PaymentRow[]; taken: PaymentRow[]; paidMinor: number; balanceMinor: number; }
> export function readOrderPayments(order: { total?: string | number | null; meta_data?: readonly MetaDataEntry[] | null }, options?: { dp?: number; methods?: readonly PaymentMethodDescriptor[] | Readonly<Record<string, PaymentMethodDescriptor>> }): OrderPayments
> ```
> **Implementation.**
> - `options` may be omitted (the reports and paid-sale callers below pass none), so read it as `const { dp = 2, methods = [] } = options ?? {}`. Then `rows = readLedger(order.meta_data)` and `view = derive(order.total, rows, methods, { dp })`.
> - `taken = effectiveRows(rows).filter(isSettledPaymentRow)`.
> - `paidMinor` / `balanceMinor = toMinor(view.paid | view.balance, dp)`.
> - Return `{ ...view, rows, taken, paidMinor, balanceMinor }`.
> - Write a JSDoc on `taken` saying it differs from `paid`: paid is captured only (ADR 0040 D6) and nets R-/R+, while taken includes an offline device authorization and excludes R- and the reversed row (#3647).
> - Export it from `payments/index.ts` and `src/index.ts` (value and type), and add `'readOrderPayments'` to the sorted list in `src/index.test.ts` with a dated comment like the existing ones.
>
> **Test first.** Write `packages/order-math/src/payments/order-payments.test.ts`, through the interface only. Run it red, then green:
> 1. No ledger meta: `rows` and `taken` are `[]` and `balance` equals the total.
> 2. A cash leg corrected to card (original captured, R- `reverses` the original, R+ `corrects` it): `taken` is `[R+]` only, and `paid` equals what `derive` gives.
> 3. An offline device authorization (`capture_mode:'device', recorded_offline:true, status:'authorized'`): it is in `taken`, and `paid` is `'0.00'`.
> 4. `dp: 0` and `methods` with `defaults.order_status`: `status` and `balanceMinor` follow.
>
> Use fixtures shaped like `derive.test.ts` and `tender-correction.test.ts`.
>
> **Migrate (no behaviour change).**
> - `packages/core/src/screens/main/pos/checkout/receipt-stage/receipt-stage.tsx:198-209`: `const payments = readOrderPayments(payload, { dp, methods })`. Use `payments` in place of `derived`, `payments.rows` in place of `rows`, and `payments.taken` in place of `settledRows`. Leave the method-title building, `storeSettledTender(payload, rows.length, dp)` and every other line as they are.
> - `packages/core/src/screens/main/reports/cards/aggregate.ts:154-161`: `const { rows: ledger, taken: settled } = readOrderPayments(order)`. `dp` does not matter here because only `taken` is used.
> - `packages/core/src/screens/main/orders/paid-sale.ts`: `readOrderPayments(payload).taken.length > 0`. Keep the `meta_data` parameter type.
> - Drop the imports these files no longer use.
>
> **Do not touch.**
> - Any other `readLedger` caller, `derive`, `effectiveRows`, `isSettledPaymentRow`, `countedLegs`.
> - `query/src/register-session/*` (it deliberately counts correction rows).
> - `services/customer-display/ledger.ts`, `sale-completion.ts` (slice 4 fixes it separately).
> - No new env vars, flags or options.
>
> **Run** (one suite at a time, with workers capped):
> ```
> pnpm --filter @wcpos/order-math test -- --maxWorkers=2 src/payments/order-payments.test.ts src/index.test.ts
> pnpm --filter @wcpos/core test -- --maxWorkers=2 receipt-stage aggregate paid-sale standalone-dialogs reports/margin
> ```
> Then run `typecheck` and `lint` for both packages.
>
> **Budget.** At most 150 added production lines (estimate ~55; tests excluded). If you exceed it, stop and report; do not raise it.
>
> **Done when:**
> - The new tests pass.
> - The pinning tests pass untouched: `receipt-stage.test.tsx` "B4", `aggregate.test.ts` "B2", `paid-sale.test.ts`, `standalone-dialogs.test.tsx`.
> - Typecheck and lint are clean.
> - There is one commit and a PR to `main` whose body says: money path, read-only, no behaviour change, and slices S2–S4 follow.

## Open questions for the project manager

1. **S6 turns quiet acks into banners in three edge cases.** These are a declared coupon with no `coupon_info`, an ambiguous code, and sub-cent tolerance; they are cases the engine already refuses to call expected.
   - (a) Ship S6 as a defect fix under ruling Q2 (*"a silenced overrule is worse than a bannered sale"*) and the #3930 desk ruling "No new tolerance".
   - (b) Keep both classifiers as they are.
   - (c) Move cases (b–d) into the engine.

   **Pick: (a).** It needs the owner's yes, because the change is merchant-visible (banner and escalation count).
