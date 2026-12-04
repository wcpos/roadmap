# Deletions and quick wins (candidate 4 + candidate 15 "Quick wins")

Checkouts read (detached `origin/main`, 2026-12-04): Free `bb7edbdc`, Pro `ac8d8f04`, monorepo `42d02259`, electron `ba22ac4c`, all seven terminal extensions, paypal-reader, template. Nothing was built or run. Each item is sorted as **dead, safe** / **owner's word** / **keep**.

## Verdicts

| # | Item | Verdict | Class | Reason |
|---|---|---|---|---|
| a | Free schema 7–14 folds + legacy read paths + Pro's fold wait | **Go** (3 PRs) | owner's word | No released tag sits at schema 6–13. Steps 7–14 run on 1.11→2.0 and on fresh installs, but they do nothing there. Only a dev build of `next` reaches them. |
| b1 | Pro guards for an older bundled Free (9 sites) | **Go** | dead, safe | Pro vX always bundles Free tag vX (`release.yml:62-69`, `manual-release.yml:71-78`). Every guarded symbol is in Free main. |
| b2 | Pro `packages/eslint/` | **Go** | dead, safe | It has no package.json, so pnpm skips it. Its nested `.github/workflows` never run. `@wcpos/eslint-config` comes from npm. |
| b3 | Pro test doubles in `includes/Payments/Adapters/` | **Go** (move to `tests/`) | dead in prod, safe | Only the two refund test files use them. |
| b4 | Pro commented-out code (`Init.php:56,260-267`, `Single_Product.php:47-56`) | **Go** | dead, safe | The code is entirely commented out. |
| b5 | Pro `update-0.5.php` | **Go** | dead, safe | The file is all comments. |
| b6 | Pro updaters 0.4, 1.7.5, 1.8.0, 1.8.7, 1.8.11, 1.8.14 | **No-go** unless the owner says otherwise | owner's word | They carry live data migrations for sites on Pro older than 1.8.14 (see Corrections 9). |
| b7 | Pro fallback version `'1.8.14'` (`woocommerce-pos-pro.php:98`) | **No-go** | keep | It is unreachable and changing it buys nothing. |
| b8 | Pro's two private `body()` helpers (`Registers.php:657`, `API/V1/Stores.php:376`) | **No-go** | keep | Two 6-line helpers. Sharing one across classes adds coupling and removes nothing. |
| c1 | `Ledger::completion_due` public | **No-go** | keep | It has 4 internal callers. Making it private forces a rewrite of the test that pins the money rule (`Test_Ledger_Write.php:2242`). |
| c2 | `Receipt_Mode` (24 lines, one caller) | **No-go** | keep | It is shallow but harmless. Receipts/fiscal work is active on `next`, so leave it to that lane. |
| c3 | `woocommerce_pos_request()` deprecation note | **Go** (1 Free note + 3 extension PRs) | not dead | The note names the wrong extensions. SumUp, Square and PayArc still call the alias. |
| d1 | Duplicate `@wcpos/order-math` key (`packages/query/package.json:37,42`) | **Go** | dead, safe | Identical duplicate JSON key. |
| d2 | `@wcpos/database` `"./*"` → explicit list | **No-go** | keep | Metro and TS both bypass `exports`. An explicit list would fence Jest only, and core/hooks/utils use the same `./*`. |
| d3 | `packages/query/src/index.ts:123-127` re-exports | **No-go** | keep | Live seam: core reaches storage-failure signals through `@wcpos/query`, because the storage-import fence bans `@wcpos/database`. |
| d4 | `packages/query/src/collection-map.ts` | **No-go** | keep | A deliberate one-symbol subpath with 7 importers. Pinned by `seam.test.ts:402` and `package-exports.test.ts:79`. |
| d5 | `packages/components/scripts/icons/rename.json` | **Go** | dead, safe | Nothing reads it. It was a one-time codemod map from #2796 (`ba44de6a8`). |
| d6 | Commented-out login `Stack.Screen` (`apps/main/app/(app)/_layout.tsx:304-311`) | **Go** | dead, safe | No `(modals)/login` route exists. |
| d7 | E2E-only `require` in `pos/cart/index.tsx:193-198` | **No-go** | keep | Deliberate (`190c7d65a`): the literal env guard strips it from normal bundles, and Maestro reads `e2e-cart-add-timing`. |
| d8 | `--duration-*-duration` motion tokens | **No-go** | keep | A naming artefact. 17 of 19 `--duration-*` tokens are unread, so pruning three is not a rule. |
| d9 | `scripts/*.md` orphan notes (2 files) | **Go** | dead, safe | Nothing references them, and git keeps their history. |
| d10 | Gallery key `'v2-dialog'` | **No-go** | keep | Cosmetic. It would mean renaming 190 baseline PNGs. |
| d11 | `@wcpos/order-math` "No RxDB" vs type-imports of `@wcpos/database` | **Go, narrowed** | not dead | The runtime is pure. The coupling is type-only in 4 src files. Swap in the package's own structural input types and fence it. |
| e1 | Electron `util.ts` unused exports, `constants.ts`, `usb-query-model` side list, stale path comment | **Go** | dead, safe | One PR. The side list folds into the typed registry. |
| e2 | Three electron test files not in `pnpm test` | **No-go** | keep | They run in CI on purpose, as separate steps (`.github/workflows/test.yml:43,51-52`). |

