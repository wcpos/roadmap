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

## Status at 2026-12-23

Merged, by workstream. Slice numbers are the spec's own.

| Workstream | Merged | Next slice |
|---|---|---|
| `ci-workflows` | 1 (wcpos/.github #28, tagged v1.0.0), 2–9 (windcave #36, mercadopago #26, payarc #51, mollie #55, sumup #91, stripe #247, square #62, template #1) | 10: the translation and roadmap workflows |
| `electron-seam` | 1 (electron #660), 2 (electron #661), 3 (electron #663), 4 (electron #664: the drift check as one node manifest of 12 mirrors), 5 (electron #671: the translation pin in `translation-version.json`), 6 (electron #672: invoke handlers registered from one table typed over `INVOKE_CHANNELS`), 7 (electron #674: send listeners from the same table; the three chooser replies stay per window), 8 (electron #673: the serial and HID choosers share `device-chooser.ts`), 9 (electron #678: Bluetooth on the same chooser, with the frame and origin rules serial and HID have) | none; the workstream's slices are all merged |
| `shared-contracts` | 1, thermal bounds (monorepo #3973), 2 (woocommerce-pos #3004: Free's write contract holds the money oracle and a test runs it against the serializer; monorepo #4122: the app's copy is byte-identical and order-math pins its tax lines), 3 (monorepo #4124: `scripts/free-contracts.mjs` pulls the write contract from a pinned Free commit; Lint checks the copies by hash, and an optional job reports when Free `main` has moved), 4 (woocommerce-pos #3038: `payments-vocabulary.json` with a test pinning the PHP constants to it; `trash` joins the never-settled statuses), 5 (monorepo #4149: the app copies the file and pins its lists to it; `checkout-draft` is never settled, so a web draft order's receipt shows unpaid; three more server-owned meta keys are stripped from pushes) | 6: Free's three thermal parsers run one shared table of attribute cases |
| `deletions-and-quick-wins` | S1 (monorepo #3977); S7–S9, ruled "A" on 12-05 (Pro #942, Free #2924, Free #2928); S2 (Pro #962); S4a–c (sumup #96, square #66, payarc #54); S5 (Free #2950); S3 (electron #675: unused exports in `src/main/util.ts`, `constants.ts` deleted), S6 (monorepo #4101: order-math source names no `@wcpos/database` type and a lint rule refuses one; core defines its own `CartLine`) | none; the workstream's slices are all merged |
| `money-outcome-and-tender` | C5-S1 (monorepo #3975), D1 (#3972), D2 (#3985), D3 widened (#3986, #3988), a cancel reports every unvoided payment (#3989), C5-S2 (monorepo #4119: close, gateway submit, cancel invoice and clear attempt report through `money-outcome.ts`), C5-S3 (monorepo #4125: void and not-mirrored reports; `voidReport` returns a list, since one cancel can hold a failed void and a leg kept for a refund), 10a (monorepo #4145: `startTerminalLeg` starts a device or server leg; the started result also names the server reader to remember), 10b (monorepo #4146: the rounding fee lives in `payments/rounding-fee.ts`) | 10c–10e, gated by the spec's open question 1 |
| `ledger-reads-and-verdicts` | S1 (monorepo #3976: `readOrderPayments` and `takenLegs`), S4 (monorepo #4024: `paymentLegs` counts a corrected leg once), S2 (monorepo #4025: checkout money-command reads), S6, ruled "A" twice on 12-08 (monorepo #4061: core's re-classifier deleted; four coupon cases the engine refuses now show the banner), S3 (monorepo #4102: the tender pane, ledger view and cart tab chip read through `readOrderPayments`; each read costs about 60 ns more), S5 (monorepo #4108: `hasRefundableBalance` in order-math; the Refund action and both status pickers ask it), S7 (monorepo #4115: the legacy inventory in `legacy-scope-inventory.ts`; `stillLoggingFor` and `drainLegacyScopeOnce` stay with the engine cache they read) | none; the workstream's slices are all merged |
| `register-and-session` | 1 (monorepo #4012: `deriveRegisterState`), 2 (monorepo #4021: `deriveRegisterAllowed`), 3 (monorepo #4054: the open card and Sign out read `allowed`; the sheet's counting reads and the switch confirm keep their own conditions, because the derived state differs from them mid-retry and mid-abandon), 4 (monorepo #4057: `countingElsewhere` dropped from the hook), 5 (monorepo #4104: order writes stamp the store session's register binding; `getCurrentBoundRegisterId` deleted), 6 (monorepo #4112: one `SiteTransport` profile and `siteTransportOf`, carried whole by the engine, the refresh, user validation and the REST client; a test holds it to the `use_*` keys of the sites schema) | none; the workstream's slices are all merged |
| `free-order-reads-and-fiscal` | 1 (Free #2912), 2 (#2913), 3 trimmed (#2914), 4 (#2962), 6 (#2963) | 5: Pro uses Free's forced read, after a Free release carries slice 3 and Pro's pin moves to it |
| `free-pro-seam` | S1 (Pro #938), S2 (Free #2917), S13 (Free #2918), S3 (Free #3030: `Bootstrap::boot()` holds what both main files did), S4 (Pro #1021: Pro boots through it and shows its failure notice when the bundled class is missing), S5 (Free #3035: `Order_Lock::with_fresh_order` and `Ledger::refund_legs`; each returned leg carries `recorded_amount`), S6 (Pro #1024: both refund allocators run their legs through `refund_legs`), S7 (Pro #1025: `Refund_Sweep::mark()` uses `with_fresh_order`; the other two lock sites keep their order of steps and call `reread_meta`; the release probe checks four Free methods), S8 (Pro #1023: the idempotency store wraps Free's repository; Pro's own class is deleted), S9 (Free #3041: the two register field filters may return a `WP_Error`, with nothing written), S10 (Pro #1026: Pro's register refusals go through those filters and its own hook is deleted; a move that races a session opening now answers 409), S11 (Free #3043: `Activator::register_update_plan()`; plans run after Free's own upgrade under its lock, and a missing update file leaves the plan due) | S12: Pro registers its plan and its own runner goes; it removes the `wcpos_pro_db_upgrade_lock_ttl` filter, which waits on the owner's word |
| `terminal-extension-host` | 1 (sumup #93); SumUp admin refunds, ruled 12-05 (sumup #94); 2 (Pro #966); 3, `wcpos_pro_complete_order()` (Pro #967); 4, `wcpos_pro_save_reader_settings()` (Pro #968); 5 (sumup #98: SumUp onto the host steps, requires Pro 2.0.9; its release needs the catalog `requires_wcpos: 2.0.9`); the host step's `@throws` documented (Pro #990); 6 (stripe #261: Stripe onto the host steps, `OrderCompletion.php` deleted); 7 (mollie #59: Mollie onto the host steps; an already-paid answer writes its history under Free's order lock), 8 (template #4: CI runs on a generated copy; template #3: legacy adoption under the order lock with a forced read, requires Pro 2.0.9) | none; the workstream's slices are all merged |
| `ui-library` | 1 (monorepo #4014), 2 (monorepo #4055: the overlay sizes a picker's panel against its trigger; a pinned native multi-select narrower than 128pt now matches its trigger exactly), 3 (monorepo #4059: one `FieldFrame` for the eight form wrappers), 7, ruled "A" on 12-08 (monorepo #4062: every field box draws the red `invalid` state from `aria-invalid`), 4 (monorepo #4148: the overlay sizes a searched list and names the sheet caps; iPhone and iPad simulator captures matched the pinned sizes), 6 (monorepo #4153: the quantity keypad's grow starts from the measured box; its first frame was 4 to 8 px inside the box), 5, ruled "A" on 12-13 (monorepo #4180: SegmentedControl, Stat and CodeChip render on `PressableSurface`; a segment presses with the accent wash, and hover shows on a fine pointer only) | none; the workstream's slices are all merged |
| `fences-and-actions` | 1 (monorepo #3978), Maestro testID check (monorepo #3984), 2 (monorepo #4064: one token-sheet reader and one OKLCH module), 3 (monorepo #4103: `ACTION_EVENT_SPECS` declares each event's budget, rewritable keys and required guards; the dispatcher enforces the guards), 4 (monorepo #4109: the five selector groups are named `wcpos/*` rules; 138 scope-by-rule cells unchanged), 5 (monorepo #4111: the ratchet scanners share `scanFiles` and `ratchetAgainstBase`), 6 (monorepo #4116: the five skin tests assert rendered classes) | none; the workstream's slices are all merged |

Also merged, found along the way:

- The adopting order refresh vouches only for the answer it knew and writes only over the chain it read (monorepo #4002); a stale pull is dated at its request time (monorepo #4051).
- Pro's unused `wcpos_pro_db_upgrade_lock_ttl` filter removed, ruled "A" on 12-07 (Pro #984).
- Mercado Pago legacy adoption: an unreadable order is logged and skipped (mercadopago #28); the read is forced under the order lock and only a paid order is skipped, requires Pro 2.0.9 (mercadopago #29, ruled "A" on 12-08).
- The cashier sheet holds its rows and reads "counting" after a close refused back at counting, ruled "A" on 12-08 (monorepo #4060).
- The coupon form's amount field carries the form's error: named by its row's key, described by the message, red box; the "Discount" key still focuses the discount type (monorepo #4076).
- An order write after a drawer carry stamps the carried-to register (monorepo #4110).
- Live passes on dev-pro and dev-free on 12-10 and 12-11 led to these fixes, all merged: store sentences decode HTML entities (monorepo #4156); a web picker shows its empty row (#4157); a cashier who cannot delete orders voids by cancelling (#4158); a retried void reports and re-plans (#4159); the drawer's expected cash counts a refund once (#4160); a session acknowledgement keeps only schema fields (#4161); PAYMENT201 reworded for any payment method (#4154, docs #1129); the refund form sends one request per press and Free's refund route redirects (#4155); a retry lands the answers it received before a failure (#4163). Shipped in v2.0.7.
- Merged after v2.0.7: a recovered payment or void writes its Logs row once (monorepo #4164); a void press shows no unanswered notice while it is in flight (#4165); the register panel's sales count follows the store's rule (#4167, #4171, Free #3049); a retried offline record writes one row (#4168); Cancel payment is not offered under the unanswered notice, and a cancel view closes once its void has landed (#4173).
- Merged 12-16 to 12-22: a searched picker's panel stays on the side it opened on, ruled "A" on 12-16 (monorepo #4190); the receipt page answers cross-origin reads and a bad key with 403 (Free #3075); the pay and received pages answer their refusals with 4xx (Free #3079); a coupon line keeps the uuid the till posted (Free #3082); a refused create deletes the draft it left, ruled on 12-22 (Free #3120); the refund form offers the refundable balance on a cash-rounded sale (monorepo #4196; its round-down case was refused by the store and is fixed by monorepo #4290, which sends the rounding fee line with a full refund); the review gate reads a bot reply with its fenced blocks removed (wcpos/.github #31, tagged v1.0.1; monorepo pin in #4283).
- Merged 12-22 to 12-23: a refund receipt keeps a refunded negative fee's sign (Free #3131); refunding a line one unit at a time returns the line exactly (monorepo #4292); a payment voided elsewhere re-plans the open checkout, and its rounding sweep runs in the order's slot (monorepo #4166).
- Decided 12-23: the refused-coupon conversion records the amounts the till applied instead of replaying the coupon (Free #3143 open; Free #3066 is superseded).
- PayPal reader: troubleshooting logs for store owners (paypal-reader #23) and a lost-connection warning (#24); the docs name the PayPal Terminal as the required device (docs #1118).

- Pro's page-cache exclusion (Pro #935) and the encoded-home-path case in both plugins (Free #2911, Pro #936).
- Review-gate manual dispatch in three extensions (stripe #244, payarc #50, windcave #35).
- Log masking: a digit run is read head to tail by one rule (monorepo #3974); Pro's redactor keeps whole UUIDs (Pro #943).
- Free's test suite fails on notices and deprecations and restores error reporting between tests (Free #2915, #2919); the PHP 8.5 deprecations in production code (Free #2934); the local wp-env WooCommerce floor (Free #2936).
- PHP 8.6: the test bootstrap, a `class_uses()` assertion and `Response_Telemetry` (Free #2958, Pro #963); the harness fails a test on a deprecation only when this plugin's code raised it (Free #2961); the matrix bot never lowers a `Tested up to` header (same PRs). Both matrix PRs then went green and merged (Free #2690, Pro #846).
- The Reports closures E2E spec stubs every ranged order read, which ends the `hero-delta` red on `main` (monorepo #4020, issue #3934).

Corrections the implementation made to these specs:

- `free-order-reads-and-fiscal` slice 3: `Completion_Stamp::defer()` and `Attempts::reconcile()` keep this request's copy of status and total. The spec's claim that the `Attempts` read was only latent was wrong; `Test_Completion_Stamp::test_deferred_gateway_completion_mints_what_the_gateway_took_after_another_request_changed_the_order` depends on it.
- `ledger-reads-and-verdicts` slice 1: one read was not enough. The reports aggregate ran 63% slower through `readOrderPayments`, so the "which legs took money" question got its own read over parsed rows, `takenLegs(rows)`.
- `shared-contracts` slice 2: the oracle's `tax_lines[].tax_total` was stale. Rounded at subtotal, WooCommerce stores the raw per-rate sum, so `pos` and `server6dp` now read `5.994000` and `0.719280` in both repos.
- `money-outcome-and-tender` D3: the mapping in the spec would have shown false sentences. Try again reuses the press's refusal routing for a record, names the payment for a void only while it holds money, and shows the store's sentence with no code for a refused cancel, capture or intent.
- `free-order-reads-and-fiscal` slice 4: six of the seven fiscal sites read only meta, so they take `reread_meta()`; only `retry_standing()` builds a document from order fields and takes `fresh()`.
- `register-and-session` slice 2: the panel's `mayRetry` (refused movements) matches no `allowed` field and keeps its raw flags; the count pane's Close and the band's visibility read `sessionUnreachable` and `canManageCash` directly.
- `ui-library` slice 1: a dimmed or disabled chip keeps the web pointer, because the POS filter bar's dimmed chip is a tooltip trigger.
- `terminal-extension-host` slice 4: `Reader_Curation::save()` reads the stored option directly, because Free's `read_raw()` is protected.
- `electron-seam` slice 4: `locales.json` differed from the monorepo's by one key (`native` for `gsw`), not only by wrapping; the new check found it and the key was renamed.
- `deletions-and-quick-wins` S8: a released 1.11 → 2.0 upgrade must refuse to record schema 14 when a till table failed to create. A removed step did that as a side effect; the installer now checks both tables. S9: uninstall keeps dropping the six legacy table names.

Open:

- SumUp, Stripe, Mollie and Mercado Pago `main` require Pro 2.0.9 (sumup #98, stripe #261, mollie #59, mercadopago #29). The catalog floor for each is a draft the owner merges with that extension's release (extensions #28, #29, #30, #31).
- Refund and reallocation fiscal retries stop after five attempts; ruled "A" on 12-08 to fix inside the fiscal work on `next` (recorded on #673).
- Electron #674: a system-printer print and Clear Data in the packaged app were not run by hand.
- Electron #678: no Bluetooth printer was paired on a packaged build; merged on the owner's word of 12-09, "I don't have a printer set up now, so I can test. Just merge".
- All of Pro #942, Free #2924 and Free #2928 ship in one release train.
