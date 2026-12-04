# Shared contracts: one source per fact the app and plugins share

Checkouts read (detached `origin/main`, 2026-12-04): app `monorepo-v2-worktrees/research-arch` @42d02259b, Free `woocommerce-pos-worktrees/research-arch` @bb7edbdc, Pro `woocommerce-pos-pro-worktrees/research-arch` @ac8d8f0. Paths below are relative to the repo named. "app" = monorepo, "Free" = woocommerce-pos, "Pro" = woocommerce-pos-pro.

## Verdicts

| Candidate | Verdict | One-line reason |
|---|---|---|
| (d) Thermal bounds | **Go** (slice 1 is the defect fix) | Observed: app `parse-xml.ts:222-228` has no ceiling and the ESC/POS and ePOS paths feed what it returns, so `<feed lines="100000">` prints 100000 feeds while the app's own preview draws 1. |
| (d2) Shared template→tree vectors | **Go, narrowed** | Share attribute-level vectors (element, attribute, raw string → parsed value), not whole trees: the three parsers build differently shaped trees on purpose (raw-text nodes and drawer connectors exist only in the app). |
| (a) Write contract and money oracle | **Go** | Observed drift both ways; Free is the canonical home (its README says so, and the server implements the contract). Mechanism: the app keeps a byte-exact copy it fetches from Free, with a hash manifest. Not a published package. |
| (a) Pro parity harness | **Go, narrowed** | Move it into the app workspace beside `@wcpos/order-math`. It stays a manual tool: it creates orders on live dev stores, so it cannot run in CI. The offline guard is Free running the oracle. |
| (b) Payments vocabulary | **Go, narrowed** | A JSON vocabulary file canonical in Free. Free's PHPUnit pins the PHP constants to it and an app vitest pins the TS behaviour to it. No generated code. The contract version is excluded, because "1.3" on each side is two different facts. |
| (c) Store record in Pro | **Go** | The Store record owns admin validation and saving. `Stores::save_meta_fields` (an if/elseif chain plus a throwaway `new Store()`) collapses into it. |
| (c) Store field list | **Go, narrowed** | A Free JSON field list replaces Free's two hand-written exact-match lists, and the app gets a conformance test against `SERVER_OWNED_STORE_FIELDS`. Pro's three lists take Free's part from the running Free Store. No generated RxDB schema, no generated store-edit types. |
| (c) Rename `policies_conditions` | **No-go** | Not a defect. It is the admin REST key that mirrors the meta key `_policies_conditions`. Renaming it changes a REST field for no user gain. |
| (e) General setting declared in five places | **No-go** | The five places answer five different questions: default, REST validation, sanitisation, which settings reach the till, and the admin UI type. Only defaults and validation overlap, and folding them saves about 5 lines per field. |

## Corrections

