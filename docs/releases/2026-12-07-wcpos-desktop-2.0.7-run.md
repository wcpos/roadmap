# 2.0 train: desktop 2.0.7 (app 2.0.5), run record (2026-12-07)

Written by the electron worker on 7 Dec 2026. The other legs of app 2.0.5 are `2026-12-07-wcpos-app-2.0.5-run.md` (web) and `2026-12-07-wcpos-app-2.0.5-native-run.md` (iOS and Android). Times are UTC.

## Word

Paul, 7 Dec 2026, after app 2.0.5 went out web-only: "This should be done automatically when the web bundle updates, that's what a release is". The desk read his word for app 2.0.5 as covering desktop. The desk ran every gated step (dispatch and publish) itself.

## Checklist (desktop boxes)

- [x] **C4. Electron `release/2.0.7`.** In electron#667, `package.json` went from 2.0.6 to 2.0.7, and `.monorepo-ref` went from `v2.0.2` to `v2.0.5` (a tag). The PR also carries a byte copy of `src/main/redact.ts` from monorepo `packages/utils/src/logger/redact.ts` at v2.0.5 (monorepo#3974). Without it, the drift check's `exact` relation is red at the new pin. The desk accepted this.
- [x] **Local checks on the PR head (this machine).**
  - `pnpm test`, `tsc`, `pnpm lint` and `node scripts/check-monorepo-drift.mjs` at v2.0.5 were all green.
  - The renderer was built from the pin with `pnpm --filter @wcpos/main build:electron` on a v2.0.5 checkout, then `electron-forge package` ran on Node 24.
  - The packaged app passed the smoke test, and the renderer entry file in the packed app was byte-identical to the pin build.
  - Evidence: electron#667 comment 7483859492.
- [x] **Feed dry check before publish.** All 6 queries served v2.0.6, and the content-length matched the rebuilt v2.0.6 bodies (1905 / 1901 / 2250 / 1993 / 2007 / 1790).
- [x] **E1. Electron.**
  - Drift was green at v2.0.5.
  - #667 merged at `3c82de5e5b6de9ef5045816c64ae6c9d5a9d5a64` (desk approval, `--match-head-commit`).
  - The desk dispatched `gh workflow run tag-and-release.yml -R wcpos/electron --ref main -f platform=all` as run 47833375754 (13:41:52Z to 14:01:06Z, head `3c82de5e`). All 7 jobs succeeded: build-expo, validate-flathub-extra-data, publish-macos, publish-macos-arm64, publish-windows, publish-linux and release-notes.
  - The draft had 9 assets: `RELEASES`, `WCPOS-2.0.7-arm64.dmg`, `WCPOS-2.0.7-x64.dmg`, `WCPOS-2.0.7-Setup.exe`, `WooCommercePOS-2.0.7-full.nupkg`, `WCPOS-darwin-arm64-2.0.7.zip`, `WCPOS-darwin-x64-2.0.7.zip`, `woocommerce-pos_2.0.7_amd64.deb` and `woocommerce-pos-2.0.7-1.x86_64.rpm`.
  - The notes are app 2.0.5's, and the footer reads "Desktop build of WCPOS app **2.0.5**".
  - The desk published it at 14:02:32Z with `gh release edit v2.0.7 -R wcpos/electron --draft=false --latest --target 3c82de5e…`. Tag `v2.0.7` points to `3c82de5e5b6de9ef5045816c64ae6c9d5a9d5a64`, and `releases/latest` is v2.0.7.
- [x] **Feed check after publish (14:04:35Z).** This is a headers-only `curl -sI` on `updates.wcpos.com/electron/<platform>/2.0.5`. Every query answers 200, with a content-length equal to the body rebuilt from the v2.0.7 release:

  | Query | Expected (v2.0.7) | Live | v2.0.6 would be |
  |---|---|---|---|
  | darwin-arm64 | 3645 | 3645 | 1905 |
  | darwin-x64 | 3641 | 3641 | 1901 |
  | win32-x64 | 3990 | 3990 | 2250 |
  | linux-x64 `?format=deb` | 3733 | 3733 | 1993 |
  | linux-x64 `?format=rpm` | 3747 | 3747 | 2007 |
  | linux-x64 (no format) | 3530 | 3530 | 1790 |

  The rebuild was validated first: it reproduces electron's `src/main/fixtures/update-feed-2.0.6.json` lengths exactly.

## Notes worth keeping

- **A pin bump can turn drift red on its own.** When the monorepo changes a file that electron mirrors byte for byte (an `exact` relation in `scripts/check-monorepo-drift.mjs`), the copy must land in the same PR as the pin. As a separate PR it is red at the old pin.
- **There is no `latest` input on main's Publish.** `tag-and-release.yml` on `main` takes only `monorepo_ref` and `platform`; only `1.11.x` has `latest`. Publish with `gh release edit … --draft=false --latest --target <merge sha>`. The draft's `target_commitish` is `main` until it is published.
- **App 2.0.3 and 2.0.4 never got a desktop build.** Desktop went from app 2.0.2 straight to 2.0.5.
- **Job 2 is in progress:** the electron `desktop-follow.yml` listens for the monorepo's `monorepo-app-released` (spec: `~/agent/handoff/electron-desktop-follow-2026-12-07/spec.md`). Until it ships, C4 stays by hand.
