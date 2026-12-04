# Free: fresh order reads, locks, status questions, fiscal durable writes

Repo: `wcpos/woocommerce-pos` (Free, PHP 7.4 floor, so no `?->`), callers in Pro and the terminal extensions. Read at `origin/main` bb7edbdc (2026-12-04), Pro ac8d8f0, `origin/next` fetched 2026-12-04. Every path below is relative to the Free checkout unless it names another repo.

## Verdicts

| Candidate | Verdict | Reason |
|---|---|---|
| 9: read this order fresh, under a lock | **Go, narrowed** | One forced read in `Order_Meta_Store` (`forget` / `fresh` / `reread_meta`), with no lock in it. Two live misses of the #2739 class get their own slices first. Extensions are left to candidate 12. |
| 9 (b): one lock module | **No-go** | 9 sites with 5 different failure contracts. The 0 s, 5 s and 10 s waits encode the deadlock rule, and older MySQL is handled 3 different ways on purpose. A shared module would need a mode flag per site, so it would be shallow. |
| 13: fiscal records, one now-or-later path | **No-go on `main`; Go on `next`, ridden with Fiscal 3/4 (#671/#673)** | The file has no `next` changes yet and no fiscal ticket is claimed, so `main` would merge cleanly. The interface still depends on chain-insertion rules that do not exist yet (#669, #671). |
| 15 row: order-status questions | **Go, narrowed** | 7 of the 13 sets are already named. Name the 3 unnamed ones and fix one name collision. No merges. |
| (e): three writers of the till session row | **No-go** | The writers own disjoint columns under the register lock with conditional UPDATEs. Fiscal 5 (#674) reworks closures on `next`. |
| Reported defect: `Receipt_Print_Counter.php:99` | **Confirmed** (narrow) | → Slice 1 |
| Reported defect: two reopen rules in `Order_Writer` | **Refuted as a fiscal defect** | The rules diverge, but no wrong fiscal record is reachable from the shipped app. One audit-note gap goes to the open questions. |
| New defect: `Session_Figures::late_legs()` :662-666 | **Confirmed** (narrow, money path) | → Slice 2 |

## Corrections

- **"`Ledger::fresh` is the only copy that also clears the post cache and OrderCache"**: wrong. `Services/Session_Figures.php:627-636` `forget_order()` clears both, plus two caches `fresh` skips: the WC_Data meta cache key and `order-items-{id}`. Pro `Payments/Server/Order_Status_Void.php:109-116` does the same. (Observed)
- **"`Session_Figures.php:635` is a fresh read"**: it is an eviction, used after a rollback (:605-620) and to free memory in two loops (:382, :420). (Observed)
- **"Six hand-written GET_LOCK sites"**: there are 8 in Free. The review missed `Activator.php:868` and the second `Pos_Uuid` lock. Pro adds `Services/Meta_Register_Repository.php:369`, which takes the same `Register_Store::DEFAULT_LOCK` as Free's `Activator.php:868` and `Option_Register_Repository.php:161`. (Observed)
- **"Only `Order_Lock` knows older MySQL drops a held lock"**: wrong. `Register_Store::warn_if_locks_cannot_nest()` (:70-76), called from `Cash_Movement_Store.php:157` and `Option_Register_Repository.php:160`, also knows. `Cash_Movement_Store.php:167-176` adds a compare-and-set on `movements` specifically because the register lock can be dropped. (Observed)
- **"Pro ×13 lock sites must forget and re-read"**: Pro has 7 `Order_Lock` sites and 5 forced re-reads. All 5 already call `forget_datastore_cache`, and no Pro defect was found. Pro's `Test_Forced_Rereads_HPOS.php` pins them. (Observed)
- **"Four extensions carry their own reload"**: correct. stripe `OrderCompletion.php:70`, mollie and payarc `PaymentReconciler.php`, square `Services/OrderMeta.php` each clear the posts cache, OrderCache and both HPOS data-store caches, so they are at `Ledger::fresh` strength. No extension defect. (Observed)
- **"Order-status sets: none named"**: wrong for 7 of the 13 sets. See the table under Design C. (Observed)
- **"`status == pos-open && previous != pos-open` was added in 25af5ffc"**: the inline test predates it, as the diff of 25af5ffc shows: it removes the same literal at the old reopen-note line. 25af5ffc named it `$reopens` and reused it to skip reattribution records (`API/V2/Writers/Order_Writer.php:951-952`). (Observed)
- **"Each fiscal record type hand-builds the same durability sequence"**: the sequences differ. A sale parks its built document and the sweep recovers it (:531, :929-997, :266). A tender correction retries 5 times, then parks and is swept (:1171, :1268, :1302). A refund late check (:847) and a reallocation (:1106) retry 5 times and are then **dropped with a log** (:1145); they never reach the sweep. (Observed)
- **"36 of 54 commits are fixes"**: 54 non-merge commits on `main`; 38 have "fix" in the subject. (Observed)

## Design

### A. Candidate 9: one forced order read

**Per-copy table.** P = posts and post_meta object cache (`clean_post_cache`); OC = WooCommerce `OrderCache` (HPOS); DS = HPOS data-store row and meta caches (`Order_Meta_Store::forget_datastore_cache`, which only matter when `woocommerce_hpos_datastore_caching_enabled = yes`); M = forced meta read (`read_meta_data( true )`); I = `order-items-{id}` cache.

| Site | Bypasses | vs `Ledger::fresh` (P, OC, DS, M) | Live defect? |
|---|---|---|---|
| `Payments/Contract/Ledger.php:2918` `fresh()` | P OC DS M | (reference) | No |
| `Services/Session_Figures.php:627` `forget_order()` (eviction) | P OC DS I + the meta cache key | stronger | No |
| `Payments/Contract/Completion_Stamp.php:309` | DS M | weaker: status and totals can come from this request's copy | No. Its callers run after a `Ledger::fresh` under the same lock, or inside the status hook of the same save. (Inferred) |
| `Gateway_Submission.php:520` `reread()`, `:586` catch | DS M | weaker | Not shown. Meta is all they read. (Inferred) |
| `Attempts.php:260` | DS M | weaker | Latent. `get_total`/`is_paid` feed the `$known` mint only for `paid`, whose caller already read fresh. (Inferred) |
| `Command_Log.php:123` | DS M | weaker | Not shown. It reads the command entry, which is meta. (Inferred) |
| `Fiscal_Record_Writers.php` 276, 442, 831, 1096, 1184, 1273, 1303 | DS M | weaker: sale documents read totals and items | Latent; no cross-request scenario shown. (Inferred) |
| `Ledger.php:1921` `refresh()` (in place, after its own write) | DS M + `data_store->read` + items reset | different job | No. This request's own save keeps its caches current. Leave it. |
| `Receipt_Snapshot_Cleanup.php:159-164` (eviction after an SQL delete) | meta key + OC (HPOS) or post_meta (CPT) | misses DS | Harmless: the retired keys are no longer read. (Inferred) |
| **`Receipt_Print_Counter.php:99`** | **M only** | **misses DS** | **Yes**, see below |
| **`Session_Figures.php:665` `late_legs()` (clone + M)** | **M only** | **misses DS** | **Yes**, see below |

**Defect 1 (`Receipt_Print_Counter::locked()`, :91-104).** On HPOS with data-store caching on, `read_meta_data( true )` goes to `OrdersTableDataStoreMeta::get_meta_data_for_object_ids()`, which serves this request's cache (WooCommerce 11.4 `src/Internal/DataStores/Orders/OrdersTableDataStoreMeta.php:107-119`).
Scenario: requests A and B print order O at the same moment, and each loads O (count 0) before taking the counter lock. A counts 1, saves and releases. B takes the lock, its forced read returns its cached 0, and B also counts 1. Both copies print as originals (`is_reprint=false`), and the spec's reprint marking (fiscal spec §11, DUPLICATA) is wrong.
On posts storage the forced read is direct SQL (`class-wc-data-store-wp.php:83`), so posts storage is safe. (Observed code; the race itself is Inferred)

**Defect 2 (`Session_Figures::late_legs()`, :662-666).** The method's own comment says it re-reads because "a caller can still hold the object loaded before the closure stamped it". On HPOS with caching on, that re-read is served from the same stale cache.
Scenario: the `wcpos_fiscal_correction_retry` cron job (`Fiscal_Record_Writers.php:1208`) loads O. A close stamps R− and R+ (the close takes order locks with no wait, `Session_Figures.php:24-28`, and O is unlocked at that moment). The retry then takes the order and register locks, and `record_correction()` (:1350) sees both legs unstamped and writes a `late_sale` for money the closure already counted. That record is write-once, and closure figures double the move.
The window is milliseconds, but the result is a permanent fiscal record. #2739 fixed this exact gap in four other fiscal re-reads. (Observed code; the race itself is Inferred)

**Deepened module.** `Services/Order_Meta_Store.php` already owns the storage-dependent knowledge: `hpos()`, `schema()` and `forget_datastore_cache()`. Pro imports it, and its test runs on both storages (`Test_Order_Meta_Store` + `_HPOS`). It gains:

```php
/** Drop every copy of this order or refund the request holds: posts + post_meta, WC_Data meta key, order items, OrderCache, HPOS data-store row and meta. */
public static function forget( int $id ): void;
/** The order or refund as storage holds it (forget, then load, then forced meta read); null when gone. */
public static function fresh( int $id ): ?\WC_Abstract_Order;
/** Re-read the caller's own object's meta from storage (DS forgotten first). For callers that must keep and save their object. */
public static function reread_meta( \WC_Abstract_Order $order ): void;
```

- **What moves behind it:** the cache list and its WooCommerce-version guards (`class_exists` / `method_exists`). It also takes the rule that a forced meta read must forget DS first, which is the rule both defects broke.
- **What callers stop knowing:** which caches exist, which are HPOS-only, and the order of the steps.
- **Seam and adapters:** the seam is the function boundary. `fresh` has 14 Free callers; `reread_meta` has 2 Free callers plus 4 in Pro.
- **`Ledger::fresh`:** keeps its signature and its `Ledger_Persistence_Exception`, and becomes a 3-line wrapper.
- **What stays:** `forget_datastore_cache()` stays public because Pro calls it 5 times (no capability removal).

**Alternative rejected: `Order_Lock::with_fresh( $id, fn( WC_Order $fresh ) )`.** 5 of the 16 reads run outside any lock (`Gateway_Submission::reread`, `Command_Log`, `Completion_Stamp::defer`, `Fiscal::retry_standing`, `late_legs` in `record_sale_locked`). The busy-lock outcome also differs at every site: throw, null, an order note, a log line, or a 409. Coupling the read to the lock would force a mode parameter onto each caller.

**Not done here:**
- Extensions move with candidate 12 ("complete once from a provider result" deletes their locks and reloads together).
- Pro's in-place sites are already correct; slice 5 is locality only.

### B. Candidate 9(b): locks, No-go

| Site | Name | Wait | On busy | Reentrant | Older MySQL |
|---|---|---|---|---|---|
| `Payments/Contract/Order_Lock.php:59-104` | `wcpos_order_{id}_{blog}` | 5 s (callers 0 or 5) | false / WP_Error 409 | count | option lease on every lock |
| `Services/Register_Store.php:28-40` | `wcpos_register_{id}` | 10 s | false / throw | no | warns (:70-76) |
| `Services/Fiscal_Record_Store.php:38-55` | sequence | const | false | per-instance depth | none |
| `Services/Receipt_Print_Counter.php:94` | per order | 5 s | Busy exception | no | none |
| `Services/Option_Register_Repository.php:161`, `Activator.php:868`, Pro `Meta_Register_Repository.php:369` | `DEFAULT_LOCK` | 10 s | throw | no | warns (Free repository only) |
| `Sync/Pos_Uuid.php:271`, `:347` | per item / customer | 10 s / 5 s | log, return | no | none |
| `Sync/Mutation_Store.php:420` | hashed record | param | false | no | none |

The lock order lives in two docblocks: writers take order, then register, then fiscal sequence (`Fiscal_Record_Writers.php:336-343`), and the close never waits on an order (`Session_Figures.php:24-28`). A shared module would carry that order as data without enforcing it, and a wrapper adds nothing a deletion test would miss. **No-go.**
The only real duplicate is the `DEFAULT_LOCK` triple across Free and Pro. It is not worth a PR of its own; fold it into candidate 11 if that PR touches `Meta_Register_Repository`.

### C. Candidate 15 row: order-status questions

| Set | Members | The question it answers | Named today |
|---|---|---|---|
| `Ledger::IN_PROGRESS_STATUSES` (Ledger.php:78) | pos-open, pos-partial, pending, failed | the ledger may still project the order; past it, a cash leg is refunded, not voided | yes, docblock; windcave consumes it |
| `Sale_State::OPEN_STATUSES` (:23) | pos-open, pos-partial, pending, on-hold | a sale takes lines, tender and a close; a reopen's target | yes |
| `Completion_Stamp::reopened_statuses()` (:100) | the above + failed, cancelled | a move into it marks the completion reopened | yes (method) |
| `WooCommerce_Tax::OPEN_STATUSES` (:83) | pending, pos-open, pos-partial | tax is not yet a record of what was charged | yes, but the **same name as Sale_State's with different members** |
| `Gateway_Contract::NEVER_SETTLED_STATUSES` (:26) | pos-open, pos-partial, failed, cancelled, refunded, checkout-draft | a configured status that can never be a settled outcome | yes |
| `Pushable_Document::STATUSES` (:36) | pos-open, pending, on-hold, cancelled | what a till may push (D4) | yes |
| `Completion_Stamp::completed_statuses()` (:277) | WooCommerce paid statuses + the payment-complete status | a sale counts as completed | yes (computed) |
| `Stock_Validator::exempt_statuses()` (:658-668) | 10 statuses, filterable | exempt from checkout stock validation | yes (method + public filter) |
| `Orders.php:136,154,166,181,240`; `Templates/Received.php:124` | pos-open, pos-partial | "is this one of WCPOS's own two statuses" | **no, a literal in 6 places** |
| `Stock_Validator.php:125` | WooCommerce's draft SQL + the two POS statuses | reserved-stock draft statuses | literal inside a `str_replace` on WooCommerce's SQL |
| `Templates/Received.php:197` | pending, on-hold | WooCommerce's own awaiting-payment statuses | literal (WooCommerce's set) |
| `Order_Writer.php:951` | to = pos-open, from ≠ pos-open | "this push moved the order into the POS cart" (reopen note, reattribution skip) | **no, inline** |

No two named sets ask the same question (Observed: each docblock states a different one). Proposal:
- Add `Orders::POS_STATUSES = array( 'pos-open', 'pos-partial' )` for the six literals.
- Rename `WooCommerce_Tax::OPEN_STATUSES` to `UNRECORDED_TAX_STATUSES`. It is used only inside its own class; no consumer in Pro, the extensions or `next` (Observed).
- Name `Order_Writer`'s inline test as a private `enters_pos_cart()`, with a docblock saying it is the audit question and not `Sale_State::reopens()`.
- Leave `Stock_Validator.php:125`, `Received.php:197` and every public constant alone.

**The two reopen rules.** `Sale_State::reopens()` (:122) is the money question: a locked sale moving into an open status. `enters_pos_cart` is the audit-note question. Where they disagree, on the paths the shipped app can reach:

| Push | Sale_State | Inline rule | What happens |
|---|---|---|---|
| Locked sale → pos-open (app reopen action, monorepo `orders/use-reopen-order.ts:166`) | true | true | Agree. |
| pending, on-hold or pos-partial (unlocked) → pos-open | false | true | A "re-opened via POS" note; the cashier and store notes are folded into it by design ("mutually exclusive note policy"); no reattribution record. That record would be none anyway unless an earlier, reopened completion has a sale record. No wrong fiscal record. |
| cancelled or failed → pending or on-hold (the app's status picker offers them, monorepo `orders/edit/form.tsx:493-499`) | true | false | The money side treats it as a reopen (gate, tender adoption). There is no WCPOS reopen note; WooCommerce's own status note remains. A status-only push carries no cashier change (form.tsx:239-257, Inferred), so there is no reattribution difference. **Audit gap only.** |

Not a defect slice. See open question 2.

### D. Candidate 13: one durable fiscal write (design only, for `next`)

**Evidence for "wait":**
- `git log origin/main..origin/next -- includes/Services/Fiscal_Record_Writers.php` shows only the sync merge f64e3c87. (Observed)
- Fiscal tickets #669-#684 are all OPEN and unclaimed, and #671 is blocked by permissions #625-#627. (Observed)
- Fiscal 1 adds a hash chain per till and Fiscal 3 adds store-issued chained records (spec `docs/specs/2026-11-23-fiscal-compliance-v2.1.0-spec.md` §3, §8). Whether a parked record may be inserted later, and where it enters the chain, is decided there. (Inferred)

A `main` refactor now would design the parking interface before that rule exists, so **wait, and do it on `next` as the opening slice of #673** (after #671 lands).

**Sketch for that slice.**
- Shape: a `Fiscal_Deferred_Write` collaborator with `run( WC_Order $order, string $session_id, string $park_key, callable $work, array $retry ): ?bool` and `recover( WC_Order $order ): void`.
- What `run` owns: the close's locks (`under_close_locks`, :344), a lock miss, a refused insert, the retry (5 attempts, 60 s), parking on the order and the sweep.
- What each record type supplies: its work, its park key and its retry tuple.
- **Rejected alternative:** an abstract record-type base class. A sale parks a built document while a correction parks a row id it rebuilds from, so a template-method base would carry flags.
- **Hard constraint:** keep accepting the three cron hooks and their argument shapes: `wcpos_fiscal_refund_retry (order, refund, attempt)`, `wcpos_fiscal_allocation_retry (order, payment, refund, amount, attempt)` and `wcpos_fiscal_correction_retry (order, plus, attempt)`. Events already queued on merchant sites call them by name.
- **Behaviour change it brings:** refund and reallocation late checks would gain parking and sweep recovery. Today they are dropped after 5 attempts. See open question 1.

### E. Till session row: No-go

- `Cash_Movement_Store.php:174` writes only `movements`, by compare-and-set.
- `Closure_Store.php:944` writes `closure` once `closure_id` is claimed, and `:1103` writes `print_count`.
- `Register_Session_Store::transition` (:366) writes the state columns.

All three serialize on the register lock and own disjoint columns. One writer would gain no locality, and Fiscal 5 (#674) reworks closures on `next`. (Observed columns; the "no gain" judgement is Inferred)

## Slices

Every slice targets `main` unless it says otherwise. Line counts are added production lines; the project manager sets each budget (≥150).

**Slice 1: the receipt print counter reads the stored count on HPOS with data-store caching**
- **Where:** Free, `main`. File: `includes/Services/Receipt_Print_Counter.php`. New test: `tests/includes/Services/Test_Receipt_Print_Counter_HPOS.php`.
- **Change:** call `Order_Meta_Store::forget_datastore_cache( $order->get_id() )` before the forced read at :99. Same namespace, so no import.
- **Size:** 1 line.
- **Tests:**
  - New failing test: on HPOS with caching on, count 1, cache the order, store '2' straight into the meta table, then expect `count()` to return 3. Without the fix it returns 2.
  - Pinned by `Test_Receipt_Print_Counter.php`.
  - Nothing deleted.
- **Risk:** low. Not a money path; fiscal-adjacent (reprint marking).
- **Depends on:** nothing.
- **Unchanged behaviour shows as:** existing counter tests still green; only the forced read path changes.

**Slice 2: late legs read closure stamps from storage on HPOS with data-store caching**
- **Where:** Free, `main`. File: `includes/Services/Session_Figures.php`. Test goes into `tests/includes/Services/Test_Session_Figures.php`; it skips unless HPOS, so it runs in `Test_Session_Figures_HPOS`.
- **Change:** call `Order_Meta_Store::forget_datastore_cache( $order->get_id() )` before the forced read at :665.
- **Size:** 1 line.
- **Tests:**
  - New failing test: with caching on, cache the order, stamp R+'s `closure_id` straight into the `_wcpos_payments` meta row, then expect `late_legs()` to be `[]`. Without the fix it returns [R+].
  - Pinned by `test_late_legs_are_captured_session_legs_without_this_closures_stamp` (:815) and `Test_Fiscal_Record_Writers.php`.
- **Risk:** low change on a **money path** (closure late corrections).
- **Depends on:** nothing.
- **Unchanged behaviour shows as:** the existing late-leg test passes on both storages.

**Slice 3: `Order_Meta_Store` owns the forced order read**
- **Where:** Free, `main`.
- **Files:** `Services/Order_Meta_Store.php`, `Payments/Contract/{Ledger,Completion_Stamp,Gateway_Submission,Attempts,Command_Log}.php`, `Services/{Session_Figures,Receipt_Print_Counter,Receipt_Snapshot_Cleanup}.php`.
- **Change:**
  - Add `forget`/`fresh`/`reread_meta`.
  - `Ledger::fresh` wraps `fresh`.
  - Delete `Completion_Stamp::fresh` (private) and `Session_Figures::forget_order` (private); their callers use the module.
  - `Gateway_Submission` :520 and :586, `Attempts` :260 and `Command_Log` :123 use `fresh`. `Gateway_Submission::reread` keeps its fallback to the caller's order.
  - `Receipt_Print_Counter` and `late_legs` use `reread_meta`.
  - The cleanup eviction uses `forget`.
- **Size:** ~70 lines added, ~85 deleted.
- **Behaviour change (deliberate, named in the PR):** six weak readers now also read status, totals and items from storage instead of this request's copy. This is the #2731/#2734 class, applied everywhere. Cost: more `clean_post_cache` calls, each of which bumps the posts `last_changed` key.
- **Tests:**
  - New, through the interface in `Test_Order_Meta_Store` (so they run on both storages via `_HPOS`): status committed after caching; the same with data-store caching on; meta committed after caching; items committed after caching; a refund id returns `WC_Order_Refund`; a missing id returns null; `reread_meta` updates the caller's object.
  - **Delete** `Test_Ledger_Write::test_write_reads_status_committed_after_the_order_was_cached_with_hpos_datastore_caching` (it moves into the module test). Keep the base #2734 test, because it is the Ledger's own contract.
  - Pinned by `Test_Ledger_Write(+_HPOS)`, `Test_Completion_Stamp(+_HPOS)`, `Test_Completion_Append(+_HPOS)`, `Test_Attempts(+_HPOS)`, `Test_Command_Log(+_HPOS)`, `API/V2/Test_Gateway_Submission(+_HPOS)`, `Test_Session_Figures(+_HPOS)`, `Test_Receipt_Snapshot_Cleanup(+_HPOS)`, and the slice 1 and 2 tests.
- **Risk:** medium, **money path**.
- **Depends on:** slices 1 and 2 (their tests prove `reread_meta` keeps both fixes).
- **Unchanged behaviour shows as:** every pinned suite green on both storages; the diff at each call site is a mechanical swap.

**Slice 4: fiscal writers use the forced read**
- **Where:** Free, `main`. File: `Services/Fiscal_Record_Writers.php`, at 276, 442, 831, 1096, 1184, 1273, 1303.
- **Change:** each 5-6 line copy becomes `Order_Meta_Store::fresh()` plus an `instanceof` check.
- **Size:** ~15 lines added, ~38 deleted.
- **Tests:** pinned by `Test_Fiscal_Record_Writers.php`, `Test_Fiscal_Record_Sweep(+_HPOS).php` (it includes #2739's "stored after cached" case). Nothing deleted; those are caller contracts.
- **Risk:** medium, fiscal and **money path**.
- **Depends on:** slice 3. Land it before any fiscal ticket claims this file on `next`, and check the claims at start. It reaches `next` by the routine main→next sync.
- **Unchanged behaviour shows as:** the fiscal suites green; the only semantic change is slice 3's stronger read.

**Slice 5: Pro uses Free's forced read**
- **Where:** Pro, `main`.
- **Files:** `Payments/Server/Order_Status_Void.php` (:79, `fresh_status` :109-116), `Payments/Refund_Processor.php:454`, `Payments/OrderPay/Order_Pay_Gateway.php:88`, `Payments/Server/Refund_Sweep.php:117`.
- **Change:** `fresh_status` becomes `Order_Meta_Store::fresh()` and a status read (no `?->`; PHP 7.4). The four in-place pairs become `reread_meta()`.
- **Size:** ~8 lines added, ~18 deleted.
- **Tests:** pinned by `tests/includes/Payments/Server/Test_Forced_Rereads_HPOS.php`, `Test_Order_Status_Void(+_HPOS)`, `Test_Refund_Sweep`. Nothing new.
- **Risk:** low-medium, **money path**.
- **Depends on:** a Free release containing slice 3 and Pro's composer pin moved to it.
- **Unchanged behaviour shows as:** `Test_Forced_Rereads_HPOS` green.

**Slice 6: name the status questions**
- **Where:** Free, `main`.
- **Files:** `Orders.php`, `Templates/Received.php`, `Integrations/WooCommerce_Tax.php`, `API/V2/Writers/Order_Writer.php`.
- **Change:** as listed under Design C.
- **Size:** ~25 lines.
- **Tests:** pinned by `tests/includes/Test_Orders.php`, `tests/includes/Integrations/Test_WooCommerce_Tax.php`, `Sync/Writers/Test_Order_Writer.php` and `Sync/Test_Write_Controller.php` (reopen-note and reattribution cases from 25af5ffc). Nothing new: names only.
- **Risk:** low. Not a money path.
- **Depends on:** nothing.
- **Unchanged behaviour shows as:** no member of any set changes; grep shows each literal replaced one for one.

**Candidate 13:** no `main` slices. On `next`, the opening slice of #673 is owned by the fiscal build (Design D).

**Totals:** 6 slices, about 120 added production lines (1 + 1 + 70 + 15 + 8 + 25), net about −110.

## Cross-repo ordering

1. **Free first.** Slices 1, 2 and 6 in any order, then 3, then 4. All go to `main` and reach `next` by sync.
2. **Free release.**
3. **Pro composer pin moves** to that release, then slice 5.

If Pro ships first, it calls `Order_Meta_Store::fresh()`/`reread_meta()` on a vendored Free that lacks them: a fatal on refund, void and sweep paths. Pro's CI catches it because Free is vendored.

Extensions are untouched here. The patch-compatibility rule is untouched too: no REST field, hook or option changes.

## Implementer brief: slice 1

**Goal.** On HPOS with WooCommerce's opt-in data-store caching (`woocommerce_hpos_datastore_caching_enabled = yes`), two prints of the same order can get the same count. The forced meta read under the counter lock is served from this request's data-store cache. Make that read reach the database. Test first.

**Repo and lane.** `wcpos/woocommerce-pos`, lane `main`. Work in a git worktree branched from a freshly pulled `origin/main`. Never edit the main checkout.

**Files you may touch.**
- `includes/Services/Receipt_Print_Counter.php`: one line.
- New `tests/includes/Services/Test_Receipt_Print_Counter_HPOS.php`.

Touch nothing else. No refactor and no new helper; `Order_Meta_Store` changes come in a later slice.

**Test first.**
1. Create `Test_Receipt_Print_Counter_HPOS` extending `\WC_REST_Unit_Test_Case`. `use Automattic\WooCommerce\RestApi\UnitTests\Helpers\HPOSToggleTrait;` and copy `setUp`/`tearDown` from `tests/includes/Services/Test_Order_Meta_Store_HPOS.php` (`setup_cot()`, `toggle_cot_feature_and_usage( true )`, the `wc_allow_changing_orders_storage_while_sync_is_pending` filter, and the reverse in `tearDown`).
2. Write the test `test_count_reads_a_count_stored_after_the_order_was_cached_with_hpos_datastore_caching`:
   - **Guard.** Skip unless `defined( CustomOrdersTableController::class . '::HPOS_DATASTORE_CACHING_ENABLED_OPTION' )`. Then `update_option( CustomOrdersTableController::HPOS_DATASTORE_CACHING_ENABLED_OPTION, 'yes' )` in a try/finally that deletes the option. Assert the precondition `OrderUtil::custom_orders_table_datastore_cache_enabled()`. The pattern is at `tests/includes/Payments/Contract/Test_Completion_Stamp.php:1060-1075`.
   - **Arrange.** `$order = OrderHelper::create_order()`; `( new Receipt_Print_Counter() )->count( $order )` returns 1. `$cached = wc_get_order( $order->get_id() )`; assert `'1' === $cached->get_meta( '_wcpos_receipt_print_count' )`, which is the precondition that the request has cached it. Then simulate another request's print: `$s = Order_Meta_Store::schema();` and `$wpdb->query( $wpdb->prepare( "UPDATE {$s['meta']} SET meta_value = '2' WHERE {$s['owner']} = %d AND meta_key = '_wcpos_receipt_print_count'", $order->get_id() ) )`.
   - **Act.** `$count = ( new Receipt_Print_Counter() )->count( $cached );`
   - **Assert.** `assertSame( 3, $count )`, and the stored value read by direct SQL is `'3'`.
3. Run it and watch it fail (it returns 2):
   `pnpm exec wp-env run --env-cwd='wp-content/plugins/woocommerce-pos' tests-cli -- vendor/bin/phpunit -c .phpunit.xml.dist tests/includes/Services/Test_Receipt_Print_Counter_HPOS.php`
   - Name the file, never a directory: a directory argument runs nothing and exits 0.
   - Worktree setup traps are in `/Users/kilbot/.claude/projects/-Users-kilbot-Projects-roadmap/memory/free-worktree-phpunit-setup-traps.md`.
   - Run one suite at a time; the machine is memory-limited.

**Fix.** In `Receipt_Print_Counter::locked()`, immediately before `$order->read_meta_data( true );` (:99), add `Order_Meta_Store::forget_datastore_cache( $order->get_id() );`. The class is in the same namespace, so no import. Run the new test green, then run `tests/includes/Services/Test_Receipt_Print_Counter.php` and `tests/includes/API/` receipt tests (`grep -rl Receipt_Print_Counter tests`).

**Budget.** 1 added production line; the PR stops at 10. Tests are not counted.

**Done when:**
- The new test failed before the fix and passes after it.
- The existing counter tests pass.
- `composer`/phpcs lint passes on the two files.
- One commit: `fix(receipts): the print counter reads the stored count on HPOS with data-store caching`.
- A ready-for-review PR to `main`. The body names the race (two concurrent prints, both counted as originals), says it is live only with HPOS data-store caching on, gives the test name, and states that posts storage was never affected because its forced read is direct SQL.
- A CHANGELOG entry is not written; release prep collects it.

## Open questions for the project manager

1. **Refund and reallocation late checks are dropped after 5 held-register attempts** (`Fiscal_Record_Writers.php:847`, `:1106`, `:1145`). Sales and corrections park for the sweep; these do not. A dropped check means a refund after closure never gets its `late_refund` correction, so the closure overstates the drawer. It triggers only when a register is held for over 5 minutes or a cron event cannot be scheduled.
   - A) Treat it as a defect: an own PR on `main` now (park plus sweep, the #2686 shape), ~100-150 lines in the file the fiscal build will rework.
   - B) Treat it as a design gap: close it inside candidate 13's `next` slice, where it comes for free.
   - C) Ask Paul.

   **Pick: C**, framed as "A or B". The documented intent "after the cap nothing retries" (:63-67) means it is his ruling to change. My lean is B.
2. **The app's status picker moving cancelled or failed → pending or on-hold** gets no WCPOS "re-opened" note, while the money side treats it as a reopen.
   - A) Add the reopen note when `Sale_State::reopens()` is true, folded into slice 6 as a named behaviour change.
   - B) Leave it, since WooCommerce's status note records the move.

   **Pick: B.** It is neither money nor fiscal. WooCommerce's status note records the move; only the actor is missing (Inferred). Changing note text is a product call.
