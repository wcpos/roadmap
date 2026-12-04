# Terminal extensions: the host owns what all five re-implement (candidate 12)

MONEY PATH. Repos read at: Free `bb7edbdc`, Pro `ac8d8f0` (2.0.8), stripe `03cf05a` (2.0.2), sumup `8199768` (2.0.2), mollie `133c07b`, square `3a7628d`, payarc `0e8d5d2`, mercadopago `169e422`, windcave `39877d4`, paypal `0f48d53`, template `7426d0f`. WooCommerce behaviour was read from the WC 10.8.1 source at `~/Local Sites/wcpos/.../plugins/woocommerce`. Nothing was run.

## Verdicts

| # | Candidate | Verdict | Reason |
|---|---|---|---|
| a0 | Reported SumUp live defect (stripe#132 shape) | **Narrow latent defect, slice 1** | The common paths are protected, but only by accident: the webhook saves the order before it takes the lock, and the sweep's first read happens inside the lock. One real window remains: the request that takes the adoption snapshot. In that request the cache is primed at init, and then the sweep completes a queued order that a webhook in another request has just completed. SumUp also completes without claiming the gateway, which three siblings fixed. |
| a | Host step "complete an order exactly once from a provider result" | **Go, narrowed** | Lives in Pro (`wcpos_pro_complete_order()`), built on Free's `Order_Lock` and `Ledger::fresh()`. SumUp, Stripe and Mollie move onto it, which makes three adapters and a real seam. Square and PayArc stay as they are: their completion is one branch of a locked reconcile that handles every status, their reloads already carry the 10-02 fix, and Square's per-order lock has 32 call sites. |
| b | Legacy adoption driver moved into Pro | **No-go** | Pro already owns the shared core (`adopt()`). What is left per repo is provider discovery: meta keys, statuses, recorded-success queues. The template's stub returns `[]`, so no live extension inherits its missing lock. Its lock and retry shape is fixed in the template slice anyway, so future ports copy the right code. |
| c | Pro owns the unanswered-refund retry schedule | **No-go** | The four implementations agree on shape but not on meaning. Stripe re-sends under the same idempotency key inside a 12 h window. Square and PayArc re-run with a stored attempt key, and PayArc adds an outcome loop. Mollie re-asks and re-POSTs under its claim. The host-able part is about 15 lines of scheduling each. Moving it changes cron hook names under in-flight events. Revisit if a fifth adapter needs re-send. |
| d | `Reader_Curation` gets a writer | **Go, narrowed** | One Pro function writes through Free's `Payment_Gateways_Section`. Stripe, SumUp and Mollie adopt it in the same PRs that adopt (a), so one minimum-version bump covers both. There is no defect today. |
| e | Shared logger / redaction | **No-go** | No secret or card data is logged by Stripe, SumUp or PayPal (details under Corrections). Six loggers is duplication, not a defect. |
| f1 | Host-owned bootstrap / template sync script | **No-go** | Each plugin must own its main file, activation hook and autoloader, so each copy is about 20 lines. A sync script cannot reconcile files that differ in meaning. |
| f2 | `wcpos_pro_requires()` double notice and an option write on every admin request | **Go (Pro, 1 small slice)** | Unreachable today, because every extension requires 2.0.0. It becomes live the moment (a) bumps a minimum version, so it ships first. |
| f3 | HPOS `declare_compatibility` missing | **No-go** | WooCommerce ignores plugins without a `WC tested up to` header. Every extension missing the declaration also lacks that header. |
| f4 | Textdomain loaded in 2/8 | **No-go** | Only Mollie ships a `.mo`, and Mollie loads it. The others have nothing to load. |
| g1 | SumUp has no admin `process_refund` | **Open question** | It never existed (`git log -S process_refund` is empty). No ruling or doc says it was deliberate. Adding it is new merchant-visible capability. |
| g2 | PayArc `Legacy_Adoption::upgrade` at init 10 | **No-go** | Works today. Free's init-10 callback is registered earlier (plugins_loaded ≤ 20) and runs first, and `adopt()` needs only the provider registry, which is filled at plugins_loaded. |
| g3 | PayPal reader outside the seam | **Open question** | v0.1.1 has no Pro gate and completes without a lock. Bringing it onto the seam is a port, not host work. |
| g4 | Mercado Pago `process_refund` passing a possibly-false `wc_get_order()` | **No-go** | WooCommerce calls `process_refund` only from `wc_refund_payment()` with a loaded order. Windcave has the same line. |

Totals: **8 slices, about 360 added production lines.**

## Corrections

- **SumUp was reported "exposed like stripe#132". That is mostly wrong.** (Inferred from code plus WC 10.8.1 source; not run.)
  - **Webhook path is protected.** `AjaxHandler::process_webhook` loads the order (`AjaxHandler.php:130`), then always writes `_sumup_last_webhook` and calls `save()` (`:227-233`), and only then calls `Legacy_Adoption::complete_recorded()` (`:240`). On HPOS, `OrdersTableDataStore::update()` → `persist_updates()` → `persist_order_to_db()` calls `clear_cached_data()` (`OrdersTableDataStore.php:2159`) and `clear_caches()`, which removes the `OrderCache` entry and runs `clean_post_cache` (`abstract-wc-order-data-store-cpt.php:509-517`). Posts storage clears the same way (`:259`). So the read under the lock at `Legacy_Adoption.php:330` reads storage. Stripe's paths had no write between the load and the completion; that is the difference.
  - **Sweep path is protected.** `complete_recorded_page` (hooked on `wcpos_payments_sweep`, `sumup-terminal-for-woocommerce.php:119`) reads the order for the first time inside the lock.
  - **The remaining window.** `upgrade()` (init 20, any request) takes the snapshot with `wc_get_orders` (`:93`, `:223`), which caches the orders in this request (`class-wc-order-factory.php:156`). It queues recorded successes due now (`:169-176`). If that same request is a WP-cron run, the sweep then reads the cached unpaid copy at `:330` and calls `payment_complete()` again on an order a webhook completed in between. The result is stock reduced twice. The adoption loop's read at `:128` has the same flaw: it can adopt an order that was completed meanwhile.
- **SumUp completes without claiming the gateway.** `AjaxHandler.php:383` calls `payment_complete()` with no `set_payment_method()`. Stripe (`Gateway.php:87`), Mollie (`PaymentAttempt.php:51`) and Square (`Services/OrderMeta.php:81`) each document why the claim matters: the per-gateway POS order status, refund routing and the "Payment via" label. A recorded success is by definition one whose pay-form submit never landed, so nothing set the method. (Observed: the call is missing. Inferred: the method is wrong on those orders.)
- **"No two files byte-identical" understates the cache-clear drift.** Stripe clears the HPOS data cache only when `custom_orders_table_datastore_cache_enabled()` (`OrderCompletion.php:78-95`). Mollie (`PaymentReconciler.php:66-92`) and Free (`Order_Meta_Store::forget_datastore_cache`, `Services/Order_Meta_Store.php:57`) clear it unconditionally. Neither is wrong.
- **Free already has the canonical storage read**, but it is new. `Ledger::fresh()` became public only in `f6422565` (2026-11-29). The first Free tag that carries it is **v2.0.8** (2026-12-04); v2.0.0–v2.0.7 have it private (Observed: `git show vX:…Ledger.php`). An extension cannot call it without a minimum-version bump.
- **(e) No secrets or card data reach the logs** (Observed: every `Logger::log` call was grepped).
  - Stripe logs ids, error messages and the `$error_data` from `StripeErrorHandler.php:100`. The `http_body` / `sig_header` branch there (`:93-96`) is unreachable, because `SignatureVerificationException` is not an `ApiErrorException`.
  - SumUp logs at most 200 characters of an error body (`TransactionService.php:99`) and the message / `errors` fields of an error body (`HttpClient.php:279-301`).
  - PayPal logs `WP_Error` messages only.
- **`Redactor` is de facto public extension interface.** Mercado Pago (`Provider_Adapter.php:7`, `MercadoPagoClient.php:4`, `Gateway.php:5`), Windcave and the template `use WCPOS\WooCommercePOSPro\Payments\Server\Redactor` directly, although `wcpos-pro-functions.php` does not expose it. Renaming it would fatal three extensions. (Observation only; no slice.)
- **(f) HPOS declaration.** It is missing in Stripe, SumUp, Mollie, Mercado Pago, PayPal and the template (Observed via grep). WooCommerce 10.8.1 does register HPOS as "incompatible by default" (`CustomOrdersTableController.php:585`). But it only judges "WooCommerce-aware" plugins, meaning those with a `WC tested up to` header (`PluginUtil.php:153-157`, `:106-132`). Only Square and PayArc carry that header, and both declare. So the missing declarations have no effect today.
- **`wcpos_pro_requires()` double notice** (Observed: `wcpos-pro-functions.php:80-96`). Every extension passes `__FILE__` in its `plugins_loaded` gate *and* adds its own notice. When the gate fails, Pro persists a notice (`:88-93`) and renders and deletes it (`:103-113`), and the extension adds a second one: two notices and an option write plus delete on every admin request. It is unreachable while every extension requires 2.0.0: Pro ≥ 2.0.0-beta passes `wcpos_pro_version_satisfies`, and Pro 1.x does not define the function.
- **Extension minimum versions have a second gate the card misses.** Pro's `Extensions_Updater::site_meets_wcpos_requirement()` (`Admin/Updaters/Extensions_Updater.php:143-151`) never offers a catalog release whose `requires_wcpos` is above the site's bundled Free version. All terminal entries say `2.0.0` (`wcpos/extensions` `catalog.json`, origin/main `19ccad7`).
- **There are nine terminal extensions, not eight.** The catalog also lists `authorize-net-terminal-for-woocommerce` 0.1.0 (beta). It has no local checkout and was not read.
- **Stripe's `Text Domain` header has a trailing period** (`stripe-terminal-for-woocommerce.php:10`). SumUp ships a stray `languages/stripe-terminal-for-woocommerce.pot`. Neither matters today (no `.mo` ships); they ride slices 5 and 6.
- **Most of the "old path" is permanent configuration, not one-off legacy.** Stripe MOTO (`Gateway.php:824`), Mollie QR methods (`Settings.php:81`), Square `pos_app` (`Settings.php:156`) and the PayArc filter (`Settings.php:48`) keep the extensions' own completion live. That is why (a) is worth a host step and (b) is not.

## Design

### (a) `wcpos_pro_complete_order()`: complete exactly once from a provider result

**Seam: Pro's public extension functions** (`includes/wcpos-pro-functions.php`), beside `wcpos_pro_adopt_legacy_attempt`. The implementation is a new `includes/Payments/OrderPay/Order_Completion.php`.

```php
/**
 * Complete an order outside the ledger exactly once, from a confirmed provider result.
 * Under Free's per-order lock (the one every ledger write takes), on a storage read.
 *
 * @param int           $order_id
 * @param string        $gateway_id     Claimed onto the order if it is not already on it.
 * @param string        $title          Payment method title to claim with.
 * @param string        $transaction_id Passed to payment_complete().
 * @param callable|null $prepare        fn( WC_Order $fresh ): true|WP_Error. Runs under the lock on the
 *                                      storage read, after the paid check. It may stage meta and notes.
 *                                      A WP_Error stops the completion; whatever was staged is saved.
 * @return string|WP_Error 'completed' | 'already_paid' | 'busy' (lock refused) | prepare's WP_Error
 */
function wcpos_pro_complete_order( int $order_id, string $gateway_id, string $title, string $transaction_id, ?callable $prepare = null );
```

**Invariants:**
- The paid check reads storage (`Ledger::instance()->fresh()`) and runs inside `Order_Lock` (it waits 5 s).
- The claim happens only at completion, never at attempt start.
- `payment_complete()` runs at most once per order across webhook, sweep, poll and form submit.
- The lock re-enters within a request, so a caller already holding `Order_Lock` (SumUp's `complete_recorded`) works unchanged.

**What callers stop knowing:** which lock to take, which of four WooCommerce caches to clear, the order "lock → storage read → paid check → claim → complete", and how the claim is guarded. Each caller keeps its provider verification (inside `$prepare`) and its notes.

**What moves behind the seam:**
- Stripe `OrderCompletion.php` (103 lines, deleted).
- The completion lock use of Stripe `PaymentLock` (the `reconcile_tip` use stays).
- Mollie `PaymentReconciler::reconcile`'s claim and reload (`:14-36`), plus `complete_paid_order`'s claim and complete (`:173-185`).
- SumUp's reload (slice 1) and its claim.
- Callers that only need a storage read outside a completion call Free's `Ledger::instance()->fresh()` directly: Stripe `StripeTerminalService.php:1242` and `Utils/TipReconciler.php:39`; Mollie `PaymentSweeper.php:160,205`, `MolliePaymentService.php:101,166,252` and `PaymentAttempt.php:220`. That deletes `Mollie PaymentReconciler::reload_order`.

**Home: Pro or Free contract?** Pro.
- Extensions express their minimum as a Pro version (`REQUIRED_PRO_VERSION`, catalog `requires_wcpos` = the Free bundled in that Pro). Pro vendors Free (`FREE_PLUGIN_PATH`, `woocommerce-pos-pro.php:45`), so a Free class ships only through a Pro release anyway.
- At 2.0, Free standalone never runs a terminal extension, so a Free contract class would have no Free-side caller.
- The public extension surface is the `function_exists`-able `wcpos_pro_*` set.

The cost: Free's primitives must be re-vendored before Pro can rely on them (`Ledger::fresh` public needs bundled Free ≥ 2.0.8).

**Alternative rejected:** a narrower `wcpos_pro_fresh_order()` plus each extension keeping its own claim and complete. It deletes the cache drift but leaves the "paid check after storage read, inside the ledger's lock" ordering in each extension. That ordering is what broke in stripe#130 and stripe#132.

**Behaviour changes (name them in the PRs):**
- Completion now waits up to 5 s for `Order_Lock` (MySQL `GET_LOCK`). Before, Stripe, Mollie and PayArc failed at once with a 120 s option-claim takeover. Stripe's webhook still answers 409 on `busy` (`API.php:588-591`), just less often.
- A completion now excludes ledger writes on the same order.
- Mollie's `PaymentLock::ERROR` (DB error) state merges into `busy` ("will retry").

### (d) `wcpos_pro_save_reader_settings()`

```php
/** Merge reader choices into Free's POS gateway settings through its Section (sanitize, pre-save filter, date stamp). */
function wcpos_pro_save_reader_settings( string $gateway_id, array $values, bool $overwrite = true ): void;
// $values keys: default_reader (string), allowed_readers (string[]), lock_to_default (bool)
```

Implemented as `Reader_Curation::save()`. It reads with the Section's `read_raw()` (the stored option, not the free-tier-filtered view), then calls `merge()` and `write()` (`Services/Settings/Payment_Gateways_Section.php:193-232`, `Abstract_Section.php:219`).

Each extension's `Pos_Reader_Settings::mirror()` drops to mapping its own settings onto `$values`:
- Stripe: `Server/Pos_Reader_Settings.php:20-41`
- SumUp: `Server/Pos_Reader_Settings.php`, 56 lines
- Mollie: `Server/Pos_Reader_Settings.php:18-30`

After that, `Reader_Curation` owns both the reader and the writer.

**Alternative rejected:** extensions call `Settings::instance()->save_settings('payment_gateways', …)` themselves. That works, but the full-array write would need each extension to re-implement the merge-with-stored-gateways rule the Section owns.

## Slices

Release order inside each slice: tag the repo. Extension slices also need a `wcpos/extensions` `catalog.json` PR that sets `requires_wcpos` (noted per slice). Lane is `main` for all slices.

### Slice 1: SumUp completes a recorded legacy success on a storage read, under the gateway's claim
- **Repo:** sumup-terminal-for-woocommerce.
- **Files:** `includes/Legacy_Adoption.php` (`:128`, `:330`, new private `storage_read()`), `includes/AjaxHandler.php:383`, `sumup-terminal-for-woocommerce.php` (2.0.3), `CHANGELOG.md`, new `tests/regression/legacy-completion-reads-storage.php`.
- **Change:** port Stripe's `OrderCompletion::reload_order` (`OrderCompletion.php:70-102`) as `storage_read( int $id ): ?\WC_Order` and use it for both reads under the lock. In `complete_recorded_attempt`, claim the gateway (`Settings::GATEWAY_ID`, saved title or the default "SumUp Terminal") before `payment_complete()`.
- **Lines:** ≈ 45.
- **Tests:**
  - Pinning: `tests/regression/legacy-adoption.php` and `webhook-completes-unadopted-attempt.php`. Both stub `wc_get_order`, so they pass unchanged unless the stub must learn the cache model.
  - New, failing first: (1) the snapshot-request window; (2) the gateway claim. See the brief.
  - Deleted: none.
- **Risk:** medium; money path yes.
- **Deps:** none. Catalog stays at `requires_wcpos: 2.0.0`.
- **How the reviewer sees no other change:** only two reads and one completion branch change; the existing regression suite is green.

### Slice 2: Pro persists the version-gate notice only during the extension's own activation
- **Repo:** woocommerce-pos-pro.
- **Files:** `includes/wcpos-pro-functions.php:84-94`; `tests/includes/Payments/Server/Test_Version_Gate.php`.
- **Change:** write `wcpos_pro_requires_notices` only while `doing_action( 'activate_' . plugin_basename( $plugin_file ) )`. That is the case the persistence exists for, per its own comment at `:85-86`. Outside activation, return false with no write; the extension's own notice stands.
- **Lines:** ≈ 6.
- **Tests:** update `test_notice_is_persisted_for_failure_with_plugin_file_and_rendered_once` to run inside `do_action('activate_…')`. Add a test that a failure outside activation writes nothing.
- **Risk:** low; money path no.
- **Deps:** none. It must ship in a Pro release before any extension raises `REQUIRED_PRO_VERSION` (slices 5–7).
- **Caveat:** authorize-net was not read. If it relies on Pro's notice alone, it loses that notice outside activation.

### Slice 3: Pro `wcpos_pro_complete_order()`
- **Repo:** woocommerce-pos-pro.
- **Files:** new `includes/Payments/OrderPay/Order_Completion.php`; `includes/wcpos-pro-functions.php`; new `tests/includes/Payments/OrderPay/Test_Order_Completion.php`.
- **Lines:** ≈ 100.
- **Tests:** through the function, against real WooCommerce, in both storages:
  - Completes once.
  - Returns `already_paid` when another "request" marked the order paid behind a primed cache (write the status with `$wpdb`).
  - Returns `busy` while another owner holds `Order_Lock` (use the `Order_Lock` owners map or the option-lease path).
  - A `prepare` WP_Error leaves the order unpaid and saves the staged note.
  - Claims only when the method differs or the title is empty.
  - Re-enters under a caller's lock.
- **Risk:** medium; money path yes.
- **Deps:** the Pro build must vendor Free ≥ v2.0.8 (`Ledger::fresh` public) and above the Free that Pro 2.0.8 (or any newer Pro already released) bundles (Cross-repo ordering steps 1–2). Check `vendor/wcpos/woocommerce-pos/woocommerce-pos.php` Version in the release zip.
- **Unchanged behaviour:** a new function only; no existing caller changes.

### Slice 4: Pro `wcpos_pro_save_reader_settings()`
- **Repo:** woocommerce-pos-pro.
- **Files:** `includes/Payments/Server/Reader_Curation.php` (+`save()`), `includes/wcpos-pro-functions.php`, `tests/includes/Payments/Server/Test_Reader_Curation.php`.
- **Lines:** ≈ 40.
- **Tests:**
  - Overwrite and seed modes.
  - Other gateways' stored rows and other keys are carried through.
  - Empty reader ids are dropped.
  - `wcpos_pre_save_payment_gateways_settings` fires.
  - `settings()` reads back what was written.
- **Risk:** low; money path no (it holds reader choice).
- **Deps:** none. It ships in the same Pro release as slice 3.

### Slice 5: SumUp onto the host steps (+ stray Stripe `.pot`)
- **Repo:** sumup-terminal-for-woocommerce.
- **Files:**
  - `includes/Legacy_Adoption.php`: `complete_recorded` calls the host step, with `prepare` doing the adopted-order check plus `complete_recorded_attempt`'s lookup.
  - `includes/AjaxHandler.php:346-386`: splits into a lookup that returns true or WP_Error, and the note.
  - `includes/Server/Pos_Reader_Settings.php`, `includes/Server/Registration.php` (`REQUIRED_PRO_VERSION`).
  - Delete `languages/stripe-terminal-for-woocommerce.pot`.
- **Lines:** ≈ 25 added; about 60 deleted (slice 1's `storage_read` and claim).
- **Tests:**
  - Slice 1's cache test is deleted (Pro's `Test_Order_Completion` covers it).
  - The webhook and legacy-adoption scripts stub `wcpos_pro_complete_order` and pin the outcomes `completed` / `already_paid` / `busy` → queue.
  - `pos-reader-mirror.php` is rewritten against the stubbed writer.
- **Risk:** medium; money path yes.
- **Deps:** slices 2–4 released. Same PR: `REQUIRED_PRO_VERSION` = that Pro version, plus a catalog PR setting `requires_wcpos` to its bundled Free version, which must be above every earlier Pro's bundled Free (Cross-repo ordering step 3).
- **Unchanged behaviour:** the outcomes map onto the old return values one for one. Name the lock-wait change in the PR.

### Slice 6: Stripe onto the host steps (+ Text Domain header)
- **Repo:** stripe-terminal-for-woocommerce.
- **Files:**
  - Delete `includes/OrderCompletion.php`.
  - Callers: `Gateway.php:587,636`, `API.php:585`, `StripeTerminalService.php:1363` → `wcpos_pro_complete_order( …, Settings::GATEWAY_ID, <title>, $txn )`.
  - `StripeTerminalService.php:1242` and `Utils/TipReconciler.php:39` → `Ledger::instance()->fresh()`.
  - `Gateway::claim_order_gateway` (`:87`): delete it if no caller remains (check `grep`).
  - `Server/Pos_Reader_Settings.php`, `Server/Registration.php:15`, main file `:10` (drop the trailing period).
- **Lines:** ≈ 40 added; about 150 deleted.
- **Tests:** in `tests/includes/CompletionRaceTest.php`:
  - Delete the cache-layer and claim tests that reach past the interface: `:457`, `:488`, `:497`, `:564-650`.
  - Delete `tests/includes/Support/woocommerce-cache-stubs.php`.
  - Keep the "completes once" and webhook 409/200 tests (`:411-441`, `:517-556`) with the host function stubbed.
  - The conformance suite (`phpunit.conformance.xml.dist`) is untouched.
- **Risk:** medium; money path yes (MOTO is live).
- **Deps:** as slice 5.

### Slice 7: Mollie onto the host steps
- **Repo:** mollie-terminal-for-woocommerce.
- **Files:**
  - `includes/PaymentReconciler.php`: `reconcile`'s paid branch becomes the host step. `prepare` = `Legacy_Adoption::owned_by_pro` check + `verify_payment` + `PaymentAttempt::update_status`. `unclaimed_paid_result` handles `busy`. Delete `reload_order`.
  - `PaymentSweeper.php`, `Services/MolliePaymentService.php`, `PaymentAttempt.php:220` → `Ledger::instance()->fresh()`.
  - `Server/Pos_Reader_Settings.php`, `Server/Registration.php:8`.
  - `PaymentLock` stays: refunds use it (`RefundReconciler.php:34`).
- **Lines:** ≈ 60.
- **Tests:**
  - `tests/regression/payment-complete-race.php`: delete its cache-model cases and keep the outcome cases.
  - `payment-abandon.php` and `payment-sweeper-mixed-batch.php`: re-stub the reload.
- **Risk:** medium-high; money path yes (the QR mode is live).
- **Deps:** as slice 5.

### Slice 8: Template carries the host steps and the adoption lock shape
- **Repo:** terminal-extension-template.
- **Files:**
  - `includes/Legacy_Adoption.php`: Mercado Pago's shape (`Order_Lock` + `wcpos_payment_locked` retry + offset), `mercadopago …/Legacy_Adoption.php:9-38`.
  - `{{PLUGIN_SLUG}}.php`: version constant from Pro's release.
  - `TEMPLATE_README.md`: "complete via `wcpos_pro_complete_order`, mirror via `wcpos_pro_save_reader_settings`, log via `Redactor`".
- **Lines:** ≈ 40 (template; nothing runs at merchants).
- **Tests:** the template's `tests/` bootstrap still passes on a generated copy (`create-extension.sh` into the scratch dir).
- **Risk:** low; money path no.
- **Deps:** slice 3 released.

## Cross-repo ordering

1. **Free:** no code change. v2.0.8 already carries public `Ledger::fresh()`. But a Free release that bumps `VERSION` must come before the Pro release in step 2 whenever Free `main` still carries the version an earlier Pro bundled (today it does: Free `main` is 2.0.8 and Pro 2.0.8 bundles Free 2.0.8; Observed in `woocommerce-pos.php:28` and the Pro v2.0.8 release notes).
2. **Pro:** slices 2, 3 and 4 in one Pro release. The build must vendor a Free version strictly above the Free bundled by every earlier Pro release, and ≥ 2.0.8.
3. **Catalog plus extensions:** slices 5, 6 and 7, each a tag with a catalog PR raising `requires_wcpos` to the Free version bundled in that Pro release. Before tagging, read the previous Pro release's "bundled free plugin moves from X to Y" line (or `vendor/wcpos/woocommerce-pos/woocommerce-pos.php` `VERSION` in its zip) and confirm the floor is above Y. If it is not, stop: the floor does not exclude that Pro.
4. **Template:** slice 8, any time after Pro.
5. **Slice 1** is independent and ships first. It needs no Pro change.

**What breaks out of order:**
- An extension slice tagged before the Pro release: the raised `REQUIRED_PRO_VERSION` gate refuses to start on older Pro, and the gateway is gone until Pro updates. The catalog floor stops the auto-update from being offered, but only to a Pro whose bundled Free is below the floor: Pro's updater compares `requires_wcpos` with the bundled Free's `VERSION` alone (`Extensions_Updater.php:143-151`, which imports `WCPOS\WooCommercePOS\VERSION` as `WCPOS_VERSION` at `:14`; O). An older Pro that bundles the same Free version is offered the update and loses the gateway. That case is live, not theoretical: Pro 2.0.8 bundles Free 2.0.8, Free `main` is still 2.0.8, and a Pro release need not move the bundled Free (Pro 1.11.8 shipped Free 1.11.7 with no Pro change; O from the release notes); steps 1–3 exist to rule that out. A manual zip install still hits the gate. Without the bump, the webhook would fatal on an undefined `wcpos_pro_complete_order`. So the bump and the call land in the same PR.
- Slice 2 shipped after the bumps: double notices on every admin page of sites whose Pro is behind.

## Implementer brief: slice 1

**Goal.** In `wcpos/sumup-terminal-for-woocommerce` (lane `main`, from `origin/main` `8199768`, v2.0.2), stop a SumUp legacy "recorded success" from being completed twice. Make every such completion stamp the SumUp gateway on the order. This is a money path: work test-first, keep the change small, and do not refactor anything else.

**The defect.**
- `Legacy_Adoption::upgrade()` (`includes/Legacy_Adoption.php:82`, run on `init` 20 in any request) loads candidate orders with `wc_get_orders` at `:93` and `:223`. WooCommerce caches those order objects for the rest of the request. It then queues recorded successes as due now (`:114-118`, `:169-176`).
- When that request is a WP-cron run, `complete_recorded_page()` (hooked on `wcpos_payments_sweep`) runs next. `complete_recorded()` then re-reads with plain `wc_get_order()` under Free's `Order_Lock` (`:330`). If a SumUp webhook in another request completed the order in between, this request gets the cached unpaid copy, and `AjaxHandler::complete_recorded_attempt()` calls `payment_complete()` again (`includes/AjaxHandler.php:383`). Stock is reduced twice.
- The adoption loop's read at `:128` has the same flaw.
- Separately, `complete_recorded_attempt()` never claims the gateway, so the order keeps whatever payment method it had. Stripe, Mollie and Square all claim at completion.

**Reference fix to port (read it first).** `stripe-terminal-for-woocommerce` `includes/OrderCompletion.php:70-102` (`reload_order`), its commit `a9b8f45`, and its tests `tests/includes/CompletionRaceTest.php:564-650` with `tests/includes/Support/woocommerce-cache-stubs.php`.

**Files you may touch:**
- `includes/Legacy_Adoption.php`
- `includes/AjaxHandler.php` (only `complete_recorded_attempt`)
- `sumup-terminal-for-woocommerce.php` (version 2.0.3 in the header and `SUTWC_VERSION`)
- `CHANGELOG.md` (a `## 2.0.3` entry in the repo's plain merchant voice)
- a new `tests/regression/legacy-completion-reads-storage.php`
- if needed, a new stub under `tests/regression/stubs/`

**Do not touch:** the webhook flow, the queue logic, `Order_Lock` usage, `Pos_Reader_Settings`, `Server/*`, the conformance tests, or any other repo. No new options, filters, env vars or abstractions.

**Steps:**
1. **Write the failing test** `tests/regression/legacy-completion-reads-storage.php`, in the style of `tests/regression/webhook-completes-unadopted-attempt.php`: a plain PHP script, `expect()`, exit 1 on failure. Model one request's caches:
   - `wc_get_order($id)` returns a cached object until `clean_post_cache($id)` *and* `OrderCache::remove($id)` have run for that id. After that it returns the "storage" object.
   - Model the HPOS data caches the way Stripe's stubs do.
   - Prime the cache with an unpaid copy, mark the storage copy paid ("another request completed it"), then call `Legacy_Adoption::complete_recorded( 42, $handler )`. Expect no `payment_complete()` on either copy.
   - Add a case for the `:128` adoption read: a stale unpaid cached copy versus a paid storage copy means `wcpos_pro_adopt_legacy_attempt` is not called.
   - Add a case that a completed order ends with `get_payment_method() === Settings::GATEWAY_ID` and the saved title, or "SumUp Terminal" when none is saved. Add a case that an order already on the gateway with a title is not re-stamped.
   - Run `php tests/regression/legacy-completion-reads-storage.php` and see it fail.
2. **Implement.**
   - Add `private static function storage_read( int $order_id ): ?\WC_Order` to `Legacy_Adoption`. Port Stripe's `reload_order`: `clean_post_cache`, `OrderCache::remove`, the HPOS data-store and meta-store `clear_cached_data` when data caching is on (with Stripe's `class_exists`/`method_exists` guards), then `wc_get_order`, then `read_meta_data( true )`. Return null when there is no `WC_Order`.
   - Use it at `:128` and `:330` in place of `wc_get_order`.
   - In `complete_recorded_attempt`, just before `payment_complete()`: if the order's method is not `Settings::GATEWAY_ID` or its title is empty, set both. Take the title from `Settings::get_gateway_settings()['title']`, falling back to `__( 'SumUp Terminal', 'sumup-terminal-for-woocommerce' )`.
3. **Run the whole suite one file at a time,** as CI does: `for f in tests/regression/*.php; do php "$f" || exit 1; done`. Run `php -l` on the changed files and `composer lint` on the changed files if the deps are installed. Do not start wp-env or any server.
4. **Budget:** ≤ 60 added production lines (excluding tests and changelog). If you need more, stop and report.

**Definition of done:**
- The new test fails before the change and passes after.
- Every `tests/regression/*.php` passes.
- The version is bumped and the changelog entry written.
- One commit, `fix(legacy): complete a recorded success on a storage read, under the SumUp gateway (v2.0.3)`. The PR body names the defect, the test, and that the webhook path was already protected by its own save (`AjaxHandler.php:227-233`).

## Open questions for the project manager

1. **SumUp admin refunds (g1).**
   - (a) Add `supports = ['products','refunds']` and a `process_refund()` that routes through `wcpos_pro_order_pay_refund()`, as the six siblings do (≈ 15 lines; rides slice 5).
   - (b) Leave admin refunds out; staff refund from the POS or the SumUp dashboard.
   - **Pick (a)**, but it is new merchant-visible capability on a money path and needs the owner's word.
2. **PayPal reader (g3).** It has no Pro gate, runs at `plugins_loaded` 11, and `Gateway::process_payment` (`Gateway.php:295-322`) completes on the caller's copy with no lock. It cannot use a Pro host step unless it becomes Pro-only.
   - (a) Open its own ticket: "port PayPal onto the Pro seam (Pro-only, `wcpos_pro_requires`, host steps)".
   - (b) Leave it as a standalone beta.
   - **Pick (a)**. Making it Pro-only is the owner's ruling.
3. **Minimum-version policy for slices 5–7.**
   - (a) Raise `REQUIRED_PRO_VERSION` plus the catalog `requires_wcpos` in the same PR.
   - (b) Keep the old code behind `function_exists( 'wcpos_pro_complete_order' )`.
   - **Pick (a)**. The catalog floor prevents the gateway-loss case for auto-updates once Cross-repo ordering steps 1–3 make the floor a Free version no earlier Pro bundled, and (b) is the compatibility layer the rules forbid.
