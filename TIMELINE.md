# Timeline

Dated chronology of building Kipple with an AI coding agent, 2026-09-24 to 2026-10-17.

Sources: `git log --date=iso` in the Kipple repo (times are the author's local clock, US Eastern, UTC-4),
annotated tags, the diary in [diary/](diary/), and the session transcripts. The diary and the transcripts
record UTC; where they differ, the git time is given here. Commit counts are `git rev-list --count <tag>`
(all ancestors, merges included), so they are cumulative.

Tags in the Kipple repo (dates are the commit dates the tag points at; deploy times can be later):

| Tag | Commit date (ET) | Commit | Cumulative commits |
|---|---|---|---:|
| `v0.1.0` | 2026-09-25 07:06 | `d6e285d` | 64 |
| `v0.2.0-alpha.1` | 2026-09-25 20:08 | `4d14ca8` | 216 |
| `v0.2.0-alpha.2` | 2026-09-25 22:57 | `b74170d` | 233 |
| `v0.2.0-alpha.3` | 2026-09-26 06:27 | `59c7deb` | 323 |
| `v0.2.0-alpha.4` | 2026-09-26 09:12 | `b7d0219` | 352 |
| `v0.2.0` | 2026-09-26 09:27 | `55743ca` | 354 |
| `v0.3.0-alpha.1` | 2026-09-26 11:03 | `7497c4c` | 362 |
| `v0.3.0-alpha.2` | 2026-09-26 13:34 | `640fe2c` | 373 |
| `v0.3.0-alpha.3` | 2026-09-26 18:13 | `42fd5c8` | 492 |
| `v0.3.0-alpha.4` | 2026-09-26 22:26 | `56fc6ad` | 497 |
| `v0.3.0-alpha.7` | 2026-09-27 02:26 | `00510e3` | 529 |
| `v0.3.0-beta.1` | 2026-09-27 21:12 | `12121c7` | 599 |
| `v0.3.0-beta.2` | 2026-09-29 14:08 | `0fa8450` | 647 |
| `v0.3.0-beta.3` | 2026-09-29 17:53 | `46da6a6` | 660 |
| `v0.5.0-beta.1` | 2026-09-30 11:18 | `2a2e261` | 673 |
| `v0.5.0-beta.2` | 2026-10-01 20:45 | `acef001` | 683 |
| `v0.6.0-beta.1` | 2026-10-02 18:17 | `a51fd07` | 684 |
| `v0.7.0-beta.1` | 2026-10-03 09:12 | `28768e2` | 712 |
| `v0.7.0-beta.2` | 2026-10-03 21:34 | `1425347` | 717 |
| `v0.8.0-beta.1` | 2026-10-04 08:00 | `4110a8d` | 737 |
| `v0.8.0-beta.2` | 2026-10-04 11:55 | `48a405f` | 739 |
| `v0.8.0-beta.3` | 2026-10-05 20:15 | `2896ded` | 754 |
| `v0.8.0-beta.4` | 2026-10-06 17:13 | `3996d2b` | 765 |
| `v0.8.0-beta.5` | 2026-10-07 16:15 | `2b7dcc6` | 784 |
| `v0.8.0-beta.6` | 2026-10-09 10:21 | `5b15981` | 807 |
| `v0.8.0-beta.7` | 2026-10-10 01:07 | `a23942c` | 811 |
| `v0.8.0-beta.8` | 2026-10-10 15:23 | `ebba457` | 823 |
| `v0.9.0-beta.1` | 2026-10-11 09:36 | `ba007c3` | 837 |

`v0.3.0-alpha.5` and `v0.3.0-alpha.6` were merged (PRs #20 and #22) but never tagged; they shipped inside alpha.7. The
tag objects were created a little after these commits: alpha.4 at 22:36, alpha.7 at 08:55 and beta.1 at 21:35. Beta.2's
release commit (`585e961`, 2026-09-29 13:49, PR #88) merged at 14:01 (squash commit `95173b8`); tagged at 14:08 as `v0.3.0-beta.2`.

## 2026-09-24 (Thursday): planning and research

- 11:00 First commits: `.gitignore`, then `CLAUDE.md` with the standing decisions (Go, React, SQLite, Google
  Reader API only, no Fever, client A as primary client).
- Session 1 (transcript starts 10:34 ET): the owner pastes the kickoff prompt: build a self-hosted RSS reader to replace
  yarr, "Start in plan mode. Ultracode is on for this project." The planning session runs on Fable 5.1 at max
  effort. Large research workflows fan out (about 110 agents). Repeated usage-limit hits.
- 21:01 Kickoff prompt committed (`docs/KICKOFF.md`). 21:25 to 22:52: research reports, open-question triage,
  lemon24/reader prior-art report, phase 1 design and project plan.
- 23:08 `.gitattributes` and line-ending renormalisation.
- 23:10 to 23:56 Phase 1 implementation begins: config, embedded frontend, Dockerfile, SQLite store and
  migrations, feed fetch, sanitizer.

## 2026-09-25 (Friday): phase 1 finished, deployed; phase 2 built; two alphas

Carried over from the night before (transcript times converted to ET): at about 21:38 on 09-24 the owner notices the
token burn ("everything is burning at max/ultracode speed"), and at 23:04 tells the agent to begin phase 1 with
the model policy discussed; a start prompt for a fresh implementation session follows.

- 00:02 to 01:07 Fetch, scheduler, OPML, Reader API (item ids, streams, edit-tag), sessions and login lockout,
  status page.
- 05:18 to 05:34 Phase 1 review fixes (from an eight-reviewer Opus code review): OPML, fetch, auth, Reader API
  hardening. 15 fixes.
- 07:06 Maintenance goroutine, nightly job. 07:29 Merge of phase 1 to `main` (PR #3, merge commit `4a688f2`).
- Early morning to 07:30 (the owner answers a bullet list, then is mostly away): keeps the login lockout, cookie at 90 days,
  approves a read-only deploy key, pauses yarr. the owner makes the Cloudflare Access bypass and tunnel changes himself.
  Phase 1 is deployed on Host-A, 138 feeds imported; client A and client B both sync. Tag `v0.1.0`.
- 11:44 ET (15:44 UTC): the owner pastes the phase 2 kickoff brief. Step 0: he answers five feedback questions in
  one line.
- 11:50 to 13:29 Phase 2 backend: stats recorder, card lists, search (FTS5), image proxy, full-text extraction,
  feed CRUD.
- 13:39 CI expanded: govulncheck, staticcheck, gosec, gitleaks, Trivy, gofmt, shuffled race tests. Dependabot,
  delete-branch-on-merge, release tags, SemVer, Keep a Changelog.
- 14:01 to 16:25 Settings API, browser user-agent fallback, ingest-side full-text extraction, Reader API hold
  for pending full-text items.
- 14:54 Settings-direction discussion (in-app settings; multi-user raised and withdrawn). the owner's UI
  meeting agenda arrives at 16:30, with round 1 answers at 16:53 and round 2 at 17:05 to 17:15. the owner tests the first
  real-device build after alpha.1.
- 16:54 UI design meeting round 1 (prework, audit, decision log); 17:10 round 2 (colours, layouts, keymap,
  density, backend additions); 17:13 merged as PR #4.
- 17:34 to 18:58 Frontend: Vite 8, React 19, Tailwind 4, 20-scheme theme system, list and article view, gestures,
  five layouts, keymap, undo, backup export and restore, settings screen, feed management.
- 20:08 `v0.2.0-alpha.1` commit, deployed to Host-A (intermediate deploy: migrations 0002 and 0003).
- 22:57 `v0.2.0-alpha.2` commit, deployed after the owner's phone and PC testing and two Opus review rounds.
- Night (about 23:24 ET): the owner: "im going to sleep, continue to work as much as you can." Agent builds backend
  steps 8 to 17 (filters, device profiles, image cache, thumbnails, search stemming, saved searches, auto-read),
  does not deploy. Phase 1 ultra review PRs #5 to #8 run in separate sessions.

## 2026-09-26 (Saturday): review, docs audit, alpha 3 and 4, v0.2.0, release prep

- Overnight: ultra review results for phase 1 come back; agent fixes findings and runs a git hygiene pass.
- 05:22 ET (09:22 UTC) the owner: "Quick status update meeting for the morning, please? Give it to me at manager
  level." Five calls made.
- 06:06 to 06:27 Docs audit: eight agents, 285 discrepancies between docs and code, all addressed; merged as
  PR #9.
- About 06:39 `v0.2.0-alpha.3` deployed to Host-A (migrations 0004 and 0005 applied, health 200, 48 MiB RSS).
- 06:45 to 07:19 Phase 3 handoff written, CLAUDE.md proposals applied, diary added, 14 review-only draft PRs
  (#10 to #23) prepared.
- About 07:07 ET (11:07 UTC) the owner runs `/code-review ultra 10`: rejected (444 files, 84,636 lines against limits of 500 files and
  8,000 lines). PRs rebuilt as `main` plus one area each; old PRs closed; new PRs #24 to #37.
- About 07:20 to 08:30 ET: 13 cloud reviews (r1 to r8 backend, w1 to w5 web). the owner starts with $214 in credits and
  ends with about $17. Findings fixed on `phase-2` (07:39 to 08:43 commits).
- About 08:58 ET: the owner reports a list rendering bug on his phone (overlapping rows after opening an article and
  going back). Diagnosed in the browser pane, fixed in `b7d0219` (09:12).
- 09:12 `v0.2.0-alpha.4` commit; deployed after the owner's go-ahead at about 09:19. 09:27 `phase-2` merged to `main` (merge commit `2059af9`), `v0.2.0` tagged
  (`chore(release): 0.2.0`, `55743ca`). 09:28 phase 2 close-out diary.
- Phase 2 follow-up meeting ("what do we have left?"): release-prep list (backups, health check, license, fuzz
  tests, real-feed status). the owner asks for a licence recommendation; rejects any licence carrying his real name;
  compares Apache 2 and MIT, then Blue Oak and PolyForm; picks Blue Oak.
- 09:41 to 10:12 Four release-prep branches (not merged into `main` at the time of writing): `relprep-docker`
  (healthcheck subcommand, HEALTHCHECK, OCI labels), `relprep-license` (LICENSE first PolyForm Noncommercial,
  changed to Blue Oak Model License 1.0.0 at 09:50), `relprep-restore` (restore hardening, snapshot
  permissions), `relprep-fuzz` (fuzz targets for untrusted-input parsers).
- Seven Dependabot bump branches appear on `origin` during the day.
- About 10:07 ET the owner: GitHub Actions minutes are exhausted. Concurrency cancellation added earlier.
- About 10:10 ET the owner: asks whether to go public now with a preliminary "first public publish" to clear
  secrets, hostnames, IPs and names, and asks for this repo, `kipple-history`. This repo is the result.

## 2026-09-26 (Saturday), late morning to evening: public repo, phase 3, review, alpha.3

- 10:15 to 11:03 The code repository goes public: history rewritten with `git filter-repo` on a scratch mirror, an
  independent hostile audit found leaks the first pass missed, the original became the private `WPTK/kipple-archive`,
  a fresh public `WPTK/Kipple` was published with 362 commits and 7 tags; `v0.3.0-alpha.1` at 11:03 (Blue Oak license,
  notices, health check, hardened compose options, fuzz targets, restore fixes, local CI).
- 11:16 New session (handoff prompt): phase 3. Branch `phase3-pwa`; the two reserved Reader API settings, a test for
  auto-read on disabled feeds, then manifest and generated icons, root static files, `include=content`, star `at`,
  the `X-Kipple-API` handshake, a hand-written service worker, an IndexedDB queue for offline star and read changes,
  unread prefetch, an offline notice.
- 11:49 to 11:58 The built-in browser pane cannot register a service worker; the owner installs Claude in Chrome. In real
  Chrome the worker registers, the app launches offline, and an offline star reaches the server with its `at`.
  PR #8 opened.
- 12:06 "Follow your recommendations ... including clearing out the backlog": `/code-review high` on phase 3
  (four Opus finders) finds 15 real bugs in the agent's own work, all fixed; GitHub Releases created for all seven
  existing tags; favicon finder (PR #9) and lossless-WebP tests (PR #10) built by two agents (lossless WebP was already
  supported, the backlog item was stale). 13:04 the owner asks for the web password reset command (only a hash is stored;
  the CLI sets a new one).
- 13:07 the owner: phone tests passed, "deploy to host-a instead of host-a". PRs #8 and #10 merged, `chore(release)` PR #11,
  26-target fuzz run (23 at the time) clean, off-box database copy, a real read-only-filesystem container test,
  hardened compose applied, `v0.3.0-alpha.2` tagged (13:34) and deployed to Host-A: healthy in under a minute.
- 13:45 the owner: the ultra reviews cannot run (no credits); "if there's some internal way ... that would be fine". Eight
  read-only Opus agents audit `main` by area (about 65 findings, no critical); report in
  [audits/local-review-2026-09-26.md](audits/local-review-2026-09-26.md). the owner also notes CI can be turned back on
  (it already was; PR #12 fixed the docs line).
- 14:10 the owner: "All findings must be fixed. Even the minor ones. Spool up multiple agents." Eight fixer agents in
  parallel worktrees (disjoint file ownership) merged into PR #13; a second review of the merged diff (three agents)
  plus one on the favicon PR found regressions the fixes introduced; second fix round; GitHub CI (with `-race`) then
  caught a data race in a test the fixers wrote. See [audits/local-review-round2-2026-09-26.md](audits/local-review-round2-2026-09-26.md).
- Afternoon merges (ET): PR #8 phase 3 and #10 lossless WebP tests 13:07; #11 release alpha.2 13:34; #12 CI docs 14:11;
  #13 review fixes 16:27; #14 test-race fix 17:04; #9 favicon finder (after its ten review findings) 17:14; #15 `ot`
  unread/unstar with migration 0007 (reviewed first) 17:44; #16 release alpha.3 18:13, tagged and released on GitHub.
- 18:45 Migration rehearsal on a copy of the live database on Host-A (0006 and 0007 in about 30 ms). 18:57 the owner's
  go-ahead ("Deploy alpha.3"); off-box copy to Host-B; alpha.3 deployed: healthy, version `0.3.0-alpha.3`, no
  warnings, 51 MiB. History repo updated; phase 4 handoff written.

## 2026-09-26 to 27: phase 4 begins

- Evening: stats pre-meeting (nine topics), decisions recorded. the owner approves two CLAUDE.md edits (web app is the intended
  client; a simple opt-in Wrapped is allowed under "no social").
- Alpha.4 built and reviewed twice (see diary/2026-09-27.md); PR #17 opened. Not deployed.
- 2026-09-26 22:37 (ET): alpha.4 deployed to Host-A (tag v0.3.0-alpha.4, commit 56fc6ad, schema 8). Release published.
- 2026-09-27 00:00 (ET): alpha.5 (Stats screen, PR #19) reviewed twice and fixed; alpha.6 (export and data controls)
  started on branch phase4-stats-export.

## 2026-09-27 (Sunday): alpha.5 to alpha.7, phase 5, beta.1

Overnight (00:00 to 02:37 ET, first session; details in diary/2026-09-27.md):

- 00:04 PR #19 (alpha.5 Stats screen) merged, release PR #20. 00:26 a test run inside Docker on Host-B briefly restarted
  Docker Desktop: public services down 20 to 50 s (CHALLENGES.md #25).
- 01:12 CI `-race` catches five new export tests timing out (25,000 single-row inserts in one write); fixed by chunking.
  01:33 PR #21 (alpha.6 export and data controls) merged, release PR #22. PR #23 (alpha.7 Wrapped), #24 (Dependabot config)
  and #25 (release) merged by 02:26; main at `00510e3`, zero open PRs. 02:37 morning brief.

Daytime and evening (diary/2026-09-27-sunday.md; commit times from git, PR merge times from the merge commits):

- 08:32 Morning meeting. 08:53 the owner authorises the deploy, vulnerability reporting and HTTPS for the site. 08:55
  `v0.3.0-alpha.7` tagged. 09:22 stuck worktree process killed. About 09:27 alpha.7 deployed to Host-A after the off-box
  copy, migration rehearsal (0009) and 26-target fuzz run.
- 09:32 to 09:52 kipple-history scrub, first pass: private original renamed to an archive, rewritten history published as
  a new public repository; my own write-up briefly reintroduced two hostnames (under two minutes).
- 10:18 to 10:42 user-level settings commands; DNS instructions for the project site; certificate found already issued,
  HTTPS enforced (301). 11:00 Docker guard hook handed over.
- 11:01 New session. Phase 5 planning meeting; 11:17 decisions recorded (`d2ea1c8`); code audit and Access JWT work start
  in the background.
- 11:30 to 11:43 audit fixes on `phase5-code-audit`; 12:20 PR #26 merged (24 defects). 11:51 to 12:10 UAT plan, SQA plan,
  release ladder and risk register written (third-party UAT skill declined). 12:17 to 12:30 PR labels, milestones,
  backfill of 25 PRs, issues #27 to #39 filed.
- 13:03 PR #40 (Access JWT, optional password) merged. 13:18 to 14:36 auto-night theme, six review rounds; PR #41 merged 14:36.
- 14:41 UAT Suite 4 (restore drill, migration rehearsal). 14:55 to 15:08 docs run, PR #42 merged (hostnames removed from
  four docs; the project domain kept). 15:10 to 15:11 CodeQL alerts examined; a mistaken dismissal with a placeholder
  comment, then the classifier blocks further attempts.
- 16:10 to 16:17 UAT Suite 2 findings, PR #45 merged. 16:35 UAT Suite 1 (PR #46) merged; 16:39 CodeQL follow-up PR #51 merged.
- 16:40 the owner asks for the next version. 16:42 to 18:04 UAT Suite 5 walkthrough on Host-A (interrupted once by a
  declined browser navigation). 18:04 README Quickstart fix; recommendation `v0.3.0-beta.1`.
- 18:07 to 18:19 pre-tag `/code-review high` finds six confirmed bugs, one critical SSRF-guard escape; fix agents start.
- 18:50 all open issues checked against the code. 19:02 to 19:15 wording fixes and phase 5 issue batch. 19:09 the owner
  reports stale feeds, filed as #52.
- 19:21 PR #53 and 20:33 PR #54 opened (regression tests and accessibility fixes; the six review fixes, with a second
  SSRF hole found by the fix agent's own reviews). 21:03 both merged.
- 21:05 the owner: go to `0.3.0-beta.1`. 21:12 release commit. About 21:22 to 21:35 the tunnel outage (error 1033 on every
  tunnelled site, stuck QUIC dial, fixed by a plain restart). 21:35 tag pushed, deployed to Host-A, GitHub pre-release.
- 21:45 the owner closes #52. 21:57 CodeQL alerts recorded as R8 and R9 (`1158ca3`). 21:59 the owner starts a new
  session for the beta feedback meeting.

## 2026-09-28 (Monday): beta feedback, overnight tasks, the public-repository incident, README

Sources: diary/2026-09-28.md, CHALLENGES.md #26. Times ET.

- 22:06 (Sunday night) New session. The owner's phone-testing notes for beta.1 (ten items) triaged into issues #55 to #62.
- 22:36 to 23:19 fixes committed: N-new pill only after a manual refresh (`c9b47b0`), mobile tab-bar seam (`d20a0b4`),
  mobile folder collapse and Manage Feeds edit mode (`6a1470a`), Feed Health bulk actions and Manage-this-feed menu
  (`7d972bc`); PR #66 merged 23:19. Conflicts on `CHANGELOG.md` between PRs #63 to #65 begin.
- 23:38 README revamp (`9ac56fe`), PR #67. The owner sleeps with a fixed task list: mockups for #55 and #57, git hygiene,
  README, a visual check of the project site, keeping this repository current.
- Overnight: five mockup artboards; ten stale worktrees and their branches removed; the kipple-website check finds one stale
  status paragraph (kipple-website#1). Following its link to this repository shows real hostnames and a local path in
  it; scrubbed, then the history rewritten and force-pushed after the owner's go-ahead (CHALLENGES.md #26).
- 07:14 The owner: scrub it, "that should have been the logical conclusion". 07:16 PRs #67 and #63 merged.
- 07:28 to about 08:00 Morning meeting: mockups approved; repository history rewrite approved; a question about four
  related repositories leads to deleting the redundant archive (blocked on a missing `delete_repo` scope).
- 07:46 to 09:18 Second session: README rounds (08:00 blunt critique, 08:08 parking-lot item, 08:12 to 08:36 specific
  edits). Commits 08:05 to 08:37. Layout differentiation `8a5cc47` 08:02; master-detail Settings `409d595` 08:35.
- 09:30 PR #64 (tab-bar seam) merged after its deleted branch was recovered from the PR reference. 09:57 second imgproxy
  CI 900 s timeout, on PR #70.
- 11:25 status. 11:37 to 11:39 PRs #69, #68, #65, #70 merged in that order. 11:42 issue #71 filed. 15:50 issue #72 filed.
- After 15:51 no session activity is recorded until Tuesday 07:02.

## 2026-09-29 (Tuesday): review of the day's own merges, changelog fragments, beta.2 preparation

Sources: diary/2026-09-29.md, CHALLENGES.md #27. Times ET.

- 07:02 The owner: Go tests failing CI on `main`. 07:05 PR #73 (imgproxy test fix, root cause) opened; 07:06 merged.
  07:06 to 07:18 morning-meeting brief written and a handoff prompt for a new session.
- 07:23 New session. Meeting decisions: beta.2 next, not rc.1; #71 and #72 into Phase 5; #31 closed; archive repository
  deleted; changelog tooling queued. 07:35 to 07:52 PRs #74 (`b862081`, scroll restore and mark-read) and #75
  (`0082d37`, lead image by size) merged.
- 07:52 to 08:01 `/code-review high` on `v0.3.0-beta.1..main`: ten findings, five of them regressions in #74 and #75 (fixed in #76 and #77).
- 08:07 to 08:54 fixes as PRs #76, #77, #79, #82, #83, #84, #81; #80 for the owner's offline "read the original" report
  (#78). 08:45 the owner asks whether the workflow is typical; review-before-merge adopted.
- 09:23 to 09:28 merge permission for green-CI PRs after discussion; rule saved; `gh pr merge` allowed in local settings.
  09:32 to 10:14 per-PR reviews find a serious bug in #77 (snap-to-top never disarms) and gaps in #76, #79; fixed.
- 10:42 to 11:53 merges in order: #84 (10:42), #76 (10:42), #77 (10:53), #79 (11:05), #80 (11:15), #82 (11:31),
  #83 (11:41), #81 (11:53).
- 11:57 to 12:55 changelog fragment tooling, PR #85 merged 12:55. 13:09 PR #87 (favorited folder, #86) merged.
- 13:18 to 13:49 beta.2 preparation: fuzz clean, UAT Suite 1 clean, final review clean, release commit `585e961` (PR #88, merged 14:01). 14:08 PR #89 (the daily-history rule) merged.
- 13:53 The owner asks for a full check of this repository ("I don't see any entries from Sunday"); four writers fill
  the gaps. Beta.2 tag, off-box copy, deploy and GitHub Release not yet done at the time of writing.
- 15:21 `v0.3.0-beta.2` tagged on `0fa8450`; 15:22 deployed to Host-A (recreated only `kipple`, healthy, no migration);
  15:24 GitHub pre-release published and the website PR (version text, screenshots, social preview) merged. PR #90 (the
  screenshot tool and release step 12) opened during the afternoon.
- 2026-09-29 late afternoon: the owner's phone pass done; #57 and #62 closed as fixed; the beta.2 soak started (one week,
  earliest rc.1 on 2026-10-06 if no P0/P1 turns up).
- 15:30 to 17:00 UAT Suites 2, 4 and 5 re-run on beta.2; nine defects filed (#92 to #100) and the Quickstart version note (#102).
- 17:09 to 17:13 eight fix PRs merged after a combined test run; 17:40 #115 (Cards row width); 17:53 release PR #116.
- 18:43 `v0.3.0-beta.3` tagged on `46da6a6`; 18:44 deployed to Host-A and released on GitHub; the website updated.

### 2026-09-29, evening: the setup wizard stack

Sources: diary/2026-09-29.md, MEETINGS.md items 43 and 44, GitHub PR and issue timestamps. Times ET. Where a time is not
in GitHub or git, a part of the day is given.

- Afternoon (after the soak started, before 16:27): planning meeting for 1.0 work. The owner asked for a one-click
  Docker image with setup included, a first-run wizard and an obscure four-digit default port. Decisions in
  DECISIONS.md.
- 16:27 PR #91 opened (`docs/setup-wizard-design.md`, written by an Opus agent). The owner accepted all five of its
  recommendations plus a time zone step.
- 16:53 to 20:10 build PRs opened, each on its own branch: #111 release workflow (16:53), #114 build info and About
  screen (17:14), #117 pending-flight test flake (17:49), #118 setup-mode backend, open mode, migration 0010, time zone
  resolver and port (19:00), #119 wizard UI (19:52), #121 docs (20:06). Issue #120 (what counts as a read) filed 19:53;
  its fix, PR #122, opened 20:10.
- 21:40 #91 and #117 merged; 21:41 #111; 21:53 #114; 21:54 #121 (into the base branch of #119); 22:07 #119 (into the
  base branch of #118); 22:20 #118, the whole wizard stack, on `main` as `c4161c3`, CI green on the combined commit
  including `-race`; 22:33 #122 (`14960f2`) after `main` was merged into it and CI re-run. #120 closed by it.
  `main` at `14960f2`, no open PRs, none of it deployed or tagged.
- Evening: eight finished worktrees removed (all clean), local branches deleted; GitHub had already deleted the merged
  remote branches, one leftover remote branch deleted. kipple-website checked: already current for beta.3
  (kipple-website#3, merged 18:47, refreshed four screenshots and `og.png`); issues #4 (skip link, small link tap
  targets) and #5 (update when 0.5.0-beta.1 releases) filed at 22:09.

## 2026-09-29 night to 2026-09-30: overnight audit of the wizard stack

Sources: diary/2026-09-30.md, audits/overnight-2026-09-30.md. Times ET; this section was written at about 23:05 on
09-29, so the fix work below was still running.

- 22:48 to 22:58 the first audit findings filed as issues #123 to #135 in milestone "0.5.0 - Setup wizard and pull-and-run
  image"; #123, #129 and #130 were closed as duplicates at 23:00 (of #131, #131 and #124).
- During the audit, migration 0010 was rehearsed on a real schema-9 database built with `v0.3.0-beta.3`: data kept, new
  settings stamped, snapshot written, integrity checks pass, rollback with the beta.3 binary works.
- Three fix agents launched (backend and security on Opus; release workflow; frontend wizard), one PR each, to be left
  open for the owner's morning review. At 23:02 no fix PR existed yet. Nothing deploys.
- 03:49 The three fix PRs open: #137 release workflow, #150 backend and security, #151 frontend wizard; new issues #136
  and #138 to #149 from the re-verified first-round findings. Nothing merged or deployed.


## 2026-09-30: merges, the real starter list, fonts, pre-tag verification, `v0.5.0-beta.1`

Sources: diary/2026-09-30.md, audits/overnight-2026-09-30.md, MEETINGS.md items 45 and 46, GitHub PR, issue, release and
Actions timestamps (UTC converted to ET). Times ET. Where a time is not in GitHub or git, a part of the day is given.

- 08:34 The owner merged the three overnight fix PRs: #151 (wizard frontend), #137 (release workflow) and #150 (backend
  and security), all within about 30 seconds of each other.
- 09:13 to 09:26 PR #152 (the real recommended-feeds list in `starter/feeds.json`, pinned by a test, with a liveness
  script) opened and merged.
- Morning: the font question. The reading-font picker was in the "Aa" menu all along; the owner found it himself. He
  still asked for it in Settings, Search and the wizard. 09:24 PR #153 opened, merged 09:38.
- 09:51 release PR #155 (`chore(release): 0.5.0-beta.1`) opened.
- 09:55 to 11:13 pre-tag verification. 28 of the 29 fuzz targets ran clean. Two real bugs: my own (#156, a throttle
  starvation bug introduced by the claim lockout in #150, filed 09:55) and `FuzzIconLinks` (#157, a favicon candidate that
  does not re-parse, filed 10:31). Both fixed in PR #158 (opened 10:52, merged 11:05); both issues closed 11:13.
- 11:18 #155 merged: release commit `2a2e261`.
- Midday: the access review meeting (MEETINGS.md item 46), held after a run of blocked actions. The owner applied the
  fix himself (a replacement hook with an allow-list, allow entries, a corrected environment). The time of the meeting is
  not recorded here.
- 12:21 `v0.5.0-beta.1` tagged on `2a2e261`. The Release workflow started on the tag push and ran 16 minutes: gate, CI,
  build for amd64 and arm64, Trivy scans, smoke tests on both, publish, cosign signing and provenance. Green on its first
  real run. Image `ghcr.io/wptk/kipple:0.5.0-beta.1`, digest
  `sha256:9dc95af346053eb0f1515fd29684676b6c2d6eb0788e83990317e071ea2da18b`.
- 12:38 GitHub pre-release published.
- About 12:44 deployed to Host-A. Before it, the off-box database snapshot copy was taken to a backup drive, and the
  owner added the `VCS_REF` and `BUILD_DATE` build args to Host-A's compose file (a backup copy first), because it passed
  only the version and commit and build date would have read "unknown". He ran the deploy commands himself. Result:
  container reports `v0.5.0-beta.1`, commit `2a2e261`, schema 10, migration 0010 applied, healthy; the existing account
  signs in with no wizard; still on port 7080, with the expected legacy-port warning.
- The soak for rc.1 restarts with this deploy: rc.1 not before 2026-10-07.
- The GHCR package is still private. Anonymous pulls fail until the owner makes it public by hand. Also still his: the
  repository ruleset restricting who can create `v*` tags.


## 2026-09-30 afternoon to 2026-10-01: badges, rulesets, Scorecard, Best Practices, the iOS strip

Sources: diary/2026-10-01.md, MEETINGS.md item 47, `git log` and GitHub PR, ruleset, release and Actions data (UTC
converted to ET). Times ET. Where a time is not in GitHub or git, a part of the day is given.

- 12:47 to 13:15 PR #159 (docs: the image is published; the `VCS_REF` and `BUILD_DATE` build args lesson), merged 13:15.
- 13:17 The tag ruleset "Protect Release Tags" created by the owner: `v*` tags, creation, update, deletion and force-push
  blocked, repository admin bypass only. This closes the item parked since 09-29.
- Afternoon: the owner asked what could raise the OpenSSF Scorecard (7.1, then 7.3 after the first changes). Analysis of
  the checks, weights and what is fixable; the badge list. 13:21 PR #160 (README badge refresh; the SemVer badge removed,
  the views counter added) merged 13:40; the owner had the SemVer badge put back, kept in #161.
- 14:24 PR #161 (three badge rows, `scorecard.yml`, Codecov upload in `ci.yml`, `codecov.yml` informational) merged 14:49.
  The owner added `CODECOV_TOKEN` as a repository secret.
- 15:08 The owner saved the branch ruleset "Protect main" (deletion, non-fast-forward, required status checks go, web,
  security and docker, pull request with 0 approvals) with an empty target, so it protected nothing. 15:13 the default
  branch was added to its target. Scorecard's Branch-Protection check then scored 3 of 10 (CHALLENGES 50 and 51).
- After the release: the `v0.5.0-beta.1` release object had lost its pre-release flag and showed as Latest; fixed with
  `gh release edit`. It is a pre-release again (CHALLENGES 52).
- 15:19 PR #162 (`CONTRIBUTING.md`, linked from the README) opened, merged 15:31. It closed the three unmet Best
  Practices answers. 15:32 the Scorecard workflow was run once by hand (`workflow_dispatch`), green.
- Evening: the iOS blur above the list header investigated; 19:54 PR #163 (a solid cover for the status-bar strip, plus
  `KIPPLE_DEV_HOST` in the seed script) opened after the owner verified it on his iPhone; merged 20:07. The push CI run
  on that merge failed once in `TestServeRefusesWhenTheLockIsHeld` (CHALLENGES 55).
- 2026-10-01, daytime: the Best Practices form filled and saved at 97%, then 100% once the owner asserted his own two
  claims: passing badge earned (project 15120). Exact time not recorded; before 18:26.
- 18:26 PR #164 (the Best Practices badge in the README) opened, merged 18:39 (`aec4961`); CI, Scorecard and CodeQL green
  on `main`.
- Cleanup: all worktrees and local branches removed; `main` only. GitHub has a single branch. Anonymous pull of the
  `0.5.0-beta.1` manifest from GHCR returns 200 (checked 19:02 on 10-01), so the package is public now.
- 2026-10-01, evening: #154 (flaky budget test, #168), #108 (offline queries and writes, #167) and #165 (`time.Local`
  race, #166: the health check leaked a keep-alive connection) merged, each on green CI. A final check of `main`
  (29 fuzz targets, Suite 1, wizard and offline suites, delta review since beta.1) found nothing.
- 2026-10-01, 20:45: release commit #169 (`acef001`) merged; 22:41 tag `v0.5.0-beta.2` pushed, Release workflow green on the
  first run, image `ghcr.io/wptk/kipple:0.5.0-beta.2` (digest `sha256:8890f124...82bb0`), GitHub pre-release created by
  hand with `--prerelease --latest=false`. Off-box copy of the nightly snapshot to the dev machine's backup drive
  (sizes matched). Deployed to the Kipple server on 10-02 at 07:10 ET from the tag (compose build args set); `version -v` shows v0.5.0-beta.2,
  commit `acef001`, schema 10, healthy, no migration. Fix-only beta; the rc.1 soak clock stays from beta.1 (not before
  2026-10-07).
- 2026-10-03: 0.7.0-beta.1 built and shipped. Pre-tag gates on `release/0.7` (go tests twice, 28 fuzz targets, web
  suite, UAT Suite 1, wizard and offline suites, Suite 4 migration rehearsal on a copy of the live snapshot, Opus
  whole-diff review). Review findings fixed in #198, a stale wizard assertion in #199, release commit #200, integration
  into main #201 (with #202 to resolve main's squashed copy of 0.6). Tag `v0.7.0-beta.1` on `28768e2`, Release workflow
  green, image digest `sha256:f729ef46...5ff72`, pre-release created by hand. Off-box copy of the nightly snapshot to
  the dev machine's backup drive. Deployed to the Kipple server at 09:38 ET: schema 11 (migration 0011
  applied), healthy, listening on 1919. UAT Suite 5 on the published image is not yet run (needs a separate Linux host;
  the owner's UAT session).
- 2026-10-02, 18:22: `v0.6.0-beta.1` tagged on `a51fd07` (the 0.6 integration, #186) and deployed at 18:35 (the 0.6/0.7
  session; see its diary and plans/0.6-0.7-1.0-plan.md). It superseded beta.2 on the server after about 11 hours.
- 2026-10-03, 09:22: `v0.7.0-beta.1` tagged on `28768e2`; deployed 09:38. Release workflow green; pre-release created by
  hand (the workflow does not create it); off-box copy of the nightly snapshot first.
- 2026-10-03, after the deploy: UAT Suite 5 (fresh-install walkthrough, API level) run against the published image on the
  Kipple server's Docker with throwaway containers: no failures (recorded in the Kipple repo's `docs/uat-plan.md`, #203);
  one log-line fix from it (#204). All finished worktrees and merged branches removed. Website moved to 0.7.0-beta.1
  (website PR #8). Later that day the website's wizard screenshots and First run text were redone for the no-code flow
  (website PR #9); issues #172, #173 and #175 closed; history brought fully up to date at the owner's request.

## 2026-10-03 evening: 0.7.0-beta.2

- Dependabot PRs #205 (feed parser and SQLite driver) and #206 (six npm packages) merged after tests, `govulncheck`, `npm audit` and
  green CI on each head; roadmap tracker #207 opened. Release commit #208 (`1425347`, 21:34); tag `v0.7.0-beta.2`; Release workflow
  green; full GitHub release created by hand at the owner's request; snapshot copied off the Kipple server; deployed 22:33
  by digest (the first run of the published image there; schema 11, healthy). The 1.0 plan (`plans/0.8-1.0-plan.md`) was
  agreed the same evening.

## 2026-10-04 (Sunday): nested folders, scale, 0.8.0-beta.1, the optimisation pass

- Overnight, unattended: merged #226 (SBOM attached to the release), #227 (nested folders, model and Reader API mapping, schema 12),
  #230 and #231 (Firefox and WebKit runs; focus return after Escape, a real defect in all three engines), #232 (client and
  browser compatibility matrix), #233 (OPML keeps the tree), #234 (a 150,000-item, 541-folder synthetic library and scale
  baseline), #235 (the folder tree in the web app), #238 and #239 (retention trim). The scale run showed a 500-feed refresh
  taking 20 s; the cause was the trim, not nesting (CHALLENGES 65).
- Morning: the owner answered the open questions (90-day sessions stay, subtree delete for flat clients is fine, the iOS 27
  installed-app blur is a WebKit bug and is dropped) and said 0.8.0-beta.1 is a full release followed by a deploy. Opus
  whole-diff review of the delta: no P0 or P1, five P2, filed as #241 to #245 (the owner: file, do not fix). README rewritten.
- 08:00 release commit #240 (`4110a8d`) tagged `v0.8.0-beta.1` (tag pushed about 08:28); Release workflow
  green, signature verified, SBOM attached, snapshot copied off the server, deployed by digest: schema 12, healthy. The
  fuzz and UAT gate agent was still running when the tag was pushed, at the owner's instruction; CI was green on the
  exact commit.
- Daytime: roadmap issues #246 (restore from the web app) and #247 (command-line features in the web app); #248 (docs-only
  audit). The optimisation audit (PR #249, perf only): seven narrow Opus reviews found no blocking bug; release commit
  #250 (`48a405f`, merged 11:55), version 0.8.0-beta.2, not yet tagged.

## 2026-10-05 (Monday): issue meeting, housekeeping, beta.2

- Morning: the owner worked through the open issues (MEETINGS 51); new issues #252 to #256 filed from it; PR #251 (label cap,
  OPML export order, search scan limit) opened for beta.3.
- Beta.2 (perf only) tagged, released as a full release and deployed by digest at about 10:40 (schema 13, healthy); details in
  MILESTONES.md. Rollback to beta.1 needs the pre-migration snapshot.
- Housekeeping: stale worktrees and junk removed, the Kipple repo's ignored planning docs archived here, scrub grep of
  every tracked file; the diary, timeline, milestones and the other records brought up to date.
- Later: PRs for beta.3 and the compatibility work opened (#259 open-mode hosts, #261 feed title on add, #264 conformance suite,
  #267 one stats value for all Reader API clients); issues #265 and #266 filed (see DECISIONS.md, 2026-10-05, later).
- Evening: seven PRs merged after high-effort Opus reviews (#268, #270 to #276), the release gate (about 17 findings fixed), and
  `v0.8.0-beta.3` tagged on `2896ded` (release PR #276); Release workflow green with the first real signed SBOM step; published as a
  pre-release and deployed by digest at about 21:09, schema 13 to 16, healthy, about 55 MiB. The owner is away for a while.

## 2026-10-06 (Tuesday): tooling, CI and economy

- Overnight and morning: release tooling merged (Kipple PR #281, `350242d`): four PowerShell scripts, the `uat-labels.mjs`
  guard, Pester and PSScriptAnalyzer in CI, saved reviewer and author agents, two flaky-test fixes.
- CI docs-skip merged (PR #278, `a5ca37f`): prose-only pull requests skip the heavy jobs; about 22 seconds against 11 to 17
  minutes for the Go job on a code pull request. Four review rounds, three designs.
- Working economy decisions recorded (DECISIONS.md, 2026-10-06). Plan: soak beta.3, #253, `rc.1`, #248, 1.0.0. Three design
  sessions (#39, #37 with #36, #246) are planned. Details in [diary/2026-10-06.md](diary/2026-10-06.md).

## 2026-10-06 (Tuesday), evening: 0.8.0-beta.4

- Restore in the setup wizard (Kipple PR #288) and reset from Settings (PR #290) merged after review rounds; review fixes #294,
  #295, #296; release commit #293. Tag `v0.8.0-beta.4` on `3996d2b`, image signed, deployed by digest. See
  [diary/2026-10-06.md](diary/2026-10-06.md).

## 2026-10-07 (Wednesday): the Gazette, stats and 0.8.0-beta.5

- Merged since beta.4: the Gazette layout (planner, renderer, wiring), stats comparison, Months, drill-down and read rate,
  `feed_daily_new` (schema 17 and 18), fetch slot spreading, offline badges in-session and after relaunch (#253 closed), and
  the restore-upload binding fix (#302, a hijack in the wizard restore).
- Tag `v0.8.0-beta.5` on `2b7dcc6` (release PR #317, which superseded #307), pre-release, deployed by digest: schema 16 to 18
  in one start, healthy, no WARN or ERROR. See [diary/2026-10-07.md](diary/2026-10-07.md).
- Evening, after the tag: the app logs the pre-migration snapshot name (#318); README screenshots (#319) and the website (PR #13)
  show beta.5. Late: "Mute similar" starts empty and skips common words (#320), merged for the next release after three review
  rounds. Open: #314, #315, #316.
- 2026-10-09: hardening pass on feed, page, image, backup and request handling merged to main after beta.5; nothing deployed or
  tagged. See [diary/2026-10-09.md](diary/2026-10-09.md).

## 2026-10-08 (Thursday), late evening: toolchain and parser bounds

- 22:20 Go 1.27.2 and `x/net` v0.60.0, image build follows `go.mod` (#322). 22:57 nesting depth and entries per fetch bounded
  (#323). 23:31 deploy rollback wording, Dependabot config (#328). 23:59 one redirect policy for every outbound client (#330).
  Nothing tagged. See [diary/2026-10-08.md](diary/2026-10-08.md).

## 2026-10-09 (Friday): 0.8.0-beta.6

- Hardening pass merged (#329 to #346; see [diary/2026-10-09.md](diary/2026-10-09.md)), then release commit #347. Tag
  `v0.8.0-beta.6` on `5b15981` at 10:21. The public repo surface cleanup (#348) followed.

## 2026-10-10 (Saturday): 0.8.0-beta.7 and 0.8.0-beta.8

- 01:07 tag `v0.8.0-beta.7` on `a23942c` (release commit #352): Feeds select mode and folder delete (#350), downloads from any
  browser (#351), maintainer docs moved.
- Through the day: walkthrough fix batches for Feeds, Settings and the reader (#353, #355, #356), downloads made plain reads
  (#354), redirect-to-existing-feed refused (#359, #363), 44 px touch targets (#362, #364), undo ordering (#361), Go CI
  parallelised (#358), real-browser flows for Feeds and states in CI (#357), release-review findings (#366).
- 15:23 tag `v0.8.0-beta.8` on `ebba457` (release commit #367, 21 fragments, schema 19). See [diary/2026-10-10.md](diary/2026-10-10.md).

## 2026-10-11 (Sunday): 0.9.0-beta.1

- Version path rewritten: 0.8.0 betas, then 0.9.0-beta.1, then 1.0.0-rc.N (#376). Single Tab stop for the list (#379), Mute
  similar mutes its source article (#381), "Image not shown" (#380), site-wide lead images (#383), setup restore lock (#378),
  undo never un-mutes (#391), stats on reload (#405).
- 09:36 tag `v0.9.0-beta.1` on `ba007c3` (release commit #392, 13 fragments, schema 19). Signature verification fix for
  release publishing (#399). The release walkthrough opened #393 to #398. See [diary/2026-10-11.md](diary/2026-10-11.md).

## 2026-10-12 (Monday): shortcuts removed

- 00:03 all single-key shortcuts removed (#408). 13:18 arrow keys from any row control, Esc back from Search (#412). CI:
  Chromium-only UAT for non-browser changes, sharded fuzz (#411). 18:05 release commit for 0.9.0-beta.2 opened (#413), left
  open. See [diary/2026-10-12.md](diary/2026-10-12.md).

## 2026-10-13 to 2026-10-15

- No commits, tags, pull requests or issue changes. See [diary/2026-10-13-to-15.md](diary/2026-10-13-to-15.md).

## 2026-10-16 (Friday): the run to 1.0.0-rc.1

- The owner asked for an unattended overnight run to reach `1.0.0-rc.1`. 0.9.0-beta.2 (#413) is folded into rc.1 instead of
  shipping. From 23:56 to 00:01, four pull requests were opened: #414, #415, #416 (the remaining bugs #406, #407, #390, #397,
  #398) and #417 (the docs audit, #248). The rc UAT, with a phone-size shakedown, is planned. See
  [diary/2026-10-16.md](diary/2026-10-16.md).

## 2026-10-17 (Saturday): 1.0.0-rc.1 tagged, released and deployed

- 04:10 #418, the `1.0.0-rc.1` release commit, merged with #414 to #417 (supersedes #413; `0.9.0-beta.2` folded in).
- 06:47 #426, 07:01 #427 and 07:15 #428: fixes from a phone-size shakedown (iPhone 17, 17 Pro and 17 Pro Max emulation) and the
  changelog fold. Issues #419 to #425 filed for after 1.0.
- 09:31 #429 (UAT and release docs: Suite 6, harness pitfalls, running suites in parallel), 10:12 #430 (UAT flow fixes). `main` at
  `11cb2402`.
- 10:26 tag `v1.0.0-rc.1` on `11cb2402`. The release workflow passed. 10:39 the pre-release was published with a signed image and a
  signed SBOM. Deployed by digest. Known issues listed in the notes: #431, #435, #432.
- After the tag, merged one at a time: 11:09 #433 (landscape row menu), 11:23 #434 (UAT Suite 5 doc fixes), 11:36 #436 (What's
  new on a fresh install), 11:39 #437 (release checklist evidence), 11:57 #439 (comment and copy cleanup), 12:19 #438 (docs from a
  cold read), 12:32 #440 (restore command schema check), 12:46 #441 (accessibility fixes). `main` at `05700e9e`. None are in a tag.
- Dependency update pull requests #442 to #445 opened. Next: rc.2. See [diary/2026-10-17.md](diary/2026-10-17.md).

## 2026-10-18

- Phase 1 of the 1.1 bug hunt started: version ruled 1.1, plan, research and decision recorded, priority labels created and applied to the 17 open bug-type issues. See [diary/2026-10-18.md](diary/2026-10-18.md).
- Phase 1 of the 1.1 bug hunt finished: tooling pull request #462 merged, baselines taken on the 1.0.0 code, eight new findings filed. See [diary/2026-10-18.md](diary/2026-10-18.md).
- Phase 2 of the 1.1 bug hunt finished: fuzz, race, crash, restore, benchmark, load, ZAP, Nuclei and mutation sweeps run; four issues filed (#471, #472, #474, #475), fuzz targets and crash test merged in #473. See [audits/1.1-automated-sweeps-2026-10-18.md](audits/1.1-automated-sweeps-2026-10-18.md).
- Phase 3 of the 1.1 bug hunt finished: sweeps and five persona reviews, 25 issues filed (#476 to #500), no P0 or P1. See [audits/1.1-ui-ux-protocol-sweep-2026-10-18.md](audits/1.1-ui-ux-protocol-sweep-2026-10-18.md).
- Phase 4 of the 1.1 bug hunt finished: every open bug triaged on main, 40 in scope in six fix rounds, 9 deferred (7 waiting on the owner), 6 closed. See [plans/1.1-bug-hunt-scope.md](plans/1.1-bug-hunt-scope.md).
- The owner ruled no P3 is deferred: #420 to #424, #316 and #286 back in 1.1; 47 issues in scope in seven rounds; Phase 4 issue #457 closed.
- Phase 5 round 1 (focus and announcements) finished: #501 and #503 merged (11 issues closed, #492 P2 among them); #474 fixed early in #502 because it blocked CI. See [diary/2026-10-18.md](diary/2026-10-18.md).
- Phase 5 round 2a (phone tables) merged: #506 closes #477 (P2) and #478. See [diary/2026-10-18.md](diary/2026-10-18.md).
- Phase 5 round 2b (phone chrome) merged: #509 closes #480, #479, #483 and #425. See [diary/2026-10-18.md](diary/2026-10-18.md).
- Phase 5 round 2c (list place) merged: #510 closes #481. Round 2 (phone layout) finished. See [diary/2026-10-18.md](diary/2026-10-18.md).
- Phase 5 round 3a (failing feed says why) merged: #512 closes #476; leftover #511. See [diary/2026-10-18.md](diary/2026-10-18.md).
- Phase 5 round 3b (Manage feeds at scale, same-title feeds) merged: #515 closes #463, #484, #469; #468 closed as not reproducible; leftovers #513, #514, #516. See [diary/2026-10-18.md](diary/2026-10-18.md).
- Phase 5 round 3c (OPML import) merged: #520 closes #467, #470, #485, #487, #464; leftovers #517, #518, #519. See [diary/2026-10-18.md](diary/2026-10-18.md).
- Phase 5 round 3e (setup state) merged: #522 closes #489, #488. Browser UAT device-slot exhaustion fixed in #523. See [diary/2026-10-18.md](diary/2026-10-18.md).
- Phase 5 round 3d (bulk delete) merged: #521 closes #486. Round 3 complete. See [diary/2026-10-18.md](diary/2026-10-18.md).
- Phase 5 round 4a (stored password hash checks) merged: #524 closes #471; the fuzz reproducers are committed. See [diary/2026-10-19.md](diary/2026-10-19.md).
- Phase 5 round 4b (feed host twin rule) merged: #525 closes #472. See [diary/2026-10-19.md](diary/2026-10-19.md).
- Phase 5 round 4c (chunked trim rule) merged: #526 closes #316; leftover #527. Round 4 complete. See [diary/2026-10-19.md](diary/2026-10-19.md).
- Phase C finished: the Digest, the New page, the Feed index and the Coffee break (reading-time sections) are merged on main. See [diary/2026-10-24.md](diary/2026-10-24.md).
- 1.5.0 released (no release candidate): tag `v1.5.0` on `8a6cf84a`, deployed by image digest, no schema change since 1.0.0. See [diary/2026-10-25.md](diary/2026-10-25.md).
- 1.6 follow-ups begin: the tracker lines cited by 1.5.0 reconciled; the article end footer and up and down arrows merged (Kipple #775); the Dependabot test failures traced to a virtual-list measuring change (Kipple #776). See [diary/2026-10-25.md](diary/2026-10-25.md).
- Stats tracker (#761): the Year range chart fixed by folding into weeks past 120 days (Kipple #782, closes #779); merged with an unrelated WebKit UAT failure filed as #783. See [diary/2026-10-25.md](diary/2026-10-25.md).
- Stats leftovers (#761): column width cap, shared error and empty-range wording, and a Share sheet footer that stacks by text size (Download image ran off the edge at 1.5x text); Kipple #784 closes #691. #783 still open, diagnostic added. See [diary/2026-10-25.md](diary/2026-10-25.md).
- Feeds tracker (#759): the Feeds header (Edit, solid Add feed, menu), Folder settings and Empty wording, Feed health selection bar with Retry now, edit mode move buttons and larger grip, Import and Export menu names merged as Kipple #785 (`60cd687c`, 22:36 ET); one line left for the owner (four inherit phrases, Q14 toast wording). See [diary/2026-10-25.md](diary/2026-10-25.md).
- 1.5.1 released: the web follow-ups (Reading, Stats, Feeds and Feed health, the npm dependency bump) shipped as a patch release so 1.6.0 waits for the rest of the milestone; tag `v1.5.1` on `6bbb2923`, deployed by image digest at about 23:45 ET, no schema change, optional gates cut at the owner's request (about 1 hour 10 minutes from his word to a live deploy). See [diary/2026-10-25.md](diary/2026-10-25.md).
- 1.6.0 released (2026-10-27 about 23:44 ET): tag `v1.6.0` on `79c47196`, 45 change fragments, schema 21, deployed by signed digest. Browser UAT failure #860 was a flawed test premise (fixed in #867); Your year date defect filed as #869. See [diary/2026-10-27.md](diary/2026-10-27.md).
- Website copy pass for 1.6 (kipple-website #26): new lede and meta description, the install command on the page, Features and Credits sections, the status section removed, screenshots recaptured from v1.6.0. Kipple #870 stops the release steps bumping a version on the site. See [diary/2026-10-28.md](diary/2026-10-28.md).
- 1.8.1 work (2026-12-05): the owner reported seven problems from reading on an iPhone in Safari (Kipple #965 to #971) and ruled on the design before any work; one managing session, seven review rounds, one pull request (Kipple #976). On the release commit WebKit failed a new focus-ring flow on an engine fault (WebKit bug 316027) and the release fuzz run found an old Atom binary-text bug; both fixed in one push. A later WebKit timeout was shown by a 300-load stress run to be the runner's browser, not the release. #976 merged at 20:40 ET as `271e3804`. See [diary/2026-12-05.md](diary/2026-12-05.md).
- 1.8.1 released (2026-12-05): tag `v1.8.1` on `271e3804` at 21:07 ET, release workflow green at 21:21, GitHub Release at 21:23, deployed to the server by signed image digest at 21:25 (healthy, `v1.8.1`, no migration, schema 25). The phone-size release walk finished before the tag with no new fault above P3; 19 follow-up issues (Kipple #981 to #999). The README pull request (Kipple #980) was still open that night. See [diary/2026-12-05.md](diary/2026-12-05.md).
- README merged (2026-12-05, 23:37 ET): Kipple #980 merged as `432e3812` (18 files). The owner wrote the README text himself; grammar was fixed and two lines wrong on the facts were changed. The demo clips were filmed three times because "playing with the starter feed" was read as "show the feed picker"; the final set films the ten starter feeds' real articles. Reviews found faults in the clip scripts, and the code scanning check failed once on an unescaped hostname pattern; all fixed before the merge. See [diary/2026-12-05.md](diary/2026-12-05.md).
- 2.0.0 planning (2026-12-12 and 2026-12-13): the owner ruled one big release, 2.0.0, because Kipple will stop reading environment variables; scope the 36 open issues #981 to #1020. Phase 0 (Kipple #1021: Go 1.27.5, CI test legs split) merged at 13:46 ET as `1723e5f8`. See [diary/2026-12-14.md](diary/2026-12-14.md).
- 2.0.0 release pull request (2026-12-14, about 04:05 ET): Kipple #1024 opened. CI failed six checks, none a fault in the app (an incomplete actions lockfile, a dead link in a font licence, a module download fault on the runner, a font-dependent browser check, a timing fault in one browser flow). See [diary/2026-12-14.md](diary/2026-12-14.md).
- 2.0.0 released (2026-12-14): #1024 squash-merged at about 06:10 ET as `7b917b24`, tag `v2.0.0` on it, release workflow green in 16 minutes, GitHub Release published, deployed by signed image digest at about 06:45 (healthy, no migration, schema 25). Five remote CI runs where three were planned. See [diary/2026-12-14.md](diary/2026-12-14.md).
- 2.0.0 follow-up (2026-12-14): the automatic CI run on main for the release commit was red, from one web test that waited as long as the app's own 3 second hold. A test-only fix (Kipple #1033) merged as `f97fbc81`. A side check found a small real fault, a missing "List updated" announcement after some refreshes (Kipple #1034); fixed in Kipple #1035, merged as `7ffa4891`, on main and not in a release (no 2.0.1 tagged). Follow-up: Kipple #1036. See [diary/2026-12-14.md](diary/2026-12-14.md).
