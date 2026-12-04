# Free ↔ Pro seam: one bootstrap, one upgrade runner, refunds executed behind Free's Ledger

Checkouts read: Free `origin/main` bb7edbdc (2026-12-04), Pro `origin/main` ac8d8f0 (2.0.8), app `research-arch`. All paths below are relative to those repos. O = Observed (read in code), I = Inferred.

## Verdicts

| Candidate | Verdict | Reason |
|---|---|---|
| (a) One bootstrap | **Go** | Pro hand-copies ~200 lines of Free's main file; 4 mirror fixes in 6 weeks (07c6209, 0399fb4, 926c4dd, polyfills) and a fifth drift live now (page-cache list). A Free `Bootstrap` class, autoloaded, removes the copy without changing load order. A stronger parity test cannot catch the drift that actually happened (a wrong path string inside a closure). |
| (b) One upgrade runner | **Go, narrowed** | Two named things: Free's runner catches only `RuntimeException` (real defect, fix first); Pro's copy of the lock + `pending_db_updates` goes behind Free by Pro registering its update table. Free's own stamp-before semantics stay. |
| (c) Refunds allocated in Free | **Go, narrowed** | The order-pay allocator skipping `effective_rows` is **not** a live defect (refuted below). A different live defect exists in `Refund_Processor` (a failed middle leg drops every later leg). Move the *execution* rule ("return these legs; nothing moved → refuse; something moved → keep, report what is owed") and the "fresh locked read" into Free. Row-*selection* policy stays in Pro (three different policies, all Pro concepts). |
| (d) Register refusals through Free hooks | **Go** | Free's two field filters may return `WP_Error`; Pro's route-string interception (`Registers.php:563-596`) and raw session SQL (`:671-679`) go. Refusal moves inside Free's register lock. |
| (e) Idempotency collapse | **Go, narrowed** | Pro-only: Pro's `Idempotency_Repository` (228 lines, every branch but `reserve()` dead) goes; the store adapter wraps Free's repository and maps `reserve()` to Free's `claim()`. Split keys are **not** a defect. |
| (f) v1 checkout through money commands | **Go, narrowed to one slice** | v1 takes `Order_Lock` around dispatch. Moving v1 onto Attempts/money commands is **No-go** now: older app builds and extension filters depend on the v1 wire shape, and the 2.0 app reaches v1 only on a fallback path. |
| (g) Order-pay events carry a code | **No-go** | Events are persisted on ledger rows and parsed by **two** readers (Pro panel and the app's `labels.ts`) over messages written by Pro, extensions and the app itself. A code cannot retire the regex readers (old rows have no code), so it adds a parallel path; drift only costs "unpolished" raw text, never money. |

## Corrections

1. **Order-pay allocator is safe without `effective_rows`** (O). It selects only `capture_mode ∈ {server, device}` rows (`Order_Pay_Gateway.php:149`). A tender correction refuses any row that is not `capture_mode: manual`, `source: app`, `provider: null` (`Ledger.php:2104`), and writes R-/R+ as `capture_mode: manual` (`Ledger.php:2133`). So no row it selects can be reversed or corrected. Two more guards back that up: `available_for_refund()` answers 0 for a corrected row or an R- (`Ledger.php:1637`), and `Ledger::refund()` refuses both (`Ledger.php:1294`). No refusal or misallocation scenario exists. Switching to `effective_rows` is a hygiene change, not a fix.
2. **The live refund defect is elsewhere** (O, unproven by test). `Refund_Processor::allocate_refund_locked` (`Refund_Processor.php:476-500`) `break`s after the first leg that fails once money has moved. The note names only that leg's amount, the never-attempted later legs disappear from `refund_result.allocations`, and the WC refund record keeps the full amount. Scenario: legs newest-first are card 50 (succeeds), card 30 (declined) and cash 20 (never attempted). The note says 30 is owed; the customer is actually owed 50. `Order_Pay_Gateway` computes the full owed amount (`:168-172`, pinned by `Test_Order_Pay_Gateway.php:78`). The two allocators have diverged.
3. **"10 Pro files read raw row keys" is not a leak to remove** (O/I). The row array *is* the interface Free hands capture-mode handlers (`Capture_Mode_Registry`, `Ledger.php:1324`). `Server_Handler`, `Device_Handler`, `Status_Map`, `Late_Completion` and `Legacy_Adoption` are adapters, and reading `provider_refs` (their own bag) is their job. Only the two allocators read *policy* keys (`status`, `capture_mode`, `kind`). "Pro reads no raw row keys" is the wrong goal.
4. **"13 lock sites"** (O): Pro has 7 `Order_Lock::with_lock` sites (`Late_Completion.php:63`, `Order_Status_Void.php:71`, `Refund_Processor.php:451`, `Payments_Answer_Controller.php:54`, `Order_Pay_Gateway.php:85`, `Refund_Sweep.php:90,112`) and 6 `forget_datastore_cache` calls. Only 4 sites do the forget + `read_meta_data(true)` pair.
5. **"The app's legacy tab still calls v1 checkout" is wrong** (O). `tender/legacy-tab.tsx` drives the store's order-pay webview. `POST orders/{id}/checkout` comes from the older `Checkout` modal (`use-checkout-session.ts:398`), which mounts only when the payment-methods catalogue is not loaded or reports an unsupported schema (`checkout.tsx:83-86`). Older app builds also call it.
6. **The panel regex is not Pro-internal** (O). The app's `pos/checkout/tender/labels.ts:117-160` holds the same catalogue. `Connection unstable`, `Leg released` and `Reader session was lost` are written by the app itself (`server-leg.ts:543,640`, `device-leg.ts:226`).
7. **Split idempotency keys are not a defect** (O). Pro's layer serves only scope `refund` (`Refund_Processor.php:39`). Free's v1 checkout uses `checkout:<order_id>` (`Checkout_Controller.php:335`). Each scope uses one lock scheme consistently, so they never meet. It is also unrelated to v1 checkout. The refund layer dedupes only a single request's retries, because the app mints a fresh key per attempt (wiki `client/checkout-refunds.md:53`).
8. **Upgrade "hook init@1 vs woocommerce_init"** (O): both run after WooCommerce's `init@0`. The divergences that matter are the catch, a defect in Free (`Activator.php:1188` catches `RuntimeException` only, while `version_check` bumped the latch first at `:1136`), and stamp timing (Free stamps before and restores, Pro stamps after success). `Activator::pending_db_updates()` is already `public static` in Free (`:1406`); Pro's copy (`:263-280`) is pure duplication.
9. **Session-status SQL is equivalent** (O). `status != 'closed'` (Free `Register_Session_Store.php:129`) equals `IN ('open','counting')` (Pro `Registers.php:678`), because the only statuses are open, counting and closed (`:231,319,377`). Pro's "table may be missing" branch is dead, since Pro always bundles a Free that installs it.
10. **Parity test scope** (O): `Test_Bootstrap_Parity.php` also compares the `WC requires at least` header (`:48-63`), not only requires and three constants.
11. **Why Pro does not require Free's main file** (O): Free's main file returns early whenever Pro is in `active_plugins` (`woocommerce-pos.php:77-92`). `PLUGIN_FILE` must be Pro's basename for activation hooks (pro `:124-126`). `FeaturesUtil::declare_compatibility` needs Pro's `__FILE__`. The vendored copy has no `vendor/autoload.php`, because Composer installs Free's deps into Pro's vendor. And Ping must stand back when standalone Free is active (pro `:153-200`). Making Free's main file dual-mode would put all of that Pro knowledge into Free.

## Design

### (a) `WCPOS\WooCommercePOS\Bootstrap` (Free, `includes/Bootstrap.php`)

How Free reaches Pro (O): Pro `composer.json` requires `wcpos/woocommerce-pos: dev-main` with no lock file. CI resolves Free `main` HEAD on every run. `manual-release.yml:71-79` pins the Free tag `v${VERSION}`, so Pro X.Y.Z always ships Free X.Y.Z, and Free's classes autoload from `vendor/wcpos/woocommerce-pos/` through Pro's merged autoloader. Composer `files` entries already run Free code inside Pro (`includes/load-integrity.php`), and that is the precedent here.

Interface:
```php
final class Bootstrap {
  /** Everything both hosts do once their own constants and autoloader are in place. Idempotent per request. */
  public static function boot( string $host_file ): void;
  /** Named so hosts can assert registration with has_action(). */
  public static function disable_page_cache(): void;        // plugins_loaded@0
  public static function is_uncacheable_request( string $request_uri, string $home_path ): bool;
}
```
`boot()` does the following, in today's Free order:
- loads `.env` next to `$host_file`, using Pro's hardened parser (skips lines without `=`, respects `getenv`);
- defines `WC_MIN_VERSION`, `PHP_MIN_VERSION` and `MIN_PRO_VERSION` (guarded);
- requires `vendor_prefixed/autoload.php` and `Vendor_Prefixed_Polyfills.php`, resolved from **its own `__DIR__`**, so each copy loads its own;
- registers the two CLI commands under `WP_CLI`;
- constructs `Activator` and `Deactivator`;
- declares FeaturesUtil compatibility for `$host_file`;
- hooks `disable_page_cache` at `plugins_loaded@0`.

What stays per host: host constants (`VERSION`, `PLUGIN_FILE`, `PLUGIN_PATH`, `PLUGIN_URL`, `TRANSLATION_VERSION`), Ping, autoloader require, the autoload-failure notice. Pro alone keeps the free-active detection, deactivate-Free hook and notice, and the early `wcpos-functions.php` requires.

Why it is safe (O/I): Bootstrap is a class reached only through an autoloader, and Free calls it only *after* its Pro-is-active bail-out, so the two copies on disk never both declare it. Free's main file stops declaring its three namespaced functions, so a renamed-folder Pro (where Free's exact-path bail misses) is no worse than today. Multisite and active-plugin detection are untouched.

