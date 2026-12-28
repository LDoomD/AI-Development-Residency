# Handoff: Week 4 step 9 is built (Time off with its count, layer rules, the Paperwork list, all merged); the owner decides when step 9 is done, then step 10 (the two-account test) is next (2026-12-28, forty-ninth report)

Replaced by report 50 (`Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-28-handoff-step-9-complete-paperwork-rename-delete-merged-owner-checks-then-step-10-two-account-test-next.md`) as the start point.

Replaces: `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-27-handoff-step-9-edit-dates-built-not-committed-doc-catch-up-pr-43-open-race-decision-checks-and-hand-test-next.md` (report 48) as the start point. Reports 48, 47, 46, 45, 44, 43 and 42 stay the sources for the working rules and the older open decisions. This report adds only what changed after report 48: pull requests 44 to 48 and the safety checklist checks. Paths in backticks start at the top folder of the course repository (`AI Developer Residency `, the name ends with a space). Paths of the app repository (Desktop, Week_4_Caregiving-Coordinator) are written without backticks.

> Paste to start: "Read the handoff report at /Users/landodoom/Desktop/AI Developer Residency /Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-28-handoff-step-9-time-off-count-layer-rules-and-paperwork-merged-two-account-test-and-live-launch-next.md (the folder name 'AI Developer Residency ' ends with a space), then the reading digest named in its section 8 in full. In the app repository run git fetch, git status, git log --oneline -8 and gh pr list --state all --limit 6, and compare the Notion pages' last-edited dates with the digest. Tell me in three very short sentences where we are, then ask open decision 1 and wait."

## 0. Start here
- Where we are: Week 4, checklist step 9 (Build one feature at a time). Both Week 4 features are on main: Time off (task 1.1.1, now with edit dates and the count) and the Paperwork list (task 1.2.2). The owner's full-autonomy instruction (2026-12-27) covered building both and merging Claude's own pull requests, and ends when step 9 is done: **stop at the start of step 10; do no step 10 work until the owner says.**
- The outcome so far, in one sentence: main (commit 5ea5a93) has Time off, its count function, three layer rules in the architecture gate, and a Paperwork list (list, add a program, a program page with steps and status changes) that was tried by hand in the browser with a fake account; no migration was needed.
- Next milestone: the owner confirms step 9 is done (and which Notion boxes to tick), then step 10: test locally with two accounts (Keep Your App Safe Checklist, lecture board 1), then steps 11 to 13 (Vercel, live test).

