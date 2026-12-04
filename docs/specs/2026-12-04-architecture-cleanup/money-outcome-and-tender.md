# Money outcome and the tender press

Read from `monorepo-v2-worktrees/research-arch` at `42d02259b` (origin/main, 2026-12-04). All paths are under `packages/core/src/screens/main/` unless they say otherwise. Stakes: design only, but every slice below is on the **money path** unless it says otherwise. Lane for every slice: **`main`** (2.0.x). `origin/next` has not touched any of these files (Observed: `git log origin/main..origin/next` lists only permissions work and syncs).

## Verdicts

| Candidate | Verdict | One-line reason |
|---|---|---|
| 5. Money outcome → what the cashier hears | **Go, narrowed** | One module for the **money-command** reports (press, Try again, record, close, gateway submit/cancel/clear, void, not-mirrored). The two **HTTP** classifiers (contract checkout, refund) stay where they are: they are already pure and table-tested, and they use a different, deliberate refusal rule. They share only a few request predicates (optional slice C5-S4). |
| 10. The tender press: capture modes as adapters | **Go, narrowed and gated** | Hook side only: move each capture mode out of `runPress` into its own module (5 slices). The data side ("one command per verb owning the whole write") is **No-go**: `moneyCommandPoster` is already the deep module. `TenderKeypad` is out of scope. Slices 10c–10e wait until the store-credit train has shipped (open question 1). |

## Corrections

- **"Starting a leg bypasses `device-leg.ts` / `server-leg.ts`"**: wrong. The terminal service creates both legs (`services/terminal-payments/service.ts:546` `createDeviceLeg`, `:565` `createServerLeg`, reached through `begin` at `:465`). What the press repeats is the step before that: check the reader is ready, mint the row, save provenance, `legPressed`, `service.begin` (`pos/checkout/tender/use-tender-flow.ts:1041-1101` vs `:1102-1145`). Observed.
- **"The data-side command is shallow, so the screen does the write's bookkeeping"**: mostly wrong. `moneyCommandPoster` (`packages/query/src/commands/money-command.ts:624-817`) handles journal, claim, freeze, approval, revision choice, stale re-send, veto adoption, mirror and settle behind `post` / `mirror` / `settle` / `defer`. That is a deep module. What the per-verb hooks add is specific to each verb: refusal attention needs `t()` (`payments/use-record-manual-payment.ts:158-162`), the void runs the rounding sweep (`payments/use-void-payments.ts:62-71`), the correct command mirrors the summary only (`payments/use-correct-tender.ts:96`). The one real piece of screen-side bookkeeping is the rounding fee around a manual record (`use-tender-flow.ts:908-936, 1214-1240`). Slice 10b moves it. Observed.
- **"Core imports engine internals (`checkout/store-credit-facts.ts:3`, `checkout/refused-wire.ts:4`)"**: both files exist, but neither is on the tender press. `hasPendingLocalWork` is one of the shared derivations ADR 0033 item 8 exports for UI. `sanitizeOutboundOrderPayload` is a pure function. ADR 0033 item 7's seam test asserts zero violations. This belongs with the Pay / store-credit work, not candidate 10. Observed.
- **"Tests per adapter, not 33 mocks"**: does not hold. An adapter still calls the same collaborators: terminal service, drivers, gateway submit, record, close, ledger write, logger, translations. Per-adapter tests would need the same mocks. `TenderFlow` is the interface, and the 6,636-line test already tests through it, split by mode: `describe` blocks at `use-tender-flow.test.tsx:2618` (server), `:3238` (device), `:4318` (gateway), `:5880` (rounding), `:6389` (offline manual). Observed.
- **"`runPress` has 44 deps"**: 43 entries with `tiles` listed twice, so 42 unique (`use-tender-flow.ts:1377-1421`). Observed.
- **"One module owns outcome → level, code and title for checkout, tender, void and refund"**: over-broad. Contract checkout (`pos/checkout/hooks/use-checkout-session.ts:90-172`) and refund (`orders/refund/refund-failure.ts:70-150`) classify **plain HTTP** errors. They treat any 4xx except 408/409/429 as a definitive refusal (`refund-failure.ts:51-60`, `use-checkout-session.ts:152-158`), because a retry mints a new idempotency key (`refund-failure.ts:62-69`). Money commands are journaled and re-sent under the same id, so they follow `isDefinitiveMoneyRefusal` instead (`packages/sync-core/src/woo/moneyCommandAnswer.ts:13-24, 201-215`): 401/403/407/426 are re-sendable and two 5xx codes are definitive. Merging the two families would either change one rule or need a transport flag. Observed.
- **"27 of 134 checkout fixes in 60 days were wording or codes"**: not reproduced. Since 2026-10-05, 358 commits touch `pos/checkout`, `orders/refund` and `pos/commands`, and about 22 subject lines are about outcome codes or wording. The point stands either way. Observed (subject-line grep only).