What callers stop knowing: Pro no longer knows Free's env format, constants, polyfill path, CLI set or page-cache paths.

Rejected alternative: strengthen `Test_Bootstrap_Parity` to compare hooks. Closures cannot be compared, so the live drift (`wcpos-login` vs `wcpos-auth` inside a closure) would pass, and every new Free line would still need a Pro mirror.

### (b) Update plans run by Free's upgrade

Interface, Free `Activator` (no new class):
```php
/** Call at plugin-file load. $updates: version => absolute file, ascending. */
public static function register_update_plan( string $latch_option, string $version, array $updates ): void;
```
Free's `version_check` already counts as due when Free's latch, the sync schema or role caps are stale. It now also counts as due when any registered plan's latch is below its version. The deferred `woocommerce_init` closure runs Free's own `db_upgrade` when Free's latches are due. Then, only if that did not throw, it runs each plan in registration order: `pending_db_updates()` → include files → `update_option(latch, version)` on success. Any `Throwable` is logged and the plan's latch stays unstamped. There is one lock (Free's `WP_Upgrader` lock, `:1211`).

What Pro stops knowing: the lock, the TTL, the hook timing, the catch policy and `pending_db_updates`. A Pro update that needs Free's fold (`updates/update-2.0.0.php` throws today when another request holds Free's lock) is ordered by construction.