1. **The payments contract version is not one fact.** Observed: Free `includes/Payments/Contract/Descriptor_Builder.php:61` serves the version the store implements. App `packages/utils/src/payments-contract.ts:2` (`APP_PAYMENTS_CONTRACT`) is the version the app implements; it is sent in the User-Agent (`packages/utils/src/sync-protocol.ts:120`) and compared against the server's number (`packages/query/src/store-payments-contract.ts:12`). They must be allowed to differ across version skew, so single-sourcing them would break the negotiation.
2. **`NEVER_SETTLED_STATUSES` differ on purpose, not by mistake.** Observed:
   - PHP `Gateway_Contract.php:26` filters a stored gateway setting, which `:153-159` then validates against `wc_get_order_statuses()`. `trash` is never a registered order status (Inferred), so PHP gets it for free; `checkout-draft` is registered, so it must be listed.
   - TS `packages/core/src/screens/main/pos/checkout/sale-completion.ts:210-217` filters a live order status, where `trash` can occur.
   - Neither side has a live defect. The union (both lists plus each other's extra) is a no-op in PHP and in practice a no-op in TS (Inferred: a POS order is never `checkout-draft`). Slice 4 takes the union.
3. **"4 PHP order-status lists, 4 TS lists" overstates the duplication.** Only two pairs are true twins. Observed equal:
   - `Ledger::IN_PROGRESS_STATUSES` (`Ledger.php:76`) and `isCompletingStatus` (`packages/order-math/src/payments/derive.ts:232-234`).
   - `Pushable_Document::STATUSES` (`includes/API/V2/Writers/Pushable_Document.php:36`) and `PUSHABLE_ORDER_STATUSES` (`packages/sync-core/src/woo/orderWriteContract.ts:65`).
   - `Sale_State::OPEN_STATUSES` (`Sale_State.php:23`) and `UNPAID_CLOSE_STATUSES` (`moneyCommandAnswer.ts:107-115`) have no counterpart on the other side (Inferred).
   - `Payment_Veto::RESERVED_CODES` contains RESENDABLE as a subset rather than being equal to it (`Payment_Veto.php:19-24` vs `moneyCommandAnswer.ts:14-19`).
4. **Real gaps the review missed.** Observed:
   - TS `PaymentSource` is `'app' | 'webview'` (`packages/order-math/src/payments/types.ts:156`), while PHP `Ledger::SOURCES` also has `'woocommerce'` (`Ledger.php:81`). This is a type gap only; no TS code branches on `row.source`.
   - TS has no runtime list of payment statuses. `PaymentStatus` is only a type (`types.ts:155`).
5. **Free's receipt-schema "pattern" cannot be reused across the seam.** Observed:
   - Its generated files are untracked since 5f6b68af (2026-05-12), so the app has nothing at a Free commit to fetch.
   - In `packages/receipt-schema/package.json`, `precheck: build` regenerates before `--check`, so the check can never fail.
   - Instead, the plan uses a committed JSON pinned by PHPUnit.
6. **Write-contract drift is narrower than "drifted both ways" suggests.** Observed with sha256:
   - `header-mirrors.json`, `invalid-envelopes.json` and `responses.json` are byte-identical.
   - `schema.json` differs only by Free's additions: `differs` on the conflict body, and `force` on delete (Free 50227098, b33f1672).
   - `valid-envelopes.json` differs both ways. The app changed `order-update` status from `processing` to `on-hold` for ADR 0040's pushable set (app 8c4817fc6). Free added `product-delete`, `order-delete-force` and `category-delete`.
   - `order-money-oracle.json` is app-only, as reported.
   - Wiki `architecture/plugin-free/v2-order-money-precision.md:28` still says "byte-identical". That is stale (doc fix noted under slice 3).
7. **Only one of the "two write paths" in Pro runs in production.** Observed: Pro `Store::save()` (`includes/Abstracts/Store.php:545-558`) and its setters have no production caller in `includes/`; only `tests/includes/Abstracts/Test_Store.php` calls them. The production write is `API/V1/Stores.php:390-516`. The deepening gives `save()` its production caller rather than merging two live paths.
8. **"Three parsers" is right; the printer package is not a fourth.** Observed: `packages/printer/src/renderer/*.ts` only re-export `@wcpos/receipt-renderer`. But `packages/printer/src/renderer/__tests__/parse-xml.test.ts` (241 lines) tests the same parser through that re-export.
9. **The app's preview also differs from Free on the numbers and on what happens out of range.** Observed:
   - `render-html.ts:111` allows a barcode height up to 600 and `:133` a QR scale up to 20, where Free allows 255 and 16.
   - `safeInteger` (`:175-178`) falls back to the default when a value is out of range. Free clamps to the bound instead.

## Design

### D1. Thermal attribute bounds (d)

**Confirmed defect (Observed).** `intAttr` (`packages/receipt-renderer/src/parse-xml.ts:222-228`) accepts any positive integer that is a safe integer. Nothing downstream caps the result:
- `writeNewline` → `encoder.newline(lines)` (`render-escpos.ts:653-666`).
- `effectiveScale` has a ceiling of `+Infinity` on ESC/POS (`:786-790`).
- Row and line padding repeat `columns`, which comes from `paper-width` (`:441-488`).
- ePOS `positiveInteger` (`render-epos-xml.ts:243-245`) applies only a floor, for feed (`:120`), barcode height (`:147`) and QR size (`:160`).
- The preview does cap (`render-html.ts:84`), but anything out of range falls back to the default, so the merchant previews 1 line while the printer feeds N.
- Free fixed exactly this on its side: `includes/Templates/Thermal/Thermal_Bounds.php` with `Thermal_Markup_Parser::int_attr`, mirrored in `packages/thermal-utils/src/thermal-renderer.ts:136-161`.

**Interface.** It is unchanged: `parseXml(xml): ReceiptNode`. The invariant is new: every numeric field in the tree is inside Free's `Thermal_Bounds` table.

```ts
// parse-xml.ts (module-private)
const THERMAL_BOUNDS = { paperWidth:{min:1,max:120}, sizeMultiplier:{min:1,max:8}, barcodeHeight:{min:1,max:255},
  qrcodeSize:{min:1,max:16}, imageWidthDots:{min:1,max:2000}, feedLines:{min:1,max:50}, colWidth:{min:1,max:120} } as const;
function intAttr(el, name, fallback, bounds): number // existing grammar; a valid numeral above max → max
```

- **Seam.** The parser, as in Free: every printer path goes through `parseXml` (`index.ts:56-81`, `render-template.ts:151`; Observed, no production caller builds a tree by hand).
- **What callers stop knowing.** Nothing; they never knew about bounds. That is the bug.
- **Alternative rejected: also clamp in each emitter**, as Free does for hand-built trees. No production caller hands the emitters a tree built by hand, so it adds code without adding protection. The parser holds the invariant.

**Out of scope for slice 1: the grammar** (decimals, `0`, negative numbers, exponent form). Free truncates and clamps these, while the app falls back to the default. Slice 7 handles it, behind an open question.

### D2. Shared contract files: canonical in Free, byte-exact copies in the app (a, b, c, d2)

**One mechanism for every shared file.**
- Free holds each contract as a committed JSON file, and Free's tests pin the PHP (and Free's TS) to it.
- The app keeps a byte-exact copy, fetched from a named Free commit and recorded in a manifest with a sha256 per file.
- App tests pin the TS to the copy.