## The table today (site × condition → level · code · what the cashier reads)

Sites. **P** = press catch (`use-tender-flow.ts:1292-1373`). **PZ / PG / PM** = press inline: zero-balance close (`:990-1009`, `closeMessage` `:241-251`), gateway submit (`:1185-1202`), manual record (`:1240-1266`). **R** = Try again (`:812-847`). **V** = void (`voidAndReport` `:1649-1747`). **I** = cancel invoice (`:1543-1597`). **C** = clear attempt (`:1603-1642`). **M** = record hook (`payments/use-record-manual-payment.ts:164-193`). **L** = answered but not mirrored (`:729-758`). **K** = `classifyCheckoutFailure`. **F** = `classifyRefundFailure`. **X** = correct tender (`payments/use-correct-tender.ts:101-112`).

"Title" means `toast.title`. With no title, the toast shows the code's catalogue summary and action hint (`contexts/merchant-toast.ts` `resolveMerchantToastText`). Every row is Observed in code.

| # | Condition | Site → output today |
|---|---|---|
| 1 | Nothing left the till (pre-flight refused, order changed before send) | **P**, no live leg: error PAYMENT999, title `payment_not_recorded`, text2 `''`. **P**, live leg (render rows, or latest ledger read inside the catch): error PAYMENT201 `payment_unanswered`. **P**, `revision_unavailable` on a fresh command: PAYMENT201 (**D2**). **M** `failed`: error "Checkout failed", `pushFailureCode(cause, CHECKOUT101)`, title `pos_cart.checkout_failed`. **PZ** offline: error CHECKOUT101, message `close_needs_connection`, no title (**D4**). **V** offline: info `void_needs_connection`. **K/F** offline: warn SYNC121, own sentence, text2 `reconnect_then_retry`. |
| 1a | Tab asleep | **M** and **PZ** wait for wake and re-send (#3719, #3770). **K/F**: info, no code, "background, nothing charged / refund not sent". |
| 2 | The store answered and refused | **P** via `RecordManualPaymentError`: error PAYMENT213, title `payment_refused_by_store {reason}` (#3485). **PG**: error PAYMENT212, title = the store's sentence only when `provider` (comment at `:1194`, test `:5093`). **PZ**: error CHECKOUT101, message = store sentence, no title (**D4**). **R**, any kind: error PAYMENT212, title = store sentence (**D3**). **I**: error PAYMENT212, no title. **C**: warn, no code, `attempt_not_cleared` or the store sentence. **V**, all refused: error PAYMENT221 `void_failed`, type `payment.void-refused`. **V**, retained captured leg: info `cancel_refund_required`. **M** row refusals: PAYMENT501/511/521 through `payment-refusal-attention.ts`, which already has a single home. **K**: `wpCode ?? CHECKOUT101` at catalogue severity, PAYMENT301 for a gateway refusal, CHECKOUT101 warn for settled failed/cancelled. **F**: `wpCode ?? (403 ? AUTH201 : SYNC211)`, plus PAYMENT312 and the unverified-payment row. **X**: warn, no code, title = reason sentence. |
| 3 | The store vetoed | **P** (submit or record): error PAYMENT213, title = veto sentence. **PZ** and **R**: info, no code, veto sentence. |
| 4 | Order changed since approval, no veto | **PZ** and **R**: info, no code, `order_changed_retry`. **P** (gateway submit): error PAYMENT999, title `payment_not_recorded`, text2 `''`. |
| 5 | Command held by another sender (`in_flight`) | **R**: info `payment_still_sending` (#3772). **P**: PAYMENT201. |
| 6 | Gateway attempt still in flight (409 `wcpos_payment_in_flight`) | **PG**, **PZ**, **R**: warn, no code, `attempt_unanswered` (#2906). |
| 7 | No answer (lost, 5xx, malformed) | **P** (sent): error PAYMENT201 `payment_unanswered` plus `invalidParams`. **M** `unknown`: error PAYMENT201, context `reason`. **R** fallback: error PAYMENT201. **V** not refused: error PAYMENT201 `void_failed`, type `payment.void-unknown`. **I** throw: error PAYMENT999 `invoice_cancel_failed`. **C** throw: warn, no code, `attempt_clear_unanswered`. **K**: error CHECKOUT201. **F**: error PAYMENT311. **X**: warn, title `change_tender_unconfirmed`. |
| 8 | Answered, local mirror failed | **L** record: warn PAYMENT111. **L** sent: warn PAYMENT113, title. **L** close: warn PAYMENT111, title `sale_closed_not_synced`, own text2, `showErrorCode: false` (#2932). **I**: PAYMENT113, title. **X**: success toast plus a warn row with no toast. **V**: the mirror throws out of `voidPayments` and the cashier reads error PAYMENT221 "refund the named payments" (**D1**). |
| 9 | Answered, then the follow-up threw | **P**: warn PAYMENT101, message = error (checkout LEDGER line 36). **K** `completed`: warn PAYMENT101. |
| 10 | Provenance push failed before send | **P** `savingProvenance` and **M** `failed` give the same report: "Checkout failed", `pushFailureCode(…, CHECKOUT101)`, title `pos_cart.checkout_failed`. Two copies. |
| 11 | 401 handled as an auth cancel | **K**: warn AUTH101 `sign_in_nothing_charged` (bootstrap or start only). **F**: warn AUTH101 `refund_sign_in`. Money commands: 401 can be re-sent, so the command stays journaled (row 7). |
| 12 | Unexpected throw before any send | **P**: error PAYMENT999 `payment_not_recorded`; text2 `''` only with no live leg. **PM** `invalid` outcome: error PAYMENT999, no text2 override. |

Out of scope: the terminal-leg outcome rows and toasts (`services/terminal-payments/service.ts:415-449`; PAYMENT211 toast at `use-tender-flow.ts:1453-1469`). They are a third family, owned by the leg state machine.

### Disagreements, judged

| Where | Deliberate or defect |
|---|---|
| Row 1a: journaled kinds wait for wake, HTTP kinds say "nothing charged" | Deliberate: #3719 and #3770 bodies. |
| Row 1: **P** says nothing was taken only with no live leg | Deliberate: #3689 body and tests at `use-tender-flow.test.tsx:1393`, `:1426`. |
| Row 1: **M** `failed` → CHECKOUT101 vs **P** → PAYMENT999 for the same "nothing sent" | Neither proven deliberate nor wrong. Both say retry is safe. Preserve, no slice. |
| Row 1/7: **P** treats `revision_unavailable` on a fresh approved command (submit, close) as "sent" → PAYMENT201 "check the terminal". `sendMoneyCommand` dropped the unsent entry (`money-command.ts:265-275`), so there is nothing for Try again to re-send. **M** already treats any `phase === 'unsent'` as not sent (`payments/record-manual-payment.ts:229`). | **D2, latent defect** (Inferred; the same shape #3689 fixed). Not pinned by any test. |
| Row 2: **R** labels every definitive refusal PAYMENT212 "gateway did not accept", including a re-sent cash record (the press says PAYMENT213, #3485) and a re-sent close (the press says CHECKOUT101) | **D3, latent defect** (Inferred). The only test is the gateway case (`:5172`). The re-sent entry's kind is known but not exported (`refusedEntries`, `money-command.ts:110, 483`). |
| Row 2/1: a **PZ** refusal or offline close writes a translated cashier sentence as the log message only. The toast shows CHECKOUT101's summary, so the store's reason never reaches the cashier. | **D4, latent defect** (Inferred). Every other coded site that writes a cashier sentence passes it as `toast.title` (#3485's second commit, #2932). The tests at `:1602`, `:1618` pin only message and code. |
| Row 2: contract refusal (**PG**, not `provider`) and **I** show PAYMENT212's summary, not the store sentence | **PG** deliberate (comment `:1194`). **I** not evaluated, preserve. |
| Row 3: veto is info at close and Try again, PAYMENT213 at the press | Deliberate: `9e73b26a6` body ("Close and Try again show the store's sentence … submit … under PAYMENT213"). |
| Row 4: order changed is info at close and Try again, PAYMENT999 at the gateway press | Both truthful. Preserve, no slice. |
| Row 5: `in_flight` → PAYMENT201 at the press | The UI gates the press while the journal holds a sent entry (`use-tender-flow.ts:289-299, 862-867`), so this is not reachable through the UI. Preserve. |
| Row 7: **I** with no answer → PAYMENT999, others → PAYMENT201 | A cancel moves no money. Preserve. |
| Row 8: a void whose store answer landed but whose mirror threw reads PAYMENT221 "refund the named payments, the money is still held", with no payment named. The mirror rethrows (`money-command.ts:789-794`), and `voidPayments` does not catch it (`payments/void-payments.ts:117`). | **D1, latent defect** (Inferred, not reproduced). It contradicts tender LEDGER line 28 and the `refused` doc at `payments/void-payments.ts:25-31`: a hand refund on top of an applied void returns the money twice. The existing throw test (`:679`) asserts only the gate. |
| Row 11 and the definitive-refusal rule, money vs HTTP | Deliberate (see Corrections). |
| `CanceledError` ×3 (`hooks/use-payment-gateways.ts:20-26`, `use-checkout-session.ts:122-124`, `refund-failure.ts:83`), the 4xx refusal list ×2, `isSleeping` ×2 | Duplicated predicates, same answers today. C5-S4. |

## Design

### Candidate 5: `pos/checkout/money-outcome.ts`

**Interface.** Pure functions that turn what a money command did into the one report the cashier reads, plus one function that says that report on the caller's logger. It follows the precedent of `payments/payment-refusal-attention.ts:17-60`: a pure function returns the logger arguments.

```ts
export interface MoneyReport {
  level: 'info' | 'warn' | 'error';
  message: string;                       // log message; the cashier sentence where one exists
  code?: ErrorCode;
  toast?: { title?: string; text2?: string };
  context?: Record<string, unknown>;     // site extras (refusal, serverCode, invalidParams, error…)
}
/** What the press knew when it threw. liveLeg is lazy: today's code reads the latest ledger only on the last branch. */
export interface PressFacts { answered: boolean; savingProvenance: boolean; sent: boolean; liveLeg: () => boolean }
export function pressFailure(error: unknown, facts: PressFacts, t: T): MoneyReport;          // S1
export function retryFailure(error: unknown, t: T): MoneyReport;                              // S1
export function recordFailure(outcome: FailedOrUnknown, cause: unknown, t: T): MoneyReport;   // S1
export function attemptUnanswered(attemptId: string, t: T): MoneyReport;                      // S1
export function closeFailure(closed: UnfinishedClose, t: T): MoneyReport;                      // S2
export function gatewayRefusal(outcome: GatewayRefused, verb: 'submit' | 'cancel', t: T): MoneyReport; // S2
export function voidReport(outcome: VoidPaymentsOutcome | { thrown: unknown }, t: T): MoneyReport | null; // S3
export function notMirrored(kind: 'recorded' | 'sent' | 'close' | 'cancel', t: T): MoneyReport;   // S3
export function sayMoneyReport(logger: Pick<CategoryLogger, 'info' | 'warn' | 'error'>, report: MoneyReport, context: Record<string, unknown>): void;
```

**What moves behind it.** All of the triage: `refusedBeforeSend`, the `phase === 'unsent'` rule, `isDefinitiveMoneyRefusal` / `moneyRefusalOf` / `moneyInMotionOf`, `MoneyCommandError` reasons, `RecordManualPaymentError`, `vetoSentence`, `pushFailureCode`, `invalidParamContext`, the `text2: ''` trick, and which code goes with which sentence.

**What callers stop knowing.** Error classes and code choice. A caller gathers facts (answered, sent, live leg), builds its base context, and calls `sayMoneyReport`. The deletion test: delete the module and the rules go back to the 8 call sites they come from today.

**Where the seam sits.** Between the screen's money commands and the logger. It is not a seam with adapters: it is one module with one implementation.

**Tests.** One table test, `pos/checkout/money-outcome.test.ts`, with one row per line of the table above and real error classes (`new MoneyCommandError(reason, { id: 'command', sentAt: null } as never)`, as `payments/server/server-leg.test.ts:1545` does). Hook tests that only vary the error shape are replaced by table rows. Hook tests that pin fact-gathering stay (lists in each slice).

**Alternative considered: one exported classifier** (`classify(error) → 'not-sent' | 'refused' | 'unknown' | …`), with each site keeping its own wording and codes. Rejected: the drift happened in the choice of code and wording (#3485, #3689, #3772 were all that), not in classification. Classification already has one home in sync-core.

**Second alternative: include K and F.** Rejected: see Corrections. Only their request predicates are shared (C5-S4).

### Candidate 10: the press's capture modes as modules

**Interface (unchanged for callers):** `TenderFlow` / `useTenderFlow` (`use-tender-flow.ts:144-220, 268`). The pane, the column and all 6,636 test lines keep using it.

**Inside:** `commitTender` (`:896-1267`) becomes a dispatch over five press modules that share one signature:

```ts
type PressProgress = { sent(): void; answered(): void; savingProvenance(on: boolean): void };
type PressLeg = (press: { sale: StampedSale; queue: OrderMutationContext; method: PaymentMethodDescriptor | null; approval: OrderApproval; progress: PressProgress }, deps: PressDeps) => Promise<void>;
// zero-balance (press-zero-balance.ts) · device + server (start-terminal-leg.ts) · gateway (press-gateway.ts) · manual (press-manual.ts)
```

`PressProgress` replaces the three mutable closure flags (`answered`, `sentMoneyCommand`, `savingProvenance`, `:891-895`) that C5's `pressFailure` reads. There are five adapters, so this is a real seam. Device and server share one module because they share the mint-and-begin step.

**Data side: No-go.** The poster is the deep module (see Corrections). Moving `useRecordManualPayment`, `useVoidPayments` and `useCorrectTender` into `@wcpos/query` would drag `t()`, attention and provenance (UI-layer concerns) into the data layer, or add an injection seam with one adapter each.

**`TenderKeypad` (`tender/tender-pane.tsx:201-1081`): not in this workstream.** It is UI, its changes are design taste, and it is not a capture mode.

**Alternative considered: a `CaptureAdapter` registry keyed by `capture.mode` that extensions could add to.** Rejected: capture modes are fixed by the payments contract. Terminal extensions add drivers, not modes. A registry would be a seam with no second consumer.

**Tests for candidate 10.** All 6,636 lines survive, and none move or are replaced: the interface is unchanged, and each mode slice is pinned by its existing `describe` block. No per-module tests are added, because each module has one caller and `TenderFlow` is the test surface. The 33 mocks stay.

### Dependency on the ledger-read workstream (candidate 6)

Notes only, no hard dependency. `pressFailure` takes `liveLeg` as a fact. Today the hook computes it with `readLedger(order.getLatest()…).some(isLivePaymentStatus)` (`:1350-1354`); when candidate 6's read exists, the hook asks that instead and C5's interface does not change. Slices 10c (the gateway `not_with_split` re-check, `:1159-1163`) and 10d (record `derive`) read the ledger: whichever lands second adopts the other's call.

## Slices

C5 runs S1 → S2 → S3. Each defect slice follows the slice that owns its row. 10a and 10b can follow C5-S1. 10c–10e are gated (open question 1).

**C5-S1: Press, Try again and record report through `money-outcome.ts`.** Monorepo, `main`. Files: new `pos/checkout/money-outcome.ts` and `money-outcome.test.ts`; `pos/checkout/tender/use-tender-flow.ts` (`:252-258` `noteUnanswered`, `:812-847`, `:998`, `:1190`, `:1297-1373`); `pos/checkout/payments/use-record-manual-payment.ts:164-193`; `tender/use-tender-flow.test.tsx` (deletions only). About 235 added production lines. Behaviour-preserving. Test plan: everything left in `use-tender-flow.test.tsx` and all of `payments/use-record-manual-payment.test.tsx` pass unedited. The new table test covers table rows 1, 2 (P, R), 3 (P, R), 4 (R), 5 (R), 6 (R), 7 (P, M, R), 9, 10, 12 (P). Seven hook tests are deleted (in the brief). Risk: medium, money path yes (wording and codes only, no writes). Depends on nothing. Reviewer check: the hook diff is deletions plus one `sayMoneyReport` call per site; each table row cites the deleted test it came from.

**C5-S2: Close, gateway submit, cancel invoice and clear attempt reports.** Files: `money-outcome.ts` (+`closeFailure`, `gatewayRefusal`, `clearFailure`, `invoiceCancelled`), `use-tender-flow.ts` (`:241-251`, `:990-1009`, `:1193-1202`, `:1543-1597`, `:1603-1642`), tests. About 170 lines. Behaviour-preserving. Tests that pin it: zero-balance blocks `:1257-1500` and `:1602-1640`; gateway blocks `:4318-5676`, including the in-flight block `:5118`. Table rows for PZ, PG, I and C. Delete hook tests that are pure mapping only after reading each one: candidates are those whose setup is only `mockManualPost.mockRejectedValue…` plus an assertion on `mockError`. Name them in the PR's `Test-Removal:` line. Risk: medium, money path yes. Depends on S1.

**C5-S3: Void and not-mirrored reports.** Files: `money-outcome.ts` (+`voidReport`, `notMirrored`), `use-tender-flow.ts` (`:729-758`, `:1649-1747`, logging parts only; the device-settlement guard and the return values stay in the hook), tests. About 150 lines. Behaviour-preserving, including D1. Tests that pin it: the void tests at `:2380-2520` and the not-mirrored tests at `:1283`, plus LEDGER checkout 36 tests. Risk: medium, money path yes. Depends on S1. Re-point tender LEDGER lines 28, 43 and 24 evidence if their quoted code moves.

**C5-D1: A void the store applied but this till could not mirror is "unknown", not "refund it".** Files: `money-outcome.ts` (the `thrown` row) and the test. About 5 lines. Failing test first, in the hook test: `mockVoidPayments.mockRejectedValueOnce(new Error('mirror failed'))` → expect code `PAYMENT201`, context type `payment.void-unknown`, never `PAYMENT221`. Risk: low, money path yes; it changes a cashier instruction. Depends on S3.

**C5-D2: A fresh approved command that got no revision was not sent.** `pressFailure`'s not-sent rule becomes: `refusedBeforeSend(error)`, or `MoneyCommandError` with reason `revision_unavailable` and `phase === 'unsent'`. Do **not** change `payments/leg-finality.ts`, which terminal legs share. About 5 lines. Failing table row and one hook test first: gateway press, `revision_unavailable` with phase `unsent`, no live leg → PAYMENT999 with title `payment_not_recorded`. Risk: low, money path yes. Depends on S1.

**C5-D3: A Try again refusal is coded by the command's kind.** Files: `packages/query/src/commands/money-command.ts` (export `refusedCommandKind(error)` reading the existing `refusedEntries` WeakMap), `packages/query/src/index.ts`, `money-outcome.ts` (`retryFailure` maps record → PAYMENT213, close → CHECKOUT101, void → PAYMENT221, otherwise PAYMENT212; the title stays the store's sentence). About 40 lines. Failing tests first: a query unit test for the export, and table rows. Risk: medium, money path yes. Depends on S1. Codes and docs pages already exist, so the registry is unchanged.

**C5-D4: A refused or offline zero-balance close shows its own sentence.** `closeFailure` adds `toast: { title }`. The strings already exist. About 3 lines. The failing hook test first extends `:1602`. Risk: low, money path yes, cashier-visible copy (open question 2). Depends on S2.

**C5-S4 (optional): Request predicates once.** Add `isAuthCancel(error)` and `isDefinitiveRequestRefusal(status)` to `packages/hooks/src/use-http-client/` beside `is-expected-preflight-block.ts`, and use them in `use-checkout-session.ts:122-124, 152-158`, `refund-failure.ts:51-60, 83, 91` and `hooks/use-payment-gateways.ts:20-26`. About 25 added and 30 deleted. Tests that pin it: `use-checkout-session.test.ts:1210-1320` and `refund-failure.test.ts` (whole file), plus a small predicate test. Risk: low; money path yes (refund), no change. Independent.

**10a: One terminal-leg start for device and server.** New `pos/checkout/tender/start-terminal-leg.ts`; `use-tender-flow.ts:1041-1145` becomes one call. It returns `{ kind: 'refused', sentence } | { kind: 'started', rowId }`; the hook keeps `splitting.legStarted()` and `remember`. About 120 added (−105). Tests that pin it: `describe('server tender')` `:2618-3237`, `describe('device tender')` `:3238-3665`, `describe('provider completion provenance before intent')` `:3666-4083`. No test edits. Risk: medium, money path yes (starts a card charge). Depends on C5-S1 (fewer lines in the press catch to rebase against).

**10b: Rounding fee in one module.** Move `feeMinor` / `withFees` (`:228-239`), `roundingFee` / `patchFees` (`:911-936`) and the `unround` pattern (`:1223-1240`) to `pos/checkout/payments/rounding-fee.ts` beside `rounding-sweep.ts`. About 70 added (−60). Tests that pin it: `describe('cash rounding (#66, #84)')` `:5880-6388` and the rounding-sweep tests. Risk: medium, money path yes (writes fee lines that move the stored total). Independent of 10a.

**10c: Gateway press module.** `tender/press-gateway.ts` from `:1147-1211`. The hook passes `attemptRef` and `setErrorsFor` as callbacks. About 110 lines. Tests that pin it: `describe('gateway capture mode (contract 1.2)')` `:4318-5676`. Risk: medium-high (invoice send, attempt-id replay). Depends on C5-S2 and is gated.

**10d: Manual record press module.** `tender/press-manual.ts` from `:1213-1266`. About 100 lines. Tests that pin it: the manual tests in `:512-2617`, `describe('offline manual tenders')` `:6389-6636`, and cash rounding. Risk: medium-high. Depends on 10b and C5-S1; gated.

**10e: Zero-balance close module and `PressProgress`.** `tender/press-zero-balance.ts` from `:961-1011`; `commitTender` becomes the five-way dispatch, and `PressProgress` replaces the three flags. About 90 lines. Tests that pin it: `describe('an answered zero-balance close')` `:1257-1500`, `describe('register still to be chosen')` `:4084-4317`, `describe('the conditions gate')` `:5677-5879`. Risk: medium-high. Depends on 10a–10d and C5-S2; gated.

Totals: 13 slices (C5: 8 including the optional S4; C10: 5). About 1,130 added production lines in all, no slice over 235.

## Cross-repo ordering

Everything is in the monorepo. No plugin or extension release is involved: server answers, error codes, the error registry and docs pages are unchanged. D3 changes the code a row carries, but every code it uses already has a page. D3 touches `packages/query` and `packages/core` in one PR. The routine main→next sync carries all of it, and `next` has no edits to these files. Ordering risk lies inside the repo: the store-credit train has landed 21 commits on `use-tender-flow.ts` since 2026-11-04 (Observed). Rebase each slice on the newest `main`, and do not start a slice while an open PR touches the same lines. On 2026-12-04, `gh pr list` showed none (Observed).

## Implementer brief: slice 1

> **Goal.** Move the outcome reports of the tender press's catch, Try again's catch and the manual-record hook into one pure module, `packages/core/src/screens/main/pos/checkout/money-outcome.ts`. Every logger call these sites make today must stay **exactly** the same: level, message, `code` present or absent, `toast` present or absent with the same fields (including `text2: ''`), and context keys and values. This is a refactor on the money path. If any existing test needs an edit other than a listed deletion, stop and report it.
>
> **Repo, lane, setup.** wcpos/monorepo, lane `main`. Work in a git worktree off a fresh `origin/main`. Budget: **≤ 300 added production lines**; stop and report if you reach it.
>
> **Create** `pos/checkout/money-outcome.ts` (paths relative to `packages/core/src/screens/main/`). Exports:
> - `interface MoneyReport { level: 'info' | 'warn' | 'error'; message: string; code?: ErrorCode; toast?: { title?: string; text2?: string }; context?: Record<string, unknown> }`
> - `sayMoneyReport(logger, report, base)`: calls `logger[report.level](report.message, { ...(report.code ? { code: report.code } : {}), showToast: true, ...(report.toast ? { toast: report.toast } : {}), context: { ...base, ...report.context } })`. Never add a `code` or `toast` key that the site did not have before.
> - `attemptUnanswered(attemptId, t)`: `{ level: 'warn', message: t('pos_checkout.attempt_unanswered'), context: { attemptId } }`. This replaces `noteUnanswered` (`tender/use-tender-flow.ts:252-258`) at all three call sites (`:829`, `:998`, `:1190`). At `:998` and `:1190` the base context is what that site passes today, minus `attemptId`.
> - `pressFailure(error, facts: { answered: boolean; savingProvenance: boolean; sent: boolean; liveLeg: () => boolean }, t)`. Copy the branch order and outputs of `use-tender-flow.ts:1297-1373` exactly:
>   1. `answered` → warn, `getErrorMessage(error)`, PAYMENT_OK_STATUS_CHECK_FAILED.
>   2. `savingProvenance` → error, `'Checkout failed'`, `pushFailureCode(error, CHECKOUT_FAILED_CART_SAFE)`, `toast.title = t('pos_cart.checkout_failed')`, context `{ error: message-or-String }`.
>   3. `RecordManualPaymentError` → PAYMENT_RECORD_REFUSED with `payment_refused_by_store`, title, and context `serverCode`, `status ?? null`, `error`.
>   4. A `MoneyCommandError` veto → PAYMENT_RECORD_REFUSED with the veto sentence as title, context `serverCode: 'vetoed'`.
>   5. Otherwise the `lost` rule, `facts.sent && !(refusedBeforeSend(error) && !facts.liveLeg()) && !isDefinitiveMoneyRefusal(moneyRefusalOf(error))`, giving PAYMENT_OUTCOME_UNKNOWN / `payment_unanswered`, or PAYMENT_UNEXPECTED / `payment_not_recorded` with `toast { title, text2: '' }` only when `!lost && !facts.liveLeg()`. Context: `error` plus `...invalidParamContext(error)`.
>
>   `liveLeg` must be evaluated only where today's code evaluates it (step 5), because it calls `order.getLatest()`.
> - `retryFailure(error, t)`: copy `:813-847` exactly (order_changed / veto → info with `retry: 'order_changed'`; `in_flight` → info `payment_still_sending` with `retry: 'in_flight'`; attempt in motion → `attemptUnanswered`; a definitive refusal → PAYMENT_GATEWAY_REFUSED, title = `refusal.message ?? refusal.code`, context `refusal`; anything else → PAYMENT_OUTCOME_UNKNOWN `payment_unanswered`, context `error` plus `invalidParamContext`).
> - `recordFailure(outcome, provenanceError, t)` for `kind: 'failed' | 'unknown'`: copy `payments/use-record-manual-payment.ts:164-193` exactly. The contexts there have **no** order base; keep that.
>
> **Imports (traps).** Import `RecordManualPaymentError` from `./payments/record-manual-payment`, never `./payments`: the index re-exports `use-record-manual-payment`, which will import this module, and that makes a cycle. From `@wcpos/utils/logger` import only `getErrorMessage` (value) and `CategoryLogger` (type): both hook tests mock that module with `getErrorMessage` and `getLogger` only. Also import `refusedBeforeSend` from `./payments/leg-finality`, `vetoSentence` from `./veto-sentence`, `invalidParamContext` from `./tender/invalid-param-names`, `pushFailureCode` from `../../contexts/push-failure-code`, the predicates from `@wcpos/sync-core`, `MoneyCommandError` from `@wcpos/query`, and `ERROR_CODES` / `ErrorCode` from `@wcpos/utils/logger/generated/error-codes.generated`.
>
> **Edit the callers.**
> - `use-tender-flow.ts` press catch: keep `RegisterSessionRequiredError` → `presentSessionRequired(...)` in the hook. It is a gate refusal, and tender LEDGER line 40 quotes that call. Replace the rest with `sayMoneyReport(logger, pressFailure(error, { answered, savingProvenance, sent: sentMoneyCommand, liveLeg: () => liveRows.length > 0 || readLedger(order.getLatest().payload.meta_data).some(({ status }) => isLivePaymentStatus(status)) }, t), { ...orderContext, method: method?.id ?? null })`.
> - Retry catch: `sayMoneyReport(logger, retryFailure(error, t), orderContext)`. Keep the `finally` sweep.
> - `use-record-manual-payment.ts`: replace the two `if` blocks at `:164-193` with `if (outcome.kind === 'failed' || outcome.kind === 'unknown') sayMoneyReport(logger, recordFailure(outcome, provenanceError, t), {});`. Inside `recordFailure`, `cause = provenanceError ?? ('cause' in outcome ? outcome.cause : undefined)`, as today. Keep the `order_closed` settle.
> - Delete `noteUnanswered` and now-unused imports. Do not touch anything else in either file.
>
> **Do not touch.** `payments/leg-finality.ts`, `pos/commands/close-sale.ts`, `orders/refund/*`, `hooks/use-checkout-session.ts`, `voidAndReport`, `land`, the cancel-invoice and clear-attempt sites, `packages/query`, `packages/sync-core`, the error registry and translations. No behaviour change, not even the known defects D1–D4.
>
> **Test-first steps.**
> 1. Write `pos/checkout/money-outcome.test.ts`: a table with one `it.each` row per branch above, using the real `MoneyCommandError` (`new MoneyCommandError(reason, { id: 'command', sentAt: null } as never)`, plus `veto` via the options argument), the real `RecordManualPaymentError` and plain `{ response: { status, data: { code, message, data } } }` objects. Use `t = (key, o) => o ? \`${key} ${JSON.stringify(o)}\` : key`. Include these named rows, carried over from hook tests: "a lost take with invalid fields names them (POS-357)"; "veto with message / null message (PAYMENT213)"; "a plain Error from the cash record → PAYMENT999"; "Try again: order changed", "veto %p", "in flight (POS-34W)", "revision_unavailable → unanswered", "invalid fields on the unanswered log, never their values"; "pre-flight refused, no live leg → PAYMENT999 with text2 ''"; "pre-flight refused, live leg → PAYMENT201 with no toast key"; "answered → PAYMENT101"; "saving provenance with `new WriteDeferredError('m', 401)` → AUTH101". Add a `sayMoneyReport` row proving that a report with no `code` or `toast` produces neither key. Run it; it should fail, since the module does not exist yet.
> 2. Implement the module. The table goes green.
> 3. Rewire the three call sites. Run `pnpm --filter @wcpos/core exec jest --maxWorkers=2 src/screens/main/pos/checkout/tender/use-tender-flow.test.tsx src/screens/main/pos/checkout/payments/use-record-manual-payment.test.tsx src/screens/main/pos/checkout/money-outcome.test.ts`. Everything must pass with **no edits** to the two existing test files.
> 4. Delete exactly these hook tests, now covered by table rows, from `tender/use-tender-flow.test.tsx` (line numbers at `42d02259b`): `:728` (Try again on a veto, `it.each`), `:744` (POS-34W still sending), `:762` (POS-34W refused for another reason), `:778` (POS-357 invalid fields on Try again), `:1341` (lost take with invalid fields), `:1534` (vetoed tender, `it.each`), `:1589` (plain Error → PAYMENT999). Keep every test that sets up a fact: `:709`, `:1265`, `:1318`, `:1363`, `:1393`, `:1426`, `:1459`, `:1474`, `:1495`.
> 5. Run the three suites again, then `pnpm --filter @wcpos/core typecheck` and `pnpm --filter @wcpos/core lint` (one at a time, never in parallel), and `node scripts/check-react-compiler-smells.mjs`.
>
> **PR.** Title `refactor(checkout): one module says what a money command's failure means (candidate 5, slice 1)`. The body names the moved branches. It includes the line `Test-Removal: 7 hook tests replaced by rows in money-outcome.test.ts (names listed)` (required by `scripts/check-test-removal.mjs`, which trips above 3 dropped declarations) and a "Behavior changes / regressions: none" section. If a LEDGER evidence quote now points at moved code, re-point it (checkout `LEDGER.md` lines 36 and 41 cite tests by name only, so they need no change). Do not reword any LEDGER line.
>
> **Definition of done.** The three suites are green with only the 7 listed deletions. Typecheck and lint pass. Added production lines ≤ 300. The hook diff at the four sites contains only deletions plus one `sayMoneyReport` call each, and the `use-record-manual-payment.ts` diff is the same shape.

## Open questions for the project manager

1. **When should 10c–10e run?** (a) Straight after C5-S2. (b) After the 2.0.7 coupons / store-credit train has shipped and `use-tender-flow.ts` has gone 14 days without a fix commit. (c) Never: stop after 10a and 10b. **Pick: (b).** The file took 21 commits in 30 days, half from that train; 10c–10e move the gateway, manual and close presses wholesale, and a conflict mid-train is the likeliest way to break a press. 10a and 10b are worth doing now (a real duplicate, and rounding-fee locality).
2. **D4 and D1 change what the cashier reads.** D4 surfaces an existing translated sentence in place of CHECKOUT101's summary. D1 swaps PAYMENT221's "refund these" for PAYMENT201's "check before re-charging". Treat them as defect fixes under standing authority, or hold them for Paul's copy review? **Pick: defect fixes.** No new copy, and D1 stops a double refund.