Rejected alternative: one generic runner both plugins use for their versioned files. It would move Free from stamp-before (with restore) to stamp-after, and other code reads Free's latch (`Lifecycle_Events.php:133`; when, relative to the upgrade, not checked). That is too much upgrade-path risk for the gain.

### (c) Refund execution behind Free's Ledger

Interface (Free, `Payments/Contract`):
```php
// Order_Lock
/** Lock, forget the datastore cache, re-read meta, run. Lock refusal = wcpos_payment_locked (409). */
public function with_fresh_order( WC_Order $order, callable $fn ) /* : mixed|WP_Error */;

// Ledger
/**
 * Return one WooCommerce refund across legs, in the order given, under with_fresh_order().
 * Stops at the first refused leg.
 * @param list<array{payment_id:string, amount:string}+extra> $legs  extra keys pass through to the outcome
 * @return WP_Error  when the first leg is refused (nothing returned: the caller lets WooCommerce delete the refund)
 * @return array{returned: list<array>, failed: ?array, skipped: list<array>}
 *   returned: leg + status (succeeded|pending) + provider_ref; failed: leg + error (WP_Error message); skipped: legs never attempted
 */
public function refund_legs( WC_Order $order, int $refund_id, array $legs );
```
The interface is the test surface: lock contention, fresh read, first-leg refusal, later failure listing failed plus skipped, and pass-through keys.