```jsonc
// app: scripts/free-contracts.json
{ "repo": "wcpos/woocommerce-pos", "commit": "<40-char sha>",
  "entries": [ { "free": "tests/includes/Sync/write-contract", "app": "packages/sync-core/contracts/write-contract",
                 "files": { "schema.json": "sha256:…", "fixtures/valid-envelopes.json": "sha256:…" } } ] }
```

`scripts/free-contracts.mjs` has three commands:
- `pull <sha>` writes the files and the manifest.
- `check` is offline: copies match the manifest, so nobody hand-edits a copy. Required, in the Lint job.
- `check --online` compares the manifest against Free `main`, so the app learns Free moved. Where this runs is open question 1.

**Leverage.** A new shared fact is one JSON edit in Free plus `pull` in the app. The checks prove consistency, not freshness. The offline `check` and the app's tests prove the app's copy is the pinned Free commit's file and that the TS matches it; Free's tests pin Free to its own file. After Free changes a contract and before anyone runs `pull`, all of them still pass against the app's old copy (Inferred from the mechanism). Only `check --online` reports that the copy is behind Free, and open question 1 decides where it runs. Free and app are both public repos (Observed via `gh api`), so CI needs no token beyond `GITHUB_TOKEN`.

**Alternative rejected: publish `@wcpos/sync-core` to GitHub Packages and pin it with a hash.**
- Free's PHPUnit would need an npm install from an authenticated registry inside wp-env.
- It points the wrong way: the server, not the app package, is the authority for what the server accepts.

**Alternative rejected: generate PHP constants and TS unions from one vocabulary.**
- Several relations are not equality (RESERVED contains RESENDABLE; capture modes are an open set that Pro extends).
- Generated TS would make every vocabulary change a two-repo release step.
- A test can state each of these relations; a generator cannot.

**Where the app copies live.**
- `packages/sync-core/contracts/` (already published with the package; `scripts/check-sync-packages-publish.mjs:45` checks it) for the write contract, the payments vocabulary and the store fields.
- `packages/receipt-renderer/src/__tests__/fixtures/` for the thermal vectors. Receipt-renderer does not depend on sync-core.

### D3. Money oracle in Free (a)

- Free adds `fixtures/order-money-oracle.json`, byte-identical to the app's, and a PHPUnit test.
- The test builds the scenario: GBP; 20% VAT plus a 2% compound rate; tax rounded at subtotal; 2 decimals; one line of 3 × 9.99.
- It pushes the order with no money on the wire (ADR 0040; ADR 0032 "WooCommerce owns money").
- It serialises through `Sync\Order_Serializer::serialize_order()` (dp=6, per wiki `v2-order-money-precision.md`) and asserts the money fields equal `server6dp`.
- The `pos` block stays pinned by the app's `packages/order-math/src/internal/order-totals.test.ts:833`.
- If the PHP assertion fails, that is a found defect in the serializer: report it, never edit the oracle to match.

### D4. Payments vocabulary (b)

The Free file is `tests/includes/Payments/vocabulary/payments-vocabulary.json`:

```jsonc
{ "payment": { "statuses": [...Ledger::STATUSES], "live_statuses": [...], "counting_statuses": [...],
               "kinds": [...Ledger::KINDS], "sources": [...Ledger::SOURCES], "core_capture_modes": ["manual","webview","gateway"] },
  "order":   { "in_progress": [...Ledger::IN_PROGRESS_STATUSES], "pushable": [...Pushable_Document::STATUSES],
               "never_settled": ["pos-open","pos-partial","failed","cancelled","refunded","checkout-draft","trash"] },
  "money_commands": { "resendable_codes": ["wcpos_payment_locked","wcpos_revision_stale","woo_rxdb_sync_record_locked"] },
  "server_owned_order": { "fields": [...Pos_Order_Audit::SERVER_MONEY_FIELDS], "meta_keys": [...SERVER_MONEY_META_KEYS] } }
```

**Free PHPUnit.**
- Each constant equals its JSON entry.
- `RESERVED_CODES` contains `resendable_codes`.
- `get_settled_order_status()` returns `''` for every stored `never_settled` status.

**App vitest, through each module's interface rather than private constants.**
- `isSettledOrderStatus(s, s) === false` and `awaitsStoredStatus(s) === false` for every `never_settled` status.
- `isCompletingStatus(s) === false` exactly for `in_progress`.
- `PUSHABLE_ORDER_STATUSES` equals `pushable`.
- `KNOWN_KINDS` equals `kinds`.
- A new `KNOWN_PAYMENT_STATUSES` (with `PaymentStatus` derived from it) equals `statuses`.
- `KNOWN_CAPTURE_MODES` contains `core_capture_modes`.
- A 4xx carrying each resendable code is treated as resend by the exported reader in `moneyCommandAnswer.ts`.
- The `SERVER_OWNED_ORDER_*` lists equal the server-owned lists.

**What callers stop knowing.** The comments that say "keep in step" or "mirrors" are deleted where the test now enforces the relation: `Payment_Veto.php:21`, `orderWriteContract.ts:70-72`, and the `NEVER_SETTLED` doc comments.

### D5. Store record owns admin writes (c, Pro)

```php
// Pro includes/Abstracts/Store.php
/** Apply admin-editor input to the fields this record owns. Unknown keys are ignored; an invalid value is
 *  skipped (today's behaviour); null or '' clears the override where it does today. */
public function apply_admin_input( array $params ): void;
/** Persist every applied field to post meta (policy overrides, validated scalars, kses'd text, tax_ids, use_site_logo rule). */
public function save(); // existing WC_Data override, gains its production caller
```

**What moves behind it.** The whole if/elseif chain at `API/V1/Stores.php:390-470`, including the throwaway `new Store()` at `:404-407`, and the kses allow-list at `:451-460`.

**What stays in the controller.** The active-template meta (`:472-505`). Those keys are not in `META_FIELDS`, and moving them is not needed to remove the second path.

**Callers.** `create_item` and `update_item` (`:248-330`) become `$store = new Store( $id ); $store->apply_admin_input( $params ); $store->save();`. They stop knowing validation per field, meta keys and register-policy normalisation.

**Alternative rejected: a `META_FIELDS` table of `[meta_key, validator]` that the controller loops over.** The persistence loop would stay outside the record (still two write paths), and a validator-callable table is a small framework with one user.

### D6. Store field list (c, narrowed)

- **Free.** `tests/includes/Abstracts/store-fields.json` holds the store payload keys. `Test_Stores_API.php` and `Test_Store_Abstract.php` read their expected lists from it, replacing two hand-written lists.
- **Pro.** `Test_Stores.php`, `Test_Default_Store.php` and `Abstracts/Test_Store.php` build "Free's part" from `array_keys( ( new \WCPOS\WooCommercePOS\Abstracts\Store() )->get_data() )` and keep a Pro-only list. A new Free field then no longer turns Pro CI red: Pro needs Free `dev-main`, which the memory `store-field-conformance-lists` records as the pain.
- **App.**
  - Vitest: every vendored field is in `SERVER_OWNED_STORE_FIELDS` and in `storesLiteral.properties` (`packages/database/src/collections/schemas/stores.ts:689-737`).
  - This holds today (Observed by manual comparison).
  - It matters because a field the app does not list is silently dropped (`packages/query/src/user-db/stores.ts:134` copies only `AUTO_SYNCED_STORE_FIELDS`).
