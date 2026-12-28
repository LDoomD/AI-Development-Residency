# Handoff: Week 4 step 9 is complete and merged (Time off, Paperwork with rename and delete, accessibility fixes, 19 automatic tests); the owner's own checks, then step 10 (the two-account test) are next (2026-12-28, fiftieth report)

Replaced by: `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-28-handoff-step-9-time-off-wording-and-coverage-status-pr-52-merged-wording-pass-on-other-screens-and-owner-checks-then-step-10.md` (report 51).

Replaces: `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-28-handoff-step-9-time-off-count-layer-rules-and-paperwork-merged-two-account-test-and-live-launch-next.md` (report 49) as the start point. Reports 49, 48, 47 and 46 stay the sources for the working rules and the older open decisions. This report adds only what changed after report 49: pull requests 49, 50 and 51, the Notion ticks and the browser tests. Paths in backticks start at the top folder of the course repository (`AI Developer Residency `, the name ends with a space). Paths of the app repository (Desktop, Week_4_Caregiving-Coordinator) are written without backticks.

> Paste to start: "Read the handoff report at /Users/landodoom/Desktop/AI Developer Residency /Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-28-handoff-step-9-complete-paperwork-rename-delete-merged-owner-checks-then-step-10-two-account-test-next.md (the folder name 'AI Developer Residency ' ends with a space), then the reading digest named in its section 8 in full. In the app repository run git fetch, git status, git log --oneline -8 and gh pr list --state all --limit 6, and compare the Notion pages' last-edited dates with the digest. Tell me in three very short sentences where we are, then ask open decision 1 and wait."

## 0. Start here
- Where we are: Week 4, checklist step 9 (Build one feature at a time) is built, reviewed, hand tested and merged. Notion step 9 is ticked. The owner's full-autonomy instruction (2026-12-27) ended with step 9: the normal rules apply again (show first, one decision at a time, the owner approves merges).
- The outcome so far, in one sentence: main (commit 76d53cc) has sign-up, log-in, circle setup, display names, Time off (add, edit dates, cover, outcome, count), and Paperwork (list, add, change the words, delete with a ticked box, steps, statuses), 19 automatic tests that also run in CI, and a plain 404 page; no migration was added for Paperwork.
- Next milestone: step 10, "Run and test the app on your computer": click every screen and test with two accounts that one person cannot see the other's information. Much of it was already done on 2026-12-28 with three fake accounts (section 2c), so step 10 is mostly the owner's own click-through plus Time off and screen reader checks. Then steps 11 to 13 (Vercel, live test), step 14 (the owner writes "What I Did" and "What I Learned").

