# Electron seam: mirrored files, IPC declaration, choosers, translation pin

Checkouts read: electron `origin/main` ba22ac4 (2026-12-04), monorepo `origin/main` 42d02259b. Electron's `.monorepo-ref` is `v2.0.2`; every monorepo file named below is byte-identical between `v2.0.2` and 42d02259b (Observed, `git diff --stat v2.0.2 HEAD`). All slices: repo **wcpos/electron**, lane **`main`**. No slice touches the monorepo. No slice is a money path.

## Verdicts

| Candidate | Verdict | Reason |
|---|---|---|
| (a) Mirror manifest | **Go** | 7 mirrored artifacts, 2 checked. pii-redact drifted (live defect). One port is missing outright (rxdb-premium open-write-count). |
| (a') rxdb `EVENT_BULK_CACHE` hunk | **No-go** (deliberately different) | Electron main runs RxDB storage only. The cache lives in rx-collection/rx-database code that main never loads. |
| (a'') rxdb-premium open-write-count patch | **Go, defect** | Electron already has the queue patch, which the monorepo's header names as the condition where `close()` hangs after a failed write. Electron main uses that storage. |
| (b) One declaration per IPC channel | **Go, narrowed** | Main's registration becomes a total typed map over the existing `INVOKE_CHANNELS`/`SEND_CHANNELS`. No shared `defineChannel` table with the preload. Payload checks and sender policy stay inside the handlers. |
| (b') Stale `usb-query-model` side list | **Go** (quick win) | Its own removal condition (monorepo#1884) is met in the pinned `v2.0.2`. |
| (c) Side-effect imports into `bootPlan` | **Go, narrowed: folded into (b)** | Only the IPC-only imports go. `image-cache` and `telemetry-consent` must stay import-time. `bootPlan` runs after `whenReady`, so it cannot host either. |
| (c') One shared Electron fake for 35 tests | **No-go** | Each fake has a different shape. (b) removes the one reason several of them stub `electron` at all (`ipcMain`). |
| (d) Translation pin to a data file | **Go** | The monorepo already did exactly this (#3430, `translation-version.json` + `jq`). The bot's `sed` also rewrites a comment. |
| (e) One chooser module | **Go, defect** | Three choosers share one pending-callback state machine. Bluetooth lacks the frame/opener/navigation rules that #587 gave serial and HID. |

## Corrections

1. **The pii-redact drift is wider than "%2540 and nbsp".** Electron lacks all of monorepo #3620 (23ca18945): `%2540`, ` `/` ` separators, *and* `maskPhoneRun`. That last one covers phones beside a date (`2026-11-16 612 345 678`) and spaced runs over 15 digits (`redact.ts:83-99` vs electron `pii-redact.ts:8-27`). Observed. Also, electron's file is not a copy of one file. It ports `redact.ts` (patterns) plus a subset of `sentry-core.ts:119-180` (query decode and value walk). The walk differs deliberately: no `orUnscrubbable`/symbol/function cases, because electron drops the whole event on throw (`sentry-filters.ts:70-93`). An exact-match check therefore needs the patterns split into their own file. Observed.
2. **`patches/rxdb@17.6.0.patch` lacking the EVENT_BULK_CACHE hunk is deliberate, not drift.** 422b1a3 imported "the monorepo's file, sqlite hunks only". In rxdb 17.6.0 dist, `EVENT_BULK_CACHE`/`rxChangeEventBulkToRxChangeEvents` appear only in `rx-change-event.js`, `rx-collection.js` and `rx-database.js`. Electron main imports only `exposeRxStorageRemote` + `getRxStorageSQLite` (`src/main/rxdb-storage.ts:4-6`). Observed (grep of `/Users/kilbot/Projects/monorepo-v2/node_modules/rxdb` 17.6.0).
3. **The open-write-count "effect inferred" can be firmed up.** The monorepo script header (`scripts/patch-rxdb-premium-open-write-count.mjs:1-9`) says the leak is unmasked once the queue patch keeps the queue alive. Electron carries that queue patch (`patches/rxdb@17.6.0.patch:1-33`) and not the count patch. So electron is in the exact state the monorepo test reproduces ("count stuck at 1, close() pending", 991f84006). Inferred for electron, not reproduced there.
4. **"Eight hand copies"**: I count 7 mirrored artifacts, plus 1 port that is missing rather than drifted. `ipc-channels.ts` is not a copy. Its header (`src/ipc-channels.ts:1-9`) says nothing is shared on purpose. Only its channel *names* must cover the renderer's. Observed.
5. **`src/index.ts:27-38` are not all IPC registrations.** `image-cache` calls electron-serve `serve()` at import (`image-cache.ts:51-58`). That queues into the single pre-ready `registerSchemesAsPrivileged`, and its order after the window import matters. `telemetry-consent` turns Sentry on at import (`telemetry-consent.ts:65-67`). `bootPlan` runs after `await deps.whenReady()` (`boot.ts` `boot()`), so moving these into it would break scheme registration. Observed.
6. **The packaged smoke does not prove the renderer side of most channels.** Its static scan matches only literal `ipcRenderer.invoke('…')` (`scripts/smoke-packaged-app.mjs:123`). The last macOS Publish run (run 44973629308, 2026-11-22) logged `renderer invokes [http-request, auth:prompt, clearData:request]`. That is 3 of 13 channels. Printer, novu and storage calls go through `ipc.invoke`/`getIpc().invoke` and are invisible to it. Observed. Its two "skipping the static cross-check" branches (`:103`, `:109`) also fail open.
7. **The handler count is right**: 22 = 8 `handleIpc` + 6 raw `ipcMain.handle` + 8 `ipcMain.on`, plus the dynamic rxdb channel (`rxdb-storage.ts:41`). Registration times are a fourth axis: import-time, a top-level call (`registerNovuBridge()`, `index.ts:40`), a boot phase after window creation (`auth:prompt`, `boot.ts:177`), and per window (the three chooser replies). Observed.
8. **Translation churn**: `src/main/translations/index.ts` has 110 commits, 87 by bots (55 github-actions, 32 translations-ci). Observed. The `sed` (`update-translations.yml:35`) also rewrites the version quoted in the comment at `index.ts:23`. Observed.

## Design

### (a) Mirror manifest

**Module:** `scripts/check-monorepo-drift.mjs`. It replaces the 40-line bash script. Its interface is one exported table plus `checkMirrors(fetchMonorepoFile, readLocal) → string[]` (problems). The CLI wraps it with `gh api …contents/<path>?ref=<.monorepo-ref>` (the same fetch as today) and exits 1 on any problem. It is a drift check only. Nothing is shared at runtime, which respects 102d0d9.

```js
// relation: 'exact' | 'json-equal' | 'lines-subset' | 'patch-files-subset' | 'channel-names-subset' | 'dep-equal' | 'different'
export const MIRRORS = [
  { local: 'scripts/patch-rxdb-premium-sqlite-query-translation.mjs', relation: 'exact' },
  { local: 'scripts/rxdb-premium-sqlite-query-translation.test.mjs', relation: 'exact' },
  { local: 'scripts/patch-rxdb-premium-open-write-count.mjs', relation: 'exact' },          // slice 2
  { local: 'scripts/rxdb-premium-open-write-count.test.mjs', relation: 'exact' },           // slice 2
  { local: 'src/main/redact.ts', monorepo: 'packages/utils/src/logger/redact.ts', relation: 'exact' }, // slice 1
  { local: 'src/main/device-key.ts', monorepo: 'packages/printer/src/transport/device-key.ts', relation: 'lines-subset' },
  { local: 'src/main/translations/locales.json', monorepo: 'packages/core/src/hooks/use-locale/locales.json', relation: 'json-equal' },
  { local: 'patches/rxdb@17.6.0.patch', relation: 'patch-files-subset', why: 'main runs storage only (422b1a3)' },
  { local: 'src/ipc-channels.ts', monorepo: 'packages/printer/src/ipc/channels.cts', relation: 'channel-names-subset' },
  { local: 'package.json#dependencies.rxdb', monorepo: 'package.json#devDependencies.rxdb', relation: 'dep-equal' },
  { local: 'package.json#dependencies.rxdb-premium', monorepo: 'package.json#devDependencies.rxdb-premium', relation: 'dep-equal' },
  { local: 'src/main/pii-redact.ts', monorepo: 'packages/utils/src/logger/sentry-core.ts', relation: 'different',
    why: 'subset of the walkers; electron drops a throwing event whole (sentry-filters.ts)' },
];
```

What each relation checks, and its state today:

- **exact**: sha256 equal.
- **json-equal**: equal after `JSON.parse`. locales.json differs only in Prettier wrapping, 58 lines (Observed).
- **lines-subset**: the local lines are an ordered subsequence of the monorepo's, i.e. the diff has no `<` lines. device-key.ts passes this today (Observed `diff`).
- **patch-files-subset**: every `diff --git` block in the local patch equals the monorepo's block for the same file.
- **channel-names-subset**: each of the monorepo's `INVOKE_/SEND_/ON_CHANNELS` literal arrays is contained in electron's, and `RXDB_IPC_CHANNEL_PREFIX` is equal. It passes today only if `preload-channels.ts` is folded first (slice 3).
- **different**: inventory only, with a mandatory `why`.

Callers stop knowing: which comparison applies to which file. That knowledge now lives in the one table. **Rejected alternative:** keep bash and add a `kind` column. Rejected because a subset-of-names parse and a JSON compare in bash are untestable text-munging, while the repo's script pattern is `.mjs` + `node --test`.

### (b) IPC declaration (narrowed)

The preload already derives its allowlist from `INVOKE_CHANNELS`/`SEND_CHANNELS`/`ON_CHANNELS` in `src/ipc-channels.ts`. The missing direction is main's registration, which today is proven only by a regex over source (`preload.test.ts:378-415`). **Deepened module:** `src/main/ipc-handlers.ts`, a total map typed over the channel arrays. Handler modules export their handler instead of registering at import.

```ts
type InvokeChannel = (typeof INVOKE_CHANNELS)[number];
type SendChannel = (typeof SEND_CHANNELS)[number];
export type InvokeHandler<C extends InvokeChannel> =
  (event: IpcMainInvokeEvent, req: IpcInvokeChannels[C]['req']) => Promise<IpcInvokeChannels[C]['res']> | IpcInvokeChannels[C]['res'];
export type SendListener<C extends SendChannel> = (event: IpcMainEvent, payload: IpcSendChannels[C]) => void;
/** Registered per BrowserWindow by the device chooser (bluetooth/serial/hid replies). */
export const PER_WINDOW = 'per-window' as const;
const INVOKE: { [C in InvokeChannel]: InvokeHandler<C> } = { 'print-raw-tcp': printRawTcp, /* …14 */ };
const SEND: { [C in SendChannel]: SendListener<C> | typeof PER_WINDOW } = { clearData: onClearData, /* … */ 'bluetooth-device-selected': PER_WINDOW };
export function registerIpcHandlers(ipc: Pick<IpcMain, 'handle' | 'on'>): void;
```

**Invariant gained:** the compiler refuses an allowlisted channel with no handler, and refuses a handler for a channel the preload does not allow (excess-property check). That is the 1.10.1 class of failure. The interface is now the test surface: one test passes a recording `ipc` and asserts the recorded sets equal the arrays. **What moves:** `handleIpc` (`src/main/ipc.ts`) is deleted, because the table subsumes it. IPC-only side-effect imports leave `index.ts` and become one `registerIpcHandlers(ipcMain)` call at the same point in module load, so timing is unchanged. `auth:prompt` moves from the `auth-handler` boot phase to that call. This is a **timing change**: it registers earlier, before any window exists, which is strictly safer. The `auth-handler` phase and `BootDeps.initAuthHandler` go. `registerNovuBridge()` folds in. **What stays:** payload validation and sender checks stay in each handler. Each is one adapter per channel, so a declared validator/sender field has no leverage. A uniform sender policy would be a behaviour change with no observed defect: the preload loads only in the main window's main frame (`window.ts:45-48`). `INVOKE_CHANNELS` stays a top-level literal array, because the packaged smoke parses it (`smoke-packaged-app.mjs:107`). **Rejected alternative:** one `defineChannel({name, kind, validate, sender, handler})` list read by both preload and main. The preload is a sandboxed bundle that cannot resolve main-process modules or node builtins (`preload.ts:26-28`, 45176cb), and the smoke needs the literal array.

### (e) Device chooser

**Module:** `src/main/device-chooser.ts`. It owns the state machine now written three times (`bluetooth-select.ts:14-44`, `device-select.ts:95-160`, `:163-235`). That machine is: one pending callback; the opener frame; the reply must come from this window's trusted main frame *and* the opener frame; cancel on a cross-document main-frame navigation; cleanup on `closed`.

```ts
export interface ChooserSpec<Item> {
  window: BrowserWindow;
  listChannel: 'bluetooth-devices' | 'serial-ports' | 'hid-devices';
  replyChannel: 'bluetooth-device-selected' | 'serial-port-selected' | 'hid-device-selected';
  toListItem(item: Item): { id: string; name: string };
  answer(callback: (id?: string) => void, id: string): void; // hid: no-arg cancel; bt/serial: ''
  label: string;
}
export interface Chooser<Item> { open(callback: (id?: string) => void, items: Item[]): void; update(items: Item[]): void; isOpen(): boolean; }
export function createChooser<Item>(spec: ChooserSpec<Item>): Chooser<Item>;
export function isTrustedMainFrame(window: BrowserWindow, frame: unknown): boolean;
```

The event wiring stays per device: the webContents vs session event, HID's owner lookup, and serial/HID hot-plug. Three adapters make this a real seam. **Rejected alternative:** one `registerDeviceChoosers(window)` with a device-kind switch. It only re-hosts the differences, and the duplicated part is the state machine.

### (d) Translation pin

Add `src/main/translations/translation-version.json` (`{ "version": "2026.12.0" }`), imported the way `locales.json` already is (`index.ts:5`, `resolveJsonModule`). The workflow writes it with `jq --tab`, copying the monorepo's `update-translations.yml:23-31` precedent. `ROLLING_TRANSLATION_REF` and its cache logic stay, because the next lane is re-cut at GA. Only the `sed`-avoidance naming comment (`index.ts:19-25`) is rewritten.

## Slices

All slices: wcpos/electron, lane `main`. Money path: none. The verification bar for preload-touching slices (3, 6, 7) is the packaged smoke run locally on macOS: `pnpm run package && pnpm run test:smoke-packaged out` with the renderer imported from a `build:electron` export of monorepo `v2.0.2` (`pnpm renderer:import <dir>`). The log must show `all permitted by the preload` and `SMOKE-COMPLETE`, and must not show `skipping`. PR CI does not package (`test.yml`). Publish does, but a feature-branch dispatch would create a release-lane draft, so do not dispatch it.

**1. pii-redact level with the app, under the drift check (defect).** Files: new `src/main/redact.ts` (byte copy of monorepo `packages/utils/src/logger/redact.ts@v2.0.2`), `src/main/pii-redact.ts`, `src/main/pii-redact.test.ts`, `scripts/check-monorepo-drift.sh` (+1 pair). Change: `pii-redact.ts` deletes its own patterns and `redactPersonalData`, then re-exports `redactPersonalData` from `./redact`. The walkers stay. ~160 added (the copy ~155). Tests first: the #3620 vectors in `pii-redact.test.ts` MASKS/PRESERVES, plus one `maskPersonalDataInEvent` `%2540` case. All fail today. `sentry-hygiene.test.ts` pins the event path. Nothing deleted. Risk low. Deps: none. Reviewer check: the existing MASKS/PRESERVES stay green; `cmp src/main/redact.ts <monorepo file>` succeeds; Monorepo Drift job green.

**2. Port the rxdb-premium open-write-count patch (defect, storage path).** Files: copy `scripts/patch-rxdb-premium-open-write-count.mjs` and `scripts/rxdb-premium-open-write-count.test.mjs` from `v2.0.2`. In `package.json`, append the patch to `postinstall` and `patch:premium` and add `test:open-write-count`. Add 2 pairs to the drift script. ~75 added (70 is a byte copy). Test plan: the copied test has a behavioural case against pristine premium ("count stuck at 1, close() pending") that must fail before the script runs and pass after. `test:rxdb-storage` and `test:sqlite-query-translation` pin the rest. Risk medium: it patches the storage dist. CI's install needs the licence key, which it has. Deps: none. Reviewer check: the patcher logs `esm: patched, cjs: patched`, and both copies are byte-equal to the monorepo.

**3. Fold `usb-query-model` into the typed registry; make the smoke static check fail closed.** Files: `src/ipc-channels.ts` (typed entry + `INVOKE_CHANNELS`), delete `src/preload-channels.ts`, `src/preload.ts:10,114`, `src/main/usb-printer.ts:170-174` (use `handleIpc`, drop the stale comment), `src/preload.test.ts`, `scripts/smoke-packaged-app.mjs:103,109` (`fail` instead of skipping), `scripts/smoke-packaged-app.test.mjs`. ~10 added, ~15 removed. The allowlist set is unchanged at 14 names. Test plan: `preload.test.ts` still invokes the channel; `usb-printer.test.ts`; the smoke unit test gets new fail-closed cases. Risk low to medium (preload). Verify with the packaged smoke, plus `grep -o 'INVOKE_CHANNELS=\[[^]]*\]'` on the packaged `preload.js` listing `usb-query-model`. Deps: none.

**4. Mirror manifest (node rewrite).** Files: new `scripts/check-monorepo-drift.mjs` + `scripts/check-monorepo-drift.test.mjs`, delete `scripts/check-monorepo-drift.sh`, `.github/workflows/monorepo-drift.yml` (one `run:` line), `package.json` (`test:monorepo-drift`). ~180 added, 40 removed. Test plan: unit tests per relation against in-memory fixtures (an injected fetch), one pass and one fail each. The live run must be green at `v2.0.2`. Risk low (CI only). Deps: slices 1-3, so the table starts green.

**5. Translation pin to a data file.** Files: new `src/main/translations/translation-version.json`, `src/main/translations/index.ts:19-25`, `.github/workflows/update-translations.yml:35,52`. ~12 added. Test plan: `translations/index.test.ts` gains one assertion that the fetched URL carries the JSON's version (`fetchCalls`). Risk low. Deps: none, but close any open bot PR first: once `index.ts` changes, that PR conflicts. The next `translation-release` dispatch runs the new workflow from `main`. Reviewer check: run the workflow's `jq` line on a copy and confirm only the JSON changes.

**6. IPC handler table, invoke channels.** Files: new `src/main/ipc-handlers.ts`, delete `src/main/ipc.ts`. Export the handler instead of registering it in `print-raw-tcp.ts`, `print-epos-http.ts`, `printer-discovery.ts`, `usb-printer.ts` (3), `serial-printer.ts` (2), `novu.ts`, `http-bridge.ts`, `storage-measure.ts`, `purge-legacy-databases.ts`, `auth-handler.ts`, `clear-data.ts` (`clearData:request` only). Also `src/index.ts` (drop the IPC-only imports, call `registerIpcHandlers(ipcMain)`; keep `image-cache` and import order) and `src/main/boot.ts` (drop the `auth-handler` phase and dep). ~110 added, ~60 removed. Test plan: new `ipc-handlers.test.ts` passes a recording `ipc` and asserts registered invoke == `INVOKE_CHANNELS`. Per-module tests import the exported handler, and their `electron` fakes drop `ipcMain` (test churn only). `boot.test.ts` loses its `auth-handler` ordering assertions (`:64,102,116,150,163`), because that ordering no longer exists. Deleted: the invoke half of the regex scan (`preload.test.ts:378-410`). Risk medium (every request path, including `http-request`). Verify with the packaged smoke. Deps: 3.

**7. IPC handler table, send channels.** Files: `ipc-handlers.ts` (`SEND` map with `PER_WINDOW` for the 3 chooser replies), `print-external-url.ts`, `open-external-url.ts`, `telemetry-consent.ts` (listener only; the import-time `enableSentry` stays), `window.ts:130`, `clear-data.ts:81`, `src/index.ts`. ~60 added. Test plan: `ipc-handlers.test.ts` asserts registered send == `SEND_CHANNELS` minus `PER_WINDOW`. `bluetooth-select.test.ts` and `device-select.test.ts` pin the per-window ones. Deleted: the rest of the regex scan (`preload.test.ts:411-420`). Risk medium (clear-data, print). Verify with the packaged smoke, plus a manual print and Clear Data in the packaged app. Deps: 6.

**8. Extract the chooser state machine (behaviour-preserving).** Files: new `src/main/device-chooser.ts` + `device-chooser.test.ts`, `src/main/device-select.ts`. ~110 added, ~90 removed. Test plan: `device-select.test.ts` (448 lines) must stay green before the move. Then its state-machine cases (single pending callback, stale reply, opener-frame mismatch, navigation cancel, closed cleanup) move to `device-chooser.test.ts` and leave `device-select.test.ts`, which keeps the wiring cases (session events, owner lookup, permission handlers). Risk medium (scanners). Deps: none.

**9. Bluetooth onto the chooser (defect).** Defect: the Bluetooth chooser accepts a reply from any frame of the window and outlives a main-frame navigation. It also answers `select-bluetooth-device` while the main frame is off the app origin. #587 closed all three for serial/HID. Files: `src/main/bluetooth-select.ts`, `bluetooth-select.test.ts`. ~25 added, ~30 removed. Tests first in `bluetooth-select.test.ts`, all failing today: (i) a reply whose `senderFrame` is not the trusted main frame is ignored; (ii) a cross-document main-frame navigation cancels the pending chooser with `''`; (iii) `select-bluetooth-device` while the main frame is off `isAppUrl` is prevented and answered with `''`. Risk medium (Bluetooth receipt printers): Paul runs a hardware pairing check on the packaged macOS build. Deps: 8.

**Total:** 9 slices, ~740 added production lines (~400 of them byte copies or deletions-in-kind). Largest slice: 4 (~180).

## Cross-repo ordering

- Electron only; the monorepo ships nothing. The monorepo side is read at `.monorepo-ref`.
- Out-of-order risks:
  - Slice 4 before slice 3 fails the drift job: `usb-query-model` sits outside `INVOKE_CHANNELS`.
  - Slices 1-2 add pairs that must match `v2.0.2`. They do (Observed).
  - A `.monorepo-ref` bump to a ref that changed `redact.ts`, `device-key.ts` or the patch scripts turns the drift job red. That is the intended behaviour: copy the files in the same release PR.
- `1.11.x` is unaffected. It uses filesystem storage with different patches, has no `pii-redact.ts`, and lacks #587 for all three choosers. Bringing the chooser rules to 1.11.x is not in this plan.

## Implementer brief: slice 1

**Goal.** Electron's main-process Sentry masking misses the monorepo's #3620 patterns. It lets through emails written `%2540`, phones with non-breaking-space separators, phones beside a date, and spaced digit runs over 15 digits. Make electron use a byte-exact copy of the monorepo's `redact.ts` and put that copy under the existing drift check. Repo `wcpos/electron`, lane `main`. Not a money path.

**Setup.** `git -C /Users/kilbot/Projects/electron fetch origin`, then create a worktree on a new branch from `origin/main` (never work in the main clone). Run `pnpm install` (the rxdb-premium licence must be configured; if install fails on the licence, stop and report).

**Steps (test first).**
1. In `src/main/pii-redact.test.ts`, add to `MASKS`:
   - `['2026-11-16 612 345 678', '2026-11-16 [PHONE]']`
   - `['call 612 345 678 699 111 222', 'call [PHONE]']`
   - `['+34 612 345 678', '[PHONE]']`
   - `['+34 612 345 678', '[PHONE]']`
   - `['jane%2540example.com', '[EMAIL]']`
   - `['/orders?email=jane%2540example.com', '/orders?email=[EMAIL]']`

   Add `'192.168.100.200 10.10.10.10'` to `PRESERVES`. Add one assertion that `maskPersonalDataInEvent({ message: 'send to jane%2540example.com failed' })` yields `message` `'send to [EMAIL] failed'`. Run `pnpm run test:pii-redact` and confirm it **fails**. Record the output.
2. Write the copy without editing a byte: `gh api "repos/wcpos/monorepo/contents/packages/utils/src/logger/redact.ts?ref=$(tr -d '[:space:]' < .monorepo-ref)" -H "Accept: application/vnd.github.raw" > src/main/redact.ts`.
3. In `src/main/pii-redact.ts`, delete `EMAIL`, `PHONE`, `PHONE_FIELD`, `PHONE_DATE`, `IPV4` and the local `redactPersonalData`. Import `redactPersonalData` from `./redact` and re-export it, so `sentry-filters.ts` and the tests keep their import. Leave `scrubQueryValues`, `scrubPii` and `scrubPiiValues` byte-for-byte as they are. Replace line 1 with a comment saying two things. First, the patterns come from `./redact.ts`, a byte copy of the monorepo's file checked by `scripts/check-monorepo-drift.sh`, so do not edit it here. Second, the walkers are electron's subset of `sentry-core.ts`, and they deliberately differ because `sentry-filters.ts` drops a throwing event whole.
4. In `scripts/check-monorepo-drift.sh`, add `"src/main/redact.ts:packages/utils/src/logger/redact.ts"` to `pairs`.
5. Run `pnpm run test:pii-redact`, `pnpm run test:sentry-hygiene`, `pnpm run ts:check` and `pnpm lint`. Then run `GH_TOKEN=$(gh auth token) bash scripts/check-monorepo-drift.sh`, which must exit 0. If lint or Prettier objects to `src/main/redact.ts`, do **not** reformat it. Add that one path to the ignores in `eslint.config.mjs` and say so in the PR.

**Do not touch:** `sentry-filters.ts`, `log.ts`, `.monorepo-ref`, any other mirrored file, the monorepo. Do not wire `redactSensitiveText` into `scrubPii`; that is a separate question (see below).

**Budget.** ≤ 200 added production lines. The copy is ~155 and the test lines don't count. Stop at 400 and report.

**Definition of done.** The new vectors pass. Every existing `pii-redact`/`sentry-hygiene` assertion passes unchanged. `cmp` of `src/main/redact.ts` against the monorepo file at `.monorepo-ref` succeeds. The drift script exits 0. A ready PR targets `main`. The PR body names the defect (monorepo #3620 / 23ca18945 not ported), shows the failing-then-passing test output, and lists the commands run. The Test and Monorepo Drift checks are green.

## Open questions for the project manager

1. **Electron main-process Sentry does not scrub credentials in text.** The app runs `redactSensitiveText` on every Sentry string (`sentry-core.ts:115-117`). Electron's `scrubPii` runs only the PII patterns, so a `Bearer …` or `password=…` in a main-process message or breadcrumb reaches Sentry unscrubbed by construction. Electron relies on the SDK's header deny-list (`log.ts:61-75`). Inferred; no such event has been seen. After slice 1 the function is already vendored. Options: (a) slice 1b: `scrubPii` = `redactPersonalData(redactSensitiveText(...))`, test first, ~3 lines; (b) leave it. **Pick (a)**, as its own PR after slice 1.
2. **Where the packaged smoke runs for slices 3, 6, 7.** It needs the rxdb-premium licence locally and a monorepo `v2.0.2` `build:electron` export. Options: (a) the implementer runs it locally on macOS; (b) merge these slices only at the start of a release train, so Publish's smoke gates them before anything ships. **Pick (a)**, falling back to (b) if the licence is not available locally.