## Corrections

1. **"On a released upgrade, steps 7–14 do nothing."** True in effect, but the steps do run. Every step is gated `null === $previous_schema || previous < N` (`Activator.php:249-283`). A 1.11.x site has latch `'5'` and a fresh install has `null`, so both run every step. They are no-ops because the till tables are created at full schema by `Owned_Table::create_table_if_missing()` (`Owned_Table.php:61-68`), and no legacy table exists. Observed:
   - every tag v1.10.0–v1.11.10 and `origin/1.11.x` ships `SCHEMA_VERSION '5'`;
   - every tag v2.0.0-beta.1–v2.0.8 ships `'14'`;
   - no tag ships 6–13;
   - `Register_Session_Store` schema has had every step-7–14 column and index since v2.0.0-beta.1;
   - Free v1.11.10 and Pro v1.11.12 create none of `wcpos_closures` / `wcpos_cash_movements` / `wcpos_registers`.
2. **Scope is larger than "Activator 374-1016".** The steps sit at `:249-283`. A post-latch recreation probe sits at `:325-362`. Runtime guards sit in four more places:
   - `Closures_Controller.php:212-217` (`is_folding()`);
   - `Register_Store.php:94,142-143,241,323-393`;
   - `Cash_Movement_Store.php:39-66,92-97,411-417`;
   - `Closure_Store.php:151,168-169,293-301,471-532,620-632`.

   `uninstall-functions.php:40-49` also lists the six legacy names.