- **No-go: generating the RxDB schema.** A schema change carries a version bump and a migration and must stay a deliberate edit.
- **No-go: generating Pro `packages/store-edit/src/types.ts`.** It has one consumer, ships in the same repo and PR, and is admin-only.

### D7. Parity harness (a, narrowed)

- Move Pro `tests/integration/` (2,605 lines of TS test tooling) into the app as a private workspace package, `packages/order-parity`.
- Import `@wcpos/order-math` through the workspace. That deletes the sibling-path finder and the ts-node CommonJS hack (`client-calculator.ts:8-49`).
- Then delete the Pro copy. Pro has no workflow for it (Observed: nothing under `.github/workflows` mentions `tests/integration`), and its README makes it a manual tool against dev-pro, dev-free and local.

## Slices

Order: (d) first, then (a), then the rest by value per cost. All slices target `main`, the 2.0.x lane; none of them is permissions or fiscal work. Production lines exclude tests, fixtures, JSON contracts and docs.

**1. fix(receipt-renderer): thermal attributes take Free's ceilings before any printer sees them.**
- **Repo:** app.
- **Files:** `packages/receipt-renderer/src/parse-xml.ts`; tests in `packages/receipt-renderer/src/__tests__/parse-xml.test.ts`.
- **What changes:** the bounds table, and `intAttr` gains `bounds` and clamps a valid numeral above `max` to `max`. Today a digit string too long to be a safe integer falls back to the default; after this it clamps to `max`, matching Free.
- **Size:** about 35 production lines.
- **Tests:**
  - Failing first: per attribute, an above-max value parses to max. Plus a bytes check: `encodeThermalTemplate('<receipt><feed lines="100000"/></receipt>', {})` equals the bytes for `lines="50"`.
  - Pins that must stay green: `receipt-renderer.test.ts:521-531` (invalid falls back to default) and the in-range cases throughout `receipt-renderer.test.ts`, `render-epos-xml.test.ts` and `render-escpos-drawer.test.ts`.
  - Importers' suites: `packages/printer`, `apps/template-studio`.
  - Deleted: none.
- **Risk:** low. Money path: no.
- **Dependencies:** none.
- **Unchanged behaviour:** existing tests do not change, and only values above the ceiling behave differently.

**2. test(sync): Free's write contract takes the app's oracle and runs it; it is canonical in name and content.**
- **Repo:** Free.
- **Files:**
  - `tests/includes/Sync/write-contract/fixtures/order-money-oracle.json` (byte copy of the app file).
  - `fixtures/valid-envelopes.json`: `order-update` status `processing` → `on-hold`, the ADR 0040 pushable shape the app has sent since 8c4817fc6.
  - `README.md`: list the files; the app copy is a fetched mirror.
  - New `tests/includes/Sync/Test_Order_Money_Oracle.php`, beside `Test_Order_Serialization_Precision.php`.
- **Size:** 0 production lines.
- **Tests:**
  - New: the oracle test (D3).
  - Pins that must stay green: `Test_Write_Contract_Fixture.php` (parses every valid envelope), `Test_Rest_Dispatch_Write_Contract.php` (does not read `order-update`; Observed).
  - Deleted: none.
- **Risk:** low. Money path: yes, read-only. It asserts WooCommerce's tax and total serialisation.
- **Dependencies:** none.
- **Unchanged behaviour:** the diff touches only tests and fixtures. A red oracle test is a defect to report.

**3. build(sync-core): the write contract is a byte-exact copy of Free's, checked by hash.**
- **Repo:** app.
- **Files:**
  - New `scripts/free-contracts.mjs` and `scripts/free-contracts.json`.
  - `packages/sync-core/contracts/write-contract/**`, re-pulled from slice 2's Free commit.
  - `.github/workflows/test.yml`: offline `check` in Lint, plus the online job (open question 1).
  - `packages/sync-core/src/writeContractFixtures.test.ts:37-58`: the emits-this-exact-body test iterates a named `CLIENT_EMITTED` list, and asserts each name exists in the fixtures. `order-delete-force` carries `force`, which the client never sends (Observed: no `force` in `recordPushAdapter.ts`).
- **Size:** about 130 production lines (script plus YAML).
- **Tests:**
  - Pins that must stay green: `writeContractFixtures.test.ts` (validates every envelope and response against the schema), `fakeWriteServer.test.ts`, `order-totals.test.ts:833`.
  - Deleted: none.
