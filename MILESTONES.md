# Milestones

One section per release or phase. Sizes are from git in the Kipple repo: cumulative commit counts from
`git rev-list --count`, line counts from `git diff --shortstat` between tags (added and removed lines, all files
including generated files, docs, tests and lock files). They measure volume, not quality or effort. Ancestors of
merge commits are counted, so merge commits and agent-worktree commits inflate commit counts slightly.

Totals at `v0.2.0`: 354 commits on `main` history, 544 files, 114,242 lines added. Of that, Go code 63,527 lines
in 264 files (31,146 lines of it in 128 test files), web app about 34,780 lines in 176 files (includes
`package-lock.json`, bundled fonts metadata and scripts), docs 13,156 lines in 37 files.

See also: [TIMELINE.md](TIMELINE.md), [DECISIONS.md](DECISIONS.md), [CHALLENGES.md](CHALLENGES.md).

## Planning (2026-09-24), no tag

- Shipped: `CLAUDE.md` decisions, 21 research documents, open-question triage, `docs/design.md`, `docs/plan.md`,
  kickoff prompt. Files: [plans/history/](plans/history/), [research/](research/).
- Shaping decisions: Go + SQLite + embedded React; Google Reader API only (no Fever); client A as the primary
  client; prior art lemon24/reader used for internals, not copied from client A; one image, one container, one port.
- Cost: the planning session ran everything at max effort on Fable 5.1 (about 110 subagents, well over 10M
  tokens) and hit the usage limit repeatedly. See [CHALLENGES.md](CHALLENGES.md) item on model and effort.

## Phase 1: `v0.1.0` (2026-09-25 07:06 ET, `d6e285d`)

- What shipped: feed fetch with conditional requests and backoff, SQLite store (WAL, three pools, commit gate,
  `PRAGMA user_version` migrations), retention with tombstones, scheduler and SSE hub, OPML import and export,
  the Google Reader API (ClientLogin, item id codec, streams, edit-tag, mark-all-as-read), sessions and login
  lockout, a status page, nightly maintenance. Deployed on Host-A, replacing yarr (paused, not removed).
- Size: 64 commits, 29,080 lines added in 161 files (from the empty tree).
- Decisions that shaped it: login lockout kept (10 failures per 15 minutes per IP), cookie 90 days, separate
  generated API password, stats inference off, restore window capped at 180 days, yarr paused via a compose profile.
- Process: eight-reviewer Opus code review, 15 fixes before deploy; a differential-fuzz style review of the
  Reader API form parser caught a regression (see [CHALLENGES.md](CHALLENGES.md)).
