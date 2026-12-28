# Handoff: Week 4 step 9, the wording pass is merged or open for most screens, breadcrumbs are built but not committed; next look at them in the browser, ship them, then two screens, the owner's checks and step 10 (2026-12-28, fifty-second report)

Replaced by: `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-28-handoff-step-9-done-wording-pass-merged-except-prs-53-and-56-then-owner-checks-and-step-10.md` (report 53).

Replaces: `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-28-handoff-step-9-time-off-wording-and-coverage-status-pr-52-merged-wording-pass-on-other-screens-and-owner-checks-then-step-10.md` (report 51) as the start point. Reports 50, 49, 48, 47 and 46 stay the sources for the working rules and the older open decisions. This report adds only what changed after report 51: the wording pass on the other screens, pull requests 53 to 57, and the breadcrumb work. Paths in backticks start at the top folder of the course repository (`AI Developer Residency `, the name ends with a space). Paths of the app repository (Desktop, Week_4_Caregiving-Coordinator) are written without backticks.

> Paste to start: "Read the handoff report at /Users/landodoom/Desktop/AI Developer Residency /Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-28-handoff-step-9-wording-pass-done-except-two-screens-breadcrumbs-built-not-committed-prs-53-and-56-open-then-owner-checks-and-step-10.md (the folder name 'AI Developer Residency ' ends with a space), then the reading digest named in its section 8 in full. In the app repository run git fetch, git status, git log --oneline -8 and gh pr list --state all --limit 8. The branch step-9-breadcrumbs-2026-12-28 may hold UNCOMMITTED work: do not switch branches or discard anything. Compare the Notion pages' last-edited dates with the digest. Tell me in three very short sentences where we are, then ask open decision 1 and wait."

## 0. Start here
- Where we are: Week 4, checklist step 9 (Build one feature at a time). Notion showed steps 1 to 9 ticked when report 51 was written (fetched 2026-12-28; I did not refetch it this session). Both Week 4 features (Time off, task 1.1.1; Paperwork, task 1.2.2) are on main. The owner asked for a wording and design pass on the other screens, and that is what this session did. **Step 10 is not started.**
- The outcome so far, in one sentence: main (commit 23e499f) has the new words for Time off, sign-up, name recovery and Add a program; pull requests 53 (Home) and 56 (circle setup) wait for the owner to merge; the program page words are one local commit; and a breadcrumb trail (one way back per screen) is built on screen files but not committed.
- Next milestone: finish and ship the wording pass (breadcrumbs, then the two Paperwork edit screens), then the owner's own checks (VoiceOver, reading the Paperwork words), then step 10, "Run and test the app on your computer" (two accounts; one cannot see the other's data). Steps 11 to 13 (Vercel, live test) and step 14 (the owner writes "What I Did" and "What I Learned") follow.
- Where this session stopped: Claude had just asked the owner "May I open the screens in the browser pane?" to look at the breadcrumbs, and the owner answered with a request for this handoff instead. So the breadcrumbs have NOT been seen in a browser. That look is the first job (section 6).