- **Risk:** low. Money path: no (test infrastructure).
- **Dependencies:** slice 2 merged.
- **Unchanged behaviour:** no file under `src/` other than tests changes. Follow-up for the wiki owner: update `v2-order-money-precision.md:28` and `client/order-money-precision.md:81`.

**4. test(payments): one payments vocabulary file in Free, with PHPUnit pinning the constants to it.**
- **Repo:** Free.
- **Files:**
  - New `tests/includes/Payments/vocabulary/payments-vocabulary.json` and `Test_Payments_Vocabulary.php`.
  - `includes/Payments/Gateway_Contract.php:26`: `NEVER_SETTLED_STATUSES` becomes `public` and gains `'trash'`.
  - `Payment_Veto.php:21`: the comment now points at the JSON.
  - Nothing to add to `.distignore`: `tests` is already excluded (Observed, line 4).
- **Size:** about 6 production lines.
- **Tests:**
  - New: the vocabulary test (D4).
  - Pins that must stay green: Free's `Gateway_Contract` settled-status tests and the Payment_Veto tests.
  - Deleted: none.
- **Risk:** low. Money path: yes (settled status). Adding `trash` is a no-op because `:153-159` rejects unregistered statuses (Inferred: reviewer checks `wc_get_order_statuses()`).
- **Dependencies:** none.

**5. test(payments): the app pins its payments vocabulary to Free's.**
- **Repo:** app.
- **Files:**
  - Manifest entry, plus the copy at `packages/sync-core/contracts/payments-vocabulary.json`.
  - New `packages/core/src/screens/main/pos/checkout/payments-vocabulary.contract.test.ts`.
  - `sale-completion.ts:210`: add `'checkout-draft'`.
  - `order-math/src/payments/types.ts`: `KNOWN_PAYMENT_STATUSES`, with `PaymentStatus` derived from it; `PaymentSource` gains `'woocommerce'`.
  - Delete the "Mirrors" and keep-in-step comments: `orderWriteContract.ts:70-72`, `moneyCommandAnswer.ts` where they apply.
- **Size:** about 25 production lines.
- **Tests:**
  - New: the contract test (D4).
  - Pins that must stay green: `sale-completion.test.ts`, `derive.test.ts`, `money-command.test.ts`, `payments/ledger` tests.
  - Deleted: none.
- **Risk:** low. Money path: yes (sale completion predicate). The one behaviour change: `isSettledOrderStatus('checkout-draft', …)` goes from true to false (Inferred unreachable).
- **Dependencies:** slices 3 and 4.

**6. test(thermal): Free's three parsers run one shared table of attribute test cases.**
- **Repo:** Free.
- **Files:**
  - New `tests/fixtures/thermal/attribute-vectors.json`: `{element, attr, raw, expect}` covering every bounded attribute and enum, with min, max, above-max, `0`, negative, decimal, exponent and junk values.
  - `tests/includes/Templates/Thermal/Thermal_Markup_Parser_Test.php` and `packages/thermal-utils/src/thermal-renderer.test.ts` each gain one table-driven case and lose the per-value bound cases it covers (for example `thermal-renderer.test.ts:59-150`).
- **Size:** 0 production lines.
- **Risk:** low. Money path: no.
- **Dependencies:** none.
- **Unchanged behaviour:** the diff touches only tests.

**7. fix(receipt-renderer): app thermal parsing agrees with the server on every attribute string.**
- **Repo:** app.
- **Files:**
  - Manifest entry, plus the copy at `packages/receipt-renderer/src/__tests__/fixtures/thermal-attribute-vectors.json`.
  - `parse-xml.ts`: `intAttr` adopts Free's `DECIMAL_NUMERAL` grammar and truncation, and an out-of-range value clamps to the nearest bound.
- **Size:** about 25 production lines.
- **Tests:**
  - New: the table-driven vector case.
  - Changed: `receipt-renderer.test.ts:521-531` (`lines="3.5"` → 3, `size="1e3"` → 16), as open question 2 rules.
  - Deleted: the attribute-value cases in `packages/printer/src/renderer/__tests__/parse-xml.test.ts`, which test the same parser through a re-export.
- **Risk:** low. Money path: no.
- **Dependencies:** slices 1, 3 and 6, and open question 2.
- **Named defect:** the same template renders differently in the app and on the server.

