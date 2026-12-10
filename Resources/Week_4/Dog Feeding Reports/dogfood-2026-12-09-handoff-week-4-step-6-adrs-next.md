# Handoff: Week 4, finish step 5 and write the ADRs (checklist step 6) next (2026-12-09, eighteenth report)

Replaced by: `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-09-handoff-week-4-step-5-part-4-next.md` (report 20) as the start point. The owner chose option A for business rules after this report was written.

Replaces: `Resources/Week_4/Dog Feeding Reports/dogfood-2026-11-30-handoff-week-4-step-6-adrs-next.md`. What changed since report 17: the owner dropped the seven-day order, kept the narrowed build, and skipped the GitHub plugin for good. Steps 1 to 4 were checked again with evidence. The owner's Vercel and Supabase accounts and Notion checklist were read. An "In Progress" status was added to the Kanban board. The stale repository name on the steps page was fixed (course pull request 105, merged). No app code or plan text changed. Every path in this report starts at the top folder of the course repository (`AI Developer Residency `). Paths in the app repository are written in plain text because that repository sits outside this one.

> Paste to start: "Read this handoff report, then the files in section 8. Run git fetch in both repositories and tell me whether any pull request is open. In a few short, plain sentences, say where we are using only my Build and Launch Checklist step numbers. There is no day schedule any more. Then ask me how business rules are coded, one A or B, and after my answer confirm the ADR list and write the ADRs one at a time. Short sentences. Name the file or command behind every fact. Never make anything up. Ask before Firecrawl, Chrome or the browser pane. Ask before moving any card on my Notion Kanban board."

## 0. Start here
- **Where we are:** Week 4, building the owner's caregiving app. On the owner's Build and Launch Checklist (14 steps): steps 1 to 4 are done and verified. Step 5 ("Architect the app") has a written plan, but parts 4, 5, 7, 8 and 9 of docs/architecture.md (app repository) still say "To fill together" or "No ADRs exist yet." The owner has not said step 5 is finished. Steps 6 to 14 have not started.
- **The outcome so far, in one sentence:** the Week 4 build is narrowed to the foundation (sign-up and log-in, the care circle, the foundation tables with Row Level Security) plus two features, the Breaks list (task 1.1.1) and the Paperwork list (task 1.2.2), and the owner confirmed on 2026-12-09 to keep that target.
- **Next milestone:** checklist step 6, the ADRs in docs/adr (does not exist yet, app repository). Step 6 word for word: "Write down your big decisions as ADRs. Use the Architecture Decision Record Template. Make a folder called `docs/adr`. Write one ADR for each big choice, like Next.js with Material UI, Vercel, and Supabase."
- **No day schedule (owner, 2026-12-09):** "forget about this 7 day plan lets just progress as much as we can and however we can." Follow the checklist order. Do not name days.
- **How the owner wants answers:** say done or not done plainly, one A or B decision per message, short sentences with sources, complete sentences with context. See section 7.

## 1. Locked outcomes
"Architecture plan" means docs/architecture.md in the app repository (on `main`). Owner decisions below were made in chat on the dates shown.

