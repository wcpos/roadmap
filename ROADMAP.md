# WCPOS Roadmap

The product roadmap for WCPOS and WCPOS Pro, kept in sync with the
[Roadmap board](https://github.com/orgs/wcpos/projects/4) by Drucker (the PM agent).
Human prose lives outside the generated markers and is never touched by automation;
the generated block is updated via PR by the board-ops executor (`roadmap_doc_edit`
decisions) and reviewed like any other change.

**Release cadence: one dot release per month.**

Status mapping: **Expedite/Now** = current milestone (In Progress), **Next** = Up Next,
**Later** = Backlog, **Shipped** = recently Done (auto-pruned).

## 🚨 Expedite

Critical issues that jump the queue (`priority/P0`):
- Org security P0s (leaked credential removal, TLS validation) — ship immediately, not release-gated
- Fiscal compliance Phase 1 (NF525/VeriFactu) — release **v2.2.0** (wcpos/roadmap#225), due 2026-12-31 (VeriFactu deadline Jan 2027). Moved from v2.1.0 on 2026-12-05 (Paul, 5 Dec 2026, quoted on wcpos/roadmap#640: "v2.1.0 is going to be the permissions release, we will do fiscal compliance in v2.2.0"). The plugin repos still carry it as the `Compliance / Fiscalization` milestone until the sync heals them

## Now

**v2.0.0 — A new register, checkout and cash drawer** · no fixed date:
the date follows the work (Paul, 2026-09-11). Ships from `next` stamped `2.0.0` (it was developed
as `1.11.0`; renumbered 2026-09-28, see wcpos/roadmap#363): the new register UI,
a checkout that belongs to the POS (cash, split payments, card terminals at the
till), registers and cash-drawer sessions in Free, saved closures, the customer
display, and the fiscal groundwork every European regime needs. Requires
WooCommerce 9.0. Release issue: wcpos/roadmap#195.

**v1.11.x** — rolling patches for the shipped 1.11 line on `main` (no fixed date). The 1.10
line was re-cut as 1.11.0 on 2026-10-14, the last update before 2.0.

## Next

**v2.1.0 — Control what each cashier can do** (wcpos/roadmap#452) · no fixed date:
POS permissions per role, enforced by the store and reflected at the till: refunds,
discounts, line prices, voids, whole pages such as Reports, and only your own sales.
Filed 2026-10-19 on Paul's ask. It became the first minor after WCPOS 2.0 on 2026-12-05,
when the two releases swapped (Paul: "v2.1.0 is going to be the permissions release").
Run record: wcpos/roadmap#705.

**v2.2.0 — Fiscal compliance** (wcpos/roadmap#225) · due 2026-12-31: signed and
hash-chained records, gap-free numbering, official closure reports, audit-file export
and tax-authority reporting, France and Spain first, built on the fiscal groundwork
2.0 ships. Renumbered from v1.12.0 on 2026-09-30 and from v2.1.0 on 2026-12-05.

**v2.3.0 — Works with your other plugins** (wcpos/roadmap#226) · no date yet:
loyalty, gift cards, subscriptions, email lists and pricing rules at the till.
Renumbered from v1.13.0 on 2026-09-30 and from v2.2.0 on 2026-10-19; it follows 2.2.0.

## Later

_Nothing scheduled beyond the three releases above._

## Shipped

Recently completed work.

<!-- BEGIN:generated -->
_The sections above this marker are curated by humans. Drucker's roadmap automation
will maintain machine-derived listings here (issue links per lane, milestone progress)
once the autonomy phase is enabled. Until then this block is intentionally empty._
<!-- END:generated -->