**8. refactor(stores): the Store record validates and saves its admin fields.**
- **Repo:** Pro.
- **Files:** `includes/Abstracts/Store.php` (`apply_admin_input`, `save()`), `includes/API/V1/Stores.php:248-330,390-470`.
- **Size:** about 200 production lines added, mostly moved; about 120 deleted.
- **Tests:**
  - Pins that must stay green: `tests/includes/API/Test_Stores.php` (17 tests, including the form-encoded update at `:411`), `Test_Store_Register_Policy.php`, `Test_Store_Tax_Rates.php`, `Test_Store_Templates.php`, `Test_Default_Store.php`.
  - New in `Abstracts/Test_Store.php`: one apply → save → reload round trip per field kind (currency, currency_pos, locale, timezone, tax_address, tax_ids, use_site_logo with and without a site logo, a register-policy null clear, kses text, authorized_users).
  - Deleted: none. REST stays the admin's interface.
- **Risk:** medium. Money path: adjacent (currency and tax_address feed tax and price display; no ledger code).
- **Dependencies:** none.
- **Unchanged behaviour:** REST tests do not change.

**9. test(stores): Pro's field lists take Free's part from the running Free Store.**
- **Repo:** Pro.
- **Files:** the three tests named in D6.
- **Size:** 0 production lines.
- **Risk:** low. Money path: no.
- **Dependencies:** none (any order).

**10. test(store): Free's store payload fields live in one JSON the tests read.**
- **Repo:** Free.
- **Files:** new `tests/includes/Abstracts/store-fields.json`, `tests/includes/API/Test_Stores_API.php`, `tests/includes/Abstracts/Test_Store_Abstract.php`.
- **Size:** 0 production lines.
- **Risk:** low. Money path: no.
- **Tests:** the two hand-written lists are deleted and replaced by reads of the JSON.

**11. test(database): the app stores every field Free's store payload carries.**
- **Repo:** app.
- **Files:** manifest entry, plus the copy at `packages/sync-core/contracts/store-fields.json`; new test beside `packages/database/src/collections/schemas/stores.ts`.
- **Size:** 0 production lines.
- **Risk:** low. Money path: no.
- **Dependencies:** slices 3 and 10.

**12. chore(order-parity): the live parity harness moves beside order-math.**
- **Repo:** app.
- **Files:** new `packages/order-parity/**` (moved from Pro), `pnpm-lock.yaml`.
- **Size:** 0 production lines (moved test tooling; about 2,600 lines of diff).
- **Risk:** low. Money path: no; it is a measuring tool.
- **Unchanged behaviour:** `--dry-run --server=dev-pro` lists the same permutation count as the Pro copy.
- **Dependencies:** open question 3.

**13. chore(tests): delete Pro's parity harness copy.**
- **Repo:** Pro.
- **Files:** `tests/integration/**`.
- **Size:** 0 production lines.
- **Risk:** low. Money path: no.
- **Dependencies:** slice 12 merged.

**Total:** 13 slices, about 420 production lines. The largest is slice 8, at about 200.

## Cross-repo ordering

- **Free before app, for every copied contract:** 2→3, 4→5, 6→7, 10→11. The app's `pull` fetches by Free commit, so a slice run in the wrong order fails when it is written, not in production.
- **Version skew.** No slice changes a wire shape, so a merchant cannot meet a pairing that the order broke.
- **Slice 1 and slice 8** depend on nothing; slice 8 is Pro-only.
- **Slice 9 (Pro tests):** Pro CI resolves Free `dev-main`. Slice 9 works against Free before and after slice 10, because it reads Free's runtime Store rather than the JSON.
- **12→13:** if 13 lands first, the harness is gone until 12 lands (a tool gap, not a product gap).

## Implementer brief: slice 1

**Goal.** In the app monorepo (`wcpos/monorepo`), make `parseXml` clamp every numeric thermal attribute to the ceilings Free's `Thermal_Bounds.php` uses. That way no printer path (ESC/POS, Star, ePOS) can receive an unbounded feed count, paper width, column width, size multiplier, barcode height, QR size or image width.

**The defect.** Today `<feed lines="100000"/>` makes `encodeThermalTemplate` emit 100000 line feeds (`render-escpos.ts:653-666` passes the count straight to the encoder), while the preview (`render-html.ts:84`) draws 1 line.

**Workspace.**
- Create a git worktree of the monorepo from a freshly fetched `origin/main` (lane `main`, 2.0.x).
- Never work in the main checkout. Never check out another branch there.

**Files.**
- Change only `packages/receipt-renderer/src/parse-xml.ts`.
- Tests go in `packages/receipt-renderer/src/__tests__/parse-xml.test.ts`.