| Outcome | Tag | Where it lives |
|---|---|---|
| The seven-day order is dropped. Work in checklist order with no schedule. | **Approved** (owner, 2026-12-09) | Chat; project memory note app-repo-and-current-week |
| Keep the narrowed Week 4 build: foundation, Breaks list (1.1.1), Paperwork list (1.2.2). All other tasks stay in Backlog for a later release. | **Approved** (owner, 2026-11-30; confirmed 2026-12-09) | Source: docs/architecture.md part 10, in the app repository |
| Skip the GitHub plugin. Use `gh` in the terminal for all GitHub work. | **Approved** (owner, 2026-12-09, again) | Project memory note reference-github-plugin-needs-token |
| The app repository is the Week 2 repository renamed to `LDoomD/Week_4_Caregiving-Coordinator`, private. It is one repository, not two. | **Approved** (owner, 2026-11-19) | Course pull request 105 fixed line 11 of `Resources/Week_4/MY STEPS - Week 4 Build and Launch the App (plain words, 2026-11-18).md` |
| An "In Progress" status was added to the Kanban board's Status property. No card was moved. | **Approved** (owner asked for it, 2026-12-09) | Notion board https://app.notion.com/p/0579219a469182f1954401f71214631a |
| Breaks list, Break detail, "A relative" greyed out, first-visit sentence, Paperwork page ("Only you can see this"), "Last changed X days ago" line, paperwork is a hand-typed record with no advice or reminders. | **Approved** (owner, 2026-11-30; the plan file still tags the "Last changed" line Proposed) | Architecture plan, part 2 |
| Tasks 1.1.2, 1.1.3, 1.2.1 and 1.2.3 are paused. Epics 2, 3, 4, 5 and 6 are not built in Week 4. | **Approved** | Source: docs/architecture.md parts 2 and 10, in the app repository |
| No outside email service in Week 4. Email confirmation stays off while building with fake data. | **Approved** (owner, 2026-11-25 and 2026-11-30) | Source: docs/architecture.md parts 3 and 10, in the app repository |
| Still in force: sign-up asks only for an email and a password; a "Set up your care circle" screen after first sign-in; all six foundation tables in one migration file with access rules; two separate consents (collect and share). | **Approved** | Architecture plan, parts 2, 3 and 6 |
| The end date of a break cannot be before its start date. | **Proposed** | Architecture plan, part 2 |
| Parked ideas (circle mood, tired character, break coverage picture, paperwork reminders). | **Proposed** | Source: docs/architecture.md part 10, "Parked ideas", in the app repository |
| The owner does the basic homework only. No bonus or advanced homework. | **Approved** | `caregiving-coordinator/docs/clean-deliverables/week-2-3-remaining-work-backlog-2026-11-15.md` |

## 2. Key findings and data
Checked on 2026-12-09 unless a date says otherwise.