What stays in Pro: row selection (original-method provider/bookkeeping with `partial`; manual/cash grouping; order-pay server/device rows of the order's method), RefundPlan, destinations, notes and the response shape.

What Pro stops knowing: how to take the lock, `Order_Meta_Store::forget_datastore_cache`, `read_meta_data(true)`, and the stop-and-owe rule. `manual-release.yml:81` stops grepping Free internals.

Rejected alternative: `Ledger::plan_refund( $order, $amount, $destination )` in Free. Destinations, `RefundPlan` and the device-vs-provider eligibility split are Pro policy, and Free's own refunds route takes explicit allocations from the app. A Free planner would have one caller per policy.

### (d) Register refusals

Free: `wcpos_register_update_fields` (`Registers_Controller.php:226`) and `wcpos_register_upsert_fields` (`Register_Store.php:98`) may return `WP_Error`. Free then skips the deprecated twin filter and the write, and answers the error: `update_item` inside its register lock, while `create()` returns it and `create_item` passes it through. Pro: `upsert_fields`/`update_fields` return `move_error()` / the create refusals. `refuse_store_move` and its `rest_request_before_callbacks` hook go. `has_open_session` uses `Register_Session_Store::open_for_registers()`, and `store_has_open_session` makes one batched call. `API/V1/Stores.php:376` uses a now-public `Registers::body()`.

Error codes and statuses are unchanged (`wcpos_register_store_refused` 400, `wcpos_register_store_required` 409, `wcpos_register_move_refused` 400/409). Two behaviour notes (I):
- Free's field validation now runs before the refusal, so a request that is both invalid and refused gets the validation error.
- A move that races a session opening, which today answers 200 and silently keeps the old store (the filter drops `store_id` inside the lock), now answers 409.

Rejected alternative: a new `wcpos_register_refusal` filter. It would mean a second hook beside the field filters, which already carry the request.

### (e) Idempotency

`WordPress_Idempotency_Store` wraps `\WCPOS\WooCommercePOS\Payments\Idempotency_Repository` directly. `reserve()` is `claim()`, with an array answer (stored meanwhile) mapped to `true`, because the processor re-reads at `Refund_Processor.php:126`. `release()` deletes Free's claim key. Pro's `Payments/Idempotency_Repository.php` goes, and `Order_Refunds_Controller`'s legacy constructor parameter retypes to Free's class (its only consumer is Pro's own test, O). The `Idempotency_Store` interface stays: it has two adapters (WordPress and In_Memory). Behaviour changes: the in-progress message text changes to Free's (code `wcpos_idempotency_in_progress` and 409 unchanged), claim keys move to Free's option prefix, and the stale boundary changes from `>` to `>=` 300 s.

### (f) v1 checkout lock

`Checkout_Controller::create_item` (`:189-241`) wraps stock validation → dispatch → `Ledger::flush` → state upsert in `Order_Lock::instance()->with_lock()`, after the idempotency claim. `Order_Lock` is re-entrant per request (`Order_Lock.php:62-65`, O), so the ledger writes inside the gateway still take it. Contention answers `wcpos_payment_locked` 409 with `retry_after` and releases the claim. Extension filters and the header are untouched.

## Slices

Every slice targets lane **main** (2.0.x). `next` receives them through the regular main→next sync. Expect conflicts with fiscal work in Free's `Activator.php` for S2 and S11.

**S1. Refund_Processor reports every unreturned leg after a mid-refund failure** (defect)
- Repo: Pro. Files: `includes/Payments/Refund_Processor.php` (`allocate_refund_locked`).
- Change: when a leg fails after an earlier leg returned money, the failed leg and every later leg go into the outcomes with status `failed`. Later legs get a new error string, "Not attempted: an earlier part of this refund failed." Each one gets its own "Return it another way." note, using the existing string.
- Est. +30 production lines.
- Tests: new failing test in `tests/includes/Payments/Test_Refund_Processor.php` (three legs, middle exhausted). It pins `test_refund_processor_failed_leg_note_throws_after_returned_leg_reports_record_lost` (:568) and the leg-failure tests at :351 and :380.
- Risk: medium, money path yes.
- Deps: none.
- Unchanged-proof: the existing 40 processor tests stay green, and only the new 3-leg case changes output.

**S2. Free's deferred upgrade survives any Throwable** (defect)
- Repo: Free. File: `includes/Activator.php:1188` (`\RuntimeException` → `\Throwable`; restore the latch as today).
- Defect (I): an `\Error` from a third-party hook inside a Free migration fatals that request and leaves `woocommerce_pos_db_version` bumped, so the remaining update files never run. Pro fixed the same class in d0f2173.
- Est. +4.
- Tests: new failing test in `tests/includes/Test_Activator.php`, modelled on Pro's `test_does_not_bump_version_when_db_upgrade_throws_error` (pro `Test_Activator.php:161`). Arm a callback that throws `\Error` inside `db_upgrade`, e.g. `pre_option_{Sync_Api::SCHEMA_OPTION}` added at `woocommerce_init@9`. Assert no throw, latch restored, lock released. Existing pins: `Test_Activator.php:473-647`.
- Risk: low, money no. Deps: none.

**S3. Free's bootstrap becomes one class both plugins call**
- Repo: Free. Files: new `includes/Bootstrap.php`, `woocommerce-pos.php` (lines 66-75 and 94-244 move into the class; the main file keeps Ping, host constants, the bail, the autoloader require, the class-aliases require and the failure notice, then calls `Bootstrap::boot( __FILE__ )`).
- Est. +170 (mostly moved).
- Tests:
  - `tests/includes/Test_Uncacheable_Request.php` retargets to `Bootstrap::is_uncacheable_request`.
  - New `tests/includes/Test_Bootstrap.php` covers env parsing (comments, no `=`, existing env kept), `has_action( 'plugins_loaded', [Bootstrap::class,'disable_page_cache'] ) === 0`, and that the polyfill file is loaded.
  - Pinned unchanged: `Test_Bootstrap_Pro_Coexistence.php`, `Test_Bootstrap_Eager_Class_Collision.php` (Bootstrap is post-bail, so it is not eager).
- Risk: high (load order), money no.
- Deps: none. **Breaks Pro CI**: `Test_Bootstrap_Parity::test_free_requirement_constants_match_bundled_free_bootstrap` regex-reads the constants from Free's main file. Merge S4 immediately after.
- Unchanged-proof: diff of the main file is a pure move; Free's whole suite is green.

**S4. Pro boots through Free's Bootstrap**
- Repo: Pro. Files: `woocommerce-pos-pro.php` (delete the env loader :57-89, Free requirement constants :134-143, prefixed vendor + polyfills :224-239, CLI :241-271, Free Activator/Deactivator + compat :323-335, page cache :358-397; call `\WCPOS\WooCommercePOS\Bootstrap::boot( __FILE__ )` after the `wcpos-functions` requires), `phpstan-constants.php` if it lists the moved constants.
- Est. +15 / −220. This makes the separate page-cache PR moot if it has not merged; if it has, there is nothing to reconcile.
- Tests:
  - `Test_Bootstrap_Parity`: delete the constants-regex half of test 1 (keep the header comparison); keep the require-target test and the CLI autoload test.
  - Add a `has_action` assertion that Pro registered `Bootstrap::disable_page_cache`.
  - Pinned unchanged: `Test_Ping_Ownership.php`, `Test_Vendor_Prefixed_Polyfills.php`, `Test_Bootstrap_Roles.php`.
- Risk: high (load order, multisite: Ping detection stays in Pro unchanged), money no.
- Deps: S3 merged (Pro CI resolves Free dev-main).

**S5. Free: `Order_Lock::with_fresh_order` and `Ledger::refund_legs`**
- Repo: Free. Files: `includes/Payments/Contract/Order_Lock.php`, `includes/Payments/Contract/Ledger.php`.
- Est. +110. Additive.
- Tests: new `tests/includes/Payments/Contract/Test_Ledger_Refund_Legs.php` through the interface: contention via a second `Order_Lock` instance (pattern in pro `Test_Refund_Processor.php:296`), fresh read, first-leg refusal, middle failure → failed + skipped, pass-through keys. Existing pins: `Test_Order_Lock.php`.
- Risk: medium, money yes. Deps: none.

**S6. Pro allocators execute through `refund_legs`**
- Repo: Pro. Files: `Payments/Refund_Processor.php` (original-method plans call `refund_legs`; manual/cash keep their skip loop inside `with_fresh_order`; delete both `method_exists( Ledger::class, 'effective_rows' )` fallbacks :289-298 and :399-401, and the redundant COUNTING check :413), `Payments/OrderPay/Order_Pay_Gateway.php` (selection reads `Ledger::effective_rows()`, execution via `refund_legs`, owed = failed + skipped). Order-pay selection stays where it is today, inside the lock on a fresh read (`Order_Pay_Gateway.php:85-91`, O): `refund()` wraps selection and the `refund_legs` call in one `Order_Lock::instance()->with_fresh_order()` callback. `refund_legs`' own `with_fresh_order` then nests: the lock is re-entrant per instance (`Order_Lock.php:62-65`, O), so it re-reads meta without a second acquire. In `Order_Pay_Gateway` the only remaining path to `Ledger::refund()` is `refund_legs`. Refund_Processor's plan is still resolved before the lock (`resolve_plan`, `:178`), as today.
- Est. +40 / −110.
- Tests: pinned unchanged are `Test_Refund_Processor.php` (incl. S1's test and the corrected-tender cases :1333 and :1436), `OrderPay/Test_Order_Pay_Gateway.php` (:78 owed note) and `Test_Refund_Processor_HPOS.php`. Add one order-pay test: a corrected manual row plus a server row → only the server row is called.
- Risk: medium, money yes. Deps: S1, S5.

**S7. Pro's remaining lock sites use `with_fresh_order`**
- Repo: Pro. Files: `Payments/Server/Order_Status_Void.php:71-80`, `Payments/Server/Refund_Sweep.php:77-118`, plus `.github/workflows/manual-release.yml:81` (probe `with_fresh_order` instead of `forget_datastore_cache`).
- Est. +20 / −40.
- Tests: pinned unchanged are `Server/Test_Forced_Rereads_HPOS.php`, `Test_Refund_Sweep.php`, `Test_Order_Status_Void*.php`.
- Risk: medium, money yes. Deps: S5.

**S8. Pro's idempotency store wraps Free's repository**
- Repo: Pro. Files: `Payments/Adapters/WordPress_Idempotency_Store.php`, `API/V1/Order_Refunds_Controller.php:13,69`, delete `Payments/Idempotency_Repository.php`.
- Est. +20 / −230.
- Tests: delete `tests/includes/Payments/Test_Idempotency_Repository.php` (it tests the deleted class). Pinned unchanged: `Test_Refund_Processor.php:63-126` (replay, conflict, no lock option left), `API/Test_Order_Refunds_Controller.php`.
- Risk: medium, money yes. Deps: none.

**S9. Free: register field filters may refuse**
- Repo: Free. Files: `includes/API/V2/Registers_Controller.php:105,226-228`, `includes/Services/Register_Store.php:98-100`.
- Est. +25.
- Tests: new cases in Free's registers controller tests, with a filter returning `WP_Error` on create and on update; assert nothing is written and the error is answered.
- Risk: medium, money no. Deps: none.

**S10. Pro refuses register moves through Free's filters**
- Repo: Pro. Files: `includes/Registers.php` (`upsert_fields`/`update_fields` return refusals; delete `refuse_store_move` and its hook at :37; `has_open_session` → `open_for_registers`; `body()` public), `includes/API/V1/Stores.php:376` (use it).
- Est. +20 / −60.
- Tests: `tests/includes/Test_Registers.php` stays green, including the move and registration tests at :160-:1193. Delete `test_session_missing_table_returns_false` (:278): it covers a branch that becomes unreachable.
- Risk: medium, money no. Deps: S9.

**S11. Free runs registered update plans**
- Repo: Free. File: `includes/Activator.php` (`register_update_plan`, due check, run after Free's `db_upgrade`).
- Est. +70.
- Tests: new cases in `tests/includes/Test_Activator.php`:
  - a registered plan runs after Free's own upgrade;
  - its latch is stamped only on success;
  - a throwing plan stays unstamped and logs;
  - a plan is skipped when Free's own upgrade threw;
  - only a plan being due still takes the lock.

  `test_pending_db_updates_treats_a_prerelease_as_its_release` (:2716) is pinned.
- Risk: high (upgrade path 1.11→2.0), money no. Deps: S2.

**S12. Pro registers its update plan; its runner goes**
- Repo: Pro. File: `includes/Activator.php` (delete `version_check`, the lock, `get_db_upgrade_lock_ttl`, `db_upgrade` and `pending_db_updates`; register the table at construction; `run()` keeps `new Init()`).
- Est. +15 / −170.
- Tests: in `tests/includes/Test_Activator.php`, delete the runner tests :81-:210 and :348 (they test code that moves). Keep :212 (no migration before `$wp_rewrite`). Add one test: on a stale Pro latch, Pro's update file runs at `woocommerce_init` after Free's and stamps `woocommerce_pos_pro_db_version`.
- Risk: high, money no. Deps: S11. **Needs the owner's word**: this removes the `wcpos_pro_db_upgrade_lock_ttl` filter (no consumer outside Pro's own test, O).

**S13. v1 checkout takes the order lock**
- Repo: Free. File: `includes/API/V1/Checkout_Controller.php:189-241`.
- Defect (I): a v1 gateway charge can interleave with a v2 money command on the same order, because only v2 serialises.
- Est. +25.
- Tests: a new failing test where a second `Order_Lock` instance holds the order, then POST v1 checkout returns 409 `wcpos_payment_locked`, the gateway action is not called, and the claim is released. Existing v1 checkout tests are pinned (`tests/includes/API/` Checkout tests).
- Risk: high, money yes. Deps: none.

Total: 13 slices, ≈ 565 added production lines (≈ 1,330 deleted). Every slice is ≤ 170.

## Cross-repo ordering

- A Free change reaches Pro CI on Pro's next run (no lock file, `dev-main`). It reaches dev-pro on Pro's next push to `main` (`deploy-dev.yml` runs `composer update`). It reaches merchants only in the Pro release carrying the same version, because `manual-release.yml:73` bundles Free tag `v${VERSION}` and refuses to build without one. Every Free slice must be merged before the Free tag that the Pro release with its dependent Pro slice will bundle.
- Order: S1 → S2 → S3 then **S4 within the same session** (Pro CI red on the parity test in between) → S5 → S6 → S7 → S8 → S9 → S10 → S11 → S12 → S13. S1, S2, S8, S9 and S13 are independent and can go in any order.
- Out of order:
  - S4 before S3: Pro fatals on `Bootstrap` not found, and Pro CI is red.
  - S6/S7 before S5, S10 before S9, or S12 before S11: Pro CI is red (undefined methods), with no merchant impact because a release cannot bundle a mismatched Free.
  - S9 without S10 is harmless (additive). S11 without S12 is harmless (no plan registered).
- Mixed installs: standalone Free plus Pro on different versions only overlap until Pro's `plugins_loaded@0` deactivates Free. Free calls `Bootstrap` only after its bail, so no version skew can reach `Bootstrap` methods.

## Implementer brief: slice 1

**Goal.** Fix a money-reporting defect in WCPOS Pro's refund intake. When a POS refund is split across several payment legs and a leg fails after an earlier leg already returned money, `Refund_Processor` stops and reports only the failed leg. Every later leg is never attempted and disappears from the order notes and the API response, while the WooCommerce refund record keeps the full amount. The cashier is told less is owed than really is.

**Repo, lane, setup.** `wcpos/woocommerce-pos-pro`, lane `main`.
1. `git -C ~/Projects/woocommerce-pos-pro fetch origin`.
2. Create a worktree from `origin/main` on a branch `fix/refund-unreturned-legs`.
3. Follow the repo `CLAUDE.md`: `pnpm test:setup`, then PHPUnit only through wp-env. Run one suite at a time.

**Stakes.** High, money path. Change only what is described here.

**Files.**
- `includes/Payments/Refund_Processor.php`: only `allocate_refund_locked()` (currently lines 472-514).
- `tests/includes/Payments/Test_Refund_Processor.php`: add one test.

**Do not touch.** `Order_Pay_Gateway.php` (it already reports the full owed amount), the manual/cash destination behaviour (a failed bookkeeping leg there is skipped and the loop continues; keep that), plan selection (`ledger_allocations`, `manual_ledger_allocations`), Free, the response shape beyond adding entries, and any existing translatable string.

**Test first.**
1. Add `test_refund_processor_failed_middle_leg_reports_every_unreturned_leg`. Model it on `test_refund_processor_failed_leg_note_throws_after_returned_leg_reports_record_lost` (line ~568).
   - Seed three captured rows on one `bacs` order using the test capture mode (`register_ledger_test_mode( 'bacs' )`, `create_ledger_order`, `Ledger_Seed::replace`). The amounts must sum to the order total, with the newest two rows small (e.g. 5.00 each).
   - In a `woocommerce_create_refund` callback at priority 10, exhaust the **middle** row's capacity, so `Ledger::refund()` refuses it as not allocatable.
   - Refund `original_method` for an amount that needs all three rows (e.g. 13.00, so the oldest row takes 3.00).
2. Assert:
   - (a) the result is a success with status 201 (money moved, so the refund stands);
   - (b) `Ledger_Refund_Test_Handler::$calls` holds only the newest row;
   - (c) `refund_result.allocations` in the payload lists all three legs, with the newest `succeeded` and both others `failed`;
   - (d) the order notes contain a "Return it another way." note naming the oldest row's amount (3.00) as well as one naming the middle row's amount.
3. Run it and watch it fail.

**Fix.** In `allocate_refund_locked()`, when a leg fails and `$succeeded` is not empty:
- Record the failed leg as today: status `failed`, `error` = provider message, and its note.
- Then, for every remaining allocation not yet attempted, append an outcome with status `failed` and `error` = a new translatable string in the `woocommerce-pos-pro` domain with a translators comment: "Not attempted: an earlier part of this refund failed."
- Add one order note per remaining allocation with the existing string ("POS refund #%1$d: %2$s could not be returned through %3$s — %4$s. Return it another way.").
- Then stop. `$this->allocation_outcomes` must hold all of them, and `_wcpos_refund_allocations` still holds only succeeded legs.

**Budget.** At most 40 added production lines. If you need more, stop and report.

**Definition of done.**
- The new test fails before the fix and passes after.
- The whole `tests/includes/Payments/Test_Refund_Processor.php` passes, as do `Test_Refund_Processor_HPOS.php` and `OrderPay/Test_Order_Pay_Gateway.php` (one run each, via wp-env), and `composer run lint` and `composer run phpstan` are clean on the changed file.
- One commit is made. Do not push and do not open a PR unless your brief from the orchestrator says so. Report the exact commands and results.

## Open questions for the project manager

1. **S12 removes the `wcpos_pro_db_upgrade_lock_ttl` filter.** Its only consumer is Pro's own test (`tests/includes/Test_Activator.php:121`, O). Options:
   - (a) Ask the owner to approve dropping it, so S12 ships as planned.
   - (b) Keep Pro's own runner and stop after S11/S2, leaving the lock duplication.

   Pick **(a)**: the filter has no extension consumer and the shared lock makes it meaningless.
2. **S3→S4 red window.** Merging S3 turns one Pro parity test red until S4 merges. Options:
   - (a) Merge back-to-back in one session.
   - (b) Add a Pro pre-slice deleting the constants-regex assertion first.

   Pick **(a)**: the window is minutes and (b) is an extra PR that removes a guard early.