- Later reviewed again: `/code-review ultra` on phase 1 (four review-only PRs #5 to #8) found more; fixed overnight
  into phase 2.

## Phase 2 alpha 1: `v0.2.0-alpha.1` (2026-09-25 20:08 ET, `4d14ca8`)

- What shipped: first web UI (magazine list, article view), search (FTS5), image proxy with SSRF guard, full-text
  extraction, feed CRUD, settings API, backup export and restore, gesture layer, 20 colour schemes, keymap, undo.
  Migrations 0002 and 0003. Intermediate deploy to Host-A so the phone behaviour could be checked early.
- Size: 216 cumulative commits (+152 since v0.1.0); 46,272 lines added and 1,363 removed in 277 files.
- Decisions: [UI design rounds 1 and 2](MEETINGS.md) (docs/ui-decisions.md), settings in the app not config files,
  SemVer with prereleases, Keep a Changelog, CI gates (govulncheck, staticcheck, gosec, gitleaks, Trivy).

## Phase 2 alpha 2: `v0.2.0-alpha.2` (2026-09-25 22:57 ET, `b74170d`)

- What shipped: fixes from the owner's real-device testing (iPhone and PC) and two Opus review rounds.
- Size: 233 cumulative commits (+17); 5,467 lines added and 533 removed in 83 files.
- Evidence: [human-feedback/phase2testing.md](human-feedback/phase2testing.md) and the client A log under
  [human-feedback/evidence/](human-feedback/evidence/). The debug logs for client A's mark-all-as-read `ts` question
  from alpha.1 were lost by a container recreate.

## Phase 2 alpha 3: `v0.2.0-alpha.3` (2026-09-26 06:27 ET, deployed about 06:39, `59c7deb`)

- What shipped: everything built overnight: migrations 0004 (filters, muted items, device profiles, auto-read) and
  0005 (FTS porter stemming rebuild), image cache with thumbnails, keyword filters and highlights, saved searches,
  search v2, phase 1 ultra-review fixes, and the corrected docs from the 285-item audit.
- Size: 323 cumulative commits (+90); 35,238 lines added and 1,295 removed in 268 files.
- Deploy discipline: off-box database copy, compose and `.env` backups, tag on the exact green commit, migration
  rehearsed on a copy of the real database (schema 1 to 5 in about 1.4 s), named-service deploy only. Result:
  health 200, 48 MiB memory against a 256 MiB limit.

## Phase 2 alpha 4: `v0.2.0-alpha.4` (2026-09-26 09:12 ET, `b7d0219`)

- What shipped: the ultra-review fixes (13 cloud reviews, roughly a third of findings were real) and the list
  virtualizer fix found on the owner's phone.
- Size: 352 cumulative commits (+29); 1,656 lines added and 285 removed in 77 files.
- Decision: shorten the test day ("I aggressively test when the time comes"), deploy, merge and tag right away.

## Phase 2 release: `v0.2.0` (2026-09-26 09:27 ET, `55743ca`)

- What shipped: `phase-2` merged into `main` with a merge commit (`2059af9`), then `chore(release): 0.2.0`. Same
  content as alpha.4; the release commit changes 2 files (7 lines added).
- Size: 354 cumulative commits. Review branches and PRs #24 to #37 closed and deleted.
- Deferred to the first commits of phase 3, so the tag matches what the owner tested: reserved settings, auto-read on
  disabled feeds.

## Release prep after v0.2.0 (2026-09-26, branches not on `main` when this was written)

| Branch | Commits | Content |
|---|---:|---|
| `relprep-docker` | 2 | `kipple healthcheck` subcommand; Docker HEALTHCHECK, OCI labels, hardened compose options |
| `relprep-license` | 3 | LICENSE (PolyForm Noncommercial first, then Blue Oak Model License 1.0.0), generated third-party notices |
| `relprep-restore` | 4 | Restore rejects non-flat zip names, undo hint fixed, snapshots created 0600, deploy doc updates |
| `relprep-fuzz` | 1 | Fuzz targets for untrusted-input parsers, `fuzz.ps1` runner |

These four branches were cut from `main` after `v0.2.0` and are open work at the time of writing.

## Public release: `v0.3.0-alpha.1` (2026-09-26 11:03 ET, `7497c4c`)

- What shipped: the code repository made public with rewritten history (hostnames, addresses, names removed; the
  original kept private as `WPTK/kipple-archive`), Blue Oak Model License 1.0.0, generated third-party notices,
  `kipple healthcheck` and a Docker HEALTHCHECK, hardened compose options, native fuzz targets, restore and snapshot
  fixes, local CI. Size: 362 commits (fresh history). Deployed: not until alpha.2.

## Phase 3: `v0.3.0-alpha.2` (2026-09-26 13:34 ET, deployed about 13:35, `640fe2c`)

- What shipped: the two reserved Reader API settings (`greader.ot_includes_user_changes`,
  `greader.subscribe_fetch_now`), installable app (manifest, generated icons), a hand-written service worker (offline
  launch, cached reads, image cache), an IndexedDB queue for offline star and read changes with the server's `at`,
  unread prefetch, an offline notice, `include=content`, the `X-Kipple-API` handshake, root static files. Plus a
  phase 2 bug found in the console: fonts inlined as `data:` URIs were blocked by the page's own CSP.
- Size: 373 commits; about 4,000 lines net over alpha.1 (three feature commits and review fixes).
- Deployed with hardened compose options (read-only root, dropped capabilities) after a real read-only test in a
  scratch container; version now reported correctly via a build argument.
- Verified in real Chrome: worker registered, offline launch, offline star replayed with its timestamp.

## Review fixes: `v0.3.0-alpha.3` (2026-09-26 18:13 ET, deployed 18:57, `42fd5c8`)

- What shipped: about 65 findings from a local eight-agent deep review fixed (credentials no longer carried across
  redirect migrations, private-network exceptions scoped to a feed's own host, ClientLogin brute-force budget,
  atomic feed delete, batched trim and delete, filter preview/apply correctness, regex cost limits with visible
  disabled reasons, image proxy failure handling, offline queue races, sign-in-expired handling, ops and docs), the
  favicon finder (migration 0006), and unread/unstar in the Reader API `ot` filter (migration 0007).
- Size: 492 commits; `v0.2.0` to `v0.3.0-alpha.3`: 274 files, 19,184 lines added, 969 removed. At alpha.3 the repository
  has 615 tracked files, 75,394 lines of Go (38,830 of them in test files) and 30,461 lines under `web/src`.
- Process: 8 fixers in parallel worktrees, a second review of the merged diff (found ClientLogin locking out correct
  passwords, subdomain redirects dropping Basic auth, stored filters no longer compiling, a partial feed delete),
  a second fix round, 26 fuzz targets clean, GitHub CI with `-race` green, a migration rehearsal on a copy of the
  live database. Two migrations, so a rollback goes through the pre-migration snapshot.

## Phase 4 step 1: `v0.3.0-alpha.4` (2026-09-26 22:36 ET, tag on merge commit `56fc6ad`, PRs #17 and #18)

- What shipped: the reading statistics sender. The web app records `read_time` (active time only: tab visible and
  focused, article open, idle after 2 minutes), `scroll`, `open_original` and `share` events, each with a random
  `event_id` so a replayed batch is dropped; Settings > Statistics with `stats.enabled` and `stats.week_start`. With
  statistics off the server records nothing, including stars from sync apps. Migration 0008 (`event_id` plus a partial
  unique index).
- Size: 5 commits since alpha.3; 35 files, 2,986 lines added and 81 removed. PR #17 alone: 2,979 added, 80 removed.
- What shaped it: the phase 4 pre-meeting (see [MEETINGS.md](MEETINGS.md)) chose an event id over the first-draft
  sequence number, so migration 0008 was edited in place before it was ever deployed.
- Process: the app's permission classifier denied the agent's merge of PR #17, so the owner merged #17 and #18 himself
  (see [CHALLENGES.md](CHALLENGES.md) items 24 and 34). Fuzz clean (26 targets), off-box copy of the live database, a
  migration rehearsal on a scratch copy (0008 in about 11 ms), then a named-service deploy: healthy, 56 MiB.

## Phase 4 steps 2 and 3: `0.3.0-alpha.5` and `0.3.0-alpha.6` (2026-09-27, no tags, never deployed on their own)

- Both were built overnight (from about 23:00 ET Saturday) while the owner slept, merged in the small hours of Sunday and
  folded into alpha.7. `CHANGELOG.md` has a section for each; there is no git tag and no deploy for either. They are
  listed here because each was a separate branch, a separate review round and a separate pair of PRs.
- alpha.5 (PRs #19 and #20, merged 00:03 and 00:14 ET): the Stats screen and `GET /api/stats/summary` (totals, daily
  series, streaks, weekday-by-hour heatmap, per-source figures, feeds never opened), a free-disk-space check before any
  schema migration, and migration 0009 (three covering indexes). PR #19: 31 files, 3,345 lines added, 18 removed. Two
  Sonnet build agents, three Opus reviewers (about 25 findings) and a second round (about 12 more), all fixed. Checked
  at phone size against a seeded local instance: the heatmap and sources table needed sideways scrolling on a phone.
- alpha.6 (PRs #21 and #22, merged 01:33 and 01:44 ET): statistics export (CSV, JSON, JSON Lines; raw events or a
  summary; formula-injection prefixing for spreadsheet cells; `X-Kipple-Rows` so a cut-off file is detectable), a data
  dictionary endpoint, delete a range or everything (typed confirmation, dry run, bounded batches). No migration. PR
  #21: 27 files, 2,999 lines added, 64 removed.
- Between them, five Dependabot GitHub Actions bumps (PRs #2 to #6) were merged (00:40 to 01:22 ET), then a Dependabot
  config tidy (PR #24).

## Phase 4 step 4: `v0.3.0-alpha.7` (2026-09-27 08:55 ET, `00510e3`, PRs #23 and #25)

- What shipped: Wrapped, a yearly summary at `/stats/wrapped` (year picker, seven cards, an opt-in share sheet) and the
  `stats.wrapped_enabled` setting. It is also the first build deployed after alpha.4: it carries alpha.5 and alpha.6, so
  the upgrade ran migration 0009. Phase 4 was complete.
- Size: 32 commits and 7,981 lines added, 42 removed in 62 files since alpha.4 (all of alpha.5 to alpha.7); 10,960 added, 116 removed in 83 files since alpha.3. PR #23 alone: 16 files, 1,639 lines added.
- Deployed to Host-A on Sunday morning (live by about 09:30 ET): off-box copy, migration rehearsal, named-service
  deploy, healthy at 41.6 MiB, GitHub pre-release published. kipple.cc and this repository were made public that
  morning (this repository was later found to contain real hostnames; see [CHALLENGES.md](CHALLENGES.md) item 26).

## Phase 5: release readiness (2026-09-27 daytime, merged between `00510e3` and `12121c7`, no tag of its own)

- What shipped, by PR: #26 the full code audit (scoping, scheduler starvation, stats and web fixes, changelog review;
  53 files, 1,086 lines added); #40 optional Cloudflare Access token validation and an optional web password (27
  files, 2,258 lines added); #41 the scheduled auto-night theme (20 files, 1,106 lines added); #42 the documentation
  run (14 files, 275 lines added, 152 removed); #45 UAT Suite 2 findings; #46 UAT Suite 1, a Playwright plus axe-core
  walk of every screen (`npm run uat`, 1,151 lines added); #51 the CodeQL follow-up to #46.
- What shaped it: the phase 5 planning meeting (MEETINGS item 28) set a UAT plan, an IEEE 730-shaped SQA plan,
  promotion criteria for alpha to beta to rc to 1.0, a risk register and an audit-first order, with Kipple-only scope and
  minimal owner involvement. UAT Suite 4 (a restore drill onto a throwaway volume and a migration rehearsal) passed;
  Suite 3 (real-device checks) is not a promotion gate. See [audits/](audits/) and [human-feedback/](human-feedback/).
- Process: agents ran in parallel in worktrees, one PR each, with auto-fix monitoring on every PR; reviewers were Opus.

## Beta 1: `v0.3.0-beta.1` (2026-09-27 21:35 ET, `12121c7`, PRs #53 and #54)

- What shipped: the Phase 5 content above, plus the fixes from a pre-tag `/code-review high` of the whole alpha.7 to
  main diff (six confirmed bugs, one a real SSRF-guard escape; PR #54, 33 files, 1,313 lines added), a batch of race
  regression tests and UAT accessibility fixes (PR #53), and a README Quickstart. No schema migration (still 9). From
  here `-beta.N` and `-rc.N` builds change only fixes, not features.
- Size: 70 commits, 8,241 lines added and 532 removed in 148 files since alpha.7; 202 files, 19,173 lines added and 620
  removed since alpha.3. 26 fuzz targets clean.
- Deploy prep was interrupted by a Cloudflare tunnel incident (CHALLENGES item 29); the build then went to Host-A (the
  exact deploy time is not recorded in the sources used here). Issue #52 (Unread dominated by one feed, others stale)
  was closed after the deploy: the scheduler starvation fix from PR #26 was in `main` but not yet on Host-A when the
  owner first saw it.

## Beta 1 feedback round (2026-09-27 evening to 2026-09-29 morning, no tag)

- Source: the owner's own phone-testing notes on beta.1 (ten items), triaged into issues #55 to #62 and shipped as PRs
  #63 to #70. See [diary/2026-09-28.md](diary/2026-09-28.md).
- What shipped: the "N new articles" pill only after a manual refresh (#63), a softer mobile tab-bar seam (#64), mobile
  folder collapse and an edit-mode toggle in Manage Feeds (#65), Feed Health bulk actions and a "Manage this feed" entry
  in the article menu (#66), a two-pane Settings in six groups (#70), Cards and Compact list layouts made more
  distinct (#68), two README rewrites (#67, #69).
- What shaped it: overnight mockups (three settings structures, layout redesigns), approved at the 2026-09-28 morning
  meeting; the owner rejected the first README revamp and asked for it to be redone plainly.
- Size: the merge commits for #63 to #70 add about 1,400 lines in total (a rough figure: merge-commit diffs against the
  first parent). Issues #71 (blurry thumbnails) and #72 (stale scroll position marking new rows read) were filed from the
  soak; #73 fixed the imgproxy CI hang (CHALLENGES item 27), #74 and #75 fixed #72 and #71.

## Beta 2 (in progress, 2026-09-29): release PR #88, not yet tagged

- What is in it: ten fixes from a `/code-review high` of everything since beta.1 (#76, #77, #79, #82, #83, #84 and the
  interval label #81); the offline "Read the original" bug the owner reported (#78, PR #80); the favorited-folder
  collapse bug (#86, PR #87); and the changelog fragment tooling (PR #85: one file per PR in `changes/`, folded into
  `CHANGELOG.md` by `scripts/changelog.mjs` at release time). See CHALLENGES items 30 to 35.
- Size so far: 46 commits, 2,605 lines added and 432 removed in 84 files since beta.1 (release PR #88 itself: 20 files,
  34 added, 20 removed). Fuzz clean, UAT Suite 1 clean, review clean; waiting on CI for the release commit at the time of
  writing. #88 merged 14:01 ET and #89 (the daily-history rule) 14:08. Tagged 15:21 on `0fa8450`, deployed to Host-A 15:22 and released on GitHub 15:24 (see diary/2026-09-29.md).

## v0.3.0-beta.3 (2026-09-29, evening)

- Fixes only, from the beta.2 UAT re-run (Suites 1, 2, 4, 5): 13 commits, 48 files, 992 lines added and 111 removed since
  beta.2. Backup dialog date, OPML import announcement, list gaps and position on return, offline article screen,
  Feed Health select mode, Manage this feed in the reader menu, list header width, empty-state copy, the wide-row sideways
  scroll, and the archive feed hidden everywhere. Tagged 18:43 on `46da6a6`, deployed 18:44, no schema migration.
  Soak clock kept from beta.2 (earliest rc.1 2026-10-06).
- The owner decided beta.2 is next, not rc.1: the changes since beta.1 are feature-sized, and per `docs/RELEASING.md` an
  rc needs Suites 1, 2 and 4 re-verified plus a soak week.

## Setup wizard stack on `main` (2026-09-29, evening, no tag)

- Merged 21:40 to 22:33 ET with green CI on each exact head: design #91, test fix #117, release workflow #111, build info
  and About screen #114, docs #121, wizard UI #119 and backend #118 (the whole stack, combined commit `c4161c3`, CI green
  including `-race`), then the stats read-definition fix #122. `main` at `14960f2`, no open PRs. Not tagged and not
  deployed; target is `0.5.0-beta.1` (milestone 7), and it restarts the soak.
- Size: #118 as merged is 117 files, 9,653 lines added and 436 removed (it carries #119 and the others' base work through
  the stacked branches; the per-PR figures are 47 files and 4,232 added for #119 as merged into its base, 11 files and 621
  added for #121, 11 files and 514 added for #122).
- What it contains: first-run wizard (account with optional password, theme, time zone, OPML import, starter feeds,
  "Run setup again" in Settings), open mode (no password, refuses other LAN devices unless `security.open_lan`), migration
  0010, a time zone resolver (new installs default to UTC), default port 1919 with existing databases keeping 7080
  through 0.x, a release workflow that publishes a signed multi-arch image to GHCR, build info (OCI labels,
  `kipple version -v`, About screen with copy-debug-info, stale-PWA banner, downgrade guard, what's-new after an
  upgrade), and the new read definition for stats. No update check, by decision.
- The overnight audit found further defects in it (audits/overnight-2026-09-30.md); fixes were pending at the time of
  writing.

## v0.5.0-beta.1 (2026-09-30, 12:21 ET, `2a2e261`, release commit #155)

- Contents: the setup wizard stack (see the section above) plus the review fixes and the real starter list. Merged
  between the stack and the tag: #137 (release workflow), #150 (backend and security), #151 (wizard frontend), #152 (the
  real recommended feeds, pinned by a test, with a liveness script), #153 (reading-font choice back in Settings, Search
  and the wizard), #158 (setup code always checked from a locked address; favicon candidates that do not re-parse are
  dropped) and #155 (the release commit).
- Pre-tag verification: 28 of 29 fuzz targets clean; the 29th (`FuzzIconLinks`) and a review found two bugs, #156 and
  #157, both fixed in #158 before the tag.
- First real run of the Release workflow: green (gate, CI, build amd64 and arm64, Trivy scans, smoke tests on both,
  publish, cosign signing and provenance), 16 minutes. Image `ghcr.io/wptk/kipple:0.5.0-beta.1`, digest
  `sha256:9dc95af346053eb0f1515fd29684676b6c2d6eb0788e83990317e071ea2da18b`. GitHub pre-release published 12:38:
  https://github.com/WPTK/Kipple/releases/tag/v0.5.0-beta.1
- Deployed to Host-A about 12:44, built from the tag on Host-A: `v0.5.0-beta.1`, commit `2a2e261`, schema 10, migration
  0010 applied, healthy, existing account signs in with no wizard, still on port 7080 with the expected legacy-port
  warning.
- Soak for rc.1 restarts at this deploy: rc.1 not before 2026-10-07.
- Not yet: the GHCR package is private until the owner makes it public by hand, so anonymous pulls fail; the repository
  ruleset restricting who can create `v*` tags is still owed by him.

## Size of the repository at beta.2 prep

At the beta.2 release branch: 645 commits (492 at alpha.3), 712 tracked files, about 83,800 lines of Go (about 43,200 of
them in test files) and about 40,000 lines under `web/src`.

## Not built yet

The setup wizard and pull-and-run image (#33) is now milestone 7 and on `main`, unreleased. Still post-1.0: user-chosen Google Fonts (#34), design system, demo site and brand
identity (#35), reading stats for Reader API clients (#36), further Stats screen views (#37), filters follow-ups (#38),
more reading layouts (#39): all labelled Roadmap. Before 1.0: a beta soak week with zero incidents, `-rc.1`
(Suites 1, 2 and 4 re-verified), Suite 3 on real devices, and the final go/no-go meeting. See
[plans/HANDOFF-PHASE4.md](plans/HANDOFF-PHASE4.md) and [parking-lot.md](parking-lot.md).


## Since `v0.5.0-beta.1` (2026-09-30 to 2026-10-01): released as `v0.5.0-beta.2` below

- `main` is at `aec4961`, past the beta.1 release commit. Changes: #159 (docs), #160 and #161 (badges, Scorecard workflow,
  Codecov upload), #162 (`CONTRIBUTING.md`), #163 (solid cover for the iOS status-bar strip; the only behaviour change,
  with a changelog fragment) and #164 (the Best Practices badge).
- Repository protection: tag ruleset "Protect Release Tags" and branch ruleset "Protect main" in force (DECISIONS.md).
- OpenSSF Best Practices passing badge earned 2026-10-01 (project 15120). Scorecard was 7.1, then 7.3 on the owner's
  reading; Branch-Protection scores 3 of 10 and cannot go higher without a second reviewer.
- The GHCR package is public (anonymous manifest fetch returns 200 on 10-01).
- Not tagged. The #163 fix would go into beta.2.

## v0.5.0-beta.2 (2026-10-01, tag 22:41 ET, `acef001`, release commit #169)

- Fix-only: the iOS status-bar cover (#163), offline queries and writes reach the service worker (#167, closes #108),
  a deterministic budget test (#168, closes #154), and the `time.Local` race (#166, closes #165: the health check leaked
  a keep-alive connection per probe, and the leftover goroutines raced with the zone write).
- Pre-tag: 29 fuzz targets clean, UAT Suite 1, wizard and offline suites clean, delta review since beta.1 clean.
- Release workflow green on the first run; image digest `sha256:8890f124...82bb0`; GitHub pre-release created by hand.
  Deployed 10-02 at 07:10 ET (off-box copy first); live about 11 hours, then superseded.

## v0.6.0-beta.1 (2026-10-02, 18:22 ET, `a51fd07`, integration #186)

- By the 0.6/0.7 session. "Remove and fix": the port-7080 fallback and its shim gone (#171), the web login lockout that
  strangers could use against the owner replaced by pacing and one client-address resolver (#183), dead settings and one
  time zone owner (#184), release hardening (sign before tag, example-version check, weekly fuzz; #181), small audit
  fixes (#180), offline unread overlay (#182), docs written for a stranger (#187). Release commit #192; the first run where
  signing happens before the tag. Deployed 18:35; the owner moved the tunnel origin to port 1919 afterwards.

## v0.7.0-beta.1 (2026-10-03, 09:22 ET, `28768e2`, release commit #200, integration #201)

- Contents: no setup code (the first screen creates the account, #188), open mode as one rule with `security.open_lan`
  deleted (#191), migration 0011 (schema 11: dead settings rows, and the dead keys inside device profiles), six review
  fixes (#198), a stale wizard UAT assertion (#199), deterministic timing tests (#193, #197).
- Gates: go tests twice with shuffle, 28 fuzz targets, web lint/tsc/Vitest/build, UAT Suite 1, wizard and offline suites,
  an Opus whole-diff review (no P0), and a migration rehearsal on a copy of the live snapshot (schema 10 to 11, integrity
  ok, 136 feeds and 12,165 items intact, dead keys removed from device profiles).
- Release workflow green; image digest `sha256:f729ef46...5ff72`; provenance verifies against the release workflow;
  deployed 09:38 (healthy, schema 11, listening on 1919). Suite 5 afterwards: no failures.
- After the tag on `main`: #203 (Suite 5 record), #204 (the no-account log line no longer names the in-container port).

## v0.7.0-beta.2 (2026-10-03, 21:34 ET, `1425347`, release commit #208)

- Dependency updates only (feed parser 1.5.0: an author written as `Name <email>` is read into name and email, and the
  response size limit is enforced to the end of the body; SQLite driver 1.60.1) plus the no-account log line from #204.
  11 files changed, 248 added and 461 removed lines since beta.1 (the removals are mostly lock files).
- Gates: CI only for the dependency PRs (tests, `govulncheck`, `npm audit` on each head), per the new risk-scaled gate
  rule. Release workflow green; image digest `sha256:bc91fad4...84148`; a full (not pre-release) GitHub release created
  by hand at the owner's request; deployed 22:33 by digest, the first run of the published image on the Kipple server
  (schema 11, healthy). This is the rollback target for the 0.8 builds.

## v0.8.0-beta.1 (2026-10-04, `4110a8d`, release commit #240, schema 12)

- Nested folders (#209, three PRs: #227 model, single writer, scopes and the Reader API mapping; #233 OPML import and
  export keep the tree; #235 the folder tree in the web app). Up to 8 levels. A folder's list, search, mark-all-read,
  unread count and filters cover its subfolders. Reader API clients see each nested folder as one folder named by its full
  path, holding its own feeds; deleting a folder deletes its subfolders. A library without nested folders looks exactly as
  before. Migration 0012 raises the schema to 12.
- Also: focus returns to the opener when a dialog or menu closes with Escape (#231, a defect in all three engines found
  by the new Firefox and WebKit runs, #230); the retention trim no longer reads the whole items table (#237, #228: a 500-feed
  refresh in a 150,000-item library went from about 23 s to under 4 s, trimming 36,000 items from 75 s to 24 s); the
  browser and client compatibility matrix (#232); a synthetic large-library generator and scale baseline (#234); the
  1.0 groundwork merged the day before (compatibility promise, SECURITY.md, SSRF matrix, sanitizer corpus, session tests,
  threat model, proxy recipes, SBOM on the release).
- Gates: two Go runs, fuzz, UAT Suite 1 with the folder and keyboard suites, and an Opus whole-diff review of the delta
  (no P0, no P1, five P2, filed as #241 to #245). The owner told the agent to merge and tag before the fuzz and Suite 1
  agent finished; CI was green on the exact commit, and the remaining gates were reported separately.
- Size: 737 commits at the tag (717 at beta.2); 129 files changed, 10,466 added and 1,032 removed lines since beta.2
  (includes docs, tests and the generator).
- Release workflow green, signature verified, SBOM attached, a full GitHub release, snapshot copied off the server, deployed
  by digest `sha256:cfe291f0...3e29`: schema 12, migration 0012 applied, healthy. Rollback: put the beta.2 digest back in
  the compose `image:` line and bring up only the `kipple` service; because the migration raised the schema, the
  pre-migration snapshot is the safe restore.

## v0.8.0-beta.2 (perf only; release commit #250 `48a405f`, tagged and deployed 2026-10-05, schema 13)

- No new features. The optimisation pass (#249): each item was found by an audit and measured on a seeded database
  (200,000 items). The feed list's starred counts 647 ms to 2.7 ms (a correlated subquery that read every item row),
  folder card lists 145 and 71 ms to under 0.5 ms (a deferred join sorts the narrow table first), the starred page and
  the mark-all-read ledger select from 45 and 19 ms to under 0.5 ms (two small partial indexes), a fetch commit no longer
  runs the retention count for a feed under its cap, outgoing connections are reused, `rewriteDecl` stops copying the body
  (271 KB and 4 allocations to 65 bytes and 1), word counting allocates nothing, the list redraws one row instead of all
  on a mark-read (one unstable prop), and shutdown waits for thumbnail jobs.
- Seven narrow Opus reviews (connection reuse, retention skip, SQL, charset, shutdown, list pane, CI) found no blocking bug.
  Declined on the evidence: PGO, a JSON library swap, response compression, skipping stored items at ingest. Tried and
  reverted: parallel API tests (they timed out on the two-core race-detector runner).
- 53 files changed, 736 added and 122 removed lines at the PR (mostly tests); no workaround added.
- Migration 0013 (two additive `IF NOT EXISTS` partial indexes) raises the schema to 13. An older binary refuses a newer
  schema, so rolling back to beta.1 needs the pre-migration snapshot the first start writes, not only the old image.
- Open after it: #251 (beta.3 fixes: #241, #244, #229), then the docs batch. The 0.8.0-beta.1 soak was cut to about 24 hours
  because the build is in daily use.
- Released 2026-10-05: annotated tag `e9be5e08` on `48a405f`, Release workflow green, signed with cosign and verified by hand,  SBOM sha256 `a755c738...`, a full GitHub release marked Latest, image digest `sha256:31eedc0b...432dd6`. Gates: a second Go run,  30 fuzz targets clean, UAT Suite 1 clean, a migration rehearsal on a copy of the live snapshot (137 feeds, 12,649 items,  healthy after 2.7 s) and two Opus reviews with no blocking findings. Off-box snapshot first (schema 12); deployed by digest  at about 10:40 ET, migration 0013 applied, schema 13, healthy, the public URL and the Reader API endpoint answer, about 46 MiB.  Rollback: the beta.1 digest `sha256:cfe291f0...`, with the pre-migration snapshot restored because the schema is now 13.

## v0.8.0-beta.3 (2026-10-05, tag on `2896ded`, release commit #276, schema 16)

- Tagged `v0.8.0-beta.3` on `2896ded` (the squash of release PR #276). The Release workflow was green end to end, including the
  first real run of the signed SBOM step. Image digest `sha256:46b50bb9...d053a3`; cosign verify and verify-blob were checked by
  hand, and the release notes now give the exact-identity form of the check. Published as a pre-release.
- Deployed by digest at about 21:09 ET: schema 13 to 16 (0014 clear placeholder titles, 0015 one api client, 0016 list
  overrides), healthy, no WARN or ERROR in the log, about 55 MiB. Rollback: the beta.2 digest `sha256:31eedc0b...432dd6` plus a
  restore of the pre-migration 13-to-16 snapshot, which was copied off the server to the owner's backup folder first.
- Merged today, each squash-merged after a `/code-review high` by an Opus reviewer with every finding fixed: #268 (supply-chain
  hardening: `npm ci --ignore-scripts`, a signature audit, a Dependabot cooldown, the signed SBOM, a zizmor gate, a 14-day response
  promise in SECURITY.md), #270, #271 (a weekly audit workflow; its open, update and close behaviour is unverified until it runs
  on main), #272 (link checker), #273 (#236, folder reorder in one transaction), #274 (#38: per-feed order and view, a
  reading-time filter, only-show-matching; 14 "decisions made for the owner" recorded in docs/ui-decisions.md, which the owner
  approved today), #275 (#265: public URL, allowed hosts, trusted proxies and Cloudflare Access move from environment variables
  to settings, wizard step 6 of 7, environment values only seed once), #276 (the release).
- Release gate: about 17 findings from a whole-diff review, a migration review, an HTTP review, a CI and workflow review and a
  delta review, all fixed before the tag. Examples: a setup-mode Host gate regression for LAN zones, allowed hosts merged once
  on upgrade, rollback documentation and snapshot pruning for a partial upgrade, the exact signing identity in the release notes,
  the link check skipping the compare links of the unpushed tag, a UAT locator, and axe scoped on screens with an open menu
  (no waiver). Gates run: two Go runs, fuzz (30 targets, clean), web (1376 tests), Suite 1 (exit 0, 138 screens) and a migration
  rehearsal with the shape of the owner's real environment; all passed.
- Incident note: the gate agent accidentally ran a start against the default data directory on the dev machine. The database
  there was empty, so it was harmless.

Update 2026-10-05: the "Not built yet" list above was written at beta.2 (0.3.0) preparation. Since then the wizard (#33,
closed 2026-10-05) shipped, and the roadmap items now live in issue #207 and milestone "Roadmap (post-1.0)".

## v0.8.0-beta.4 (2026-10-06, tag on `3996d2b`, release commit #293, schema 16)

- Shipped: restore a backup in the setup wizard (#246, PR #288), reset Kipple and start over from Settings (#283, PR #290), the
  reading font styles articles only with a per-device "Use it everywhere" setting (#285), and a README rewritten as a short front
  page (#291). Review fixes #294, #295 and #296 went in before the tag.
- Deployed by digest: healthy, version and commit verified, no migration, no WARN or ERROR.
- Process work the same day: release tooling (#281), CI that skips heavy jobs for prose-only pull requests (#278), and the
  working economy rules. See [diary/2026-10-06.md](diary/2026-10-06.md).
- The restore-upload hole found afterwards (#302) was present in this build and fixed in beta.5.

## v0.8.0-beta.5 (2026-10-07, tag on `2b7dcc6`, release PR #317, schema 18)

- Tagged `v0.8.0-beta.5` on `2b7dcc6` after the owner said "tag, release and deploy". Release PR #317 superseded #307. Published
  as a pre-release and deployed by digest: schema 16 to 18 in one start (0.14 s in the rehearsal on a copy of the live
  snapshot), 0 WARN or ERROR, memory flat.
- Shipped: the restore-upload binding fix (#302, #305), `feed_daily_new` (#287, #312), stats comparison and Months (#301, #306),
  the drill-down sheet (#309), per-feed read rate (#312), fetch slot spreading with a per-install salt and an RSS `ttl` fix
  (#310, #289), the Gazette layout (planner #299, renderer #308, wiring #313), offline badges in-session (#297) and after
  relaunch (#311, #253 closed), the reset notice (#300), generic wording (#298) and a Vitest worker cap (#303).
- Gates: Opus release-gate review clean (three low docs or info findings, two docs fixed in the release PR), two Go runs, fuzz
  (30 targets) clean, Suite 1 exit 0 with 4 waived S3, Suite 4 rehearsal and a restore drill that included a rollback start of
  beta.4 on the restored snapshot.
- Follow-ups: #314, #315, #316; the deploy helper cannot find the pre-migration snapshot because the app does not log its name.
- Same night, after the tag: the app now logs the pre-migration snapshot file name (#318) so the deploy helper finds it; README
  screenshots refreshed (#319); the website shows the beta.5 version text and screenshots (website PR #13).
- Merged for the next release (not in beta.5): Mute similar starts empty and skips common words (#320). See
  [diary/2026-10-07.md](diary/2026-10-07.md).

## v0.8.0-beta.6 (2026-10-09, tag on `5b15981`, release commit #347, schema 18)

- The hardening release. Shipped: Cloudflare Access signing keys fetched through the guarded transport (#333), one redirect rule
  for every outbound request (#330, #337, #339), refusal of an unrequested content coding (#332, #346), a bound on feed nesting
  depth and entries per fetch (#323, #329), plain-text item titles (#344), stored article HTML cleaned again after a restore or
  a policy change (#345), `private, no-store` for responses with no cache policy (#342), a 64 KiB header limit and a cap of 64
  open event streams (#343), image addresses that cannot be signed dropped (#341), cache validators kept only when well formed
  (#334, #338), one time limit for the image proxy's retries (#331), the pre-migration snapshot name in the log (#318), and
  Mute similar starting empty (#320). Built with Go 1.27.2 and `x/net` v0.60.0 (#322).
- The release commit folds 14 fragments and supersedes #340, which predated the last six merges. No schema change.
- Same day, not in the tag: the public repo surface cleanup (#348). See [diary/2026-10-09.md](diary/2026-10-09.md).

## v0.8.0-beta.7 (2026-10-10, tag on `a23942c`, release commit #352, schema 18)

- Shipped: Feeds select mode (a tap ticks, one progress bar), delete a folder with its feeds (type the folder's name), folders
  emptied by a delete go with it (#350), downloads that work from any browser or download manager (#351), and the maintainer
  documents and tools moved to `docs/maintainers/` and `scripts/maintainers/` (#348).
- Both code PRs had a high-effort review and green CI on their own heads and touch disjoint files, so no whole-diff review ran
  on the release commit.
- It stood for about fourteen hours: the downloads rule was replaced in #354 and beta.8 followed.

## v0.8.0-beta.8 (2026-10-10, tag on `ebba457`, release commit #367, schema 19)

- Shipped: a redirect to a feed you already have is refused when adding and handled in Feed Health (schema 19, one column,
  `feeds.redirect_ack`, one-way: rollback needs the pre-migration snapshot) (#359, #363), the Feeds, Settings and reader
  walkthrough fixes (#353, #355, #356), plain downloads with one statistics export at a time (#354, #366), 44 px touch targets
  (#362, #364), release-review findings (#366), and the undo ordering fix (#361).
- The release folds 21 fragments. Gates named in the release PR: release gates, fuzz, Suite 1 and a migration rehearsal on the
  merge commit.
- Process work the same day: Go CI in parallel and the race job split in three (#358), Feeds and states flows in CI (#357).

## v0.9.0-beta.1 (2026-10-11, tag on `ba007c3`, release commit #392, schema 19)

- Shipped: a single Tab stop for the article list (#379), Mute similar mutes the article it started from and Restore keeps the
  earlier read state (#381), "Image not shown" (#380), site-wide lead images treated as the site's (#383), the setup restore
  lock fixed (#378), undo applies to the newest change and never un-mutes (#361, #391), saved searches say when they cannot be
  loaded (#389), one phrase for a folder left with no feeds (#377, #402), and stats recorded on a full-page navigation (#405).
- The version path changed to put this release before `1.0.0-rc.1` because two features landed after beta.8 (#376).
- Gates: the release commit is docs-tier so CI was the gate; the code gates ran on `8a24004`: Go twice (one image-proxy timing
  test flaked once and passed alone), fuzz, web, changelog, starter feeds, Browser UAT Suite 1 on #391. The Node script tests
  failed once in the gate run and passed on rerun. Five low findings of the release review were fixed in #391.
- Not in the tag: the walkthrough issues #393 to #398 (#393 and #394 were fixed the same day).

## After 0.9.0-beta.1 (2026-10-12 to 2026-10-16): not released

- Merged to main without a tag: all single-key shortcuts removed (#408), arrow keys from any row control and Esc back from
  Search (#412), CI cost changes (#411).
- `0.9.0-beta.2` (release commit #413, five fragments, schema 19) was prepared on 2026-10-12 and never merged. It is folded
  into `1.0.0-rc.1` instead of shipping.
- Open for rc.1 on 2026-10-17: #414, #415, #416 (bug fixes), #417 (docs audit). Planned: the full UAT with a phone-size
  shakedown at iPhone 17, 17 Pro and 17 Pro Max sizes. See [diary/2026-10-16.md](diary/2026-10-16.md).

## `v1.0.0-rc.1` (2026-10-17 10:26 ET, `11cb2402`)

- What shipped: the first release candidate, a pre-release on GitHub published at 10:39 with a signed container image, a signed
  SPDX software bill of materials and release notes with a known-issues section (#431, #435, #432). Deployed to the Kipple server
  by image digest. The release workflow passed. `0.9.0-beta.2` was dropped and folded in.
- What shaped it: release commit #418 (04:10) landed #414 to #417 in one merge; the phone-size shakedown (iPhone 17, 17 Pro and
  17 Pro Max emulation, screenshots reviewed) found real defects in the Stats scroll, Feeds title, list header, tab highlight,
  reader width and layout menu, fixed in #426 to #428; some early findings were harness bugs (CHALLENGES item 92). #429 and #430
  wrote the lessons into the UAT and release docs and fixed two UAT flows just before the tag.
- Gates on `6ada23b1`: Go tests, fuzz and web tests green; one known Windows-only flaky backup timer test and one Windows-only
  script test (#419). Issues #419 to #425 are post-1.0.
- Merged after the tag, in no tagged build: #433 to #441 (landscape row menu, UAT Suite 5 doc fixes, What's new on a fresh
  install, release checklist evidence, docs from a cold read, comment and copy cleanup, restore command schema check,
  accessibility fixes). `main` is at `05700e9e`.
- Next, not done: `rc.2`. See [diary/2026-10-17.md](diary/2026-10-17.md).

## `v1.6.0` (2026-10-27 about 23:44 ET, `79c47196`, release commit #868, schema 21)

- What shipped: 45 `changes/` fragments folded into the 1.6.0 section of the Kipple CHANGELOG; GitHub release published 23:45. Deployed to the Kipple server by signed image digest: healthy, migrations 0020 and 0021 applied, 0 WARN and 0 ERROR, memory about 70 MiB.
- What shaped it: #860 (Browser UAT gazette-place G4 setup) was a flawed test premise, fixed in #867; `/code-review high` on `v1.5.1..main` found no blockers (two nits: an unreachable `us != 0` branch in `normalizeTS`, two over-long comments).
- Gates on the tagged commit: Go tests twice, fuzz (local and CI), web tests, changelog check, starter feeds, Browser UAT in three engines, all green. Migration rehearsal on a copy of the live snapshot: schema 19 to 21 in about 0.3 s, `integrity_check` ok. By-hand screen walk at 375 and 1280 px found one defect (#869, Your year says "Nothing read" when the browser date is behind the stats time zone; pre-existing, not a blocker). The phone-size shakedown (Suite 6) was not run.
- See [diary/2026-10-27.md](diary/2026-10-27.md).

## `v1.8.1` (2026-12-05 21:25 ET, `271e3804`, release commit in #976, schema 25)

- What shipped: the fixes for seven problems met reading in Safari on an iPhone in a browser tab (Kipple #965 to #971), as one pull request. Tag at 21:07, GitHub Release at 21:23, deployed to the server by signed image digest at 21:25: healthy, no migration, 0 WARN and 0 ERROR, memory 24 MiB. Rollback is the 1.8.0 image by digest on the same database.
- What shaped it: WebKit failed a new focus-ring flow on an engine fault (bug 316027), the release fuzz run found an old Atom binary-text bug, and a later WebKit timeout was a runner stall. All three are in [CHALLENGES.md](CHALLENGES.md) items 95 to 97.
- Gates on the tagged commit: tests, multi-arch image, scan, smoke test and signature all green. The phone-size release walk (five iPhone sizes, both orientations, WebKit) found six findings, one P2 and five P3, none new above P3.
- Size: 173 files changed, 11,774 insertions and 1,558 deletions. 19 follow-up issues (Kipple #981 to #999) in the milestone "Follow-ups from 1.8.1".
- See [diary/2026-12-05.md](diary/2026-12-05.md).

## `v2.0.0` (2026-12-14 about 06:30 ET, `7b917b24`, release pull request Kipple #1024, schema 25)

- What shipped: Kipple no longer reads environment variables. The listen address and data folder are two command-line flags (`--listen`, `--data`) and every other setting is in the app. The feed parser moved to gofeed 1.7.0. Small lead pictures were reworked, and the release adds a settings search, one shared feed menu, a customizable sidebar and a reworked Stats screen, plus seven themes and nine reading fonts. 36 issues (#981 to #1020) and nine dependency updates. No database migration (schema 25).
- Released and deployed on 2026-12-14: tag `v2.0.0`, release workflow green in 16 minutes, GitHub Release published and marked Latest after cosign verified the image digest, the image tag and the software bill of materials, then deployed to the server by signed image digest. Healthy, 0 errors in the log. Rollback is the 1.8.1 image by digest on the same database.
- What shaped it: the owner's ruling for one big release (2026-12-12); a gate review of 35 findings that found one blocker; the parser move kept article identity so articles are not brought in again as new; the first CI run of the release pull request failed six checks, none a fault in the app, and the release needed five remote CI runs where three were planned. See [CHALLENGES.md](CHALLENGES.md) items 100 and 101 and [DECISIONS.md](DECISIONS.md) (2026-12-14).
- Gates on the release head: Go tests twice, fuzz, web tests (3,190), script tests (135), starter feeds, browser flows (Chromium 76 of 76, WebKit 15 of 15, Firefox 3 of 3) and 24 of 24 CI checks.
- Size: 446 files changed, 20,594 insertions and 4,758 deletions from the 1.8.1 code; about 64 percent of the added lines are tests, test data and browser flows.
- See [diary/2026-12-14.md](diary/2026-12-14.md).