| Finding | Source | Confidence |
|---|---|---|
| Newest report before this one was report 17, merged as course pull request 104. No pull request was open in either repository. Course `main` was at 1ef390d (includes pull request 105). App `main` at a2dbbee. | `git fetch`, `gh pr list`, `git log` in both repositories | Authoritative |
| Steps 1 to 4 pass a second look. Step 1: accounts exist (next two rows). Step 2: `node -v` printed v26.4.0. Step 3: the 12 files in docs/specs in the app repository are identical to the originals (`cmp` on each). Step 4: Next.js 16.4.6 and Material UI 9.6.0 with a theme and CssBaseline; `npm run build` and `npm run lint` pass; the architecture gate says PASS; no keys found in code files. | Commands run in the app repository; app files package.json, app/theme.ts, app/layout.tsx | Authoritative |
| The CI check named `checks` passed on app pull request 8. The 21 hook tests were not re-counted today. | `gh pr checks 8` | Authoritative |
| Supabase: signed in as LDoomD, organization "Caregiver-Coordinator-App", Free Plan, 0 projects. A banner on the dashboard lists maintenance on 15 Dec, 06:15 to 07:15 (time zone not shown). | The built-in browser pane, supabase.com dashboard | Authoritative for that moment |
| Vercel: signed in as ldoomd, team "Doom Designs", Hobby plan, no projects ("Deploy your first project"). A banner says two-factor sign-in is off. That is the owner's call. | The built-in browser pane, vercel.com dashboard | Authoritative for that moment |
| The Notion copy of the owner's checklist ticks steps 1 to 4 only. Steps 5 to 14 and the four ticket lines are unticked. Page last edited 2026-11-25. | Notion connector, https://app.notion.com/p/d929219a469182e580b301c1e92cc0f7 | Authoritative |
| The Kanban board has 11 cards, all Backlog: 5 from Epic 3 and 6 from Epic 1. One Board view grouped by Status, empty groups shown. Status names now: Backlog, In Progress, Blocked, Intake, Requirements, Refinement, Ready to Implement, Development, Testing, Done. | Notion connector, database "Tasks Go Here" | Authoritative |
| Card for task 1.1.1 is "Having family or paid help that steps in" (https://app.notion.com/p/4159219a46918136b33edd1edca61ce9). Card for task 1.2.2 is "Getting through the paperwork to qualify for help" (https://app.notion.com/p/4159219a469181fc9cd8dd627cde0606). Both pages were last edited 2026-11-16. | The two card pages, read in full | Authoritative |
| The GitHub plugin sends `Bearer ${GITHUB_PERSONAL_ACCESS_TOKEN}`. The variable is not set in the owner's terminal. `gh` works, logged in as LDoomD with repo, read:org and gist scopes. | The plugin's .mcp.json; the owner's Terminal panel; `gh auth status` | Authoritative |
| The ADR template parts are Date and status, Context, Options, Decision, Consequences. Number files like `0001-use-nextjs-with-material-ui.md`. Add to CLAUDE.md: "Read every ADR in docs/adr before making changes, and write a new ADR for every big decision." | `Resources/Week_4/Architecture Decision Record (ADR) Template (Notion copy 2026-11-13).md` | Authoritative |
| The course page says "Every student builds the entire MVP #1" (basic homework item 1). The owner chose the narrowed build anyway. | `Resources/Week_4/Week 4 Coding Challenge - Code and Launch a Web App (Notion copy 2026-11-13).md`, lines 40 to 46 | Authoritative |

## 3. Excluded and deferred
- **Epics 2, 4, 5 and 6, and Epic 3's build.** Not built in Week 4. They stay in Backlog and come back in a later release.
- **The four paused Epic 1 tasks.** Their task pages stay approved and unchanged.
- **The outside email service, "Forgot password," and the second-person join.** Needed before the first relative invite and before real caregiver data.
- **Two-step sign-in for caregivers.** The build plan says to ask the owner in Week 5.
- **Parked ideas.** Proposed only.
- **Bonus and advanced homework, and Week 5 items.** Not being done.
- **Owner-only items:** the "What I Did" and "What I Learned" summary (no AI), emailing the submission, ticking steps on the Notion checklist, merging pull requests. Claude never writes the summary and never merges.
- **The GitHub plugin.** Skipped on purpose. Do not bring it up again unless the owner does.
- **The seven-day order.** Dropped. Do not bring it back.

## 4. Open decisions
The next session must not decide these alone.
1. **How business rules are coded (part 5 of the plan).** It was asked on 2026-12-09 and not yet answered. **A**, simple functions per action with shared helpers and Row Level Security as a second lock (simplest). **B**, a domain model (more structure, longest to learn). Claude's lean, marked as a guess: A, because the two features are simple lists. After the choice, write its ADR.
2. **Which ADRs, beyond the three required** (Next.js with Material UI, Vercel, Supabase). The earlier proposal was to add business rules and the narrowed scope. Confirm the list before writing.
3. **How the teacher opens the private repository.** The submission email needs the repository link, and the repository is private. No file says how access will work. Decide before step 14.
4. **Which Kanban status to use when a card starts.** "In Progress" now exists. The board also has "Development." The course says In Progress. Claude asks before moving any card. The foundation has no cards. Adding any is the owner's call.
5. **The main menu.** The Breaks and Paperwork pages sit in a main menu that is not planned. Decide before the circle screens in step 9.
6. **Which migration holds the Epic 1 tables** (`care_breaks`, `private_records`). Decided at step 7.
7. **Private records rule T4.1.4** (visible only to the writer). Still Proposed, open for a lawyer.
8. **The † rows** (Supabase region us-east-1, Vercel iad1). Confirm at step 8. The Supabase project does not exist yet.
9. **Add `npm ci`, lint and build to the GitHub check?** Today it runs only the architecture gate and the hook tests.
10. **One small file fix, waiting for the owner's yes:** the build plan line that says branch protection is not used is out of date (the owner turned it on).
11. **Build plan and roadmap order.** Decide whether to note that Epic 1 now runs before Epic 3. Both files still say Epic 3 first.
12. **The course due date.** The course page says Nov 16. The steps page says to ask Morgan about extra time. No file answers it.

## 5. Bridge to the next milestone
| This output | Goes into | Why |
|---|---|---|
| The narrowed scope and the screens for Breaks and Paperwork | ADRs (step 6) and the Database Design Template (step 7) | Tables and ADRs are written only for what is built |
| The Next.js, Vercel and Supabase choices in parts 2 and 3 of the plan | The three required ADRs in docs/adr | Step 6 says one ADR for each big choice |
| The business-rules decision | An ADR, then the code layers in step 9 | Part 5 of the plan is empty until chosen |
| The six foundation tables plus `care_breaks` and `private_records` | Step 7, one migration file with access rules on every table | Step 7 says to save the tables as a migration file |
| The BDD scenarios on the two card pages | The security scenarios before each feature (step 9) and the two-account test (step 10) | The build plan says to write secure-behavior scenarios first |
| The two Kanban cards (1.1.1 and 1.2.2) | Status moves while building | The course says to move tickets as you work. Ask the owner first. |

## 6. First steps
1. In the course repository run `git fetch`, switch to `main` and run `git pull --ff-only`. In both repositories run `gh pr list --state open`. If a pull request is open, say so in one line and let the owner decide.
2. Read this report and the files in section 8. Say in a few short sentences where we are, using only the checklist step numbers. Say plainly that step 5 is partly written and step 6 is next.
3. If open decision 1 is still unanswered, ask it as one A or B with plain trade-offs, a recommendation marked as Claude's, and the source. Wait for the answer.
4. Confirm the ADR list (open decision 2). Then make a new branch in the app repository (never commit to `main`), make docs/adr, and write the ADRs one at a time from the template. Show each ADR to the owner before the next. Apply `architectural-decision-records`.
5. With the owner's yes, add the ADR line to the app's CLAUDE.md. Run the architecture gate and the hook tests. Open a pull request with `gh pr create`. The owner merges.
6. Before the next checklist step, check the last pull request is merged and say one line if it is not.

## 7. Working rules
Full rules: `caregiving-coordinator/CLAUDE.md`, the project memory index, the app repository's CLAUDE.md, and `Resources/Week_4/Week 4 Reference Report - Figma, Notion and Checklist Review (2026-11-25).md`.
- **Never make anything up.** Name the file or command behind every fact. If not found, say "I did not find this" or "I am guessing."
- **Read the saved records before calling something a mismatch.** On 2026-12-09 Claude said the app repository did not match the steps page. It was the renamed Week 2 repository, recorded in reports and memory. Claude had not read them first.
- **Use only the owner's Build and Launch Checklist step numbers.** No day numbers.
- **Say done or not done plainly.** One A or B decision per message. Short, complete sentences with context.
- **Check a plan against the checklist, the Kanban board and the build plan** before presenting it.
- **Do not say a file is silent without searching it.**
- **Use the ux-ui-design-review skill whenever a screen choice is made** and name the law or guideline. Use accessibility-check once screens are built.
- **Every task gets a new branch and one pull request.** The owner merges. Never run `gh pr merge`. Never commit to `main`.
- **Ask before** Firecrawl, Chrome, the browser pane, changing GitHub settings, or moving a Notion card.
- **Questions get answers, not edits.** One step at a time.
- **The owner writes "What I Did" and "What I Learned."** Claude never writes or edits them.
- **Fake data only. No secret keys in the repository.** No em dashes in submitted work.
- **Project skills:** `architectural-decision-records` applies to step 6, `enterprise-architecture-standards` to step 5, `security-review` and `owasp-secure-coding-bdd` to step 9. Say which skills were applied or judged not relevant before calling work done.
- **Use the Terminal panel** for long-running commands the owner should watch. Use short commands elsewhere.

## 8. Where things live
- **Start files:** `Resources/Week_4/Week 4 Reference Report - Figma, Notion and Checklist Review (2026-11-25).md`; the steps page `Resources/Week_4/MY STEPS - Week 4 Build and Launch the App (plain words, 2026-11-18).md`; the checklist `Resources/Week_4/Build and Launch Checklist (Notion copy 2026-11-13).md`. The owner's tick-off copy: https://app.notion.com/p/d929219a469182e580b301c1e92cc0f7
- **Course page (the rubric):** `Resources/Week_4/Week 4 Coding Challenge - Code and Launch a Web App (Notion copy 2026-11-13).md`.
- **Templates for the next steps:** `Resources/Week_4/Architecture Decision Record (ADR) Template (Notion copy 2026-11-13).md`, `Resources/Week_4/Database Design Template (Notion copy 2026-11-13).md`, `Resources/Week_4/Keep Your App Safe Checklist (Notion copy 2026-11-13).md`, `Resources/Week_4/How to Run Your First Supabase Migration (Notion copy 2026-11-13).md`, `Resources/Week_4/How to Set Up GitHub and Vercel (Notion copy 2026-11-13).md`, `Resources/Week_4/Submission Template (Notion copy 2026-11-13).md`.
- **Teacher's examples (formats only, never copy):** `Resources/Week_4/WEEK 4 Example - Architecture (Notion copy 2026-11-13).md` and the four `WEEK 4 Example - ADRs - ADR-000...` files in the same folder.
- **The architecture plan:** app repository, docs/architecture.md (on `main`). Specs copies: app repository, docs/specs.
- **The owner's specs (originals):** `caregiving-coordinator/docs/build-plan-nfr-draft-2026-11-12.md`, `caregiving-coordinator/docs/risk-profile.md`, `caregiving-coordinator/docs/clean-deliverables/task-pages-epic-1-2026-11-15.md`, `caregiving-coordinator/docs/clean-deliverables/release-roadmap-2026-11-11.md`.
- **Kanban board (Notion):** https://app.notion.com/p/0579219a469182f1954401f71214631a
- **Earlier handoff (replaced by this one):** `Resources/Week_4/Dog Feeding Reports/dogfood-2026-11-30-handoff-week-4-step-6-adrs-next.md`
- **Git, course repository** (`LDoomD/AI-Development-Residency`, public): `main` at 1ef390d before this report. This report is on its own new branch with its own pull request. The local folder is on that branch until the owner merges it.
- **Git, app repository** (`LDoomD/Week_4_Caregiving-Coordinator`, private): `main` at a2dbbee. The local folder is /Users/landodoom/Desktop/Week_4_Caregiving-Coordinator, on `main`. No open pull request. docs/adr does not exist yet.
- **Memory notes** (project memory folder): app-repo-and-current-week and reference-github-plugin-needs-token, both updated on 2026-12-09.
- **Sign-ins:** the built-in browser pane is signed in to Supabase and Vercel as of 2026-12-09. Ask before using it.

## 9. Verification receipt
- **Outcomes and where each came from:** sections 1 and 2. Owner decisions are chat replies on 2026-12-09 and earlier dates shown. Repository facts come from `gh`, `git`, `npm run build`, `npm run lint` and the architecture gate on 2026-12-09. Account and Kanban facts come from the browser pane and the Notion connector on 2026-12-09.
- **Checks run:** `check_handoff.py` on this report (result in the chat); `cmp` of all 12 spec copies; secrets search of the app's code files; `gh pr list` and `git log` in both repositories.
- **Not checked:**
  - The build plan file itself, the other nine Kanban cards, and the Epic 3 task pages. Only the two build cards were read.
  - The 21 hook tests were not re-counted today.
  - Whether Vercel's GitHub app can see the repository. That comes up at step 11.
  - The Supabase region and the † rows, because no project exists yet.
  - The course due date and whether Morgan gave extra time.
  - Whether the `gh` sign-in ever expires.
  - Whether Remote Control works from the owner's phone. It was off for the session that wrote this report.
  - The Gemini notes and transcripts from class are machine-made and can contain errors.
- **How this prevents drift:** outcomes are tagged Approved or Proposed, dropped plans are listed in section 3 so they do not return, owner-only decisions are listed in section 4, and the working rules name the mistake corrected today.
