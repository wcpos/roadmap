# CI workflows: one home in wcpos/.github, monorepo shell out of YAML

Sources read: detached `origin/main` checkouts dated 2026-12-02…04 (dotgithub read at `origin/main` e652e68, 2026-12-02; local clone is at 78baef7, 2026-10-23). Read-only `gh` used for rulesets, PR states and run logs. Abbreviations: F = Free (`woocommerce-pos`), P = Pro, X = the seven terminal extensions, T = `terminal-extension-template`, M = monorepo, G = `wcpos/.github`.

## Verdicts

| Candidate / workflow | Verdict | Reason |
|---|---|---|
| (a) extension **conformance** job (X×7 + T) | **Go** | Same job in 8 repos; differences reduce to 5 inputs. Cheapest, test-only. "Pro main, not next" was fixed 7 times and T still has `next`. |
| (a) **push-js-strings / push-php-strings** (F, P, electron, M: 6 callers) | **Go** | Same mechanism; differences are the file list, event type, POT payload. |
| (a) **update-translations** (F, P, electron, M) | **Go** | Differences are the file and one edit command (+ electron's CDN wait). F/P carry a script-injection pattern the other two fixed. |
| (a) **update-pot** (F, P) | **Go, narrowed** to F+P | Differences are slug, package name, token repo. P lacks F's auto-merge step. stripe/sumup are a different, simpler variant: they stay. |
| (a) **add-to-roadmap** (F, P, electron, M) | **Go** | Identical except action pins and P's client-id. |
| (a) extension **release** (windcave, payarc, mollie, mercadopago, sumup, T) | **Go, narrowed** | 4 near-identical, sumup an older variant, T minimal. stripe, square, paypal-reader are legitimately different (PHP-Scoper builds, staged smoke tests, own build script). |
| (a) **update-test-matrix** (F, P) | **Go** | Differences are a token repo name plus fixes each side has that the other lacks. |
| (a) **deploy-dev** (F, P) | **Go, narrowed** to the deploy job | Build steps differ legitimately. The deploy job and remote install script are the same, and the 11-25 hardening landed as 3+3 parallel commits. |
| (a) **lane-coverage** (F, P) | **Go, narrowed**: direct port first, move later | Workflow byte-identical. The scanner has diverged. Moving it is ~860 lines, over the 600 law. |
| (a) **merge-gate** (F, P, M) | **No-go for sharing**; one direct fix in P | The three `merge-gate.sh` differ in logic, not inputs (502/367/286 lines). P lacks two of F's stricter bot-PR checks. |
| (a) **tests-php / tests-js** (F, P) | **No-go** | Different structure (F shards smoke 4 ways, P has Jest and no shards; 339 diff lines). Not a few inputs. |
| (a) F/P **release, manual-release** | **No-go** | Different channels: F has wporg and readme notes; P has a private zip, checksum manifest and draft→publish. |
| (a) **dependency-review** (F, X×2, M, electron) | **No-go** | The differences are the `on.paths` filters (which must stay in the caller) and electron's allow-list. The shared job would be ~8 lines. |
| (a) review-gate / dependabot-auto-merge | **Already shared**; stubs need two fixes and the pin policy | stripe and windcave carry the broken dispatch line. |
| (a) caller pinning | **SHA + `# vX.Y.Z` comment, Dependabot bumps** | See Design §Pinning and Q1. |
| (b) M: shell out of `deploy`, `test`, `e2e-native`, `publish-web-bundle` | **Go, narrowed** | Move blocks the test executes or text-matches, or that are ≥20 lines. Leave short glue inline. Keep the expression evaluator (it tests `if:`/concurrency, which stay YAML). |
| (c) P `update-test-matrix` missing #2754 | **Confirmed; fixed by sharing; no direct slice** | The guard is inert today because the PHP 8.6 images now exist. See Corrections. |
| (c) `scripts/lane-coverage.php` divergence | **Confirmed; direct port slice first** | See lane-coverage above. |

## Corrections

- **"55 review-gate pin-bump commits in three weeks"**: wrong period. Observed 63 commits touching `review-gate*.yml` in 7 repos. 57 fall in 7 days, 10-17→10-23 (the rollout). 5 fall on 11-07→11-09. 1 since 11-13, and that one is payarc #50 (a dispatch fix, not a pin). Every caller has been at `78baef7` since 10-23. The cost is per rollout, and it comes back with each new shared workflow. That makes the pinning policy the real question.
- **Stubs vs README**: Observed. `dotgithub:stubs/review-gate.yml:23` and `stubs/review-gate-publish.yml:14,24` say `@main`. `stubs/README.md` says "Pin both stubs … to a commit SHA". The installed callers do follow the README (e.g. `woocommerce-pos/.github/workflows/review-gate.yml:23` `@78baef7…`). `dependabot-auto-merge` callers are `@main` in 6 repos. review-gate.yml is unchanged between 78baef7 and e652e68 (Observed `git diff --stat`).
- **"Only review-gate and dependabot use the shared repo"**: true. Also electron `tag-and-release.yml:128` uses `wcpos/monorepo/.github/actions/setup-monorepo@main` (a cross-repo composite at `@main`). Observed.
- **Monorepo "tested as YAML text"**: half right. `scripts/ci-workflows.test.mjs` (4,606 lines, 115 tests) does assert 35 regexes on `step.run` text. It also *executes* extracted shell 58 times (`runShell(step.run…)`), after rewriting `${{ }}` and hard-coded paths in the text, e.g. `:445-448`, `:1421-1424`, `:1458`. The expression evaluator (`:29-67`) evaluates `if:`, concurrency and env expressions (`:2122`, `:2510`, `:2743`, `:3077`). Those stay in YAML, so moving shell does not retire it. "70 blocks" counts multi-line `run:` only (deploy 21, e2e-native 24, test 13, publish 12; Observed). It misses the two `reactivecircus/android-emulator-runner` `script:` blocks (`e2e-native.yml:769`, `:1617`). Those run each line in a separate shell and are the most fragile of all.
- **"Four steps already moved"**: confirmed. `deploy.yml:157,304,512` and `merge-gate.yml:63` call `.github/scripts/{main-push-e2e-proof,main-push-e2e-superseded,merge-gate}.sh`.
- **(c) #2754 urgency**: P lacks the guard (Observed: `pro update-test-matrix.yml:62` writes `experimental=$PHP_LATEST_MINOR` unguarded; F `:63-71`). The images now exist: both repos' bot PRs (F #2690, P #846, open since 11-19) ran the PHP 8.6 job for 8–27 min. So the guard cannot bite until the next PHP minor. **But both PRs are red on real PHP 8.6 test failures**: F has 15 errors and 1 failure in 9,112 tests (run 47302679222); P has 1 error (run 47302925997). So WP 7.1.5 / WC 11.3.1 pins have not landed in either repo for 15 days. That is outside this workstream (plugin PHP 8.6 compatibility). The PM should give it its own PR.
- **Drift is two-way, not just "P lacks #2754"**: P has fixes F lacks. F `update-test-matrix.yml:85-91` greps for "alpha" over a possibly multi-line RC list and blanks every RC. A multi-line value written to `GITHUB_OUTPUT` without a delimiter is malformed (Inferred). P `:77-83` filters and takes the top version. P also validates the matrix before opening the PR (`:248-250`).
- **lane-coverage**: confirmed both ways. F has 8 scanner fixes since 08-14 that P lacks: route subtrees, routeless `WP_REST_Request`, `renames`, per-method judged lanes (P's class-lane union can clear v1-only cases), and storefront scope. P has the `wc-analytics → wca` lane (#888) that F lacks (`lane-coverage.php:52` F vs `:43` P). The regression tests are 403 vs 125 lines.

**Real defects found** (fix slice named):
- stripe and windcave `review-gate.yml:26` pass `${{ inputs.pr || 0 }}` without `fromJSON`. A manual `gh workflow run review-gate.yml -f pr=N` fails validation, the bug payarc fixed on 12-04 (#50). Observed. Fixed in slices 2 and 7.
- sumup `update-pot.yml:37` writes the POT header as "WooCommerce POS Email Invoice Gateway" with the bug tracker `wcpos/email-invoice-gateway`. The committed POT carries it. Observed. Fixed in slice 6.
- sumup `release.yml:88` creates the release *before* building the zip (`:92`), and `:55-58` skips any version whose tag exists. A failed zip step leaves an asset-less release that no later push repairs. Inferred; windcave-style repair logic is absent. Fixed by slice 20.
- P POT PRs do not auto-merge. F `update-pot.yml:131-139` arms it and P has no such step. Observed: F #2875–#2907 merged by `wcpos-bot` within 1 min; P #840–#931 sat 1 h to 2 days and were merged by `kilbot` or `wcpos-mini`. Fixed by slice 12.
- F and P `update-translations.yml:25,38` / `:27,43` interpolate `github.event.client_payload.version` straight into `run:` (script-injection pattern). electron and M moved it to `env:`. Observed; the sender needs repo write, so low severity. Fixed by slices 11 and 12.
- P `merge-gate.sh:85-97` accepts a bot translation PR whose added line merely *contains* `TRANSLATION_VERSION` and `'$version'`, so trailing code on that line passes. F `:68-102` anchors the whole line. P's promotion check compares the owner, not the repository (`:41-44` vs F). Observed. Fixed by slice 27.
- T `test.yml:33` checks out Pro `next` (now the v2.1/v2.2 lane). Every extension uses `main`. windcave and mercadopago `test.yml:6` run on push to `next` only, so pushes to `main` run no tests. Observed. Fixed by slices 2, 3 and 9.

Observations that are not defects: sumup, mollie, square, mercadopago and T have no review-gate stubs, and their rulesets require nothing (Observed via `gh api …/rules/branches/main`). 7 extension repos and T have no `dependabot.yml`. Free's `.github/scripts/test-*.sh` (~2,600 lines) contain the same grep-the-YAML tests as the monorepo; slices 11, 22 and 23 retire four of them.

## Design

### The deepened module: a shared workflow in G
- **Interface** (what a caller must know): the `workflow_call` inputs and secrets, and the caller's obligations: files it must provide (e.g. `.wp-env.json` mapping `../woocommerce-pos-pro`; `.github/test-matrix.json`), and permissions the calling job grants. Triggers (`on:`, `paths:`), `needs:`, `if:` and the caller job's name stay in the caller.
- **Seam**: the caller's `uses: wcpos/.github/.github/workflows/<name>.yml@<sha> # vX.Y.Z` line. Every shared workflow below has ≥2 adapters (callers), so each seam is real.
- **What moves behind it**: action pins (Dependabot bumps once, in G), token minting, Pro checkout ref, packaging and release rules, PR titles that the review-gate automation exemption depends on. That last one gains locality: the exemption and the workflow that produces the exempted PR live in one repo.
- **Callers stop knowing**: which Pro branch to test against, which action SHAs are current, how a release decides "needed", what title makes a bot PR exempt.
- Type sketches:
  - `extension-conformance(slug?, php-versions='["7.4","8.3"]', phpunit-config, phpunit-filter?, phpunit-binary='vendor/bin/phpunit', composer-no-dev=false; secret WCPOS_BOT_PRIVATE_KEY)`
  - `push-translation-strings(files: newline list, event-type, pot-file?; secret TRANSLATION_APP_PRIVATE_KEY)`
  - `update-translation-version(file, edit-command, cdn-probe-url?; secret TRANSLATION_APP_PRIVATE_KEY)`
  - `update-pot(slug, package-name; secrets WCPOS_BOT_PRIVATE_KEY, TRANSLATION_APP_PRIVATE_KEY)`
  - `add-to-roadmap(; secret PROJECT_BOT_PRIVATE_KEY)`
  - `extension-release(slug?, beta-notes: versioned|next-md|changelog-unreleased, php-version?, exclude?: newline list)`; `.distignore` is honoured iff present, which preserves all six adopters (only windcave and mercadopago have one, and both honour it today; Observed)
  - `update-test-matrix(; secret WCPOS_BOT_PRIVATE_KEY)`
  - `deploy-dev-sites(package, default-sites; env secret HETZNER_SSH_KEY via environment development)`
- Public GitHub App client-ids are written as constants in G (as P already does, e.g. `pro update-test-matrix.yml:274-276`). Callers pass only private keys.
- **Alternative rejected: composite actions** (step-level). The duplicated bulk is job-level: matrix, `defaults.working-directory`, `runs-on`, token-scoped checkout. A composite action cannot hold that, so callers would keep ~70% of each copy. For release I also considered composite `check`/`publish` actions with caller-owned build steps, so stripe and square could join. Rejected: the six adopters' build is one line, and stripe and square are not planned to join.

### Pinning (callers)
- **Pick**: SHA plus a version comment, `@<40-hex> # v1.2.0`. G cuts semver releases (it has no tags today; Observed). Dependabot's `github-actions` ecosystem bumps the pin, and the existing `dependabot-auto-merge` merges non-major bumps. Inferred: Dependabot updates job-level `uses:` refs that carry a version comment. Slice 2's follow-up verifies it on the first G release after v1.0.0.
- Trade-off against a moving `@v1` tag:
  - The bump PR is a canary only for a shared workflow that runs on that PR *and* is a required check there. GitHub auto-merge waits for required checks only (Inferred from GitHub's documented behaviour). Today that holds for review-gate alone, in the 7 repos that require it: F, P, M, electron, stripe, windcave, payarc (Observed via `gh api …/rules/branches/main`). It does not hold for conformance: it is required in no repo (Observed), and a Dependabot run receives no Actions secrets, so the Pro checkout cannot run (stripe `test.yml:153-154` skips the job for `dependabot[bot]` and says why; stripe, windcave, payarc and sumup have no Dependabot secrets, Observed). Workflows triggered by push, schedule or dispatch (release, translations, update-test-matrix, deploy-dev) never run on the bump PR at all.
  - So the guard that stops a bad G change sits in G, before the tag: Cross-repo ordering rule 1 tags only a SHA that one caller has already run green. A Dependabot bump then moves each repo to a tested SHA, and the bump PR adds a canary only for review-gate.
  - The README's recorded SHA rule (`stubs/README.md`) stays true.
  - Cost: rollout waits for the weekly Dependabot run, and the 7 extension repos that have no `dependabot.yml` must gain one plus the auto-merge stub.
  - `@v1` costs nothing per repo but ships every G change to 13 repos at once. For review-gate, whose publisher holds `statuses: write`, that removes the canary.
  - Hand-bumped SHAs are the status quo that produced the 57-commit week.
- Breaking input changes are a major version. Auto-merge skips majors, so a human moves those.

### (b) Monorepo: a script per step
- **Module**: `.github/scripts/<workflow>-<purpose>.sh`. **Interface**: named env vars in; exit status, `GITHUB_OUTPUT` keys and `GITHUB_STEP_SUMMARY` text out. Every `${{ }}` that used to be interpolated into shell becomes an `env:` entry in the YAML (this also removes injection-shaped interpolation).
- **Seam**: the step's `run: bash .github/scripts/x.sh` plus its `env:` map. Two adapters exist for the twin blocks (Android and iOS jobs call the same script). The others have one caller, but the test is a second, real caller.
- **Tests**:
  - `runShell(step.run, …)` becomes `runShell('bash .github/scripts/x.sh', …)` with the same assertions.
  - The text surgery (`.replace('${{ … }}', …)`, path rewrites) is deleted.
  - `assert.match(step.run, …)` pins are deleted where a behavioural test of the script covers them, otherwise converted to one.
  - Structural tests (`needs`, `if`, `concurrency`, `env` wiring, `step.run === 'bash …'`) stay. They test YAML, which is what they should test.
  - Tests stay in `scripts/ci-workflows.test.mjs`, which `pnpm test:scripts` runs via `node --test scripts/*.test.mjs` (package.json:17). No new test runner.
- **Alternative rejected**: rewrite the shell as `.mjs` (like `scripts/ci-plan.mjs`). A pure move keeps each diff reviewable as "same text, new file". A rewrite would need behavioural equivalence evidence the owner's rules demand.

### (c)
- update-test-matrix: sharing fixes both directions. The union of fixes goes in G: F's docker-image guard, P's RC filter, and P's pre-PR validation. No direct P slice is needed because the guard is inert until the next PHP minor.
- lane-coverage: the per-repo facts (extra route→lane prefixes, current v1 routes) move into `tests/lane-coverage/annotations.json` as `route_lanes` and `current_v1_routes`. The scanner file then becomes byte-identical in F and P. Moving it to G afterwards is a pure relocation that needs the owner's lift (Q2).

## Slices

Lane: `main` for every slice; for G and X `main` is the only lane. Ordering principle: cheapest × most copies first. No slice is a money path. Release, deploy-dev, M1 and M5 touch production distribution. "Added" means added production lines (tests and docs excluded); the monorepo figures are moved shell.

### Phase 1 — conformance (8 copies)

**1. G: reusable `extension-conformance.yml` + actionlint CI + pinning README**
- Files: new `.github/workflows/extension-conformance.yml` and `.github/workflows/ci.yml`; README.md section.
- Added ~105. Risk low.
- Tests: actionlint in the new CI. The canary is slice 2's PR pinned to this branch's head SHA. No old tests.
- Behaviour check: identical step list and identical PHPUnit `Tests: N, Assertions: M` per PHP version against windcave main's last run.
- Post-merge: PM cuts G release `v1.0.0`.

**2–9. Adopt in windcave (2, canary), mercadopago (3), payarc (4), mollie (5), sumup (6), stripe (7), square (8), T (9)**
- Each PR:
  - Replaces the conformance job with a `uses:` call.
  - Re-pins review-gate and dependabot-auto-merge refs to v1.0.0's SHA (review-gate.yml is unchanged, so behaviour is unchanged).
  - Adds `.github/dependabot.yml` (github-actions, weekly, grouped) and the auto-merge stub where missing (depends on Q1). Admin precondition: the repo's "Allow auto-merge" setting is on (today only stripe and sumup; Observed via `gh api repos/wcpos/<repo> --jq .allow_auto_merge`), or the stub's `gh pr merge --auto` step fails (Inferred).
  - Puts `if: github.actor != 'dependabot[bot]'` on the calling conformance job (stripe and sumup have it today). A Dependabot run has no `WCPOS_BOT_PRIVATE_KEY`, so without it the job goes red on every bump.
- Per-repo extras:
  - windcave and mercadopago: split lint and case-collision into a `lint` job; trigger `push: [main]`.
  - sumup: fix the POT package name and URL.
  - stripe and windcave: `fromJSON(inputs.pr || 0)`.
  - square: `phpunit-binary: ../woocommerce-pos-pro/vendor/bin/phpunit`, `composer-no-dev: true`, php `["8.1","8.3"]`.
  - T: `slug: '{{PLUGIN_SLUG}}'`, `phpunit-config: phpunit.xml.dist`, `phpunit-filter: 'Tests\\'`. This drops `ref: next`.
- Added ~25–40 each (~280 total). Risk low.
- Tests: that repo's PR CI runs the reusable job. Compare the PHPUnit summary with the repo's last main run. No tests are deleted (none exist).
- Depends on slice 1 and the v1.0.0 tag. Slice 2 may open early pinned to the slice-1 branch SHA, then re-pins before merge.

### Phase 2 — translations and roadmap (F, P, electron, M)

**10. G: `push-translation-strings.yml`, `update-translation-version.yml`, `update-pot.yml`, `add-to-roadmap.yml`**
- Exact PR titles kept: `chore(i18n): update <path>.pot`, `chore: update translation version to <v>`.
- Added ~300. Risk low.
- Tests: F's `test-update-pot-pr-auth.sh` moves to G and runs in G's CI (moved, not new). Add `node --test scripts/*.test.mjs` to G CI here.
- Post-merge: tag v1.1.0.

**11. F adopt** (5 workflows)
- Added ~60, deletes ~420.
- Fixes: injection.
- Tests: `.github/scripts/test-push-js-strings.sh` reads the `files:` input instead of `cp` lines; `test-update-pot-pr-auth.sh` deleted (moved in 10).
- Verify: `workflow_dispatch` push-js-strings with `force=true` on main, then check the translations repo got the `update-js-strings` dispatch. Open a test issue and check it lands on project 4 in Triage, then close it.

**12. P adopt** (same 5)
- Added ~60.
- Fixes: injection; POT auto-merge.
- Tests: P's `test-push-js-strings.sh` and `test-update-pot-pr-auth.sh` updated or deleted as in F.
- Verify: the next POT PR merges by `wcpos-bot` without a human.

**13. electron adopt** (push-js-strings, update-translations with `cdn-probe-url`, add-to-roadmap). Added ~40.

**14. M adopt** (same 3). Added ~40.

- Cross-repo note: `next` copies of push-js/php-strings in F, P and M keep the old file until the routine main→next sync. Schedule- and dispatch-triggered workflows run from `main` only.

### Phase 3 — extension release (6 copies; production distribution)

**15. G: `extension-release.yml`**
- Content: windcave's flow — beta only by dispatch on `next`, stable only by push to `main`, tag+asset repair, single-top-level zip, `--target $GITHUB_SHA`. Inputs as in Design.
- Added ~160. Risk medium.
- Post-merge: tag v1.2.0.

**16–21. Adopt in windcave, payarc, mollie, mercadopago, sumup (fixes the asset defect), T**
- Added ~20 each.
- Tests: none exist. Verification:
  - The adoption merge push runs the skip path ("Version has not changed and ZIP asset already exists").
  - The repo's next real release: `unzip -Z1` file list equals the previous release's list modulo changed files.
  - Adopt first in whichever repo releases next.

### Phase 4 — Free/Pro maintenance

**22. G: `update-test-matrix.yml`**
- Version-decision shell goes to `scripts/update-test-matrix.sh`, and `sync-tested-up-to.sh` moves in (identical in F and P; Observed md5). Union of fixes.
- Added ~360. Risk low.
- Tests: direct script tests with stubbed `curl`/`docker`/`gh`. They replace F's and P's `test-update-test-matrix-version-logic.sh`, `-pr-auth.sh`, `-checkout-credentials.sh` and `test-sync-tested-up-to.sh`. Add a failing case first for the multi-line RC (F's defect) and for the missing docker image (P's gap).
- Post-merge: tag.

**23. F adopt**: delete the ~336-line workflow and the 4 text tests. Added ~15.

**24. P adopt**: same. Gains #2754.
- Verify both: dispatch `update-test-matrix` on main and check that the bot PR body matches today's #2690 / #846 content.

**25. F: lane-coverage scanner reads `route_lanes` / `current_v1_routes` from annotations.json**
- F's values move there unchanged.
- Added ~35. Risk low.
- Tests: `scripts/tests/test-lane-coverage.php` adds a case that a per-repo prefix maps to its lane. The PR's own lane-coverage run shows identical counts against main.

**26. P: scanner and regression tests replaced by F's (byte-identical); P's annotations get `wc-analytics → wca`**
- Added ~150 (diff of P's file). Risk low.
- Tests: P's 125-line test file is replaced by F's 403-line one. Behaviour change (intended, named): the class-lane union no longer clears v1-only cases. That can raise P's v1-only count once; the ratchet compares base and head with the same scanner, so it cannot fail on that alone. Inferred; the PR run shows it.

**27. P: `merge-gate.sh` adopts F's anchored translation-line regex and same-repository promotion check**
- Named defect; the failing case goes into `test-merge-gate.sh` first.
- Added ~25. Risk medium (the merge path for bot PRs).
- Verify: the next translations-ci PR still auto-merges.

**28. G: `deploy-dev-sites.yml`**: the deploy job, with the remote install script as a file scp'd beside the tarball (F's site validation included).
- Added ~130. Risk medium (dev sites only).

**29–30. F and P adopt** (build job stays).
- Tests: F's `test-deploy-dev-workflow.sh` (558 lines) keeps the build-job assertions; its deploy-job assertions move to G. P's `test-deploy-dev-install.sh` moves to G.
- Verify: push to main, then dev-free/dev-pro report the new commit.

**(Q2, needs the owner's lift) G: move the lane-coverage scanner, tests and workflow**
- Pure move, ~860 added. Callers' required check `REST lane coverage` becomes `<job> / REST lane coverage`, so an admin updates both rulesets in the same hour.

### Monorepo (independent of G; may run in parallel)

**M1. deploy.yml**
- Move 9 blocks (~347): `Check shard results` :781, `Update main verification ledger` :916, `Resolve E2E lane` :137, `Run E2E tests` :593/:610, `Health check` :558, `Deploy production` :214, `Get deployment URL` :246/:255, `Comment on PR` :1109, `Upload merged report` :997.
- Tests repointed: `:222-300`, `:439-497` (delete the `superseded_N` text rewrite; use env `SUPERSEDED_1..6`), `:499`, `:1005-1075`, `:1133-1190` (delete text pins `:1142-1153`, covered by `:1168-1190`), `:2207-2220`, `:2223`, `:2314-2380`, `:3116`.
- Risk medium. The PR's own run exercises the PR path. Push-only paths are covered by tests; watch the first main push.

**M2. test.yml**
- Move `Run apps/main tests` :167 + failure summary :257 (test `:2816`), `Coverage ratchet` :269, `Generate coverage summary` :326, `Prove narrowed unit tests ran` :216 (~212).
- Risk low; self-verifying on its PR.

**M3. e2e-native.yml (a), device suites**
- Android emulator `script:` :769-871, iOS `Run Maestro suite` :1263, `Boot simulator` :1202, tombstone collection (~290).
- Tests `:3209-3349`, `:3478`, `:3809-4377`, `:4202-4314`, `:1670`.
- Risk medium: emulator-runner ran each line in its own shell. The script must keep per-line failure semantics (`set -e`) and must not gain state that lines previously did not share.
- Verify: dispatch on the branch for both device classes.

**M4. e2e-native.yml (b), helpers and gates**
- Twins merged into one script each: `Surface app errors` :982/:1495, `Upload app-error report` :1007/:1497, `Flow timing triage` :914/:1441.
- Gates: `Check native results` :1680, `Update main native ledger` :1738, `Refuse an unrequested EAS build` :357, `Recover builds` :311, `Resolve revision` :205 (~300 after dedupe).
- Tests `:627`, `:1401-1600`, `:1747`, `:1810`, `:1957-2101`.

**M5. publish-web-bundle.yml**
- Move `Publish to web-bundle` :302, `Purge and verify jsDelivr` :406, `dev-next worker` :463, `Sign, publish` :534, `Record version` :219, `Source maps` :271 (~204).
- Tests `:768-870` (`:794`, `:813-850`, `:860-863` become behavioural).
- Risk high (the bundle merchants load).
- Verify: `workflow_dispatch` from the branch with `monorepo_ref=<current next SHA>` and `bundle_branch=next`. That republishes next's own build through the new scripts; needs the PM's word because dev-next serves it.

**Totals.** 35 slices, about 3,300 added production lines. Of those, ~1,350 is monorepo shell moved out of YAML and ~1,000 is workflow code moved into G. Net, the repos shrink by an estimated 4,000+ lines (copies deleted). The 860-line lane-coverage move under Q2 is not counted.

## Cross-repo ordering

1. G slice merges, then the PM tags `vX.Y.Z`, then the callers adopt. An adopter merged against an untagged branch SHA works until that branch is deleted. Then every run fails "workflow not found". Rule: callers merge only SHAs reachable from a G tag. Slice 2 may *open* early on the branch SHA, as the canary.
   - No tag without a green canary. For every reusable workflow a G release adds or changes, one caller runs it pinned to the exact SHA the PM will tag, before the tag: a human-opened PR for a `pull_request` workflow (it receives secrets, unlike a Dependabot run), or a `workflow_dispatch` from a caller branch for a push, schedule or dispatch workflow. The PM tags only that SHA and links the green run in the release notes. This, not the Dependabot bump PR, is what stops a bad G change reaching 13 repos (see Design §Pinning).
2. The order within G does not matter (each reusable workflow is independent). Recommended order: 1 → 10 → 15 → 22 → 28.
3. F before P for slices 25–26: P copies F's scanner.
4. M1–M5 are independent of G and of each other. One open M slice at a time, because they all edit `scripts/ci-workflows.test.mjs`.
5. Required-check names: no Go slice moves a required check. Extension conformance is required nowhere, and F/P required lists don't include the moved jobs (Observed via `gh api …/rules/branches/main`). Only the Q2 move renames one (`REST lane coverage`).

## Implementer brief: slice 1

**Goal.** Add a reusable workflow to `wcpos/.github` that runs a terminal extension's Pro conformance suite, add actionlint CI for that repo, and document how callers pin. Behaviour must equal the conformance jobs the extensions run today. Stakes: CI only, no production or money path.

**Setup.** Repo `/Users/kilbot/Projects/dotgithub` (GitHub `wcpos/.github`, public, trunk `main`). Run `git -C /Users/kilbot/Projects/dotgithub pull origin main` first; the local clone is stale (78baef7). Create a worktree on a new branch from `origin/main` (expected e652e68). Never edit the main checkout.

**Read first.**
- `windcave-terminal-for-woocommerce` `.github/workflows/test.yml`: the reference job.
- `payarc` `test.yml` `conformance` job, `stripe` `test.yml:150-219`, `square` `ci.yml:78-147`, `sumup` `test.yml` `conformance` job, `terminal-extension-template` `test.yml` and `package.json`.
- All are under `/Users/kilbot/Projects/<repo>-worktrees/research-arch/`.
- In G: `stubs/README.md` and `.github/workflows/review-gate.yml` (house style).

**Create `.github/workflows/extension-conformance.yml`**
- Trigger `on: workflow_call`, with inputs:
  - `slug` (string, default `''`, meaning the repository name)
  - `php-versions` (string JSON array, default `'["7.4", "8.3"]'`)
  - `phpunit-config` (default `phpunit.conformance.xml.dist`)
  - `phpunit-filter` (default `''`)
  - `phpunit-binary` (default `vendor/bin/phpunit`, relative to the extension dir)
  - `composer-no-dev` (boolean, default false)
- Secret: `WCPOS_BOT_PRIVATE_KEY` (required). Do **not** use `secrets: inherit`.
- Job: one job, `name: Conformance PHP ${{ matrix.php }}`, `runs-on: ubuntu-latest`, `strategy.fail-fast: false`, `matrix.php: ${{ fromJSON(inputs.php-versions) }}`, `defaults.run.working-directory: ${{ inputs.slug || github.event.repository.name }}`.
- Steps, in this order, copied from windcave:
  1. Checkout the extension into that path, `persist-credentials: false`.
  2. `actions/create-github-app-token@f418cff399f7aef4c2f0ad47e25ca7a6abbdd6fc # v3.4.0` with `client-id: Iv23liQNYIQPj8Hs1P4I` (wcpos-bot; a public value, comment it like Pro's `update-test-matrix.yml:274-276`), `private-key`, `owner: wcpos`, `repositories: woocommerce-pos-pro`, `permission-contents: read`.
  3. Checkout `wcpos/woocommerce-pos-pro` `ref: main` to `woocommerce-pos-pro`, with the token and `persist-credentials: false`.
  4. setup-php: matrix version, `coverage: none`, `tools: composer`.
  5. `composer install` for the extension (add `--no-dev` iff the input is set), then for `--working-dir=../woocommerce-pos-pro`. Both get `--no-interaction --prefer-dist --no-progress`.
  6. setup-node 22.
  7. `npm i -g @wordpress/env`, then write `.wp-env.override.json` with the PHP version, then `wp-env start`.
  8. Build an args array: `-c "$PHPUNIT_CONFIG"`, plus `--filter "$PHPUNIT_FILTER"` only when non-empty. Run `wp-env run --env-cwd="wp-content/plugins/$SLUG" tests-cli -- "$PHPUNIT_BINARY" "${args[@]}"`.
- Every `${{ inputs.* }}` / `${{ matrix.* }}` reaches shell through `env:`, never interpolated into `run:`.
- Pin actions by SHA with version comments, using SHAs already used in the org: checkout `3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1`, setup-php `bf6b4fbd49ca58e4608c9c89fba0b8d90bd2a39f # v2.35.5`, setup-node `949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0`.
- Header comment: what the workflow is, who calls it, and that callers pin by SHA (see README).

**Create `.github/workflows/ci.yml`**
- Runs on `pull_request` and push to `main`, with `permissions: contents: read`.
- One job: checkout (`persist-credentials: false`), then `docker run --rm -v "$PWD:/repo" -w /repo rhysd/actionlint:<version> -color`.
- Confirm the version with the `version-check` skill; 1.7.7 is expected. If actionlint flags the existing `review-gate.yml` or `dependabot-auto-merge.yml`, do not change them: stop and report what it flags.

**Edit `README.md`** (currently just `# .github`). Add a "Calling a shared workflow" section, ≤15 lines:
- `uses: wcpos/.github/.github/workflows/<file>@<40-hex sha> # vX.Y.Z`
- The SHA must be reachable from a release tag, and a release is tagged only after one caller ran the changed workflow green at that SHA.
- Dependabot (`github-actions` ecosystem) bumps the pin, and `dependabot-auto-merge` merges minor and patch bumps.
- An input removal or rename is a major release.
- Name the callers of `extension-conformance.yml` and its inputs.

**Do not touch.** `review-gate.yml`, `dependabot-auto-merge.yml`, `scripts/*`, `stubs/*`, `.github/dependabot.yml`. No other repo except the canary below. No tags or releases: the PM tags after merge.

**Test-first steps.**
1. Write `ci.yml` and run actionlint locally via docker on the unmodified tree. Record the output.
2. Write `extension-conformance.yml` and run actionlint again; it must be clean.
3. Push the branch and open the G PR.
4. Canary (this becomes slice 2's PR; open it as **draft**):
   - In a new worktree of `windcave-terminal-for-woocommerce` from `origin/main`, replace the `test` job with two jobs.
   - `lint` keeps the matrix, the PHP lint and the case-collision steps.
   - `conformance` is `uses: wcpos/.github/.github/workflows/extension-conformance.yml@<G branch head SHA>`, `with: { phpunit-config: phpunit.xml.dist, phpunit-filter: 'Tests\\' }`, `secrets: { WCPOS_BOT_PRIVATE_KEY: ${{ secrets.WCPOS_BOT_PRIVATE_KEY }} }`.
5. Behaviour check: from the canary run's PHP 7.4 and 8.3 logs, the PHPUnit summary line (`OK (N tests, M assertions)` or `Tests: N…`) must equal windcave's latest green PR or `next` run of the old job. Paste both lines in the G PR body. If they differ, stop and report.
6. Mark the G PR ready for review. Leave the canary as draft: slice 2 re-pins it to the release SHA after the PM tags.

**Budget.** ≤150 added production lines in G (expected ~105). Stop at the ceiling and report; do not raise it.

**Done when.**
- The G PR is open and ready for review, with actionlint green.
- The windcave draft canary is green for both PHP versions, with matching test counts quoted in the G PR body.
- The PR body states: files added, inputs, the canary link, and that no existing workflow changed.
- Report: G PR URL, canary PR URL, branch head SHA.

## Open questions for the project manager

**Q1. Caller pin policy** (gates slices 2+ and the README text in slice 1).
- (A) SHA + `# vX.Y.Z` comment, bumped by Dependabot and auto-merged. This adds `dependabot.yml` + the auto-merge stub to 7 extension repos and T, which needs the `wcpos-project-bot` app installed there and "Allow auto-merge" switched on (off today in all but stripe and sumup; Observed).
- (B) Moving `@v1` tag behind a tag ruleset: zero per-repo PRs, and it contradicts `stubs/README.md`.
- (C) Hand-bumped SHAs (status quo).
- In all three the guard against a bad G change is the pre-tag canary (Cross-repo ordering rule 1). Only review-gate gets a second, per-repo canary from the bump PR, under (A) or (C).
- **Pick: A.** The recorded SHA rule stands, each repo moves only to a SHA that already ran green in one caller, and a repo can stay one release behind while a problem is found.

**Q2. Moving the lane-coverage scanner into G** is a pure ~860-line relocation over the 600 law, and needs a same-hour ruleset rename of `REST lane coverage` in F and P.
- (A) Ask the owner to lift for that one PR after slices 25–26.
- (B) Leave two byte-identical copies.
- **Pick: A.** (B) is how they drifted.

**Q3. M5 canary**: a branch dispatch republishing `next`'s own build to `@next` (dev-next).
- (A) Do it.
- (B) Verify only by tests and the next real publish.
- **Pick: A.** The content is unchanged, and it is the only end-to-end proof before a merchant-facing publish.
