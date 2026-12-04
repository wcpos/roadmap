# Register and session: one state, one binding, one transport profile

Base read: monorepo `origin/main` at `42d02259b` (2026-12-04), detached checkout `monorepo-v2-worktrees/research-arch`. All paths below are relative to that checkout unless marked `roadmap:`. Every claim is labelled **O** (Observed: read in code, test or git) or **I** (Inferred).

## Verdicts

| Candidate | Verdict | One-line reason |
|---|---|---|
| (a) Register visible state | **Go, narrowed** | Cart column, register panel, count pane, cashier sheet, switch confirm and open card move to one derived state. Pay and the cart foot stay on `useRegisterStatus` (status only, kept for render cost). The reports strip and session card are left alone. |
| (b) Register binding for order writes | **Go** | Three writers stamp `_wcpos_register` from "the site/store last bound or read". A store-keyed read already exists (`scopedRegisterId`). Delete the module-level `current`. |
| (c) Store facts pushed in by setters | **No-go** (beyond b) | The setters are ports into the module-cached engine, which outlives the store session on purpose, and into native SDK callbacks. A store-session-scoped module would be gone before its reader needs it. |
| (d) Site transport profile | **Go, narrowed** | One `SiteTransport` type and one projection, carried whole from the site record to the preamble. Writers (connect, re-probe) are not touched. The refresh omissions are harmless today. |
| (e) Session background jobs | **No-go** | The 15 bridges already sit together under both providers (`_layout.tsx:229-272`). A "jobs module" would be a list plus a renderer, which fails the deletion test. |
| (f) Capability "unknown" read both ways | **No-go here** | Already decided for `next`. Permissions spec slice 1: "A failed or missing permissions read denies, never allows" (roadmap: `docs/specs/2026-11-22-cashier-permissions-v2.2.0-spec.md:87`). |

## Corrections