## 1. Locked outcomes
- **Approved (the owner, chat; source: the chat of 2026-12-27 and 2026-12-28 and report 49):** layer rule in the gate (pull request 45); "a real break" = a time off marked "happened" (to check after Week 4); race on the outcome rule recorded as a known limit; leave the 404 for a member who did not make a row; keep the home line "Plan days away from caregiving and who covers them."; full autonomy until step 9 was done; fake accounts `fake.paperwork.two@example.com`, `fake.paperwork.three@example.com`, `fake.paperwork.parent@example.com`; "Yes, plan it and build it" for rename and delete on Paperwork (2026-12-28).
- **Merged to main after report 49:** 49 UX fixes (a saved program opens its own page; a name example; a top back link); 50 success lines expire, limit sentences at 20 programs and 40 steps, the file app/not-found.tsx in the app repository, 9 tests, `npm test`; 51 rename and delete, `?done=` success lines, focus ring and input borders in the app repository's file app/theme.ts, 10 script tests, a CI step for the tests. Source: `gh pr view`, git log, 2026-12-28.
- **Proposed (Claude's choices, not read by the owner):** the Paperwork limits and words (20 programs, 40 steps each, name 1 to 200 characters, step 1 to 1,000); the rename and delete plan and scenarios (docs/architecture.md part 2, docs/security-specs/paperwork.md "Added 2026-12-28"); success wording ("Name changed.", "Step deleted."...); a hard delete with no undo; the theme focus ring and darker borders (theme colours only, ADR-0007 stays open).

## 2. Key findings and data
### 2a. State (2026-12-28)
| Item | Value | Source |
|---|---|---|
| origin/main | 76d53cc (merge of pull request 51); pull requests 35 to 51 MERGED | gh pr view 51 |
| Local branch | step-9-paperwork-checks-and-ux-2026-12-28 (merged; no new commits); only CLAUDE.md (not Claude's) modified | git status |
| Dev server, AGENTS.md | stopped; AGENTS.md deleted | lsof, ls |
| Notion | Build and Launch Checklist: steps 1 to 9 ticked, "When you start a ticket, move it to In Progress" ticked; Keep Your App Safe Checklist: 4 boxes ticked; Kanban 1.1.1 and 1.2.2 In Progress, the other 9 in Backlog | notion-update-page results and query, 2026-12-28 |
| Fake data in Supabase | accounts raza@raza.com, fake.tester.one, fake.tester.two, fake.paperwork.test, fake.paperwork.two (17 programs, steps), fake.paperwork.three, fake.paperwork.parent; all delete before real sign-ups | pane observations |

### 2b. Reviews (fresh-context agents, from code; Claude read every report)
- Source for this list: the agents' reports of 2026-12-28 and the arch-log. `ux-ui-design-review` on Paperwork: 0 Blocker, 3 Major, 7 Minor, 5 Suggestion. Fixed: 1, 4, 6, 7, 8 (list), 9, 10. Open: save a status without a Save button (3), the same title on every program (5), single-line step box (11), list rows show only name and status (13), no "last changed" on a program (14), wording suggestions (15).
- `accessibility-check` on the Paperwork screens: 0 Blocker, 2 Serious, 5 Minor; on the new edit screens: 0 Blocker, 2 Serious, 4 Minor. All fixed except the same-title finding.
- `judge-arch` plus `security-review` on rename and delete: architecture 0 High, 0 Medium, 3 Low; security 0 Critical, 0 High, 1 Medium (no tests, fixed), 4 Low. Open and recorded: each edit reads the whole list (bounded), no audit line for deletes (risk profile not reread), no rate limit (ADR-0015), a very quick second delete may show not found, the main caregiver's database right is closed only by the gateway filters.
- Detail and every "not checked" are in the file docs/reviews/arch-log.md in the app repository (the three 2026-12-28 entries at the end).

### 2c. Browser tests, 2026-12-28 (localhost against Supabase; signed-in email read before each save)
Passed: 20 program and 40 step limits (form replaced by the limit sentence; a 21st program refused); a spouse account sees no programs of another account and gets the not-found page on its program address; a parent account has no Paperwork link and is sent home from `/paperwork` and `/paperwork/new`; no sideways scroll at 375 pixels; Tab, Enter and Space work; rename (spaces-only refused, markup shown as plain text); delete needs the tick; a step id used as a program id, a program id in another program's step address and a tampered hidden id all show not found and delete nothing; step delete lifts the 40 limit; success lines and focus after rename and delete; a made-up `?done=` shows nothing.

## 3. Excluded and deferred
- A notes field, date field and reminders on Paperwork; a screen for the main caregiver; undo after a delete; inviting a second person to a circle (needs its own ADR); the main menu; the other 9 Kanban tasks and Epic 3.
- Rule 4 of architecture part 4 (server/ runs on the server only) has no gate rule.

## 4. Open decisions
The next session must not decide these alone. Ask one at a time.
1. **Start step 10 now, and who does what?** Claude can finish the rest of step 10 with the owner watching (Time off with two accounts, keyboard pass, 200 percent zoom). Only the owner can do the VoiceOver check and read the proposed Paperwork wording.
2. **Read and approve the Proposed Paperwork limits, words and the rename and delete plan** (section 1).
3. Audit line for deletes (security finding S1): needed or not, after rereading docs/risk-profile.md.
4. Still open from report 49 and earlier: UX findings 3, 5, 11, 13, 14, 15; delete a time off or a helper name; a "last changed by" record; a paid helper who never agreed to be named; delete the fake accounts and rows before real sign-ups (list in 2a); the three Low display-name security items; WCAG 3.3.7 for the recovery screen; the "circle" wording; the "Nickname" label; the digest content; moving the Kanban tickets to Done only when the features work on the live app (steps 11 to 13).

## 5. Bridge to the next milestone
| This output | Goes into | Why |
|---|---|---|
| The three fake accounts and the 2c results | Step 10 two-account test and the safety checklist boxes "each person can see only their own" and "I tested this with two accounts" | Paperwork is proved with spouse and parent accounts; Time off with two accounts is not yet done |
| The "not checked" lists in the arch-log | Steps 10 and 13 | VoiceOver, 200 percent zoom, real contrast, a phone, keyboard on Time off |
| Merged code on main | Steps 11 to 13 (Vercel) | Keys go into Vercel's settings; the service_role key never leaves the server |

## 6. First steps
1. Read this report and the digest in full. In the app repository run git fetch, git status, git log --oneline -8 and gh pr list --state all --limit 6. Expect origin/main at 76d53cc or later. Compare the Notion last-edited dates with the digest (the Notion connector asked for a sign-in at the end of this session: if it cannot be read, say so). Tell the owner in three very short sentences where we are, then ask open decision 1 and wait.
2. Step 10, with the owner's yes for each account and the browser pane: test Time off with two fake accounts (one cannot see the other's time off); then tick the two safety boxes only for what was proved.
3. Do not start step 11 (Vercel) without the owner: it uses the owner's accounts and keys.

## 7. Working rules
Full rules: the app repository's CLAUDE.md and report 38, section 7. Most likely to be broken:
- **Very short replies in very simple English, one decision at a time, explain every term first** (ADHD). Reply to "stop and ask" with the smallest next step.
- **Never make anything up;** name what was read and what was not. Do not say "done" for a thing that was only built: say what was run.
- **The autonomy ended with step 9.** Show text before saving, one decision at a time, the owner approves merges, commit and push only when asked (the owner said "Yes, merge it" for 49, 50 and 51 each time).
- **Do not stop and offer "moving on" while the owner's list has open items:** on 2026-12-28 the owner said "we need to do everything"; finish the items, say what needs the owner.
- **Check the whole report of any subagent before relaying it;** take counts from the list.
- **Say "Time off" on screens;** run the right project skills and say which ran; ask before the browser pane and before creating any account (the owner has said yes in chat each time); read the signed-in email first; never type a real password.
- **Never stage CLAUDE.md or AGENTS.md; never commit to main;** make a new branch from origin/main with --no-track (git switch fails while CLAUDE.md differs only if the branch changes it; it worked from origin/main). The arch-log is append only. Stop the dev server by its process id and delete AGENTS.md.
- **Handoff routine:** update the digest (parts B and C) first, then write the report; run `check_handoff.py`.

## 8. Where things live
- Reading digest (updated at this handoff; content still not approved): `Resources/Week_4/Week 4 Reading Digest (DRAFT 2026-12-26).md`. The roadmap `Resources/Week_4/WEEK BRIEF.md` was not changed.
- Reports 49 and 48: `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-28-handoff-step-9-time-off-count-layer-rules-and-paperwork-merged-two-account-test-and-live-launch-next.md` and `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-27-handoff-step-9-edit-dates-built-not-committed-doc-catch-up-pr-43-open-race-decision-checks-and-hand-test-next.md`.
- Course sources (saved copies): `Resources/Week_4/MY STEPS - Week 4 Build and Launch the App (plain words, 2026-11-18).md` and `Resources/Week_4/Keep Your App Safe Checklist (Notion copy 2026-11-13).md`.
- App repository (Desktop, Week_4_Caregiving-Coordinator): origin/main at 76d53cc. Paperwork code: app/paperwork/ (list, new, [id], [id]/edit, [id]/steps/[stepId], forms, edit-actions.ts, done-notice.tsx, format.ts), server/gateways/private-records.ts, server/scripts/ (get-paperwork, add-program, add-step, change-paperwork-status, change-paperwork-text, delete-paperwork, paperwork-row, paperwork-person, paperwork-rules, count-my-paperwork). Tests: tests/ (run `npm test`). Plan: docs/architecture.md part 2; scenarios: docs/security-specs/paperwork.md; reviews: docs/reviews/arch-log.md.
- Claude memory: /Users/landodoom/.claude/projects/-Users-landodoom-Desktop-Week-4-Caregiving-Coordinator/memory/ (MEMORY.md lists the notes; project-autonomy-until-part-9-done.md is marked ended).
- Course repository git state: branch week-4-handoff-47-step-9-2026-12-27 with uncommitted entries from earlier sessions (including the digest and reports 49 and 50). Claude committed nothing there.

## 9. Verification receipt
- Outcomes and where each came from: sections 1 and 2 name the pull request, command or pane observation, or say chat.
- Checks run on the last change: npm test 19 of 19, tsc exit 0, eslint exit 0, arch-gate PASS (81 of 104 files), 21 gate tests earlier in the session, npm audit 0 vulnerabilities, npm run build exit 0 (lists the five Paperwork screens), the GitHub check passed on pull requests 49, 50 and 51, the browser tests in 2c.
- Not checked:
  - VoiceOver or any screen reader; real colour contrast (the agents' ratios are estimates); the touch-device hover border; 200 percent zoom and 320 pixel width; keyboard on the Time off screens; a phone.
  - That a deleted program's steps are gone in the database (only the migration's `on delete cascade` was read); the count scripts against real Supabase.
  - Time off with two accounts; another account's Time off rows.
  - Notion after the merge of pull request 51 (the connector asked for sign-in); the Build and Launch Checklist text was not refetched after the ticks.
  - `accessibility-check` was not run a third time on the last small fixes; `ux-ui-design-review` was not rerun after the fixes; docs/risk-profile.md was not reread this stretch.
  - The uncommitted entries in the course repository; a fresh-agent test of this report was not run.
- How this prevents drift: only the owner's answers are tagged Approved; Claude's limits, words and plans stay Proposed; the first steps compare git and dates before trusting any note and stop for the owner's answer.
