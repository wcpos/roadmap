# UI library: the overlay owns picker sizing, one field frame, the pressable surface everywhere

Repo: wcpos/monorepo, `packages/components` (+ one CSS block in `apps/main/global.css`). Read at `research-arch` = `origin/main` `42d02259b` (2026-12-04). All slices target **`main`** (2.0.x); they reach `next` through the normal main→next sync. No other repo is involved.

## Verdicts

| Candidate | Verdict | Reason |
|---|---|---|
| (a) Overlay owns picker sizing | **Go, narrowed** | Two slices: trigger width (pin / floor) and the searched-list height + sheet cap. Both caps stay (70% is deliberate for searched lists, not drift). Platform checks that are not sizing stay put. |
| (b) One field frame for forms | **Go, narrowed** | Frame takes the item, aria, label press default, description, message. The two inline rows (switch, checkbox) keep their own row. The keypads' trigger aria is not part of it (see Corrections). |
| (c) Chip joins the pressable surface | **Go** | Three live defects (sticky hover on touch web, no native haptic, a `disabled` chip is not dimmed). `dimmed` → disabled is deliberate and kept. |
| (c') SegmentedControl, Stat, CodeChip onto the surface | **Go, narrowed** | Same hover defect; one visible press change on SegmentedControl needs the PM's nod (Q1). |
| (d) OverlayShell web / native file split | **No-go** | High risk (focus, dismiss, exit-mount), jest does not resolve platform files, and no recorded regression came from the interleave. Revisit trigger below. |
| (e) Keypad grow keyframes in `global.css` | **No-go on moving; Go, narrowed** | Keep the keyframes in CSS; feed them the measured geometry through CSS variables. The hard-coded 36 px box is stale (the box is 40/44/52). Cosmetic, last. |
| (f1) `@wcpos/components/settle` export | Recommend **keep** | Not dead: `money-list/index.tsx:6` uses it; the export is a sibling of the other theme-moment modules. |
| (f2) `property-row/testing` export | Recommend **keep the file, the export entry is optional** | Core's jest reaches it by path (`packages/core/jest.config.js:93`), not through `package.json:87`; `dialog/testing` (`package.json:25`) has the same shape. Dropping both entries is cosmetic; not worth a PR. |
| (f3) 12 of 119 icon names unused outside `icon/` | Recommend **keep** | Icon names are the vocabulary extensions compose host components with; the review itself lists the icon pipeline as "already sound". |

## Corrections

- "Same native width bug fixed twice (#3804 select, #3827 multi-select)": both PRs edit only `select/index.tsx`; #3827 extended #3804's helper `anchoredListWidth` (`select/index.tsx:200`) to the multi list (Observed, `git show --stat b27814272 f2a2446ee`). The argument for the overlay owning width still holds because `tree-combobox` carries a second, separate trigger-width plumbing (`tree-combobox.tsx:53-60,92,208,231-238,335-340`) (Observed).
- "combobox own width": the combobox measures no trigger; its panel is a fixed `w-80` (`combobox.tsx:183`) (Observed). Only select (single, multi) and tree-combobox size against the trigger.
- "14 `Platform.OS` checks in pickers": 13 in `select/index.tsx` (7), `combobox.tsx` (4), `tree-combobox.tsx` (2). Only 5 are sizing (`select:164,252`, `combobox:166,262`, `tree:330`). The rest are primitive-adapter work (`select:235` scrim, `:317,323` Radix item hosting, `:370,388` web scroll buttons), web keyboard (`combobox:217`) and Android gesture scroll (`combobox:263`, `tree:331`); they stay (Observed).
- "`overlay/index.tsx:49` says consumers never branch on Platform": it says consumers branch on the shell's `isWeb`, never on `Platform` themselves (Observed). The pickers' `Platform.OS` is a style nit, not a broken rule.
- "Sheet cap 70% vs 92% — drift?": not drift. 92% is every sheet's cap (`overlay/index.tsx:205,221,691`, from c3b4cabca, 2026-10-12). 70% is the searched-list sheet's cap, named with its reason in `lib/native-popover-sizing.ts:15-21` ("so a tall phone does not turn the sheet into a full-screen list", #1960) and pinned by `combobox.native.test.tsx:343-358` (`maxHeight: 538`). Only combobox and tree-combobox apply it (`combobox.tsx:192`, `tree-combobox.tsx:470`) (Observed; intent Inferred from the comment). Keep both, name both in the overlay.
- "Chip `dimmed` disables press whereas in PressableSurface a dimmed control still presses": deliberate. `chip/LEDGER.md` line 5: "A dimmed chip is disabled". The surface's still-pressing `dimmed` is for `MenuRow locked` (`pressable-surface/LEDGER.md` line 4). The migration maps chip `dimmed` → surface `disabled` (Observed).
- Missed by the review: a `disabled` (not `dimmed`) Chip draws at full opacity: the root dims only on `dimmed` (`chip/index.tsx:172`), against the one disabled dim (`pressable-surface/LEDGER.md` line 4). Live callers: checkout reader chips while busy or in use (`tender-pane.tsx:738`), "Pick items" (`:772`), cart customer chip while loading (`cart-header.tsx:142`), card-reader dev controls (`reader-row.tsx:352`) (Observed).
- "`price-keypad/index.tsx:150-157` and `quantity-keypad/index.tsx:217-224` repeat a third copy of trigger aria": not a copy of `form/aria.ts`. The keypads are controls named by the caller's label plus their own value (`aria-labelledby={labelledBy} {ownID}`); the form aria for them runs in core's `FormAmountField`. The copy is two keypads × 8 lines (Observed). No-go standalone; folds into Q3 if the owner rules `invalid` app-wide.
- Missed by the review: `field-box`'s `invalid` state is drawn only by the two keypads (`price-keypad:207`, `quantity-keypad:223`). Input, Textarea, Select, Combobox and TreeCombobox receive `aria-invalid` from `useFormControlAria` (`form/aria.ts:69`) but their box never goes red (`input/index.tsx:50`, `textarea/index.tsx:107`, `select/index.tsx:149`, `combobox.tsx:138`, `tree-combobox.tsx:269`) (Observed). An owner ruling, Q3.
- Keypad CSS: the quantity keyframes assume "a 36 px box" (`global.css:274-278`), but the box is `fieldBox` `h-ctl` = 40 / 44 / 52 by scale step and pointer floor (`lib/scale.ts:66-77,115`; the cart cell sets no height, `core/.../cart/cells/quantity-keypad.tsx:88`). `frame.ts:20` already computes the real inset from the measured box (Observed). The first frame's clip is off by 2–8 px; cosmetic.

## Design

### A. The overlay owns "as wide as the trigger" (slice 2)

Interface added to `lib/overlay` (one file, `trigger-width.tsx`, re-exported from `lib/overlay/index.tsx`):

```ts
/** At a picker's root: holds the trigger's measured width for its panel. */
function TriggerWidthScope(props: { children: React.ReactNode }): JSX.Element;
/** On the trigger: the onLayout that records its width (a caller's own onLayout still runs). */
function useTriggerLayout(onLayout?: (e: LayoutChangeEvent) => void): (e: LayoutChangeEvent) => void;
type AnchoredOverlayProps = { /* existing */
  /** 'trigger': exactly the trigger's width (both platforms). 'at-least-trigger': native floor at
   *  max(trigger, 128 = min-w-32); the web floor stays the adapter's CSS (Radix's variable). Unset: the panel's own size. */
  fit?: 'trigger' | 'at-least-trigger';
};
```

Moves behind the seam: `select/use-layout-width.ts` (deleted), `SelectWidthContext` + `SelectLayoutContext` (`select/index.tsx:40-61`), `anchoredListWidth` / `listStyle` / `LIST_MIN_WIDTH` (`select/index.tsx:195-211`), the native `min-w-0` under a pin (`:175`), the multi floor plumbing (`:249-253`), and tree-combobox's `TreeComboboxWidthContext` + state + `contentStyle` width (`tree-combobox.tsx:53-60,92,206-215,231-238,335-340`). The overlay applies the width only to the anchored panel (the sheet is `w-full`, as today) and puts a caller's `content.style` after it (the #3827 rule).

Callers stop knowing: trigger widths, the 128 floor, native vs web for width. Select passes `fit={matchWidth ? 'trigger' : 'at-least-trigger'}`; tree-combobox passes `fit={matchWidth ? 'trigger' : undefined}`. The web single-select floor `min-w-(--radix-select-trigger-width)` stays in select's `size` (it is Radix-select CSS, conditional on `position`). Behaviour on every platform is unchanged; whether the web multi list should also get a floor is Q2.

Rejected alternative: `AnchoredOverlay` takes a measured `triggerWidth: number` and callers keep measuring. It removes the math but leaves each picker its own context pair to thread the number from trigger to content, which is the part tree-combobox and select copied.

Three adapters (single select, multi select, tree) → a real seam.

### B. The overlay owns searched-list height and the sheet caps (slice 4)

```ts
type AnchoredOverlayProps = { /* existing */
  /** A searched, virtualised list: the sheet stops at 70% of the window (SEARCH_SHEET_CAP),
   *  the native anchored panel at 300 pt; its rows size through useOverlayListFrame. */
  searched?: boolean;
};
/** Inside the overlay: the native list frame (explicit height, capped for sheet or panel); undefined on web (flex sizing). */
function useOverlayListFrame(rowCount: number, estimatedRowSize: number): ViewStyle | undefined;
```

Reads presentation from `useOverlay()` (`'bottom'` ⇔ phone today, the same decision `AnchoredOverlay` makes at `:772,784`) instead of each list calling `useIsPhone`. `lib/native-popover-sizing.ts` stays where it is; the overlay becomes its only importer. The 92% sheet cap gets a name next to it (`SHEET_CAP`) used at `overlay/index.tsx:205,221,691`; values unchanged.

Moves: `combobox.tsx:165-173,192,260-281` (sheet metrics, native maxHeight, list height, `isNative`, `useIsPhone`), `tree-combobox.tsx:328-340,420-431,470`. Stays with callers: the Android `GestureHandlerScrollView` (`combobox:291`, `tree:437`), which is not sizing and would make the overlay import gesture-handler.

Rejected alternative: an `OverlayVirtualList` module that renders the whole native/web list (frame, Root, List, Android scroll). Deeper, but it would pull `virtualized-list` and gesture-handler under `lib/overlay` and change `ListEmptyComponent` and `renderItem` plumbing in both pickers: more lines and risk than the sizing it fixes.

### C. One field frame (slice 3)

The eight wrappers, real differences (Observed, `src/form/*.tsx`):

| Wrapper | Label placement | Label press | Control wrapped in a ref'd View | Extra |
|---|---|---|---|---|
| input | above | focus/blur toggle on its own ref | no | `descriptionTone`, imperative ref |
| textarea | above | focus/blur toggle | no | imperative ref |
| switch | in a row after the control, `grow`; row `w-full` | toggle value | no | imperative ref |
| checkbox | in a row after the control, `pb-0`; row not `w-full` | toggle value | no | — |
| select | above | `focusFirstControl` (web only) | yes | `matchWidth`, `fallbackLabel`, `''` on clear |
| segmented-control | above | `focusFirstControl` | yes | `onBlur`, ref → handle, segment mapping |
| tree-combobox | above | `focusFirstControl` | yes | display text |
| option-control | above | `focusFirstControl` | yes | open state, option lifting |

Identical in all eight: `useFormControlAria` → `FormItem nativeID` → conditional `FormLabel nativeID onPress` → control with `ariaProps` → conditional `FormDescription` → `FormMessage`.

```tsx
// form/frame.tsx
type FieldFrameProps = {
  label?: string;
  description?: string;
  descriptionTone?: 'warning';
  /** Unset: the first enabled control inside takes focus (web), and the frame wraps the control in the View it searches. */
  onLabelPress?: () => void;
  /** 'above' (default): the frame draws the label over the control. 'caller': the control's row places it (switch, checkbox). */
  labelPlacement?: 'above' | 'caller';
  children: (field: { aria: ControlAria; label: (className?: string) => React.ReactNode }) => React.ReactNode;
};
```

Callers stop knowing: item ids, `useFormControlAria`, the conditional description/message, `focusFirstControl` and its View. Each wrapper keeps only its control and its value conversion. The inline rows keep their own classes (`grow` vs `pb-0`, `w-full` vs not): unifying them is a visible change nobody asked for.

Rejected alternative: a fixed `layout: 'stacked' | 'inline'` where the frame draws the inline row too. Shorter callers, but the two inline rows differ today, so either the frame grows per-caller class props or the rows change visibly.

### D. Chip on the pressable surface (slice 1)

The root, the label half and the trailing cell become `PressableSurface`s. Mapping (behaviour kept unless marked FIX):

- `disabled` / `dimmed` → surface `disabled={!!(disabled || dimmed)}` (chip line 5, line 6). FIX: a `disabled` chip now dims (`opacity-45`) like every control.
- Wash: plain or clear chip root `wash={on ? 'selected' : 'accent'}`; action chip root `wash="none"`; action halves the same `on ? 'selected' : 'accent'`; clear chip's label half and clear control `wash="none"` + their `active:opacity-70`. FIX: hover only on a fine pointer. `selected` is one new `WASH` entry (`active:bg-selected`, `web:hover:bg-selected`), also used by slice 5's SegmentedControl: two callers.
- Haptic: FIX, the surface's light press on native (none when disabled; the split root has no `onPress`, so one tap gives one haptic).
- `sm` band → `minTarget={sm}` on each press target (chip line 17).
- Kept as chip props passed through: `aria-pressed` / native `aria-selected` via `selectedState(on)` (chip line 12; never the surface's `selected`, which would put `aria-selected` on a web button), explicit `tabIndex`, `accessible={trail ? false : undefined}` (line 7), `onPointerDown` stop and `stopPropagation` on the trailing cell (lines 1, 18), context-menu long press (line 16), `readOnly` (line 22).
- Split chip dims once: the root carries the surface dim; the halves pass `disabled` but override the dim with `opacity-100` in `className` (the surface's `className` merges last), so the pill is not dimmed twice.

### E. SegmentedControl, Stat, CodeChip on the surface (slice 5)

- SegmentedControl segment → `PressableSurface role="radio" selected wash={selected ? 'selected' : 'accent'}`; `aria-checked` comes from the surface's role mapping (unchanged output). Visible change: press feedback `active:opacity-70` → the accent wash (Q1). Gains haptic and the fine-pointer hover.
- Stat → `PressableSurface wash="accent"`: hover `bg-accent/50` → `bg-accent` (the one hover since `pressable-surface` line 10).
- CodeChip → one more `WASH` entry `bad` (`active:bg-bad/20`, `web:hover:bg-bad/20`), which is its current hover; gains the fine-pointer gate.

### F. Keypad grow clip (slice 6)

`GrowKeypad` already measures the box per open (`frame.ts`). It sets `--grow-cell` (its `cell` prop), `--grow-row` (`ROW`) and `--grow-inset` (`(ROW − box.height)/2`) on the panel's style; the four keyframes in `apps/main/global.css:279-296` read `var(--grow-inset)` etc. instead of `6px`/`42px`/`48px`. Keyframes stay in CSS (the web animation lives there, and native has no grow animation).

### Not done: OverlayShell file split (d)

827 lines, 16 `isWeb` (Observed). A split would need a third shared file for the context, props, scrim press and dismiss ref that both branches use; `jest.config.js` maps `react-native` to `react-native-web` and has no platform extensions, so both test files would need re-pointing (`index.test.tsx:21` already does this for `sheet-focus-scope`). In the last 6 weeks 9 commits touched the file (#3074 … #3679); none was a web change breaking native or the reverse (Inferred from the commit titles). Revisit if one does.

## Slices

Ordered by fix-churn saved per line. Lines are added production lines (tests, gallery stories and docs excluded). Visual-proof routine for every slice: the **Gallery** check (web Chromium, density × pointer × theme cells, phone via `DeviceScope`) must be green **without** the `gallery:update-baselines` label for a behaviour-preserving slice; a slice that changes a drawn state adds the label at PR creation and lists every changed cell. The gallery has no native cells, so native sameness is proven by the `*.native.test.tsx` suites plus device captures (iPad, iPhone or Pixel) in the PR body, before and after.

### Slice 1: Chip presses on the pressable surface
- Repo/lane: monorepo, `main`.
- Files: `packages/components/src/chip/index.tsx`, `pressable-surface/index.tsx` (one `WASH` entry), `chip/LEDGER.md`, `pressable-surface/LEDGER.md`, `chip/gallery.tsx` (a `disabled` story), tests.
- Change: Design D. Fixes three named defects: (1) hover sticks on touch web, (2) no press haptic on native, (3) a `disabled` chip is not dimmed.
- Lines: ~90.
- Tests: pinning, kept green: `chip/index.test.tsx`, `chip/as-child.test.tsx`, `pressable-surface/pressable-surface.test.tsx`; core importers (run each, one at a time): `pos/products/filter-bar.test.tsx`, `pos/cart/cart-header.test.tsx`, `pos/cart/customer.test.tsx`, `components/product/filter-bar/pills.test.tsx`, `coupons/filter-bar/pills.test.tsx`, `reports/hero/index.test.tsx`, `components/order/query-filters.test.tsx`. New failing tests first (through `Chip`): coarse pointer → no `hover:` class on any press target, fine → present; one `hapticPress` per enabled press, none disabled, none on a split root; `disabled` root carries `opacity-45`, split halves are not dimmed twice. Deleted (read source past the interface): `index.test.tsx:230-241` ("keeps the split wrapper out of the tree… read from source") and `:321-327` ("fills each cell on its own… read from source"), replaced by render assertions. `:97-115` gets a `DeviceScope pointer="fine"` wrapper.
- Risk: low. Money path: no money logic; the tender screen's chips dim while busy (the fix).
- Depends on: nothing.
- Sameness: gallery `chip--*` cells unchanged (no `disabled` cell exists today; the new `chip--disabled` cells are the one addition, label at creation). iPad capture of the POS filter bar and cart customer chip (split) before/after.

### Slice 2: The overlay sizes a picker's panel against its trigger
- Repo/lane: monorepo, `main`.
- Files: new `lib/overlay/trigger-width.tsx`; `lib/overlay/index.tsx` (`fit` prop, ~15 lines); `select/index.tsx`, `select/select-multi.tsx`, delete `select/use-layout-width.ts`; `tree-combobox/tree-combobox.tsx`; LEDGERs `select` (24, 25 point at the overlay), `tree-combobox` (6), `popover` (new line).
- Change: Design A. Behaviour-preserving.
- Lines: ~70 added (≈ 90 deleted).
- Tests: pinning: `select/select.test.tsx` (the `it.each` blocks at ~156-240 "the anchored list on ios … is floored at its trigger", "the multi-select list on ios …", `:251`, `:267` caller style keeps the floor), `tree-combobox/tree-combobox.native.test.tsx`, `form/select.test.tsx`, `tabs` tests (OptionSelect `matchWidth`). New through `AnchoredOverlay` in `lib/anchored-overlay.test.tsx`: `fit='trigger'` pins on both platforms; `'at-least-trigger'` floors natively at max(trigger, 128) and adds nothing on web; a caller style comes after the width; the sheet gets no width. Deleted: none (no test reaches the removed contexts).
- Risk: medium (every select and tree picker). Money path: no (the variation popover feeds the cart, but no money logic).
- Depends on: nothing; independent of slice 1.
- Sameness: gallery `select--*`, `tree-combobox--*`, `form--*`, `tabs` phone cells unchanged, no label. iPad captures of the #3804 scenario (variation dropdown with short attributes), a settings `FormSelect`, the category `FormTreeCombobox`; a phone capture of a select sheet.

### Slice 3: One field frame for the form wrappers
- Repo/lane: monorepo, `main`.
- Files: new `form/frame.tsx`; `form/{input,textarea,switch,checkbox,select,segmented-control,tree-combobox,option-control}.tsx`; `form/common.tsx` (`focusFirstControl` becomes frame-private); `form/LEDGER.md`.
- Change: Design C. Behaviour-preserving.
- Lines: ~140 added (≈ 170 deleted).
- Tests: pinning: `form/label.web.test.tsx` (label press and aria ids for every wrapper), `form/segmented-control.test.tsx`, `form/select.test.tsx`, `form/option-control.test.tsx`, `form/clear-parity.test.tsx`, `form/saved-mark.test.tsx`; core: `components/customer/tax-ids-form.test.tsx` (warning tone), `property-row/property-row.test.tsx` (adopted enclosing item). New `form/frame.test.tsx` through the frame: ids only for rendered nodes, default label press focuses the first enabled control, `labelPlacement='caller'` hands a wired label, description tone, message. Deleted: `form/skin.test.ts` (reads `common.tsx`, `switch.tsx`, `checkbox.tsx` source), replaced by render assertions in `frame.test.tsx` (item `gap-1.5`, label `py-1`, no `px-1` on the item).
- Risk: low–medium (every settings and edit form). Money path: no.
- Depends on: nothing. If Q3 is ruled A, slice 7 builds on this frame.
- Sameness: gallery `form--*` (38 cells) unchanged, no label. Native: an iPad capture of Cart Settings (switches, checkbox) and a coupon edit form before/after.

### Slice 4: The overlay sizes a searched list and names both sheet caps
- Repo/lane: monorepo, `main`.
- Files: `lib/overlay/index.tsx` (`searched`, `useOverlayListFrame`, `SHEET_CAP`), `combobox/combobox.tsx`, `tree-combobox/tree-combobox.tsx`, `chip/as-child.test.tsx` mock path, LEDGERs `combobox` (3, 4, 6), `tree-combobox` (10), `popover`.
- Change: Design B. Behaviour-preserving.
- Lines: ~60 added (≈ 70 deleted).
- Tests: pinning: `combobox/combobox.native.test.tsx:169,243,343` (caps, shrinks, `maxHeight: 538` sheet), `tree-combobox/tree-combobox.native.test.tsx:160,197`, `lib/native-popover-sizing.test.ts`, `lib/overlay/index.test.tsx` and `index.native.test.tsx` (92%). New in `lib/anchored-overlay.test.tsx`: `searched` caps the sheet at 70% and the native panel at 300; `useOverlayListFrame` gives the sheet cap on `bottom`, the panel cap on `anchored`, undefined on web, room for one empty row. Deleted: none.
- Risk: medium (customer, product, category, currency pickers). Money path: no.
- Depends on: slice 2 (same file region of `AnchoredOverlay`; avoid a conflict, not a logic dependency).
- Sameness: gallery `combobox--*`, `tree-combobox--*` unchanged, no label. Pixel and iPhone captures of the customer picker sheet with the keyboard up, and an iPad capture of the anchored category tree.

### Slice 5: SegmentedControl, Stat and CodeChip press on the surface
- Repo/lane: monorepo, `main`.
- Files: `segmented-control/index.tsx`, `stat/index.tsx`, `code-chip/index.tsx`, `pressable-surface/index.tsx` (`bad` wash), their LEDGERs.
- Change: Design E. Fixes sticky hover on touch web for all three; gains haptic. Visible: SegmentedControl press feedback (Q1), Stat hover step.
- Lines: ~45.
- Tests: pinning: `segmented-control/index.test.tsx` (one ink, tinted block, hug, tab stop, focus handle), `form/segmented-control.test.tsx`, core `pos/checkout/column/checkout-column.test.tsx` ("the header's segmented control hugs"), core `health/database.test.tsx` (Stat, CodeChip importers). New: coarse pointer → no hover class; one haptic per press; Space on a segment is a no-op when selected; new `stat/index.test.tsx` and `code-chip/index.test.tsx` (button role and name when pressable, a plain View otherwise, hover gated); neither module has a test today (Observed). Deleted: none.
- Risk: low. Money path: the tender's Payments | Legacy header is a SegmentedControl (no money logic).
- Depends on: slice 1 (the `selected` wash entry).
- Sameness: gallery `segmented-control--*` (95 cells) unchanged (`:active` and hover are not shot), no label. Stat and CodeChip have no gallery cells (Observed): a web capture of Store health › Logs and Database at a fine pointer, hovering a stat and a code. iPad capture of the tender header.

### Slice 6: The keypad's grow starts from the measured box
- Repo/lane: monorepo, `main`.
- Files: `grow-keypad/index.tsx` (three CSS variables on the panel style, web only), `apps/main/global.css:274-296`, `grow-keypad/LEDGER.md`.
- Change: Design F. Fixes the stale 36 px assumption (first frame off by 2–8 px at 40/44/52 px boxes).
- Lines: ~20.
- Tests: pinning: `grow-keypad/frame.test.ts`, `price-keypad/index.test.tsx`, `quantity-keypad/index.test.tsx`. New: the panel's style carries `--grow-inset` = (48 − box)/2 for a measured box. Deleted: none.
- Risk: low. Money path: the cart's quantity and price keypads (animation only).
- Depends on: nothing.
- Sameness: no gallery cell shoots an animation; a web screen recording of the cart quantity and price opening at Compact and Spacious in the PR body.

Total: 6 slices, ~425 added production lines (≈ 400 deleted). Slice 7 exists only if Q3 is ruled A.

## Cross-repo ordering

Monorepo only. Within it: slice 1 before 5 (wash entry); slice 2 before 4 (same `AnchoredOverlay` lines). Slices 1, 2, 3 and 6 are independent and can open in any order, one at a time per the review-round law. Out of order, the only break is a merge conflict, never behaviour.

## Implementer brief: slice 1

**Goal.** Make `Chip` (`packages/components/src/chip/index.tsx`) render its three press targets on the library's one `PressableSurface`, fixing three defects without changing any other drawn state: (1) on touch web a chip keeps its hover wash after a tap (its `web:hover:` classes are not gated on a fine pointer); (2) a chip gives no light press haptic on native; (3) a `disabled` chip (as opposed to `dimmed`) is drawn at full opacity.

**Setup.** Work in a new git worktree of `wcpos/monorepo` branched from a freshly pulled `origin/main`. Lane `main`. Read first: `.claude/rules/design.mdc` and `CODING_STANDARDS.md` § Design; `packages/components/src/chip/LEDGER.md` (every line is a constraint, especially 1, 5, 6, 7, 12, 16, 17, 18, 22, 23, 24); `packages/components/src/pressable-surface/index.tsx` and its `LEDGER.md`.

**Files you may touch.** `chip/index.tsx`, `chip/index.test.tsx`, `chip/gallery.tsx` (add one `disabled` story), `chip/LEDGER.md` (new lines for the three fixes, the next numbers), `pressable-surface/index.tsx` (add exactly one `WASH` entry, `selected: ['active:bg-selected', 'web:hover:bg-selected']`), `pressable-surface/pressable-surface.test.tsx` (add `selected` to the wash table), `pressable-surface/LEDGER.md` (one line). Nothing else. Do not change any Chip prop, prop value, default, variant or testID; do not touch callers in `packages/core`.

**Mapping.**
- Root, label half, trailing cell: each a `PressableSurface`.
- `disabled={!!(disabled || dimmed)}` on each (a dimmed chip is disabled, chip line 5; always a boolean, line 6).
- Wash: plain or clear chip root `on ? 'selected' : 'accent'`; action chip root `'none'`; action label half and action cell `on ? 'selected' : 'accent'`; clear chip label half and clear control `'none'`, keeping their `active:opacity-70`. Remove the chip's literal `active:bg-*` / `web:hover:bg-*` classes that the wash now supplies.
- `minTarget={sm}` on each press target, replacing the hand-placed `<MinTargetBand />`.
- Pass through as props, unchanged: `selectedState(on)` (never the surface's `selected`), the explicit `tabIndex`, `accessible={trail ? false : undefined}`, `role` (button only when it is one; none on a split root or read-only chip), the context-menu handler, `onLongPress`, the trailing cell's `stopPropagation` and `onPointerDown` stop.
- Split chip dims once: the root's surface dims; give each half `className` ending in `opacity-100` so the surface's own dim on the half is overridden (the surface merges `className` last). Comment why.

**Test-first steps** (run with `--maxWorkers=2`, one suite at a time):
1. In `chip/index.test.tsx` add failing tests: (a) under `DeviceScope pointer="coarse"` no press target's classes contain `hover:`; under `pointer="fine"` the root carries `web:hover:bg-accent` (off) / `web:hover:bg-selected` (on); (b) with `expo-haptics` mocked, one press on an enabled plain chip, on a split label half and on a trailing cell each call `impactAsync` once; a disabled or dimmed chip none; (c) `<Chip disabled />` root carries `opacity-45`; with `onClear`, the halves carry `opacity-100`. Run: `pnpm --filter @wcpos/components test -- --maxWorkers=2 src/chip` and see them fail.
2. Implement the mapping. Re-run until green.
3. Delete the two source-reading tests (`index.test.tsx` "keeps the split wrapper out of the tree, floors the clear target and forwards a boolean disabled" and "fills each cell on its own, never the pill (read from source)"); cover what they pinned through rendering (wrapper `tabindex=-1` and not accessible, the clear control's `min-w-8` / `min-w-ctl`, the action cell's `border-l`). Wrap the existing "size %s sets the height…" test in `DeviceScope pointer="fine"`.
4. Run `src/chip`, `src/pressable-surface`, then each core importer one at a time: `pnpm --filter @wcpos/core test -- --maxWorkers=2 <path>` for `pos/products/filter-bar.test.tsx`, `pos/cart/cart-header.test.tsx`, `pos/cart/customer.test.tsx`, `components/product/filter-bar/pills.test.tsx`, `coupons/filter-bar/pills.test.tsx`, `reports/hero/index.test.tsx`, `components/order/query-filters.test.tsx`. Then `pnpm --filter @wcpos/components typecheck` and `lint`.

**Budget.** 150 added production lines (tests, gallery story, LEDGERs excluded). Stop at the budget and report; do not raise it.

**Definition of done.** All suites above green; typecheck and lint clean; PR opened against `main` with the `gallery:update-baselines` label at creation (only the new `chip--disabled` cells may change; any other changed cell is a regression to fix); the PR body names the three defects, the failing tests that proved them, and has iPad captures of the POS filter bar and the cart customer chip before and after. Money-path note in the body: no money logic; tender-screen chips now dim while busy.

## Open questions for the project manager

1. **SegmentedControl press feedback (slice 5).** Today a segment presses with `active:opacity-70`; on the surface it presses with the accent wash every row, button and chip uses. A) take the surface's wash (consistent app-wide; only the pressed instant changes); B) keep opacity via `wash="none"`, which also loses the fine-pointer hover gate, so the sticky hover stays. **Pick A.**
2. **Web multi-select floor (slice 2).** Natively both select lists floor at the trigger; on web only the single list does (Radix select's CSS variable). A) keep slice 2 behaviour-preserving and leave web multi as is; B) give the popover adapter `min-w-(--radix-popover-trigger-width)` in the same slice. **Pick A**, unless the `select--multi-open` gallery cells show truncated labels, then B as a named defect.
3. **Form errors and the red box (owner ruling).** Only the keypads draw `field-box`'s `invalid` state; every other field shows an error by label colour and message only, though the control already receives `aria-invalid`. A) every field box draws `invalid` on a form error (slice 7 on top of slice 3: `fieldBox` resolves its state from `disabled / invalid / open / tone` once, ~60 lines, every form's error state changes visibly, gallery label); B) leave as is. **Pick A**, but it needs the owner's word: it changes every form.