3. **"Pro's one caller goes first."** It is one private helper, `Registers::fold_pending()` (`Registers.php:392-394`), with two call sites (`:53`, `:362-364`). Two Pro tests pin it: `Test_Registers.php:643` and `test_scoped_list_waits_for_free_fold`.
4. **Cart E2E `require`** (`cart/index.tsx:193-198`) is not dead and not a leak. Commit `190c7d65a` ("exclude cart timing tools from normal bundles") made it a literal `EXPO_PUBLIC_WCPOS_E2E` guard on purpose. `apps/main/.maestro/subflows/assert-cart-add-timing.yml:9` reads its testID.
5. **`@wcpos/database` `"./*"`** is not the fence it looks like:
   - Metro maps every `@wcpos/database/*` to `packages/database/src/*` before `exports` (`apps/main/metro.config.js:44-75`);
   - TS maps it via `paths` (`tsconfig.json:15-16`);
   - only Jest and Node read `exports`;
   - `@wcpos/core`, `@wcpos/hooks` and `@wcpos/utils` have the same `./*`.

   The 29 deep paths in use, for the record:
   - plugins: `plugins/wrapped-error-handler-storage` ×22, `plugins/rx-database-registry` ×6, `plugins` ×6, `plugins/reset-collection` ×2, `plugins/storage-timing-probe`
   - live-tab: `live-tab` ×20, `live-tab/live-tab.web` ×9
   - collections: `collections/schemas/closures` ×13, `collections/schemas/register-sessions` ×12, `collections/schemas/cash-movements` ×11, `collections` ×5, `collections/schemas/stores` ×3, `collections/schemas/tax-id` ×2, `collections/wp-credentials`, `collections/schemas/wp-credientials`, `collections/schemas/sites`
   - database files: `create-db` ×10, `clear-all-db` ×7, `clear-local-data-flag` ×3, `scope-database-files` ×2, `purge-legacy-db` ×2, `measure-storage-types` ×2, `database-names`
   - till anchor: `till-anchor` ×4, `till-anchor-key`
   - adapters: `adapters/storage/index.web` ×4, `adapters/default` ×3, `adapters/storage/storage-engines` ×2

   `subpath` is a test string, not an import.
6. **`query/src/index.ts:123-127` and `collection-map.ts`** are not dead (d3, d4 above).
7. **Electron test files** are wired on purpose. `ci-cache-guard` runs before install. The two version guards run only for the `next` lane (`test.yml:43-52`).
8. **`woocommerce_pos_request()` note** (`wcpos-functions.php:622-633`) says the alias is kept for "Stripe, Mollie, Mercado Pago and Windcave". All four stopped calling it in their 2.0.0 / 1.0.0 / v0.1.1 releases. The extensions that still call it in their latest releases are:
   - SumUp v2.0.0–v2.0.2: `includes/Gateway.php:287`
   - Square v1.0.0–v1.0.2: `includes/Gateway.php:215,673`
   - PayArc v1.0.0: `includes/Gateway.php:46`
9. **Pro updaters "upgrade path ruled 1.11 → 2.0 only".** The ruling (monorepo memory, Paul 2026-10-20) is verbatim: *"next hasn't been released, we don't need to worry about people updating on the next branch, only from 1.11.x to 2.0.0."* It is about `next` intermediates, not pre-1.11 sites. The updaters are live:
   - `update-1.7.5.php` migrates the `stores` post type to `wcpos_store`;
   - 1.8.11 and 1.8.14 dedupe postmeta;
   - 0.4 moves licence options;
   - 1.8.7 runs Free's 1.8.7 updater.
10. **`usb-query-model`** is stale because its companion landed (monorepo `packages/printer/src/ipc/channels.cts:117,158`). The fix is to add the typed entry to electron's registry, not just delete the side list.
11. **Motion tokens.** The three `-duration-duration` names come from the generator emitting every numeric export of `motion.ts`, here the `*_DURATION` constants (`generate-motion-tokens.mjs:33-35`, `motion.ts:37-41`). Only `--duration-panel-slide-out` and `--duration-crossfade` are read (`global.css:264,1520`). Inferred: nothing else reads the rest, since no class or `var()` use was found.

## Design

All Go items are deletions, so there is no new module. Two items change an interface:

- **a (fold removal).** The interface of `Activator::install_sync_schema()` becomes: "install the journal, digest, mutation and till tables at full schema; run the schema-3 and schema-6 repairs; latch 14; drop the 1.10 change-log tables". Callers stop knowing the fold states (`_folded` tables, `is_folding()`, "storage is migrating" 500s). Store reads stop probing `SHOW TABLES` while the latch is below 14. Alternative considered: keep `Legacy_Tables` and the read paths, and delete only the Activator folds. Rejected because a fold-less read path guards a state nothing can create any more.
- **e1 (usb-query-model).** The channel joins `IpcInvokeChannels` / `INVOKE_CHANNELS` (`src/ipc-channels.ts`), and main registers it through `handleIpc` (`src/main/ipc.ts:5`). The preload allowlist set is unchanged. Alternative considered: keep `PRELOAD_EXTRA_INVOKE_CHANNELS` as a standing mechanism for the next out-of-order channel. Rejected: one adapter, a hypothetical seam.
- **d11 (order-math).** Inside the package, the line-shape types become its own structural inputs from `src/types.ts` (`LineItemInput`, `FeeLineInput`, `ShippingLineInput`, `MetaDataInput`), replacing `import('@wcpos/database').OrderDocument[...]`. The assignability test (`types.assignability.test.ts`) keeps the devDependency.