1. **"Cart and panel combine the flags differently" (`pos/cart/index.tsx:95` vs `register-panel.tsx:89-94`).**
   - **O:** Apart from `canManageCash`, the two predicates are equal on every status. The cart asks for the count pane when `(counting && countingHere) || closed || (refusedClose && status !== 'open')` (`index.tsx:95-103`). The panel lands on count when `(counting && (countingHere || refusedClose)) || closed`. On `counting` both reduce to `countingHere || refusedClose`; on `closed` both are true.
   - **O:** Only the panel applies `canManageCash`. It was added there by `8adc805a1` (#3489, REGISTER231), and the tests show it is deliberate: `register-panel.test.tsx:1711` "a count request does not start counting".
   - So this is one rule ("this till owns a count") written twice, not a disagreement.
2. **`cartShown` (`index.tsx:145-150`) vs the ternary (`index.tsx:208-231`).** **O:** By case analysis over `open | counting | closed` they agree. The ternary's `countingElsewhere` is `counting && !countingHere && !refusedClose` (`use-register-session.ts:167-168`). `cartShown`'s last clause is `status !== 'open' && !countingHere && !recovering`. On `counting` both equal `!countingHere && !refusedClose`; on `closed` both are false. This is duplication, not a defect.
3. **`mutations/resident.ts:431` "falls back to `getRegisterId()` (the device id)".** **O:** That line stamps `_wcpos_till`, the till (device) identity. The register is stamped from `input.registerId` on the line before. The till and the register are different things by definition (`CONTEXT.md:405-424`: "A register is the drawer, not the device"). The till fallback is correct and stays.
4. **#3569 (`54f701d26`) is cited as a `getCurrentBoundRegisterId` defect.** **O:** It was a different source of the same class. `use-reopen-order.ts` and `use-add-item-to-order.ts` stamped the legacy site-wide pointer `register.sites[site].register_id`, and the fix switched them to `boundRegisterIdOf(register, site, store)`. The class ("stamp source ≠ the cart's binding") is right. `getCurrentBoundRegisterId` is the remaining member of it.
5. **"~30 module-level setters in the data packages."** **O:** There are 23 module `let`s in `packages/query/src`, `packages/sync-engine/src` and `packages/database/src`. At most 5 hold store or site facts: `register-document.ts:72-73,298-299` and `query/src/search-fields.ts:73`. The rest are id counters and platform singletons (storage worker, boot id, logger). The setters the card names live in `apps/main/lib` and are engine ports (see (c)).
6. **"Five probe verdicts copied … into ~10 modules."** **O:** There are 7 read-side copies:
   - `_layout.tsx:141-148,183-188,201-206`
   - `create-app-engine.ts:403-424` (two copies: the fetcher options and the refresh `site`)
   - `create-app-engine.ts:427-437`
   - `engine-fetcher.ts:244-249`
   - `use-user-validation.ts:107-131`
   - `use-rest-http-client/index.ts:226,246` (already uses `toPreambleSite` plus a separate instance check)

   There are 2 write-side producers, which are a different concern: `use-site-connect.ts:146-150` and `query/src/user-db/hydration.ts:142-161`.
7. **Token-refresh copies omit `use_cache_buster` / `use_instance_header`.** **O:** This has no effect today.
   - The cache buster applies to GET/HEAD only (`utils/src/request-preamble.ts:283-286`), and the refresh is a POST (`hooks/src/use-http-client/refresh-access-token.ts:186-194`).
   - The preamble never sets the instance header. Only `engine-fetcher.ts:258` and `use-rest-http-client/index.ts:241-247` add it, and Free reads `X-WCPOS-Instance` only in `includes/API/V2/Integrity_Controller.php` and `includes/Sync/Cors.php`.
   - No comment marks the omission as deliberate. It is harmless, and passing the whole profile keeps it harmless.
8. **Missed by the review:**
   - **O:** A second status reader, `services/register-session/use-register-status.ts`, feeds Pay (`buttons/pay.tsx:46-47`, held on `counting || closed`) and the cart foot (`foot.tsx:31`).
   - **O:** A third binding read, `scopedRegisterId` (`services/register/use-register-binding.ts:89`), already gives the store-keyed answer that (b) needs.
   - **O:** The count-request effect in the cart runs before any branch, so it can fire while the gate card shows (binding `retrying` with a live session). Slice 1 preserves this.

## Design

### (a) Register state: truth table today

Inputs are what `useRegisterSession` and `useRegisterBinding` return. "Request" is the cart's one-shot `requestRegisterPanel('count')` (`index.tsx:97-103`).

| # | binding / sessions | session.status | countingHere | refusedClose | Cart column (`index.tsx`) | Request | Panel landing (`register-panel.tsx:89`) | Pay (`pay.tsx:46`) | Cashier sheet door / hand-over hold (`user-sheet.tsx:195,727,741`) |
|---|---|---|---|---|---|---|---|---|---|
| 1 | `none` \| `retrying:'none'` \| (`unknown`+failed) \| `retrying:'failed'` | any | any | any | Gate card | runs on session facts (row 9/10/12) | n/a | hidden | n/a |
| 2 | `choose` (or local picking) | none | – | – | Picker | no | n/a | hidden | n/a |
| 3 | sessions off (bound or unknown) | none | – | – | Cart | no | n/a | sells | no door |
| 4 | `unknown` (not failed), sessions on | none | – | – | Cart, foot "Open register" opens the picker (`foot.tsx:58-66`) | no | n/a | n/a | n/a |
| 5 | bound, not loaded | – | – | – | Loading rows | no | n/a | hidden | waits (`user-sheet.tsx:845`) |
| 6 | bound, loaded | none | – | – | Open register card (no-permission sentence without `canManageCash`, `open-register-card.tsx:78`) | no | register | hidden | "closed" verbs |
| 7 | bound | open | – | false | Cart | no | register | sells | open verbs, rows free |
| 8 | bound | open | – | true | Cart (back at open after a refused close) | no | register + refused band (Retry if `canManageCash`) | sells | open verbs, rows free |
| 9 | bound | counting | true | any | Cart | **yes** | count if `canManageCash`, else register | held | "counting, back at…", opens count; rows **held** |
| 10 | bound | counting | false | true | Cart | **yes** | count if `canManageCash`, else register | held | open verbs, opens register (lands on count); rows **free** |
| 11 | bound | counting | false | false | Counting-elsewhere card | no | register | hidden | open verbs; rows free |
| 12 | bound | closed (closure unwritten, or close refused `failed`) | any | any | Cart | **yes** | count if `canManageCash`, else register | held | open verbs; rows free; Sign out does not ask (`user-sheet.tsx:850-855`) |

The following facts sit outside the table and are not changed by this plan:
- `sessionUnreachable`: the panel offers Set aside to everyone (#3753, `register-panel.tsx:204`), the count's Close is disabled (`register-count.tsx:511`), and there is no abandon on leave (`count-decision.ts:95`).
- `figuresPending`: the panel shows its notice, `startCounting` throws (`use-register-session.ts:206`), and the count's Close is disabled.
- `overdue`: the empty cart and the foot offer Close only with `canManageCash` (`index.tsx:242,274`).

**Each disagreement, with a verdict:**

| # | Where | What | Verdict | Evidence |
|---|---|---|---|---|
| D1 | cart request vs panel landing | The cart asks without `canManageCash`; the panel decides with it. | **Deliberate** | `8adc805a1` applied the permission to the panel and actions only; `register-panel.test.tsx:1711`. |
| D2 | `cartShown` vs ternary | Two encodings of one precedence. | **Agree today** (O, case analysis) | `open-orders-position.test.tsx:160,179,234,268`; `index.test.tsx:225`. |
| D3 | cashier sheet vs cart, row 10 | The cart treats a refused close at counting as this till's count; the sheet reads only `countingHere`, so the door says "open" and hand-over is not held. | **Undecided**: no test, no ruling | `user-sheet.test.tsx` has no `refusedClose` case (O). Preserved. Question 1 below. |
| D4 | Pay vs cart | Pay holds on `counting \| closed` whoever counts; on row 11 the cart is hidden anyway. | **Agree** | `pay.test.tsx:339` mocks status only. |
| D5 | Sign out on row 11 | `canManageCash` and a session counted elsewhere still ask "Close it first?"; its Close lands on the register pane (no start: `register-panel.tsx:183` needs `open`). | **I: harmless, untested** | Preserved. |
| D6 | request under the gate (row 1) | The request reads session facts while the gate card shows. | **I: accidental, harmless** (the panel opens over the gate) | Preserved by carrying `ownsCount` separately from the column kind. |

### (a) The deepened module

**Module:** `packages/core/src/services/register-session/register-state.ts`. It is a pure derivation, and `useRegisterSession()` returns its result as `state` and `allowed`. The seam is the hook's return value. Every consumer already reads that hook, so there is no new hook and no new adapter.

```ts
type RegisterStateInput = {
  binding: { status: 'bound' | 'choose' | 'none' | 'unknown'; failed: boolean; retrying: false | 'none' | 'failed' };
  sessionsOn: boolean; loaded: boolean;
  session: { status: 'open' | 'counting' | 'closed' } | null;
  countingHere: boolean; refusedClose: boolean;
};
type RegisterState = { ownsCount: boolean } & (       // ownsCount: rows 9, 10, 12, a session fact, read under every kind (D6)
  | { kind: 'gate'; failed: boolean }                  // row 1
  | { kind: 'choose' }                                 // row 2 (the cart layers local picking on top)
  | { kind: 'sessions-off' }                           // row 3
  | { kind: 'unbound' }                                // row 4
  | { kind: 'loading' }                                // row 5
  | { kind: 'closed' }                                 // row 6
  | { kind: 'open'; refusedClose: boolean }            // rows 7, 8
  | { kind: 'counting-elsewhere' }                     // row 11
  | { kind: 'own-count'; status: 'counting' | 'closed'; here: boolean; refused: boolean } // rows 9, 10, 12
);
// Slice 2+ (only the fields a migrated consumer reads):
type RegisterAllowed = {
  countPane: boolean;        // canManageCash && ownsCount            (panel landing)
  startCount: boolean;       // canManageCash && open && !figuresPending
  abandonOnLeave: boolean;   // today's mayAbandonCount, moved here
  retryClose: boolean;       // canManageCash && (refusedClose || unreachable) band's Retry
  setAside: boolean;         // sessionUnreachable (every cashier, #3753)
  close: boolean;            // canManageCash (overdue Close in cart and foot)
  openSession: boolean;      // canManageCash
  closeFirstOnSignOut: boolean;
};
```

- **Precedence**, written once: gate → choose → sessions-off → unbound → loading → closed → open → counting-elsewhere → own-count.
- **What callers stop knowing:**
  - the precedence order (today written twice in `index.tsx`);
  - how `countingElsewhere` is built;
  - the `ownsCount` rule (two copies);
  - the inputs of `mayAbandonCount`;
  - where `canManageCash` applies.
- `canManageCash` stays computed in the hook (`use-register-session.ts:162`). The `next` permissions slice 1 then changes one line, and `allowed` follows.
- **Not migrated:**
  - Pay and the foot. `useRegisterStatus` is status-only so that Pay does not subscribe to drawer figures (roadmap#423 cost class). Its rule matches `own-count | counting-elsewhere` (D4).
  - `reports/till-strip.tsx:58` and `reports/closures/session-card.tsx:42`. They ask "is there a live session", not "what does the till show".
- **Alternative rejected:** named predicates over the existing flags (more `mayAbandonCount`s).
  - The interface would stay 25 independent flags, and impossible combinations would stay representable (`countingHere && countingElsewhere`).
  - The precedence would stay in the cart.
  - Every new predicate is another place to forget `canManageCash`.
- **Second alternative rejected:** deriving inside `query/register-session/drawer.ts` (`deriveDrawer`). The binding status and the cashier's capability are core-side facts, not drawer facts.

### (b) Register binding

**Interface:** `useBoundRegisterReader(): () => string | null` in `services/register/use-register-binding.ts`. It is a stable callback that reads `scopedRegisterId(site.uuid, store.id)` at write time, without subscribing (the same read `use-add-item-to-order.ts:79` uses for its scope check since #3569). Writers take the id from their store session:
- `use-local-mutation.ts:48`
- `use-void-order.ts:77`
- `writeOrderChanges`: a `registerId` option, passed by `settlement-coordinator-provider.tsx:108`, `use-tax-exempt.ts:134` and `money-owner-hint-writer.ts:31` (the bridge passes the reader in).

`getCurrentBoundRegisterId` is deleted, together with `currentSiteUuid` and `currentStoreId` (`register-document.ts:298-304`) and the assignments in `readBoundRegister` and `bindRegister` (`:307-308,333-334`).

**Kept:**
- `getRegisterId()` (till identity, correction 3).
- The `currentRegister` snapshot. It mirrors one device-wide local document, not a "current store".

**Why `scopedRegisterId`:**
- It is keyed by (site, store), not "last read".
- Its directory is seeded from the persisted pointer (`use-register-binding.ts:67-75`) and republished by every bind and unbind (`:242-280`, `:331-337`).
- In the steady state it equals today's read (I). They differ only in the window after a store switch and before the new store's `syncBinding` runs `readBoundRegister`. Today, a write in that window stamps the previous store's register (I, not reproduced live; `use-register-binding.test.tsx:305` pins the "late answer" half of this).

**Alternative rejected:** passing `registerId` through the query runtime or engine scope. The engine scope has the site URL and store id but no site uuid, and it would make the engine own a register concept it does not have today.

### (d) Site transport profile

**Interface:** in `packages/utils/src/request-preamble.ts`:

```ts
export type SiteTransport = Pick<SiteRecord, 'use_jwt_as_param' | 'use_rest_route_param' | 'use_cache_buster' | 'use_protocol_headers' | 'use_instance_header'>;
export function siteTransportOf(site: SiteTransport): SiteTransport;          // the one projection
export type PreambleSite = SiteTransport & { wp_api_url?: string; wcpos_version?: string };
```

- **The engine path** carries `transport: SiteTransport` in place of five camelCase flags:
  - `create-app-engine.ts:110-160` `CreateAppSyncEngineOptions` / `MutableFetcherOptions`;
  - `engine-fetcher.ts:95-107` `EngineFetcherAuth`;
  - `projectFetcherOptions`.
- **`engine-fetcher.ts:244-249`** passes `input.auth.transport` to the preamble.
- **The engine pre-resolves `use_rest_route_param`.** It does `resolveRestTransport(site) === 'query'` (`create-app-engine.ts:405`) because its preamble has no `wp_api_url`. `createSessionFetcherOptions` keeps that resolution, as `{ ...siteTransportOf(site), use_rest_route_param: resolveRestTransport(site) === 'query' }`.
- **`_layout.tsx`** reads one `useSiteTransport(site)`, a new hook in `core/src/hooks`: five `useDocField`s and a memo. This replaces 5 locals, the object literal and 5 memo deps.
- **The refresh `site`, `use-user-validation.ts` and the rest client** pass the profile whole.
- **Callers stop knowing the field list.** The sixth verdict gets added in `SiteTransport`, `siteTransportOf` and the schema, nowhere else.
- **Writers keep writing their own verdicts:**
  - connect writes all five;
  - `recordSiteTransport` writes four (cache is a connect-only probe, `connect-probes.ts:434-527`).
- **Alternative rejected:** the engine reads `siteDocument.getLatest()` per request, as it already does for `wcpos_version` (`create-app-engine.ts:115`). That would change when a probe flip takes effect in the cached engine (today it is mutated in place through the options ref, `engine-fetcher.ts:100-102`). Also, `use-site-connect` builds requests before any site document exists.

## Slices

### Slice 1: Register state, derived once; the cart column reads it
- **Repo / lane:** monorepo, `main`.
- **Files:**
  - `packages/core/src/services/register-session/register-state.ts` (new);
  - `use-register-session.ts` (returns `state`);
  - `packages/core/src/screens/main/pos/cart/index.tsx` (`:88`, `:95-103`, `:143-150`, `:208-231`);
  - tests.
- **Change:** a pure `deriveRegisterState(input)`; the hook adds `state` to its return (every other field stays). The cart's ternary becomes a switch on `state.kind`, `cartShown` becomes a kind set, and the count request reads `state.ownsCount`. `overdue`/`canManageCash` at `:242,:274` are untouched.
- **Size:** about 150 added production lines.
- **Tests:**
  - **Pinning, unchanged:** `index.test.tsx` (8 cases incl. the three #2016 cases), `open-orders-position.test.tsx:160,179,234,268`, `use-register-session.test.tsx`. Both cart suites' `useRegisterSession` mocks gain `state: deriveRegisterState(<the same flags>)`, so the existing flag-shaped cases run through the real derivation.
  - **New:** `register-state.test.ts`, a table over rows 1-12 incl. precedence ties (gate with a live own count, sessions-off with unknown binding).
  - **Deleted:** none.
- **Risk:** medium. Money path: **yes**. The derivation decides whether the cart sells or the count pane is asked for, and the count writes the closure.
- **Dependencies:** none.
- **Unchanged-behaviour check:** both cart suites pass with only the mock line changed, and no test body changes.

### Slice 2: Register panel and count pane read `allowed`
- **Repo / lane:** monorepo, `main`.
- **Files:**
  - `register-state.ts` (adds `allowed`: `countPane`, `startCount`, `abandonOnLeave`, `retryClose`, `setAside`, `close`);
  - `register-panel.tsx:89-94,149,183,204,264` and the Retry wiring at `:357-366`;
  - `register-count.tsx:212,486,511`;
  - `index.tsx:242,274`;
  - `count-decision.ts:95-101` (`mayAbandonCount` moves into `register-state.ts`; its two callers migrate in this PR).
- **Size:** about 140 added production lines.
- **Tests:**
  - **Pinning:** `register-panel.test.tsx` (incl. "without the cash permission" `:1696-1764`), `register-count.test.tsx`, `index.test.tsx:163,179`.
  - **New:** `allowed` rows in `register-state.test.ts`.
  - **Deleted:** `count-decision.test.ts:~180-190` (the `mayAbandonCount` table), moved verbatim into `register-state.test.ts`.
- **Risk:** medium. Money path: **yes** (close, retry of a refused close, set aside).
- **Dependencies:** slice 1.
- **Unchanged-behaviour check:** the panel and count suites pass with only the mock line changed (as in slice 1).

### Slice 3: Cashier sheet, switch confirm and open card read `state` / `allowed`
- **Repo / lane:** monorepo, `main`.
- **Files:**
  - `user-sheet.tsx:191-205,506,727,741-749,850-855`;
  - `switch-confirm.tsx:79-80,115,183-186`;
  - `open-register-card.tsx:32,78`;
  - `register-state.ts` (adds `openSession`, `closeFirstOnSignOut`).
- **Change:** D3 and D5 are preserved exactly. The sheet reads `state.kind === 'own-count' && state.here`, not `ownsCount`.
- **Size:** about 110 added production lines.
- **Tests:**
  - **Pinning:** `user-sheet.test.tsx` (incl. "holds only the cashier rows while this device is counting"), `switch-confirm.test.tsx:570`, `open-register-card.test.tsx`.
  - **New:** none beyond table rows.
  - **Deleted:** none.
- **Risk:** low-medium. Money path: **no** (hand-over and sign-out gating; the money writes are behind slice 2's panel).
- **Dependencies:** slice 2.
- **Unchanged-behaviour check:** suites pass with only the mock line changed.

### Slice 4: Drop the hook fields no consumer reads
- **Repo / lane:** monorepo, `main`.
- **Files:** `use-register-session.ts`. Fields to drop:
  - `countingElsewhere` (sole reader `index.tsx:223` is gone after slice 1);
  - `canManageCash`, if every reader has moved to `allowed` (check at the time; reports may still read `blind`).
- **Size:** 0 added; about 10 removed.
- **Tests:** `use-register-session.test.tsx:1406-1443,1613`. The `countingElsewhere` assertions are rewritten to assert `state.kind`.
- **Risk:** low. Money path: no.
- **Dependencies:** slice 3.
- **Notes:** an internal hook only. O: there is no reference under `packages/core/src/extensions`, so nothing extension-visible is affected. Listed separately per the dead-code rule.

### Slice 5: Order writes take the store session's register binding
- **Repo / lane:** monorepo, `main`.
- **Files:**
  - `services/register/use-register-binding.ts` (+`useBoundRegisterReader`);
  - `screens/main/hooks/mutations/use-local-mutation.ts:12,48`;
  - `pos/commands/write-order-changes.ts`;
  - `pos/commands/settlement-coordinator-provider.tsx:108`;
  - `pos/commands/use-tax-exempt.ts:134`;
  - `pos/commands/money-owner-hint-writer.ts:12,31`;
  - `components/money-owner-hint-bridge.tsx:10`;
  - `pos/hooks/use-void-order.ts:9,77`;
  - `packages/query/src/register-session/register-document.ts:298-308,333-334`;
  - `packages/query/src/register-session/index.ts:7`.
- **Defect named, test first:** "a write between a store switch and the new store's binding sync stamps the previous store's register". This is I (inferred, not reproduced live). Write the failing test before the fix: render `useLocalMutation` for store B after `bindRegister(…, A)`, with B's directory seeded with B's pointer, and assert `_wcpos_register = B`.
- **Size:** about 70 added production lines.
- **Tests:**
  - **Pinning:** `use-add-item-to-order.register-drift.test.ts`, `use-reopen-order.test.ts`, `use-void-order` tests.
  - **Rewritten:** `use-register-binding.test.tsx:305-306` (assert `scopedRegisterId(site, 3) === 'b'`).
  - **Deleted assertions:** `register-document.test.ts:151,153,155,739` (`getCurrentBoundRegisterId`).
  - **Mocks updated:** `use-order-record.test.tsx:51`, `order-sheet.test.tsx:112`, `use-add-item-to-order(.register-drift).test.ts:129-130`.
- **Risk:** medium. Money path: **yes**, for attribution (which register a sale is listed under). Amounts are not affected: session binding is per payment row (`CONTEXT.md:598-601`).
- **Dependencies:** none (parallel to 1-4).
- **Unchanged-behaviour check:** every existing stamping test passes, and only the new window test changes outcome.

### Slice 6: Site transport profile
- **Repo / lane:** monorepo, `main`.
- **Files:**
  - `packages/utils/src/request-preamble.ts:30-54`;
  - `packages/hooks/src/use-http-client/refresh-access-token.ts:68-78`;
  - `apps/main/lib/create-app-engine.ts:110-160,397-437`;
  - `apps/main/lib/engine-fetcher.ts:95-107,244-260`;
  - `apps/main/app/(app)/_layout.tsx:137-210`;
  - `packages/core/src/hooks/use-site-transport.ts` (new);
  - `packages/core/src/hooks/use-user-validation.ts:107-131`;
  - `packages/core/src/screens/main/hooks/use-rest-http-client/index.ts:226,246`.
- **Size:** about 150 added production lines.
- **Tests:**
  - **Pinning:** `utils/src/request-preamble.test.ts`, `apps/main/lib/engine-fetcher.test.ts`, `apps/main/lib/create-app-engine.test.ts`, `apps/main/__tests__/user-validation-mount.test.tsx` (the 263f85dc2 regression), `core/src/hooks/use-user-validation.test.tsx`, `hooks/src/use-http-client/refresh-access-token.test.ts`, `use-rest-http-client/index.test.ts`.
  - **New:** `siteTransportOf` fence. It asserts that its keys equal the `use_*` properties of `packages/database/src/collections/schemas/sites.ts`, which is the test that would have caught 263f85dc2.
  - **Deleted:** none.
- **Risk:** medium. Every request's transport and the auth path go through it, and order pushes ride it. Money path: no direct.
- **Dependencies:** none.
- **Unchanged-behaviour check:**
  - Request bytes must be identical, as the patch-compatibility rule requires (`CLAUDE.md:144`). The preamble tests compare URLs and headers, and need no assertion changes.
  - The refresh now receives all five verdicts, which is still no change: it is a POST, and the preamble does not emit the instance header (correction 7).

**Total:** 6 PRs, about 620 added production lines, every PR ≤ 150.

## Cross-repo ordering

- Every slice is monorepo-only. No Free, Pro or extension change is needed, and nothing breaks out of order across repos.
- **Inside the monorepo:**
  - 1 → 2 → 3 → 4 in sequence: each one adds `allowed` fields to the same file.
  - 5 and 6 are independent and may land in any order.
- **Lane interplay:**
  - The `next` permissions work (spec slice 1 flips the fail-open at `use-register-session.ts:162`; slice 3 re-gates these consumers) edits the same files.
  - Landing 1-3 on `main` before permissions slice 3 starts on `next` means the main→next sync carries the derived state over, and the permission work edits one derivation, not six consumers.
  - If permissions slice 3 lands first, the sync PR conflicts in every consumer (I).

## Implementer brief: slice 1

**Goal.** Give the register one derived state, written once, and make the POS cart column read it. Behaviour must not change.

**Repo, lane, setup.** monorepo `wcpos/monorepo`, lane `main`. Work in a git worktree branched from a freshly fetched `origin/main`. PR base: `main`.

**Stakes.** Medium, money-adjacent. This code decides whether the cart sells, shows a card, or asks for the count pane while a drawer is being counted or closed.

**Read first.**
- `packages/core/src/services/register-session/use-register-session.ts` (all of it);
- `packages/core/src/screens/main/pos/cart/index.tsx:70-150` and `:200-235`;
- `packages/core/src/services/register/use-register-binding.ts:34-48` (the `Binding` type);
- `packages/query/src/register-session/drawer.ts:42-175` (where `refusedClose` and `countingHere` come from);
- `packages/core/src/screens/main/pos/cart/index.test.tsx`;
- `packages/core/src/screens/main/pos/cart/open-orders-position.test.tsx`.

**Build.**

1. **New file** `packages/core/src/services/register-session/register-state.ts` exporting `deriveRegisterState(input): RegisterState`. The precedence must reproduce today's cart exactly:

   ```ts
   export type RegisterStateInput = {
     binding: { status: 'bound' | 'choose' | 'none' | 'unknown'; failed: boolean; retrying: false | 'none' | 'failed' };
     sessionsOn: boolean; loaded: boolean;
     session: { status: 'open' | 'counting' | 'closed' } | null;
     countingHere: boolean; refusedClose: boolean;
   };
   export type RegisterState = { ownsCount: boolean } & (
     | { kind: 'gate'; failed: boolean } | { kind: 'choose' } | { kind: 'sessions-off' } | { kind: 'unbound' }
     | { kind: 'loading' } | { kind: 'closed' } | { kind: 'open'; refusedClose: boolean }
     | { kind: 'counting-elsewhere' }
     | { kind: 'own-count'; status: 'counting' | 'closed'; here: boolean; refused: boolean });
   ```

   Rules, in this order:
   - `failed = (status === 'unknown' && failed) || retrying === 'failed'`.
   - `gate` if `status === 'none' || retrying === 'none' || failed`.
   - `choose` if `status === 'choose'`.
   - `sessions-off` if `!sessionsOn`.
   - `unbound` if `status !== 'bound'`.
   - `loading` if `!loaded`.
   - `closed` if `!session`.
   - `open` if `status === 'open'`.
   - `counting-elsewhere` if `status === 'counting' && !countingHere && !refusedClose`.
   - Otherwise `own-count`.

   `ownsCount = !!session && ((status === 'counting' && countingHere) || status === 'closed' || (refusedClose && status !== 'open'))`, computed independently of `kind`. Today the cart's request effect runs even while the gate card shows; keep that.

   Keep comments short and say why: cite #2016 and #3073 as the current comments do.

2. **`use-register-session.ts`:** add `state: deriveRegisterState({...})` to the returned object, fed from `binding` (`status`, `failed`, `retrying`), `sessionsOn`, `loaded`, `session`, `countingHere`, `refusedClose`. Remove nothing from the return.

3. **`pos/cart/index.tsx`:**
   - Replace `sessionLoading` (`:88`), `recovering` (`:95`), `gateFailed` / `gateShown` / `cartShown` (`:143-150`) and the branch conditions of the ternary (`:208-231`) with reads of `state`.
   - The local `pickingRegister` and `pickerRequested` still show the picker. They apply only when `state.kind` is not `gate`, exactly as today.
   - The count-request effect (`:96-103`) uses `state.ownsCount`; keep its `reopened` ref logic byte for byte.
   - `RegisterGateCard` gets `failed={state.kind === 'gate' && state.failed}`.
   - Do not change `:242` or `:274` (`overdue`, `canManageCash`).

**Do not touch.**
- `buttons/pay.tsx`, `foot.tsx`, `use-register-status.ts`;
- `register-panel.tsx`, `register-count.tsx`, `user-sheet.tsx`, `switch-confirm.tsx`, `open-register-card.tsx`, `count-decision.ts`;
- `packages/query/**`.

No new env vars, flags or abstractions.

**Test first.**

1. Write `packages/core/src/services/register-session/register-state.test.ts`: a table test (`it.each`) over these rows, asserting `kind`, `failed` and `ownsCount`:
   - each binding gate case (none; unknown+failed; retrying none; retrying failed);
   - choose;
   - sessions off with bound and with unknown;
   - unknown with sessions on;
   - bound not loaded;
   - no session;
   - open;
   - open + refused;
   - counting here;
   - counting + refused not here;
   - counting elsewhere;
   - closed;
   - closed + refused;
   - gate with a counting-here session (`ownsCount: true`).

   It fails (no module).
2. Implement until it passes.
3. In `index.test.tsx:75-76` and `open-orders-position.test.tsx:54`, change only the `useRegisterSession` mock to also return `state: deriveRegisterState({ binding: { status: mockBindingStatus, failed: mockDirectoryFailed, retrying: mockRetrying }, sessionsOn, loaded, session, countingHere, refusedClose })`, built from the same mock values (default `false`/`null`). Import the real module inside the factory with `jest.requireActual`. No test body may change.
4. Run the suites one at a time, each with `--maxWorkers=2`:
   - `register-state.test.ts`;
   - `index.test.tsx`;
   - `open-orders-position.test.tsx`;
   - `use-register-session.test.tsx`;
   - `register-panel.test.tsx` (must be unaffected).

   Then run the package typecheck and lint for `packages/core`.

**Budget.** At most 250 added production lines; expected about 150. Tests are excluded. If you reach 250, stop and report what grew; do not continue.

**Definition of done.**
- The new table test passes.
- Every existing case in the five suites passes with no test-body edits.
- `index.tsx` no longer computes `recovering`, `gateShown`, `cartShown` or `sessionLoading` from raw flags.
- `useRegisterSession` returns everything it returned before plus `state`.
- Typecheck and lint pass.
- The PR body says the change is behaviour-preserving and names the pinning suites. It also notes `pos/cart/LEDGER.md` lines 53 and 96: their cited test names are unchanged, so re-point only if a cited line moved.

## Open questions for the project manager

1. **D3: a refused close at counting, in the cashier sheet.** Today the sheet shows the drawer as open and lets another cashier take the till (`user-sheet.tsx:195,741`). The cart, meanwhile, treats it as this till's count and holds Pay. There is no test and no ruling either way.
   - Options:
     - **(A)** Preserve it in slice 3 and ask the owner separately.
     - **(B)** Treat `own-count` like counting-here in the sheet. That is a behaviour change, with its own test and the owner's word.
   - **Pick: (A).** The refactor stays behaviour-preserving, and the question goes to the owner as one line with (B) as the alternative.