## 1. Locked outcomes
- **Approved (the owner, chat 2026-12-27):** record the outcome-rule race as a known limit (in docs/architecture.md); add the layer rule to the gate (merged, pull request 45); leave the 404 for a member who did not make a row; keep the home line "Plan days away from caregiving and who covers them."; "a real break" = a time off marked "happened" (the task page's own assumption, to check after Week 4); full autonomy until step 9 is done, including merging Claude's own pull requests; one fake test account (fake.paperwork.test@example.com) may be created on localhost.
- **Merged to main:** 44 edit the dates; 45 layer rules (three rules enforce architecture part 4, rules 1 to 3; rule 4 is not enforced); 46 the Time off count; 47 the Paperwork plan and its security scenarios; 48 the Paperwork build. Source: `gh pr list --state all` and git log, 2026-12-28.
- **Proposed (Claude chose them under the autonomy; the owner has not read them):** the Paperwork limits and words: program name 1 to 200 characters, step 1 to 1,000, caps of 20 programs and 40 steps per program, "Only you and the main caregiver can see this.", the Paperwork link on the home only for a spouse or partner circle, a step "sent and waiting" shows "(N days ago)". They are in docs/architecture.md part 2 ("Paperwork: what the Week 4 build does") and docs/security-specs/paperwork.md.

## 2. Key findings and data
### 2a. State (app repository, 2026-12-28)
| Item | Value | Source |
|---|---|---|
| origin/main | 5ea5a93 (merge of pull request 48) | git fetch, git log |
| Local branch | step-9-paperwork-build-2026-12-28 (merged; no new commits); only CLAUDE.md (not Claude's) modified | git status |
| Dev server, AGENTS.md | none running; AGENTS.md does not exist | lsof, ls |
| Kanban | ticket 1.1.1 In Progress (set 2026-12-26); 1.2.2 was NOT moved; rows not queried | not rechecked |
| Notion checklists | Build and Launch Checklist last edited 2026-12-27T20:59Z (steps 1 to 8 ticked per report 48); Keep Your App Safe Checklist last edited 2026-12-27T02:52Z, all boxes unticked (fetched 2026-12-28) | notion-fetch, notion-search |
| Fake data | raza@raza.com (three Time off rows) and fake.paperwork.test@example.com ("spouse" circle, one program "turned down" with one step); both still in Supabase | pane observations |

### 2b. What was built
- Time off count: count-my-time-off.ts (numbers only: planned, covered = confirmed, taken = happened); not run against real Supabase. Review: 0 High, 0 Medium, 3 Low, all fixed; entry in docs/reviews/arch-log.md.
- Paperwork: gateway private-records.ts (the only code that touches private_records), scripts get-paperwork, add-program, add-step, change-paperwork-status, count-my-paperwork, paperwork-person, paperwork-rules; screens under app/paperwork; the rule "spouse or partner" lives once in isPaperworkCircle (paperwork-rules.ts). The count for Paperwork exists as a script, not a database function as the task page says; docs/architecture.md declares it.
- Reviews on the Paperwork code (fresh-context agents; Claude read their findings against the files): architecture 0 High, 1 Medium, 7 Low; security 0 High, 6 Low; accessibility 2 Serious, 4 Minor. Fixed: the Medium, both Serious, most Low. Open (recorded in the arch-log): every program page has the same title; "Step added." stays on screen after a later save; every action reads the whole list (capped by the new limits); an auth outage reads as "signed out" (existing, shared with Time off).
- Checks run on the Paperwork code: tsc and eslint exit 0, arch-gate PASS, 21 tests pass, npm audit 0 vulnerabilities, npm run build lists /paperwork, /paperwork/new and /paperwork/[id]; the pure rules were run on a scratch copy (passed). Source: command output in the session of 2026-12-28 and the entry at the end of docs/reviews/arch-log.md. engineering-quality-check was NOT run on the Paperwork pull request.

### 2c. Hand test, Paperwork (localhost against Supabase, fake account)
Passed: home link for the spouse circle; empty list; spaces-only name refused with the cursor in the box; `<b>VA caregiver program</b>` shown as plain text; empty step refused; a step saved; status "sent and waiting" showed "(today)"; "turned down" kept the program on the list; a made-up id gave 404; signed out went to /log-in. Not tested: a parent circle sent home, another person's ids, keyboard-only use, screen reader, phone width, the caps, a double Enter, deleting an account.

### 2d. Keep Your App Safe Checklist, checked by command on 2026-12-28 (Notion boxes NOT ticked)
Source: command output in the app repository, 2026-12-28 (git check-ignore, git log, grep, the migrations). `git check-ignore -v .env.local` shows .gitignore line 4; `git log --all -- .env.local .env` finds 0 commits; no env file is tracked; no service_role or secret key text in app, server, proxy.ts or next.config.ts; the code reads only SUPABASE_URL, SUPABASE_PUBLISHABLE_KEY and NODE_ENV (no NEXT_PUBLIC); 8 tables, 8 "enable row level security" lines. Open items: keys in Vercel (step 11), "each person sees only their own" and "tested with two accounts" (step 10). .env.local was never opened.

## 3. Excluded and deferred
- Deleting a time off, a program or a step; notes, dates and reminders on Paperwork; a screen for the main caregiver to see another person's Paperwork; the main menu; inviting a second person to a circle (needs its own ADR). Source: docs/architecture.md part 10 and the Paperwork plan paragraph.
- Count screens: no screen shows either count; they exist for measuring later.
- The other 9 Kanban tasks and Epic 3 stay in Backlog (owner, 2026-11-30).
- Rule 4 of architecture part 4 (server/ runs on server only) has no gate rule; server/supabase/cookie-options.ts and proxy.ts do not import server-only (not checked why).

## 4. Open decisions
The next session must not decide these alone. Ask one at a time.
1. **Is step 9 done?** The autonomy ended with it. If yes, may Claude tick the Notion boxes it has evidence for (and which)? The Build and Launch Checklist's step 9 stays unticked until the owner says.
2. **Read and approve the Proposed Paperwork limits and words** (section 1).
3. Kanban: move ticket 1.2.2 to In Progress now, and both tickets to Done only when the feature works on the live app (steps 11 to 13).
4. Still open from report 48, section 4: UX findings 2 to 10 (which to fix); item 3 of report 47 (delete a time off or a helper's name); items 4 and 5 (a "last changed by" record; a paid helper who never agreed to be named); item 9 (delete the test accounts and rows before real sign-ups: now also fake.paperwork.test@example.com); the three Low display-name security items; WCAG 3.3.7 for the recovery screen; the "circle" wording; the "Nickname" label; the digest content; the Notion Kanban.
5. New from this session: the stale "Step added." line and the same title on every program page (Paperwork accessibility); whether to run engineering-quality-check and a ux-ui-design-review on the Paperwork screens (neither ran).

## 5. Bridge to the next milestone
| This output | Goes into | Why |
|---|---|---|
| The Paperwork screens, the Time off screens and the two fake accounts | The two-account test (step 10) | One account must not see the other's Time off or Paperwork; scenario 8 of docs/security-specs/paperwork.md and scenario 4 of task 1.1.1 |
| The safety checklist results (2d) | The Keep Your App Safe Checklist boxes | Evidence for the first three groups; two items wait for steps 10 and 11 |
| The not-tested lists (2c, arch-log entries) | Step 10 and 13 test plans | Parent circle redirect, ids of another person, keyboard, phone width |
| Fake accounts | Open decision 4, item 9 | Delete before real sign-ups |

## 6. First steps
1. Read this report, then the digest in full. In the app repository run git fetch, git status, git log --oneline -8 and gh pr list --state all --limit 6. Expect origin/main at 5ea5a93 or later. Compare the Notion last-edited dates with the digest (section 2a). Tell the owner in three very short sentences where we are, then ask open decision 1 and wait.
2. If the owner says step 9 is done: tick only the Notion boxes the owner names, with the evidence in section 2d; move ticket 1.2.2 as the owner decides.
3. For step 10, ask first (browser pane, a second fake account, creating any account). Read the signed-in email and get the owner's yes that it is fake before saving data. Use an example.com email. Never give or type a real password; auto mode blocked account creation once on 2026-12-28 until the owner said yes in chat, so ask in chat each time.
4. Then offer, one at a time: engineering-quality-check on the Paperwork code, the open decisions, and steps 11 to 13.

## 7. Working rules
Full rules: the app repository's CLAUDE.md and report 38, section 7. Most likely to be broken:
- **Very short replies in very simple English, one decision at a time, explain every term first** (ADHD). Words like tsc, eslint and "build" need a plain explanation the first time; the owner said on 2026-12-28 they did not know them.
- **Never make anything up;** use the Week 4 sources (digest, Notion, saved copies); name what was read and what was not.
- **The autonomy of 2026-12-27 is over once step 9 is done.** Back to: show text before saving, one decision at a time, the owner merges, commit and push only when asked.
- **Check the whole report of any subagent before relaying it;** take severity counts from the list.
- **Say "Time off" on screens**; the table care_breaks keeps its name.
- **Run the right project skills on all code and say which ran.** This session: judge-arch, security-review and accessibility-check ran on the Paperwork code; engineering-quality-check and ux-ui-design-review did not.
- **Never stage CLAUDE.md or AGENTS.md; never commit to main;** one task, one branch, one pull request; Auto-fix is asked once, in one line, on code pull requests only.
- **Ask before** the browser pane, creating any account, downloads and installs. Stop the dev server by its process ids; delete AGENTS.md that next dev makes.
- **A new branch from origin/main needs --no-track,** and git switch fails while CLAUDE.md differs; make the branch from origin/main instead of switching to main.
- **The arch-log is append only.** Handoff routine: update the digest (parts B and C) first, then write the report.

## 8. Where things live
- Reading digest (updated at this handoff; content still not approved): `Resources/Week_4/Week 4 Reading Digest (DRAFT 2026-12-26).md`. The roadmap `Resources/Week_4/WEEK BRIEF.md` was not changed.
- Reports 48, 47, 46, 45, 44, 43 and 42 are in `Resources/Week_4/Dog Feeding Reports/`; report 48 is `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-27-handoff-step-9-edit-dates-built-not-committed-doc-catch-up-pr-43-open-race-decision-checks-and-hand-test-next.md`.
- Course sources (saved copies): `Resources/Week_4/MY STEPS - Week 4 Build and Launch the App (plain words, 2026-11-18).md` and `Resources/Week_4/Keep Your App Safe Checklist (Notion copy 2026-11-13).md`.
- App repository (Desktop, Week_4_Caregiving-Coordinator): origin/main at 5ea5a93. Paperwork files: app/paperwork/ (page.tsx, format.ts, new/, [id]/), server/gateways/private-records.ts, server/scripts/ (get-paperwork, add-program, add-step, change-paperwork-status, count-my-paperwork, paperwork-person, paperwork-rules). Plan: docs/architecture.md part 2; scenarios: docs/security-specs/paperwork.md; reviews: docs/reviews/arch-log.md (240 lines, entries for the count and the Paperwork list at the end).
- Supabase: private_records and care_breaks hold fake rows; the database was not queried directly. No migration was written this session.
- Claude memory: /Users/landodoom/.claude/projects/-Users-landodoom-Desktop-Week-4-Caregiving-Coordinator/memory/ (MEMORY.md lists the notes). New: project-autonomy-until-part-9-done.md (ends with step 9).
- Course repository git state: branch week-4-handoff-47-step-9-2026-12-27 with uncommitted entries from earlier sessions (including the digest and this report). Claude committed nothing there this session.

## 9. Verification receipt
- Outcomes and where each came from: sections 1 and 2 name the pull request, command or pane observation, or say chat (owner's words).
- Checks run: git fetch, git log, gh pr list and gh pr view; for the code: tsc, eslint, the architecture gate, the 21 tests, npm audit, npm run build, the pure rules on a scratch copy, the browser hand test, and the commands in 2d; notion-fetch of the Keep Your App Safe Checklist and a Notion search; check_handoff.py on this report (result in the chat that wrote it).
- Not checked:
  - The Build and Launch Checklist page text was not refetched (only its edit time); the Kanban rows; the course page and templates.
  - Browser: a parent circle, another person's ids, keyboard-only, screen reader, 200 percent zoom, phone width, the caps, a double Enter, log out and back in.
  - The count scripts and the gateway reads against real Supabase beyond the hand test; Supabase's 1,000-row default (general knowledge, not checked in this project).
  - engineering-quality-check and ux-ui-design-review on the Paperwork code; the second agent that tries to disprove judge-arch's cleared cells; every cell of both review grids.
  - The uncommitted entries in the course repository; a fresh-agent test of this report was not run.
- How this prevents drift: only the owner's own answers are tagged Approved; Claude's limits and words stay Proposed; the first steps compare git and dates before trusting any note, and stop for the owner's answer; the autonomy end is written down.