## Slices

Lane is `main` for all. "Added" means added production lines.

### S1 · monorepo: dead files and duplicate key (slice 1)
- **Files** (all under `packages/` or `apps/` in the monorepo unless shown from the root):
  - `packages/query/package.json:37` (drop the first `@wcpos/order-math` key);
  - delete `packages/components/scripts/icons/rename.json`;
  - `apps/main/app/(app)/_layout.tsx:304-311` (delete the comment block);
  - delete `scripts/frikifunko-startup-memory-investigation.md` and `scripts/rxdb-premium-upstream-report-changelog-ordering.md`.
- **Added:** 0. Deleted about 265 lines (135 JSON, 8 TSX, 267 Markdown counted separately).
- **Tests:** none pin these. Prove the deletions by grep (zero readers) and by an unchanged `pnpm-lock.yaml` after `pnpm install --frozen-lockfile`. Typecheck `@wcpos/main` for the `_layout.tsx` edit.
- **Risk:** low. Not a money path.
- **Dependencies:** none.
- **Unchanged-behaviour evidence:** no runtime file changes except the removed JSX comment. The lockfile is byte-identical.
- **Note:** `next` still has the same comment block (`origin/next` `_layout.tsx:297-304`). Expect a trivial conflict in the main→next sync.

### S2 · Pro: dead guards and leftovers
- **Files:**
  - `includes/Init.php`: drop the `function_exists` wrap at `:107`; the `method_exists` arm at `:218`; the `class_exists` at `:232`; `init_integrations()` `:260-267` and its call `:56`.
  - `includes/API.php:27-41`: the V1 Stores guard and admin notice.
  - `includes/Payments/Refund_Processor.php:289-298,399-401`: the `effective_rows` guards; call it directly.
  - `includes/Store_Pricing.php:640-642,666`: the `Store_Scope` guards.
  - `includes/Admin/Stores/Edit_Store.php:36-44,131-142`: use `\WCPOS\WooCommercePOS\Admin::API_FETCH_METHOD_PARAM_HANDLE` directly and always depend on it.
  - `includes/Admin/Extension_Plugin_Links.php:43-45`.
  - `woocommerce-pos-pro.php:254-258,268`: the `User_Identity_Command` file guard.
  - `includes/Admin/Products/Single_Product.php:47-56`.
  - Delete `includes/updates/update-0.5.php` and its two table rows at `includes/Activator.php:235-236`.
  - Delete `packages/eslint/` (6 files).
  - Move `includes/Payments/Adapters/{Fake_Gateway_Registry,In_Memory_Idempotency_Store}.php` to `tests/includes/Payments/Doubles/` under the `WCPOS\WooCommercePOSPro\Tests\Payments\Doubles` namespace (autoload-dev already maps `tests/includes/`). Update the `use` lines in `Test_Refund_Processor.php` and `Test_Refund_Processor_HPOS.php`.
- **Added:** about 5. Deleted about 120 (plus 195 moved to tests).
- **Tests deleted:**
  - `Test_Edit_Store_Api_Fetch_Method_Param::test_store_edit_bundle_still_enqueues_without_shim_on_older_free` (`:97`) and `::test_handle_matches_free_shim_constant` (`:60`);
  - the skip guard at `Test_Refund_Processor.php:1348-1350`.