## 1. Locked outcomes
- **Approved (the owner, chat, 2026-12-28; source: this chat and the pull requests named):**
  - The wording pass on the other screens, one screen at a time: Claude shows a words table and a whole-screen mockup, the owner says yes, then Claude builds. Source: this chat; memory note feedback-ux-writing-and-mockups-before-building.md.
  - Home: title "Caring for <nickname>" (title "Home" if the circle cannot be read); the "Care circle for" line and the welcome line removed; link notes "Plan time away from caregiving and who will cover it." and "Track the programs you apply to and each step."; "Loading…". Pull request 53, OPEN (source: `gh pr list --state all`; app repository file app/page.tsx).
  - Sign-up: box "Your name" with the note "The people you care with will see this name."; password note "At least 15 characters. Spaces and symbols are fine."; the intro line removed. Pull request 54, MERGED (source: `gh pr list --state all`; app repository files app/sign-up/sign-up-form.tsx and page.tsx). The error "Enter your name." replaced "Enter a display name." (Claude's change, needed because of the new label; the owner approved the table, and this word was told to the owner in chat).
  - Name recovery screen: title "Enter your name"; line "We could not save your name. Please enter it again."; box "Your name" with the note under it; button "Save name". Pull request 55, MERGED (source: `gh pr list --state all`; app repository folder app/choose-display-name/).
  - Circle setup: title "Who are you caring for?"; "This person is"; box "Their nickname"; button "Save and continue" then "Saving…"; errors "Choose who this person is." and "Enter their nickname."; the word "circle" no longer appears on that screen. Pull request 56, OPEN (source: `gh pr list --state all`; app repository folder app/set-up-circle/).
  - Add a program: line "You will add the steps next."; note "Name only, for example: VA caregiver program. Please don't type health details or what the person you care for needs."; back link capitalised "Back to Paperwork" on every Paperwork screen (the owner saw the Add screen only; the other four are the same capital-letter fix). Pull request 57, MERGED (source: `gh pr list --state all`; app repository folder app/paperwork/new/).
  - Program page: the dropdown label "Status"; the line under a step shows only "Last changed ..." (the dropdown shows the status); the "New step" note has the example "Send the signed form." Local commit 3fc9e9c, not pushed.
  - Breadcrumbs: the owner said a screen should have ONE way back (the program page had two "Back to Paperwork" links, top and bottom), and it should look like a breadcrumb, not an underlined link button. The owner said "Yes, build that" to Claude's design (section 2c). Source: this chat; memory note feedback-one-breadcrumb-not-two-back-links.md.
  - "Yes, Auto-fix" on pull requests 53, 54, 55, 56 and 57. Source: this chat and `mcp__ccd_pr__set_monitor` results.
- **Approved earlier and still standing:** see report 51, section 1, and report 50, section 1. Source: `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-28-handoff-step-9-time-off-wording-and-coverage-status-pr-52-merged-wording-pass-on-other-screens-and-owner-checks-then-step-10.md`.
- **Proposed (Claude's choices, not read by the owner):**
  - The breadcrumb details: Home is the first item; the last item is the current page as plain text; links not underlined until hover or focus; the trail on the program page shows the program's name; the 404 page keeps its single "Back to home" link.
  - The detail-screen trail labels: "Change or delete" (program edit), "Change or delete a step", and the date range for a Time off detail.
  - Log-in screen: no word changes were proposed (it has no "Forgot password?" link because no reset feature exists; nothing fake was added).

## 2. Key findings and data
### 2a. State (2026-12-28)
| Item | Value | Source |
|---|---|---|
| origin/main | 23e499f (merge of pull request 57) | `git log origin/main`, `git fetch` |
| Pull request 53 (Home wording) | OPEN | `gh pr list --state all` |
| Pull request 54 (sign-up), 55 (name recovery), 57 (Add a program) | MERGED at 05:30:38Z, 05:32:28Z, 05:37:33Z | `gh pr list --state all` |
| Pull request 56 (circle setup wording) | OPEN | `gh pr list --state all` |
| Auto-fix | on for 53, 54, 55, 56, 57; the only event on each was the Copilot bot saying it could not review (no quota) | ci-monitor events, this chat |
| Checked-out branch | step-9-breadcrumbs-2026-12-28, made on top of step-9-program-page-wording-2026-12-28 (commit 3fc9e9c, local only, no upstream) | git status, git log |
| Uncommitted files | app/breadcrumb-trail.tsx (new) and eight edited screens: app/paperwork/page.tsx, app/paperwork/new/page.tsx, app/paperwork/[id]/page.tsx, app/paperwork/[id]/edit/page.tsx, app/paperwork/[id]/steps/[stepId]/page.tsx, app/time-off/page.tsx, app/time-off/new/page.tsx, app/time-off/[id]/page.tsx; plus CLAUDE.md (not Claude's, never stage it) | git status |
| Dev server, AGENTS.md | stopped; AGENTS.md deleted | lsof, ls |
| Notion | not refetched this session; report 51 read steps 1 to 9 ticked, steps 10 to 14 not | report 51, section 2a |
| Fake data | account fake.paperwork.two@example.com ("Test Spouse Two") has 17 Paperwork programs, none with a step, and one Time off row; nothing was saved this session | pane observations |

### 2b. What was looked at in the browser pane (localhost against Supabase, `fake.paperwork.two@example.com`, email read first)
- Seen: Home (new words), sign-up, Add a program, one program page ("Status" label, new step note).
- NOT seen: the name recovery screen and the circle setup screen (the pane's account already has a name and a circle, so both redirect home; seeing them needs a new fake account, which needs the owner's yes); the new step line on the program page (no step exists); the error messages on any screen; phone width; a screen reader; the breadcrumbs (built after the last browser look).

### 2c. The breadcrumb design (Proposed details, Approved to build)
- One component, app/breadcrumb-trail.tsx, wraps MUI `Breadcrumbs`; a trail from Home to the current page at the top of each screen.
- | Screen | Trail |
  |---|---|
  | Paperwork list | Home > Paperwork |
  | Add a program | Home > Paperwork > Add a program |
  | Program page | Home > Paperwork > <program name> |
  | Change or delete a program | Home > Paperwork > <program name> > Change or delete |
  | Change or delete a step | Home > Paperwork > <program name> > Change or delete a step |
  | Time off list, Add time off, Time off detail | Home > Time off, then > Add time off, or > the date range |
- Research: one web search for NN/g breadcrumb guidance returned fragments only. Used: start the trail with Home; breadcrumbs are a secondary aid; do not let them wrap onto many lines on mobile (https://www.nngroup.com/articles/breadcrumbs/ and https://nngroup.com/articles/breadcrumb-navigation-useful). The full "11 Design Guidelines for Breadcrumbs" article was NOT read. The claim "breadcrumb links need no underline" is Claude's understanding, not verified from a source.
- Laws named: Occam's razor (one way back), Jakob's law (people expect a trail), law of similarity (links must look different from plain text). Source: the app repository's `ux-ui-design-review` skill reference file `ux-laws-and-nngroup-guidance.md`.
- Checks run on it (source: command output in this session, app repository, branch step-9-breadcrumbs-2026-12-28): npx tsc --noEmit exit 0; npx eslint app server exit 0; npm test 25 of 25; arch-gate PASS (82 of 105 files); npm run build compiled.
- Accessibility, from code only: the trail is a labelled navigation area and the current page is marked. Open: links and the current page differ mostly by color (WCAG 1.4.1) and the real theme color was not seen; target size of the links (2.5.8) needs measuring in the browser. No full accessibility report was written.
- Risks named to the owner: a very long program name (up to 200 characters) may wrap in the trail (it is allowed to wrap); a long page now has the way back only at the top.

## 3. Excluded and deferred
- The program page's browser tab title is "Program" on every program (an old open item). Not changed; the owner did not ask.
- Colour on the list chips and on link colours: when the palette is chosen (ADR-0007, still open).
- Everything report 51 lists in its section 3 and report 50 in its section 3.
- Log-in "Forgot password?" link: no reset feature exists; deferred, nothing fake added.
- The 404 page keeps "Back to home" (no trail possible there).

## 4. Open decisions
The next session must not decide these alone. Ask one at a time.
1. **May Claude open the browser pane to look at the breadcrumb screens?** (asked, unanswered). It needs the pane's fake account, which is signed in; read the email first.
2. **How to ship the breadcrumbs.** The branch step-9-breadcrumbs-2026-12-28 sits on top of the local program page commit 3fc9e9c, so one pull request would carry both. Claude's view (Proposed): commit the breadcrumbs, push the branch and open ONE pull request that says it holds two commits. The owner has not decided.
3. **Wording for the last two Paperwork screens** (change or delete a program, change or delete a step). Not shown yet; their notes still say "Type the program's name only." and "Type the step in your own words." Show a words table and mockup first.
4. **Pull requests 53 (Home) and 56 (circle setup) are OPEN**; the owner merges.
5. **The two accessibility questions on the breadcrumb** (color only between link and current page; link size). Need the browser look.
6. **The owner's own checks:** VoiceOver on Paperwork and Time off, and reading the Paperwork words and limits (report 50, decisions 1 and 2).
7. **Is step 9 done?** Notion says yes (report 51). Do not untick or tick anything without the owner.
8. Still open from reports 50 and 51: UX findings on Paperwork (the same title on every program page, a status saved without a Save button, single-line step box), an audit line for deletes, delete a time off, delete the fake accounts and rows before real sign-ups, the "circle" wording on other screens, the digest content, moving Kanban tickets to Done only when features work on the live app.

## 5. Bridge to the next milestone
| This output | Goes into | Why |
|---|---|---|
| The breadcrumb component | Every screen added in steps 10 to 13 | One pattern, so new screens do not add back links |
| The words tables in section 1 | The step 10 "click every screen" test | Test the final words and the final navigation |
| The unseen screens in 2b | Step 10 | They need two fake accounts anyway (one with no name or no circle) |
| The fake accounts and rows | Step 10 two-account test | One cannot see the other's data: Paperwork proved on 2026-12-28 (report 50); Time off with two accounts is still not done |

## 6. First steps
1. Read this report and the digest in full. In the app repository run git fetch, git status, git log --oneline -8 and gh pr list --state all --limit 8. Expect origin/main at 23e499f or later, the branch step-9-breadcrumbs-2026-12-28 checked out with 9 changed files plus CLAUDE.md. Do not switch branches or run any command that discards changes.
2. Tell the owner in three very short sentences where we are, then ask open decision 1 and wait.
3. After the owner's yes, start the dev server in the background (npm run dev), open the Paperwork list, a program page and the Time off screens, read the signed-in email first, and look at the trail. Stop the server by its process id and delete AGENTS.md afterwards.
4. Do not commit or push until the owner says so (section 7). Then ask decision 2.
5. Do not start step 10 or step 11 (Vercel) without the owner.

## 7. Working rules
Full rules: the app repository's CLAUDE.md and report 38, section 7. Most likely to be broken:
- **Very short replies in very simple English, one decision at a time, explain every term first** (ADHD). The owner swears when a screen reads badly: that is a sign of a real problem, not rudeness; fix the cause.
- **Never make anything up;** name what was read and what was not.
- **Before building or changing any screen:** run the `ux-ui-design-review` skill and name the Laws of UX; write the words with UX writing rules; show a mockup of the WHOLE screen with the real words, plus a words table; wait for the owner's yes. Look at the built screen in the browser pane (ask first) and say what was not seen.
- **One way back per screen, shaped like a breadcrumb, not an underlined link button** (owner, 2026-12-28).
- **Do not copy task-page or plan words onto a screen without reading them as a user.**
- **The autonomy ended with step 9:** show first, the owner approves merges, commit and push only when asked. Never stage CLAUDE.md or AGENTS.md; never commit to main; one task, one branch, one pull request. After a pull request is merged, make a new branch from the fetched origin/main with --no-track.
- **Ask once per code pull request about Auto-fix, in one line;** none for docs-only pull requests.
- **Check the signed-in email in the pane before saving any test data;** ask before the browser pane, before any account, never type a real password; saving even fake data to Supabase needs a yes.
- **Run the right project skills on every code change and say which ran or were skipped** (memory note). This session: `ux-ui-design-review` ran for every screen; `accessibility-check` ran from code only for the breadcrumb (no report written); `judge-arch` and `security-review` were judged not needed (text-only changes and one new display component); the architecture gate passed each time.
- **Handoff routine:** update the digest (parts B and C) first, then write the report; run check_handoff.py.

## 8. Where things live
- Reading digest (updated at this handoff; content still not approved by the owner): `Resources/Week_4/Week 4 Reading Digest (DRAFT 2026-12-26).md`. The roadmap `Resources/Week_4/WEEK BRIEF.md` was not changed.
- Report 51 (this one's start point): `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-28-handoff-step-9-time-off-wording-and-coverage-status-pr-52-merged-wording-pass-on-other-screens-and-owner-checks-then-step-10.md`. Report 50: `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-28-handoff-step-9-complete-paperwork-rename-delete-merged-owner-checks-then-step-10-two-account-test-next.md`.
- Course sources (saved copies): `Resources/Week_4/MY STEPS - Week 4 Build and Launch the App (plain words, 2026-11-18).md` and `Resources/Week_4/Keep Your App Safe Checklist (Notion copy 2026-11-13).md`.
- App repository (Desktop, Week_4_Caregiving-Coordinator): pull requests 53 to 57 at https://github.com/LDoomD/Week_4_Caregiving-Coordinator/pulls. New files: app/breadcrumb-trail.tsx (uncommitted). The UX skill and its laws file: .claude/skills/ux-ui-design-review/ (app repository). Words tables in docs/architecture.md: sign-up and recovery rows (lines near 394 to 402), circle setup rows (near line 320) were updated in the merged or open pull requests.
- Claude memory: /Users/landodoom/.claude/projects/-Users-landodoom-Desktop-Week-4-Caregiving-Coordinator/memory/ (MEMORY.md lists the notes; a new note feedback-one-breadcrumb-not-two-back-links.md was added this session).
- Course repository git state: the digest and this report are new or changed files on the branch week-4-handoff-51-step-9-2026-12-28 and not committed; report 51 and the digest from handoff 51 were merged earlier in pull request 113 (read with `gh pr list` in the course repository during report 51's session; not rechecked this session). Many older reports and the lecture boards were left uncommitted on purpose.

## 9. Verification receipt
- Outcomes and where each came from: sections 1 and 2 name the pull request, command or pane observation, or say chat.
- Checks run: git fetch, git status, git log and gh pr list --state all in the app repository for the state table; on the breadcrumb code (branch step-9-breadcrumbs-2026-12-28): npx tsc --noEmit exit 0; npx eslint app server exit 0; npm test 25 of 25 pass; arch-gate PASS (82 of 105 files); npm run build compiled. Earlier pull requests were checked the same way before each was opened (tsc, eslint, 25 tests, gate and build; each pull request body lists them). check_handoff.py is run on this report after writing (result in the closing message of the session).
- Not checked:
  - The breadcrumbs in a browser; the new step line on the program page; the name recovery and circle setup screens; error messages on any new-word screen; phone width; VoiceOver or any screen reader; real colour contrast.
  - The breadcrumb link color against WCAG 1.4.1 and link size against 2.5.8.
  - The full NN/g breadcrumb guidelines (only fragments of two articles were read).
  - Whether pull requests 53 and 56 are still OPEN now (read when this report was written).
  - Notion (not refetched this session), the Kanban rows, the course page; the Keep Your App Safe Checklist.
  - docs/reviews/arch-log.md has no entry for these changes (judge-arch was not run).
  - A fresh-agent test of this report was not run.
- How this prevents drift: only the owner's answers are tagged Approved; Claude's choices stay Proposed; the first steps compare git and the pull requests before trusting any note, protect the uncommitted breadcrumb files, and stop for the owner's answer; section 7 says what to show before touching a screen.
