# Handoff: Week 4 step 9, the Time off wording and coverage status fix was merged as pull request 52 (afc9d13); next a wording and design pass on the other screens (the owner has not said yes), the owner's own checks, then step 10 (2026-12-28, fifty-first report)

Replaced by: `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-28-handoff-step-9-wording-pass-done-except-two-screens-breadcrumbs-built-not-committed-prs-53-and-56-open-then-owner-checks-and-step-10.md` (report 52).
Replaces: `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-28-handoff-step-9-complete-paperwork-rename-delete-merged-owner-checks-then-step-10-two-account-test-next.md` (report 50) as the start point. Reports 50, 49, 48, 47 and 46 stay the sources for the working rules and the older open decisions. This report adds only what changed after report 50: the keyboard test of Time off, the UX review of the Time off detail screen, the owner's wording decisions, and pull request 52. Paths in backticks start at the top folder of the course repository (`AI Developer Residency `, the name ends with a space). Paths of the app repository (Desktop, Week_4_Caregiving-Coordinator) are written without backticks.

> Paste to start: "Read the handoff report at /Users/landodoom/Desktop/AI Developer Residency /Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-28-handoff-step-9-time-off-wording-and-coverage-status-pr-52-open-then-merge-wording-pass-on-other-screens-and-owner-checks-then-step-10.md (the folder name 'AI Developer Residency ' ends with a space), then the reading digest named in its section 8 in full. In the app repository run git fetch, git status, git log --oneline -8 and gh pr list --state all --limit 6, and gh pr view 52. Compare the Notion pages' last-edited dates with the digest. Tell me in three very short sentences where we are, then ask open decision 1 and wait."