- **Tests kept as the pins:** `Test_Init.php` order-services test, `Test_Refund_Processor*`, `Test_Edit_Store_Api_Fetch_Method_Param::test_store_edit_bundle_depends_on_shim_when_free_registers_it`, `Test_Bootstrap_Parity.php`.
- **Risk:** low. Money path: **yes** for `Refund_Processor` (refund allocation), but only an unreachable `else` arm is removed.
- **Dependencies:** none. Pro CI runs against Free main, which has every symbol (Observed: `wcpos-functions.php:236`, `Init.php:565`, `Request_Lane.php:34`, `Ledger.php:2213`, `Store_Scope.php:179`, `Admin.php:41`, `Services/Extensions.php:17`, `CLI/User_Identity_Command.php`).
- **Unchanged-behaviour evidence:** each removed branch is reachable only when a Free symbol is missing, and the release workflows bundle the same-version Free tag.

### S3 · electron: unused exports and the side channel list
- **Files:**
  - `src/main/util.ts`: drop `isLinux`, `getFileExtension` and the unused `ROOT, SCHEME` import.
  - Delete `src/main/constants.ts`; `util.ts` is its only importer.
  - `src/ipc-channels.ts`: add `'usb-query-model': { req: { device: string }; res: string | null }` and the `INVOKE_CHANNELS` entry; fix the comment at `:213` (`apps/electron/src/main/rxdb-storage.ts` → `src/main/rxdb-storage.ts`).
  - `src/main/usb-printer.ts:171-175`: switch to `handleIpc('usb-query-model', …)` and drop the stale comment.
  - Delete `src/preload-channels.ts`, and its uses at `src/preload.ts:10,114` and `src/preload.test.ts:9,406`.