**Do not touch.**
- `render-html.ts`, `render-escpos.ts`, `render-epos-xml.ts`.
- The existing grammar: a value that is not `^[1-9]\d*$` still returns the fallback.
- `receipt-renderer.test.ts:521-531` must stay green unchanged.
- Free or Pro.

**Bounds.** Copy these from Free `includes/Templates/Thermal/Thermal_Bounds.php` (the numbers only):

| Attribute | Min | Max |
|---|---|---|
| paper-width | 1 | 120 |
| size width/height | 1 | 8 |
| barcode height | 1 | 255 |
| qrcode size | 1 | 16 |
| image width | 1 | 2000 |
| feed lines | 1 | 50 |
| col width | 1 | 120 |

Add a short comment naming `Thermal_Bounds.php` as the source.

**Steps, test first.**
1. In `parse-xml.test.ts`, add one case per attribute with a value above max. Each should parse to max:
   - `paper-width="100000"` → 120
   - `<size width="99">` → width 8 and height 8
   - `<barcode height="1000">` → 255
   - `<qrcode size="99">` → 16
   - `<image width="99999">` → 2000
   - `<feed lines="100000">` → 50
   - `<col width="9999">` (inside `<row>`) → 120
   - `<feed lines="` followed by 400 nines `"/>` → 50
2. Add a bytes test: `encodeThermalTemplate('<receipt><feed lines="100000"/></receipt>', {})` deep-equals `encodeThermalTemplate('<receipt><feed lines="50"/></receipt>', {})`.
3. Run `pnpm --filter @wcpos/receipt-renderer exec vitest run --maxWorkers=2` and confirm the new cases fail. Always pass a worker cap, and run one suite at a time.
4. Implement:
   - Add a module-private `THERMAL_BOUNDS` table.
   - `intAttr(el, name, fallback, bounds)`: keep the regex, so a non-matching value returns the fallback. Otherwise return `Math.min(bounds.max, Number(raw))`; `Number` of a huge digit string is a finite or infinite number ≥ 1, which `Math.min` handles.
   - Pass the bounds at every `intAttr` call. In `<size>`, `height` defaults to the clamped width. `heightToQrSize` receives the clamped height.
5. Re-run the receipt-renderer suite, which must be green. Then run the importers' suites one at a time: `pnpm --filter @wcpos/printer exec vitest run --maxWorkers=2`, then `pnpm --filter @wcpos/template-studio exec vitest run --maxWorkers=2`. Then run `pnpm --filter @wcpos/receipt-renderer typecheck` and `lint`.

**Budget.** At most 60 added production lines (expected about 35). If you need more, stop and report.

**Definition of done.**
- The new tests failed before the change and pass after it. Every listed suite is green, and no existing test was edited.
- The diff touches only the two files.
- One commit: `fix(receipt-renderer): clamp thermal attributes to Free's Thermal_Bounds ceilings`.
- Do not push or open a PR unless your dispatcher says so.
- Report the commands with their exit codes.
- Behaviour change to state: values above a ceiling now clamp to it, including digit strings too long to be safe integers, which used to fall back to the default.

## Open questions for the project manager

1. **Where does the online freshness check (`free-contracts.mjs check --online`) run?**
   - (A) Required on every app PR. Strong, but every unrelated app PR goes red as soon as Free changes a contract first.
   - (B) Only on app PRs that touch the copied paths or their readers, plus a nightly scheduled run; not required.
   - (C) Never; only the offline hash check.
   - **Pick B.** The offline check already guarantees one source, and the online check only reports that the app copy is behind Free.
2. **Slice 7: may the app adopt Free's attribute grammar?** Under Free's grammar, `"3.5"` becomes 3, `"0"` becomes the minimum, and `"1e3"` clamps to the maximum, where today the app falls back to the default.
   - (A) Adopt it. This changes one existing app test, `receipt-renderer.test.ts:521-531`.
   - (B) Keep the app's grammar and record the differences inside the shared vectors.
   - **Pick A.** The template is written once and printed by both sides, and Free's `Thermal_Bounds` docblock already rules that "a bound that holds in only some of them is not a safety net, it is a divergence".
3. **Parity harness:**
   - (A) Move it into the app workspace and keep it manual (slices 12-13).
   - (B) Leave it in Pro and accept the sibling-clone lookup.
   - (C) Move it and also run it nightly against dev-pro.
   - **Pick A.** C would load the shared dev stores, which the php-fpm worker ruling already treats as contended, and the CI-level money guard is slice 2's oracle test.