## 0. Start here
- Where we are: Week 4, checklist step 9 (Build one feature at a time). **Is step 9 finished? Notion says yes** (steps 1 to 9 ticked, fetched this session; its edit time read 2026-12-28T03:57Z). Both Week 4 features (Time off, task 1.1.1; Paperwork, task 1.2.2) are on main. **But** this session the owner found wording and layout problems on the Time off screens, and the fix is pull request 52, **merged on 2026-12-28 at 05:15:32Z, merge commit afc9d13** (read with `gh pr view 52`; I did not check who clicked merge). My view (Proposed): step 9 can be called done now, once the owner has read the words. I did not change any Notion tick.
- The outcome so far, in one sentence: main (commit afc9d13) has everything report 50 lists, and pull request 52 (branch step-9-time-off-coverage-wording-2026-12-28, commit 2211949, 14 files, one GitHub check "checks" passed, now merged) rewrote the Time off words and replaces the "fell through" button with one "Coverage status" dropdown.
- Next milestone: step 10, "Run and test the app on your computer" (click every screen; two accounts; one cannot see the other's data), after the owner's own VoiceOver check, and after the wording pass on the other screens if the owner says yes (section 4). Steps 11 to 13 (Vercel, live test) and step 14 (the owner writes "What I Did" and "What I Learned") follow.
- The owner's main complaint this session, so the next session does not repeat it: screens were built with copied task-page words ("Paid help I name", "No one yet", "Where does the cover stand?", "Fell through") and an odd layout, without a real UX writing pass and without showing the whole screen first. See section 7.

## 1. Locked outcomes
- **Approved (the owner, chat, 2026-12-28; source: this chat and pull request 52):**
  - The label "Paid help I name" becomes "Paid help" on every screen.
  - The words, as the owner said "Yes, build that" to the table shown: section title "Coverage"; question "Who will cover this time off?"; options "A relative" (greyed out), "Paid help", "Not arranged yet"; name box "Name of paid help"; status box "Coverage status" with the choices Not requested, Pending, Confirmed, Cancelled; button "Save coverage"; outcome part "After your time off" with the question "Did you take this time off?" and the answers "Yes, I took it" and "No, it did not happen"; before the start date the line "You can say whether you took it from <start date>."
  - One dropdown replaces the separate "The cover fell through" button. "Cancelled" keeps the helper's name. The status box is hidden when "Not arranged yet" is chosen. The Add screen asks only for dates and who will cover (no status). The list shows one word per row.
  - "Yes, open the PR" and "Yes, Auto-fix" for pull request 52 (Auto-fix was on; the only event was the Copilot bot saying it could not review). Source: this chat, 2026-12-28; `gh pr view 52`.
  - Replaced and thrown away on the owner's say: a small "quiet button" with a confirm question for "fell through" (built, never committed).
- **Approved earlier and still standing:** see report 50, section 1 (layer rule, "a real break" = a time off marked happened, leave the 404, keep the home line, fake accounts, rename and delete on Paperwork). Source: `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-28-handoff-step-9-complete-paperwork-rename-delete-merged-owner-checks-then-step-10-two-account-test-next.md`.
- **Proposed (Claude's choices, not read by the owner):**
  - Row chips are plain outline chips with no colour, because the palette is undecided on purpose (memory note: color palette deferred, ADR-0007). The owner saw coloured chips in the mockup and did not comment on colour.
  - Wording not in the approved table: "Earlier paid help: <name>" (shown when a different person is named later), "Last changed Dec 28, 2026." under the status box, "You took this time off. Recorded <date>." and "This time off did not happen." as the recorded lines, "Not arranged" as the list word, and the error messages in server/scripts/time-off-rules.ts, read this session (source: the pull request 52 diff) ("Choose who will cover this time off.", "Enter the name of paid help.", "Choose the coverage status.", "Choose whether you took this time off.", "You can answer this once the time off has started.").
  - The Paperwork limits, words and the rename and delete plan from report 50 (still not read by the owner). Source: `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-28-handoff-step-9-complete-paperwork-rename-delete-merged-owner-checks-then-step-10-two-account-test-next.md`, section 1.

## 2. Key findings and data
### 2a. State (2026-12-28)
| Item | Value | Source |
|---|---|---|
| origin/main | afc9d13 (merge of pull request 52), after 76d53cc (pull request 51); pull requests 35 to 52 merged except as noted by `gh pr list` | git log origin/main, `gh pr list` |
| Pull request 52 | MERGED at 2026-12-28T05:15:32Z (merge commit afc9d13); its one check "checks" had COMPLETED SUCCESS at 2026-12-28T05:13:16Z; commit 2211949; no human review (the Copilot bot said it could not review: no quota) | `gh pr view 52`, ci-monitor event |
| Local branch | step-9-time-off-coverage-wording-2026-12-28 was still checked out in the app repository when this report was written; it is merged, so give it no new commits; only CLAUDE.md (not Claude's) is modified | git status |
| Dev server, AGENTS.md | stopped; AGENTS.md deleted (Next.js makes it every time the server starts) | lsof, ls |
| Notion | Build and Launch Checklist: steps 1 to 9 ticked, "move it to In Progress" ticked, steps 10 to 14 and the other three ticket boxes not; last edited 2026-12-28T03:57Z. The Keep Your App Safe Checklist and the Kanban rows were NOT refetched this session | notion-fetch, this session |
| Fake data in Supabase | accounts raza@raza.com, fake.tester.one, fake.tester.two, fake.paperwork.test, fake.paperwork.two, fake.paperwork.three, fake.paperwork.parent; one Time off row of fake.paperwork.two was edited many times (now Dec 20, 2026 to Jan 13, 2027, "Not arranged yet", earlier paid help "Test Helper Again", outcome "happened" recorded Dec 28, 2026). All delete before real sign-ups | pane observations |

### 2b. Keyboard test of the Time off screens (localhost against Supabase, fake.paperwork.two, email read from the home page first)
- Passed: the first Tab on the list lands on the saved row (on a clean page load); Enter opens it; the Add form: Tab order start date, end date, radio buttons (the greyed "A relative" is skipped), name; Space picks a radio; Enter saves; typing digits into the date boxes works (each date has month, day and year parts that Tab moves through); on the detail screen Enter in a date box saves and focus stays on "Save dates" (the report 48 worry that focus jumps did not happen); the status dropdown changes by typing the first letters; Save announces "Saved." (role alert).
- Limits: the Down arrow did not change the dropdown in the test tool (guess: a tool limit); I used one JavaScript focus() call to place the cursor in a few spots; the outcome form was tested only after the start date was moved into the past.
- Seen, not fixed: two "Saved." lines can stay on screen together (the old one is not cleared); after a successful save that removes a button, focus drops to the top of the page (the old button did the same).
- Next.js's own dev toolbar can take the first Tab on a page that was reached by a click; it did not happen on a clean load (dev mode only; I am guessing it is not in the live build).

### 2c. Reviews on the Time off detail screen (the `ux-ui-design-review` skill, from code plus the owner's screenshot; no user testing)
| # | Severity | Finding | State now |
|---|---|---|---|
| 1 | Major | "The cover fell through" was a full-width button the same size as Save, with no confirmation | Fixed: the button is gone (pull request 52, source: `gh pr view 52`) |
| 2 | Minor | After a fall-through the text said "Fell through" but the dropdown showed "Not asked" | Fixed: the dropdown has the choice "Cancelled" |
| 3 | Minor | Two "Saved." lines can stay on screen | Open |
| 4 | Suggestion | "cover" as a noun and "fell through" are jargon | Fixed by the approved wording |
| 5 | Suggestion | the same facts shown twice (text lines, then the form) | Fixed: the read-only summary lines were removed |
- UX writing sources used (web search summaries only, full articles not read): NN/g UX writing study guide https://www.nngroup.com/articles/ux-writing-study-guide/ and FAQ https://www.nngroup.com/articles/ux-writing-faqs/ (plain words, understood first time, no jargon); Pega writing guidelines https://design.pega.com/design/ux-writing-guidelines (specific field labels); radio buttons for a short list (Appian under 5 options, Procore more than 6 means a dropdown) https://docs.appian.com/suite/help/22.2/ux_inputs.html and https://design.procore.com/radio-button; the Laws of UX reference in the app repository's `ux-ui-design-review` skill (Hick's law, Von Restorff, Fitts's law, Occam's razor, recognition over recall). The project has no UX writing skill.
- Root cause of the wording problem: the words came from the task page and the plan (docs/architecture.md line 107 said "Paid help I name" and was marked Approved) and were copied onto the screen. No one read them as a user would.
- `accessibility-check` on the quiet button (later discarded): 0 Blocker, 0 Serious, 1 Minor. It was not rerun on the final pull request 52 screens. Source: the skill report in this chat, 2026-12-28.

### 2d. What pull request 52 changes (app repository)
- Screens: app/time-off/page.tsx (list with one outline chip per row), app/time-off/new/add-time-off-form.tsx, app/time-off/[id]/page.tsx (Dates, Coverage, After your time off), app/time-off/[id]/cover-form.tsx (new dropdown, no fell-through button), app/time-off/[id]/outcome-form.tsx, app/time-off/[id]/actions.ts, app/time-off/format.ts (the words).
- Server: server/scripts/change-time-off-cover.ts ("Cancelled" keeps the name; with nobody arranged only "not asked" is accepted), server/scripts/time-off-rules.ts (messages).
- Tests: tests/time-off-cover.test.mjs (6 tests) and stand-ins tests/stubs/auth.mjs, care-breaks.mjs, get-my-time-off.mjs, registered in tests/resolve-hooks.mjs.
- Docs: docs/architecture.md (the Time off rows and a new "Coverage status" decision bullet), docs/security-specs/time-off.md, docs/database-design.md (one line). No migration: the stored values are still "not asked", "asked", "confirmed", "fell through".

## 3. Excluded and deferred
- Colour on the list chips: comes back when the palette is chosen (ADR-0007, still open).
- "A relative" stays greyed out until a second person can join a circle (needs the email service; its own ADR).
- Everything report 50 lists in its section 3 (notes and dates on Paperwork, a main-caregiver screen, undo after delete, inviting a second person, the main menu, the other 9 Kanban tasks, Epic 3).
- A project skill for UX writing: not made (Proposed idea only; the owner did not ask for it yet).
- Rule 4 of architecture part 4 still has no gate rule.

## 4. Open decisions
The next session must not decide these alone. Ask one at a time.
1. **Run the same wording and design pass on the other screens** (Paperwork, home, sign-up, log-in, circle setup, display name) before the owner's own checks? Show a mockup of the whole screen with the real words first and wait for a yes (section 7). Claude proposes it; the owner has not said yes.
2. **Is step 9 done?** Notion says yes and pull request 52 is merged. If the wording pass on other screens finds changes, the owner may want the tick kept anyway. Do not untick or tick anything without the owner.
3. **The owner's own checks:** VoiceOver on the Paperwork and Time off screens, and reading the Paperwork words and limits (report 50, decisions 1 and 2).
4. **Chip colour,** after the palette is chosen.
5. **The two stale "Saved." lines,** and focus dropping to the top after a save that removes a button: fix now or leave.
6. Still open from report 50 and earlier: UX findings on Paperwork (save a status without a Save button, the same title on every program page, single-line step box, list rows, no last-changed), an audit line for deletes, delete a time off, a "last changed by" record, delete the fake accounts and rows before real sign-ups, the display-name Low items, the "circle" wording, the "Nickname" label, the digest content, moving Kanban tickets to Done only when features work on the live app.

## 5. Bridge to the next milestone
| This output | Goes into | Why |
|---|---|---|
| Pull request 52 (merged) | The step 10 two-account test of Time off | Test the final words and the new dropdown, not the old ones |
| The keyboard results in 2b | Step 10 "click every screen" and the safety checklist | Keyboard use is proved on Time off and Paperwork; VoiceOver is not |
| The wording rules in section 7 | Any screen touched in steps 10 to 13 | The owner will read every word |
| The three fake accounts and the Time off row | Step 10 | One cannot see the other's data: Paperwork proved on 2026-12-28; Time off with two accounts is still not done |

## 6. First steps
1. Read this report and the digest in full. In the app repository run git fetch, git status, git log --oneline -8, gh pr list --state all --limit 6 and gh pr view 52. Expect origin/main at afc9d13 or later and pull request 52 MERGED. Compare the Notion last-edited dates with the digest (the Build and Launch Checklist read 2026-12-28T03:57Z). The Notion connector named "Notion" worked this session; the plugin copy asked for a sign-in, so use the connector.
2. Tell the owner in three very short sentences where we are, then ask open decision 1 and wait.
3. If the branch checked out is step-9-time-off-coverage-wording-2026-12-28 (it is merged), make a new branch from the fetched origin/main with --no-track before any new commit; give the merged branch no new commits.
4. Do not start step 10 or step 11 (Vercel) without the owner.

## 7. Working rules
Full rules: the app repository's CLAUDE.md and report 38, section 7. Most likely to be broken:
- **Very short replies in very simple English, one decision at a time, explain every term first** (ADHD). The owner swears when a screen reads badly: that is a sign of a real problem, not rudeness; fix the cause.
- **Never make anything up;** name what was read and what was not.
- **Before building or changing any screen:** (1) run the `ux-ui-design-review` skill and name the Laws of UX; (2) write the words with UX writing rules (plain words, no idioms or jargon, specific labels, parallel wording, professional tone; look them up, no project skill exists); (3) show a mockup of the WHOLE screen with the real words, no placeholder notes inside it; (4) wait for the owner's yes. The owner approved the previous plan once and still rejected the result, so also show the words in a table.
- **Do not copy task-page or plan words onto a screen without reading them as a user.** Words in docs/architecture.md marked Approved are not proof that they read well.
- **Prefer one clear control** (a dropdown or radio choices that show every state) over a checkbox or a button that hides a state.
- **The autonomy ended with step 9:** show first, the owner approves merges, commit and push only when asked. Never stage CLAUDE.md or AGENTS.md; never commit to main; one task, one branch, one pull request (the label fix and the status box were made into one pull request because the owner's decisions merged them).
- **Check the signed-in email in the pane before saving any test data;** ask before the browser pane, before any account, never type a real password; stop the dev server by its process id and delete AGENTS.md.
- **Run the right project skills on every code change and say which ran or were skipped** (memory note). Pull request 52: `ux-ui-design-review` ran; `engineering-quality-check` ran; `accessibility-check` ran only on the discarded quiet button; `judge-arch` and `security-review` judged not needed (no layer or file structure change, the new script tests cover the refusals); the architecture gate passed.
- **Handoff routine:** update the digest (parts B and C) first, then write the report; run `check_handoff.py`.

## 8. Where things live
- Reading digest (updated at this handoff; content still not approved by the owner): `Resources/Week_4/Week 4 Reading Digest (DRAFT 2026-12-26).md`. The roadmap `Resources/Week_4/WEEK BRIEF.md` was not changed.
- Report 50 (this one's start point): `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-28-handoff-step-9-complete-paperwork-rename-delete-merged-owner-checks-then-step-10-two-account-test-next.md`. Report 49: `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-28-handoff-step-9-time-off-count-layer-rules-and-paperwork-merged-two-account-test-and-live-launch-next.md`.
- Course sources (saved copies): `Resources/Week_4/MY STEPS - Week 4 Build and Launch the App (plain words, 2026-11-18).md` and `Resources/Week_4/Keep Your App Safe Checklist (Notion copy 2026-11-13).md`.
- App repository (Desktop, Week_4_Caregiving-Coordinator): pull request 52 (merged), https://github.com/LDoomD/Week_4_Caregiving-Coordinator/pull/52 (branch step-9-time-off-coverage-wording-2026-12-28, commit 2211949, merge commit afc9d13). Time off code: app/time-off/ (list, new, [id] with cover-form, dates-form, outcome-form), server/gateways/care-breaks.ts, server/scripts/ (add-time-off, change-time-off-cover, change-time-off-dates, record-time-off-outcome, get-time-off, get-my-time-off, count-my-time-off, time-off-rules). Tests: tests/ (run `npm test`; 25 pass on the pull request branch). The UX skill and its laws file: .claude/skills/ux-ui-design-review/ (app repository).
- Claude memory: /Users/landodoom/.claude/projects/-Users-landodoom-Desktop-Week-4-Caregiving-Coordinator/memory/ (MEMORY.md lists the notes; a new note feedback-ux-writing-and-mockups-before-building.md was added at this handoff).
- Course repository git state: the digest and reports 49, 50 and 51 go into a docs pull request on a new branch from origin/main (the old branch week-4-handoff-47-step-9-2026-12-27 is already merged as pull request 112); look for it with gh pr list in the course repository. Other uncommitted older reports, the lecture boards and `Resources/Week_4/WEEK BRIEF.md` were left uncommitted on purpose (not part of this handoff).

## 9. Verification receipt
- Outcomes and where each came from: sections 1 and 2 name the pull request, command, Notion fetch or pane observation, or say chat.
- Checks run on pull request 52 (app repository, branch step-9-time-off-coverage-wording-2026-12-28): npx tsc --noEmit exit 0; npx eslint app server exit 0; npm test 25 of 25 pass; arch-gate PASS (81 of 104 files); npm run build compiled; npm audit 0 vulnerabilities (run before one last one-line edit to app/time-off/format.ts; tsc, eslint and tests were rerun after it); the GitHub check "checks" passed and the pull request shows MERGED (both read with gh pr view 52); browser tests described in 2b and in section 1.
- Not checked:
  - VoiceOver or any screen reader; real colour contrast (only one ratio was calculated, for a discarded button); 200 percent zoom and 320 pixel width; a phone.
  - `accessibility-check` and `ux-ui-design-review` on the final pull request 52 screens; the Add screen after the label change was read in code and not opened in the browser.
  - Time off with two accounts; another account's Time off rows.
  - That a deleted Paperwork program's steps are gone in the database (report 50).
  - Notion's Keep Your App Safe Checklist and the Kanban rows (not refetched this session); the course page.
  - docs/reviews/arch-log.md has no entry for pull request 52 (judge-arch was not run).
  - The uncommitted entries in the course repository; a fresh-agent test of this report was not run. The merge of pull request 52 was read after the report was first drafted; I fixed every line that said "open" and re-read the file, but I did not recheck the digest line by line (see its handoff 51 bullet).
- How this prevents drift: only the owner's answers are tagged Approved; Claude's words and colour choices stay Proposed; the first steps compare git, the pull request and Notion before trusting any note and stop for the owner's answer; section 7 says what to show before touching a screen.