- **Added:** about 5. Deleted about 30.
- **Tests:** `src/preload.test.ts` allowlist test (exposed set unchanged) and `src/main/usb-printer.test.ts`. The packaged smoke `scripts/smoke-packaged-app.mjs` proves the two IPC registries agree.
- **Risk:** low. Not a money path.
- **Dependencies:** none (monorepo #1884 already on main).
- **Unchanged-behaviour evidence:** `[...INVOKE_CHANNELS]` after the change equals `[...INVOKE_CHANNELS, ...PRELOAD_EXTRA_INVOKE_CHANNELS]` before it.

### S4a / S4b / S4c · SumUp, Square, PayArc: stop calling the deprecated alias
- **Files:**
  - SumUp `includes/Gateway.php:287`, test stub `tests/regression/gateway-availability.php:18`;
  - Square `includes/Gateway.php:215,673`, stub `tests/stubs/wordpress.php:84`;
  - PayArc `includes/Gateway.php:46`, stub `tests/regression/support/gateway-availability-cases.php:20`.
- **Change:** `woocommerce_pos_request` → `wcpos_request` (present since Free 1.10.0).
- **Added:** about 3 each.
- **Tests:** each repo's gateway-availability regression, with the stub renamed.
- **Risk:** low. Money path: **adjacent**, because it decides whether the terminal gateway is offered at POS checkout.
- **Dependencies:** none.
- **Evidence:** `wcpos_request()` is the alias's whole body (`wcpos-functions.php:630-632`).

### S5 · Free: correct the alias note
- **Files:** `includes/wcpos-functions.php:613-627`. The docblock names SumUp, Square and PayArc, with the S4 PR numbers. Removal stays "2.2 at the earliest, once those releases have been out for a minor".
- **Added:** about 3 (comment only). Risk: none.
- **Dependencies:** none. Merge after the S4 PRs are opened, so it can cite them.

### S6 · monorepo: order-math type fence (Go, narrowed)
- **Files:**
  - `packages/order-math/src/internal/lines/pos-data.ts:5-7`, `cart-line.ts:66-70`, `settle.ts:32`, `retax-line.ts:12`: alias the package's own `*Input` types;
  - `packages/order-math/eslint.config.mjs`: ban `@wcpos/database` in `src/**` except `*.test.ts`, covering the inline `import('…')` type form too (`no-restricted-syntax` on `TSImportType`).
- **Added:** about 20.
- **Tests:** `pnpm --filter @wcpos/order-math typecheck`, lint, and its jest suite (`--maxWorkers=2`). Test first: the new lint rule must fail on the current src before the swap.
- **Risk:** low. Money path: **yes** (order math), but the change is type-only, so the emitted JS must be byte-identical.
- **Stop condition:** if a structural type lacks a field the helpers read, stop and report. Do not widen the types.
- **Dependencies:** none.

### S7 · Pro: remove the wait for Free's register fold (owner's word)
- **Files:** `includes/Registers.php:11` (use), `:53` (`&& ! self::fold_pending()`), `:353-364` (docblock throw line and guard), `:391-394` (helper).
- **Added:** 0.
- **Tests deleted:** `Test_Registers::test_upgrade_withholds_the_version_until_the_legacy_table_is_folded` (`:643`) and `::test_scoped_list_waits_for_free_fold`.
- **Pins kept:** the other `Test_Registers` seeding and backfill tests (`:196-199` `db_upgrade('1.10.0','2.0.0')`).
- **Risk:** low. Not a money path.
- **Dependencies:** none, but it **must merge before S8 and S9** (see ordering).

### S8 · Free: delete schema steps 7–14 and the folds (owner's word)
- **Files:**
  - `includes/Activator.php`: delete `:21-22,24-25` (uses), `:249-283` (steps 7–14), `:325-362` (post-latch probe), and `:374-1019` (`upgrade_business_days`, the three folds and their helpers, `add_column_if_missing`, `add_index_if_missing`, `legacy_table_exists`, `query_failed`).
  - Keep: `install_till_tables()`, the health check, schema 3 and 6, the latch write and the `:364-371` change-log drop.
- **Added:** about 2. Deleted about 720.
- **Test first:** add `Test_Sync_Install::test_schema_five_install_upgrades_to_fourteen_with_full_till_tables`. Arrange a 1.11.10 shape (latch `'5'`, journal / digest / mutation tables, no till tables). Assert latch `'14'`, then the session and fiscal tables with every column and index from `schema_sql`. It must pass **before and after** the deletion.
- **Tests deleted (40):**
  - `Test_Activator`: 38. All `test_closure_fold_*`, `test_movement_fold_*`, `test_register_fold_*`, `test_schema_thirteen_upgrade_adds_the_carry_columns`, `test_activation_and_upgrade_install_session_table_without_movement_table`, plus the fixtures `arrange_schema_nine_with_legacy_closures`, `arrange_schema_ten_with_legacy_movements`, `arrange_schema_eleven_with_legacy_registers` and their teardown helpers.
  - `Test_Closure_Store`: `test_business_day_upgrade_adds_columns_and_preserves_stamps`, `test_approval_schema_upgrade_adds_columns_once`.
- **Tests kept as pins:** `Test_Sync_Install` (fresh install, schema 3, schema 6 from `'5'`, unhealthy-latch, change-log drop), `Test_Activator::test_fresh_session_schema_carries_closure_columns_and_indexes`, `::test_fresh_session_schema_carries_movements_column`.
- **Risk:** low for released sites. Money path: **yes**, because it touches the upgrade path that installs the till and fiscal tables.
- **Dependencies:** S7 merged on Pro main. Otherwise Pro CI against Free main fails: the S7 tests create a legacy table that nothing folds.
- **Conflict note:** `origin/next` changes `Test_Activator.php` by +265 lines, in the role-caps area. Expect a manual merge in the main→next sync.

### S9 · Free: delete the legacy read paths and `Legacy_Tables` (owner's word)
- **Files:**
  - delete `includes/Services/Legacy_Tables.php`;
  - `Closure_Store.php`: `LEGACY_TABLE` `:20-21`, `with_legacy` / `legacy_row` / `migrating_tables` / `is_folding` `:471-532`, call sites `:151,168-169,293-301`, create guard `:620-632`;
  - `Cash_Movement_Store.php`: `:21-25`, the legacy merge in `list()` `:51-64`, create guard `:92-97`, `:411-417`;
  - `Register_Store.php`: `:15-16`, `:94,241` guard calls, `:142-143`, `row()` / `rows()` legacy arms `:323-346`, `:348-393`;
  - `API/V2/Closures_Controller.php:212-217`;
  - `uninstall-functions.php:40-49` (six legacy names) and the matching `Test_Uninstall.php:41` constant.
- **Added:** about 3. Deleted about 270.
- **Tests deleted (10):**
  - `Test_Closure_Store`: `test_legacy_closure_is_read_only_while_the_fold_is_pending`, `test_create_refuses_while_folded_table_exists_or_probe_fails`, `test_folded_closure_is_read_while_recreated_legacy_table_is_empty`, `test_latest_for_registers_while_fold_is_pending_returns_newer_legacy_closure`, `test_last_while_fold_is_pending_applies_date_filters_to_legacy_closure`;
  - `Test_Cash_Movement_Store`: `test_list_mid_fold_merges_legacy_rows_without_duplicates`, `test_list_mid_fold_legacy_void_stamp_wins_over_folded_target`;
  - `Test_Register_Store`: `test_pending_register_fold_reads_the_legacy_table_mints_nothing_and_refuses_writes`;
  - `Test_Closures_Controller`: `test_closure_last_while_fold_is_pending_returns_newer_legacy_closure_in_reach`;
  - `Test_Activator`: `test_movement_create_while_legacy_table_exists_refuses`.
- **Pins:** the remaining Closure / Cash_Movement / Register store and controller suites.
- **Risk:** low. Money path: **yes**, because closures and cash movements are till money. On released sites, every removed branch runs only when `Legacy_Tables::pending()` returns non-empty, and that can't happen once the latch is 14 or with no legacy table.
- **Dependencies:** S7 on Pro main (Pro calls `Legacy_Tables`; without S7 a Pro build that bundles Free with S9 hits a class-not-found fatal) and S8.

**Totals:** 11 PRs, about 50 added production lines, about 1,300 production lines deleted (excluding the 267 Markdown lines), 52 tests deleted (50 Free, 2 Pro), 1 test added.

**Behaviour changes for S7–S9:**
- A site holding a latch of 6–13, or any `wcpos_closures` / `wcpos_cash_movements` / `wcpos_registers` (incl. `_folded`) table, is no longer folded. Its legacy rows are ignored, and a session table missing step 8/9/13/14 columns would fail SQL. It needs a fresh install. Only a dev build of `next` can be in this state.
- During a 1.11→2.0 upgrade, before the latch reaches 14, store reads no longer run two `SHOW TABLES` probes each. They can no longer throw "storage probe failed" on a DB error.
- Uninstall no longer drops the six legacy table names.

## Cross-repo ordering

1. Independent, any order: S1, S2 (Pro), S3 (electron), S4a/b/c (extensions), S6. S5 follows the S4 PRs being opened.
2. **S7 (Pro) → S8 (Free) → S9 (Free).**
   - If S8 lands first, Pro's two fold tests fail on Pro CI, which runs against Free main (`tests-php.yml`, "test against free plugin main").
   - If S9 lands in a Free tag while Pro's same-version tag lacks S7, Pro fatals with `Legacy_Tables` not found. That happens on every scoped register list (`Registers.php:53`) and on activation/upgrade backfill (`:362`), because Pro vX bundles Free tag vX.
3. S7–S9 ship in one release train, because Free and Pro tag together.

## Implementer brief: slice 1

> **Goal.** Delete four dead artefacts and one duplicate JSON key in wcpos/monorepo. No behaviour change. Lane `main`.
>
> **Setup.**
> - Main clone: `/Users/kilbot/Projects/monorepo-v2` (GitHub `wcpos/monorepo`).
> - `git -C /Users/kilbot/Projects/monorepo-v2 fetch origin`, then create a worktree from `origin/main` at `/Users/kilbot/Projects/monorepo-v2-worktrees/chore-dead-files` on branch `chore/delete-dead-files`.
> - Never check out a branch in the main clone.
>
> **Exact changes (nothing else):**
> 1. `packages/query/package.json`: the `dependencies` object lists `"@wcpos/order-math": "workspace:*"` twice (lines 37 and 42). Delete the first occurrence (line 37, above `@date-fns/tz`) and keep the alphabetical one.
> 2. Delete `packages/components/scripts/icons/rename.json`. First prove it has no reader: `git grep -n "rename.json"` must print nothing outside the file itself. If it prints a reader, stop and report.
> 3. `apps/main/app/(app)/_layout.tsx`: delete the JSX comment block `{/* <Stack.Screen name="(modals)/login" … /> */}` (lines 304–311 on origin/main 42d02259). First prove `apps/main/app/(app)/(modals)/` has no `login` route (`ls`). Touch no other line.
> 4. Delete `scripts/frikifunko-startup-memory-investigation.md` and `scripts/rxdb-premium-upstream-report-changelog-ordering.md`. First prove that `git grep -n "frikifunko-startup-memory-investigation\|rxdb-premium-upstream-report-changelog-ordering"` prints nothing.
>
> **Do not touch:**
> - `packages/core/src/screens/main/pos/cart/index.tsx` (its E2E `require` is deliberate);
> - `packages/query/src/index.ts`, `packages/query/src/collection-map.ts`;
> - `packages/database/package.json` exports;
> - `scripts/generate-motion-tokens.mjs`, `apps/main/global.css`;
> - the gallery registry and baselines.
>
> **Validation, in order:**
> - `pnpm install --frozen-lockfile` must succeed. Afterwards `git diff --stat pnpm-lock.yaml` must be empty. Use the `install` skill's rules before running it.
> - `pnpm --filter @wcpos/main typecheck` (or `pnpm exec tsc --noEmit -p apps/main`).
> - `pnpm --filter @wcpos/query typecheck`.
> - Lint the edited TSX file.
> - No jest run is needed. If you run any, pass `--maxWorkers=2` and run one suite at a time.
>
> **Budget:** 0 added production lines; ceiling 20. If any other file must change to make validation pass, stop and report instead.
>
> **Done when:**
> - one commit, `chore: delete dead files and a duplicate dependency key`;
> - pushed, with a ready-for-review PR against `main`;
> - the PR body lists each deletion with its zero-reader evidence (the grep commands and their empty output) and the empty lockfile diff;
> - CI green.
>
> Expect a trivial conflict on `_layout.tsx` in the next main→next sync, because `next` carries the same comment; say so in the PR body.

## Open questions for the project manager

1. **The owner's word for S7–S9 (one question to Paul).** "Every released Free since 1.10.0 is at sync schema 5 or 14; schemas 6–13 and the closures, movements and registers tables existed only in dev builds of `next`. May we delete the schema 7–14 upgrade steps, the three table folds, the legacy read paths in the closure, movement and register stores, `Legacy_Tables`, and Pro's wait for the register fold (about 1,000 lines and 52 tests)? A dev site still below schema 14 would need a fresh install."
   - A: yes, all three PRs. **Pick.**
   - B: delete only the Activator folds (S7 + S8) and keep the read paths. Rejected: the read paths then guard a state nothing creates.
   - C: no.
2. **Pro updaters older than 1.8.14 (b6).** Only ask this if you want the code gone. "Do we still support a site jumping straight from Pro older than 1.8.14 to 2.0? `update-1.7.5.php` moves the `stores` post type to `wcpos_store`, so deleting it would drop that site's stores."
   - A: keep them. **Pick.**
   - B: delete them and say 2.0 needs 1.11 first.
