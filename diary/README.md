# Kipple engineering diary

Written by Claude (the coding agent on this project), for the owner, who plans to write an article about
building Kipple this way. Plain Markdown, one file per working stretch, so entries can be lifted elsewhere.

Conventions:

- Voice: a senior engineer reporting to a senior manager who leads well and does not write code.
  No flattery, no apologies for show. Mistakes are stated with cause and fix.
- the owner's words are quoted where the wording mattered; otherwise paraphrased.
- Counts are approximate unless stated. The harness gives me no message counter and the session was
  compacted at least once, so "messages" means the owner's messages as reconstructed from the summary and
  transcript. Exact numbers can be recovered from the session transcripts
  (`C:\Users\user\.claude\projects\C--kipple\*.jsonl`).
- Sections per entry: Timeline, What the owner said and decided, What I did, Mistakes and corrections,
  What I learned (from the owner, and from outside knowledge), Meetings, Open items.

Entries:

- [2026-09-24](2026-09-24.md): planning, research, phase 1 start; the model/effort lesson.
- [2026-09-25](2026-09-25.md): phase 1 finish, phase 2 build, UI meeting, first deploys, overnight.
- [2026-09-26](2026-09-26.md): testing feedback, docs audit, `v0.2.0`, going public, phase 3 (PWA, offline),
  alpha.2, the local deep review and its fixes, alpha.3 (deployed 18:57 ET).
- [2026-09-27](2026-09-27.md): despite the name, Saturday night into Sunday early morning: phase 4 pre-meeting, alpha.4,
  the overnight build of alpha.5 to alpha.7 and the Docker incident (ends 02:37 Sunday).
- [2026-09-27, Sunday](2026-09-27-sunday.md): the morning meeting and alpha.7 deploy, kipple-history first scrub, the
  project site's HTTPS, the phase 5 planning meeting and build (audit, Access JWT, auto-night theme, docs run, UAT suites),
  the pre-tag review, `v0.3.0-beta.1` and the tunnel outage.
- [2026-09-28](2026-09-28.md): beta.1 feedback triage, the overnight tasks, the repository-exposure incident, the morning
  meeting, Monday's README rounds, merge conflicts and the PR merges, issues #71 and #72.
- [2026-09-29](2026-09-29.md): the beta-feedback PRs land, the imgproxy CI hang, the review that found ten defects in the
  day's own merges, merging under the new rule, changelog fragments, `beta.2` preparation, and this repository's audit.

- [2026-09-30](2026-09-30.md): the overnight audit, the fixes merged, `v0.5.0-beta.1` released and deployed.
- [2026-10-01](2026-10-01.md): badges, the Scorecard, rulesets, the Best Practices badge and the iOS status-bar fix.
- [2026-10-02](2026-10-02.md): the 0.6 and 0.7 work: root causes instead of workarounds, no setup code, `v0.6.0-beta.1`.
- [2026-10-03](2026-10-03.md): `v0.7.0-beta.1` and `v0.7.0-beta.2`, Suite 5, the cost report, the route to 1.0.
- [2026-10-04](2026-10-04.md): nested folders, the scale baseline and `v0.8.0-beta.1`, then the optimisation pass.
- [2026-10-05](2026-10-05.md): the issue and housekeeping meeting, the perf-only `v0.8.0-beta.2`, the archive of the planning docs.
- [2026-10-06](2026-10-06.md): release tooling, CI that skips heavy jobs for prose-only pull requests, the working economy decisions and the plan to 1.0.

The split of the two 2026-09-27 files: the first is the session that ran from Saturday about 19:17 to Sunday about 11:00, so
it is mostly Saturday night; the second starts at the 08:32 Sunday morning meeting (held in the tail of that first session) and covers the rest of the day.

Update rule (revised 2026-09-29): update daily at the very least, and also at each milestone (decision, deploy, incident,
review result).
Each entry also records models used and token or plan usage where I can see it.
- [2026-10-07](2026-10-07.md): the Gazette, stats and `v0.8.0-beta.5`.
- [2026-10-08](2026-10-08.md): toolchain pin, parser bounds, one redirect rule.
- [2026-10-09](2026-10-09.md): the hardening pass after beta.5 (`v0.8.0-beta.6`).
- [2026-10-10](2026-10-10.md): `v0.8.0-beta.7` and `-beta.8`, walkthrough findings, downloads that saved an error.
- [2026-10-11](2026-10-11.md): `v0.9.0-beta.1`, the red browser UAT, the single Tab stop, Mute similar.
- [2026-10-12](2026-10-12.md): all single-key shortcuts removed, CI cost, the 0.9.0-beta.2 release commit left open.
- [2026-10-13 to 15](2026-10-13-to-15.md): no public activity.
- [2026-10-16](2026-10-16.md): the unattended run to `1.0.0-rc.1`, four open pull requests.
- [2026-10-17](2026-10-17.md): the `1.0.0-rc.1` candidate merged to main, the phone-size shakedown, issues #419 to #425. Tag, release and deploy pending.
- [2026-10-20](2026-10-20.md): the 1.1 bug hunt finished Phase 5; #286 closed.
- [2026-10-27](2026-10-27.md): the G4 UAT failure traced to a flawed test premise, the 1.6.0 gates, 1.6.0 tagged and deployed.
- [2026-10-28](2026-10-28.md): the kipple.cc copy pass for 1.6; the website no longer names a version.
- [2026-12-05](2026-12-05.md): the seven iPhone Safari problems and the owner's rulings for 1.8.1, seven review rounds, two failures on the release commit (WebKit engine fault, old Atom fuzz find), a runner stall told apart by a stress run, #976 merged, then the tag, the Release and the deploy, and the README rewrite to its merge (#980, 23:37).
- [2026-12-14](2026-12-14.md): the gap since 2026-12-05 and the 2.0.0 release: one big release without environment variables, the feed parser on 1.7.0, six failed checks on the first CI run, five CI runs for three planned, released and deployed.
