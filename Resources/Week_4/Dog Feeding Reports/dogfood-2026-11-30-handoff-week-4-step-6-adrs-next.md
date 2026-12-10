# Handoff: Week 4, finish step 5 and write the ADRs (checklist step 6) next (2026-11-30, seventeenth report)

> **Replaced by:** `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-09-handoff-week-4-step-6-adrs-next.md` (2026-12-09, eighteenth report). Use that report as the start point for new chats. The seven-day order in section 0 of this report was dropped by the owner on 2026-12-09.

Replaces: `Resources/Week_4/Dog Feeding Reports/dogfood-2026-11-25-handoff-week-4-step-5-epic-1-screens-next.md`. What changed since report 16: the owner narrowed the Week 4 build to the foundation plus two features, the screens for those two features were decided, the Week 4 course files and four class sessions were read in full, the Notion Kanban board was checked, and the owner approved a seven-day order. Every path in this report starts at the top folder of the course repository (`AI Developer Residency `). Paths for the app repository are written in plain text because that repository sits outside this one.

> Paste to start: "Read this handoff report, then the files in section 8. Run git fetch in both repositories and tell me whether any pull request is open. In a few short, plain sentences, say where we are using only my Build and Launch Checklist numbers and the approved seven-day order in section 0. Then start Day 1: ask me how business rules are coded, one A or B at a time, and after that write the ADRs one at a time. Short sentences. Name the file or command behind every fact. Never make anything up. Ask before Firecrawl, Chrome or the browser pane. Ask before moving any card on my Notion Kanban board."

## 0. Start here
- **Where we are:** Week 4, building the owner's caregiving app. On the owner's Build and Launch Checklist (14 steps, four groups): steps 1 to 4 are done, and step 5 ("Architect the app") has a written plan that now covers the whole narrowed build. The owner has not said step 5 is finished. Parts 4, 5, 7, 8 and 9 of the plan (docs/architecture.md in the app repository) are still empty. They come from Morgan's example page and are not on the owner's step 5 text.
- **The outcome so far, in one sentence:** the Week 4 build is narrowed to the foundation (sign-up and log-in, the care circle, the foundation tables with Row Level Security) plus two features, the Breaks list (task 1.1.1, parent circle) and the Paperwork list (task 1.2.2, spouse or partner circle), and the owner approved a seven-day order to build and launch it.
- **Next milestone:** Day 1 of the approved order: finish step 5, then step 6, the ADRs in docs/adr (does not exist yet). Step 6 word for word from the checklist: "Write down your big decisions as ADRs. Use the Architecture Decision Record Template. Make a folder called `docs/adr`. Write one ADR for each big choice, like Next.js with Material UI, Vercel, and Supabase."
- **Why the build was narrowed (owner, 2026-11-30):** the owner must finish Week 4 in seven days and said there is no grading, only finishing.
- **The approved seven-day order (Approved, the owner, 2026-11-30).** The split across days is Claude's proposal that the owner approved. No file gives hours.

| Day | Checklist steps | What gets done |
|---|---|---|
| 1 | 5, 6 | Merge any open pull request. Choose how business rules are coded (part 5 of the plan). Write the ADRs: the three required (Next.js with Material UI, Vercel, Supabase), plus business rules and the narrowed scope. Add the ADR line to `CLAUDE.md`. |
| 2 | 7 | Design the tables with the Database Design Template. One migration file with access rules on every table. The database diagram. |
| 3 | 8, 9 | The owner makes the Supabase project. Confirm the region rows. Claude runs the migration after showing what it changes. Keys go in `.env.local`. Build sign-up and log-in. Write the security scenarios first. |
| 4 | 9 | Circle setup screen, signed-in home, log out. |
| 5 | 9 | The Breaks list. Card 1.1.1 to In Progress (ask the owner first). |
| 6 | 9, 10 | The Paperwork list. Card 1.2.2 to In Progress (ask first). Two-account test, with the two accounts in different circles. |
| 7 | 11 to 14 | The owner imports the repository into Vercel and adds the keys. Push through a pull request. The owner tests the live app, including on a phone. Cards to Done (ask first). Claude saves what was built. The owner writes the Submission Template alone, no AI. |

- **How the owner wants answers:** say done or not done plainly, one A or B decision per message, short sentences with sources, complete sentences with context. See section 7.

## 1. Locked outcomes
All of these were chosen by the owner in chat on 2026-11-30 unless a date says otherwise. The Where column says where each is saved. "Architecture plan" means docs/architecture.md in the app repository (on `main`).

| Outcome | Tag | Where it lives |
|---|---|---|
| The Week 4 build is narrowed to the foundation, the Breaks list (1.1.1) and the Paperwork list (1.2.2). All other tasks stay in Backlog and come back in a later release. | **Approved** | Source: docs/architecture.md part 10, in the app repository (merged as app pull request 8) |
| Epics 2, 3, 4, 5 and 6 are not built in Week 4. Epic 3's screens stay planned in part 2 of the plan but are not built. The access log and the share consent are therefore not built in Week 4. | **Approved** | Source: docs/architecture.md part 10, in the app repository |
| Breaks list: a list page called "Breaks." Each row shows dates, who covers it and its status. An "Add a break" button opens a short form. | **Approved** | Architecture plan, part 2 ("Epic 1, tier by tier") |
| Break detail: opens from a row. Two separate parts: "Who covers it" (not asked, asked, confirmed, fell through, with the date of the last change) and "Did the break happen?" When a cover falls through, the earlier person's name stays visible. | **Approved** | Architecture plan, part 2 |
| "A relative" is greyed out, with the line "You can pick a relative once they've joined your circle," because the circle has only its creator in Week 4. "Paid help I name" and "No one yet" work. | **Approved** | Architecture plan, part 2 |
| First visit to Breaks: one plain sentence and one "Add a break" button. The words are a draft. | **Approved** | Architecture plan, part 2 |
| Paperwork: a page in the spouse or partner circle's main menu with "Only you can see this" at the top. A list of programs, one row each with its status. Tapping a program opens its steps, each with a status and the date last changed. First visit uses the same one-sentence pattern as Breaks. | **Approved** | Architecture plan, part 2 |
| A short line "Last changed X days ago" on each step marked "sent and waiting." The owner said yes in chat. The plan file still tags it Proposed. Fix the tag at the next edit of that file. | **Approved** (file says Proposed) | Architecture plan, part 2 |
| Paperwork is a record the spouse types in by hand. It gives no advice, stores no program rules, links to no office, and sends no reminders. | **Approved** | `caregiving-coordinator/docs/clean-deliverables/task-pages-epic-1-2026-11-15.md`, task 1.2.2; architecture plan, part 2 |
| Tasks 1.1.2, 1.1.3, 1.2.1 and 1.2.3 are paused. Their approved task pages are untouched. | **Approved** | Source: docs/architecture.md parts 2 and 10, in the app repository |
| No outside email service in Week 4. Email confirmation stays off while building with fake data. An email service is chosen before the first relative is invited and before any real caregiver data. | **Approved** (the owner approved the corrected seven-day order, which says this; confirmation off was approved 2026-11-25) | Architecture plan, parts 3 and 10; `caregiving-coordinator/docs/clean-deliverables/non-functional-epics-features-tasks-2026-11-15.md`, T3.1.5 |
| The seven-day order in section 0, with the Kanban moves and the build plan's security checks added. | **Approved** | This report, section 0 |
| Still in force from 2026-11-25: sign-up asks only for an email and a password; a "Set up your care circle" screen after first sign-in; all six foundation tables in one migration file with access rules; two separate consents (collect and share); the UX laws reference is used on every screen choice. | **Approved** | Source: docs/architecture.md parts 2, 3 and 6, in the app repository; report 16, section 1 (`Resources/Week_4/Dog Feeding Reports/dogfood-2026-11-25-handoff-week-4-step-5-epic-1-screens-next.md`) |
| The end date of a break cannot be before its start date. | **Proposed** | Architecture plan, part 2 |
| Parked ideas: a circle mood display, a tired character like the Duolingo owl, break coverage as a picture, paperwork reminders. None is built or approved. | **Proposed** | Source: docs/architecture.md part 10, "Parked ideas", in the app repository |
| The owner does the basic homework only. No bonus or advanced homework. | **Approved** | `caregiving-coordinator/docs/clean-deliverables/week-2-3-remaining-work-backlog-2026-11-15.md`; Week 4 reference report |

## 2. Key findings and data
These come from reading the Week 4 course files, the four class sessions, the Week 2 and 3 deliverables, the owner's Notion board and GitHub. Section 9 says what was not read.

| Finding | Source | Confidence |
|---|---|---|
| The owner's Notion Kanban board ("Week 2: Backlog Kanban Board," database "Tasks Go Here") holds 11 cards: 5 from Epic 3 and 6 from Epic 1. All 11 show the status Backlog. Page url: https://app.notion.com/p/0579219a469182f1954401f71214631a. The board's real status names were not seen; only "Backlog" appeared in the rows. | Notion connector query, 2026-11-30 | Authoritative |
| The course says to move a ticket to In Progress when you start it and to Done when it works on the live app. | `Resources/Week_4/Week 4 Coding Challenge - Code and Launch a Web App (Notion copy 2026-11-13).md`, requirement 2; `Resources/Week_4/Build and Launch Checklist (Notion copy 2026-11-13).md`, last group | Authoritative |
| The foundation work (sign-up, circle, tables) has no Kanban cards. The roadmap says the foundation rows have no task pages or cards. | `caregiving-coordinator/docs/clean-deliverables/release-roadmap-2026-11-11.md`, Update 2026-11-16 | Authoritative |
| The MVP #1 scope tables hold 15 outcomes for Audience 1 and 12 for Audience 2, which is the 27 tasks. | `caregiving-coordinator/docs/clean-deliverables/vision-and-scope-boards-2026-11-10.md`, the two MVP #1 scope tables | Authoritative |
| The course page says "Every student builds the entire MVP #1" (basic homework item 1) and "Every MVP #1 ticket on your Backlog Kanban Board is in Done" (item 4). The owner chose to narrow anyway. | `Resources/Week_4/Week 4 Coding Challenge - Code and Launch a Web App (Notion copy 2026-11-13).md`, lines 40 to 46 | Authoritative |
| The teacher's own example narrows its MVP #1 and lists what is "deferred, not dropped." On 11/7 he told a student whose MVP was flagged as too big that without Claude such an app could take 9 to 12 months and with Claude it is "still way more than a week," and he said "we trust your judgment" when she chose a working slice. | `Resources/Week_4/WEEK 4 Example - Vision and Scope - Hat Check - MVP 1 Requirements (Handoff) (Notion copy 2026-11-13).md`; Google Doc 14nCNoeW1S8wyTnpv9NNdAp-vZgljIc5iCSJtxBHhHec, 01:44 to 01:50 and 01:28 | Credible secondary (machine-made transcript) |
| The roadmap order is Epic 3, then 1, then 4, then 5 and 6, then 2 (Epic 2 last, Dec 14 to 18). Building Epic 1 and skipping Epic 3 changes that order. Both the owner's roadmap and the build plan still say Epic 3 first. | `caregiving-coordinator/docs/clean-deliverables/release-roadmap-2026-11-11.md`; `caregiving-coordinator/docs/build-plan-nfr-draft-2026-11-12.md`, box 2 build order | Authoritative |
| The build plan lists "GitHub repo and branch rule, then connect Vercel" first (box 5 build order). The checklist puts the Vercel import at step 11. The owner follows the checklist. | `caregiving-coordinator/docs/build-plan-nfr-draft-2026-11-12.md`, box 5; `Resources/Week_4/Build and Launch Checklist (Notion copy 2026-11-13).md`, step 11 | Authoritative |
| The build plan's security checks: `owasp-secure-coding-bdd` before each feature that takes input, `security-review` before each commit with keys or personal data, `data-lifecycle-compliance` before launch. Confirm the Supabase region (us-east-1) and the Vercel region (iad1) when the Supabase project is made. | `caregiving-coordinator/docs/build-plan-nfr-draft-2026-11-12.md`, boxes 1 and 4; `caregiving-coordinator/docs/clean-deliverables/non-functional-epics-features-tasks-2026-11-15.md`, T1.2.1 | Authoritative |
| Supabase's built-in email sender sends only to project team members, is limited to 2 messages an hour, and is "not meant for production use." A custom email server removes the team limit. Supabase lists Resend, AWS SES, Postmark, Twilio SendGrid, ZeptoMail and Brevo as services that work. I found no prices or data locations in any file. | `caregiving-coordinator/docs/sources/build-plan-2026-11-12/01-supabase-auth-smtp.html` | Authoritative for the saved page, which may have changed |
| In the 11/7 session a student tested sign-up with her own account email. The class notes say the email of the person who created the Supabase project is automatically a team member. Class advice was to demand authoritative evidence from the AI. | Google Doc 14nCNoeW1S8wyTnpv9NNdAp-vZgljIc5iCSJtxBHhHec, 02:21 to 02:41 | Credible secondary |
| The Week 4 course files never mention an email service or invites. The email service comes from the owner's own build plan. | Search of `Resources/Week_4/*.md` for smtp, email service, invite, confirm email, 2026-11-30 | Authoritative |
| Course files disagree on small points: the migration guide says `.env` and the checklist says `.env.local`; the safety checklist says the repository is public and the owner's is private. | `Resources/Week_4/How to Run Your First Supabase Migration (Notion copy 2026-11-13).md`, step 7; `Resources/Week_4/Keep Your App Safe Checklist (Notion copy 2026-11-13).md`, line 9 | Authoritative |
| The ADR template parts are: Date and status, Context, Options, Decision, Consequences. Number files like `0001-use-nextjs-with-material-ui.md`. Add to `CLAUDE.md`: "Read every ADR in docs/adr before making changes, and write a new ADR for every big decision." | `Resources/Week_4/Architecture Decision Record (ADR) Template (Notion copy 2026-11-13).md` | Authoritative |
| The Database Design Template asks for: what the app saves, one section per table with columns, who can see and change each table, how tables connect, access rules, a diagram (Supabase Schema Visualizer or a Mermaid file in docs), and migration files. Save a copy as docs/database-design.md in the app repository (that file does not exist yet). | `Resources/Week_4/Database Design Template (Notion copy 2026-11-13).md` | Authoritative |
| Four of Epic 1's tasks (1.1.2, 1.1.3, 1.2.1, 1.2.3) only store what the caregiver types, and their task pages say no advice text is written because the research counts problems but not what helps. | `caregiving-coordinator/docs/clean-deliverables/task-pages-epic-1-2026-11-15.md`, "Open items" | Authoritative |
| GitHub, 2026-11-30: app pull requests 7 and 8 are merged; app `main` is at a2dbbee; course `main` is at 0944c35 before this report; no other pull request was open when checked. The check named `checks` passed on pull request 7. The check on pull request 8 was not seen. | `gh pr view`, `gh pr list`, `gh pr checks`, `git log` on 2026-11-30 | Authoritative |
| The GitHub plugin (MCP) failed to connect with error 400 ("Authorization header is badly formatted"). `gh` and `git` in the terminal work. | Tool status message, 2026-11-30 | Authoritative |

## 3. Excluded and deferred
- **Epics 2, 4, 5 and 6, and Epic 3's build.** Not built in Week 4 (owner, 2026-11-30). They stay in Backlog and come back in a later release. Epic 2 is last on the roadmap.
- **The four paused Epic 1 tasks (1.1.2, 1.1.3, 1.2.1, 1.2.3).** They need a purpose before they are built. Their task pages stay approved and unchanged. The owner's idea that a private note should serve a purpose led to the parked ideas below.
- **The outside email service, "Forgot password," and the second-person join.** Out of Week 4. Needed before the first relative invite and before real caregiver data.
- **Two-step sign-in.** The build plan says to ask the owner in Week 5.
- **Parked ideas** (circle mood, tired character, break coverage picture, paperwork reminders). Proposed only. They are in part 10 of the plan.
- **The spouse circle's break plan.** The use case "Spouses taking a break knowing their partner is cared for" has no task page.
- **Features 4.2 and 6.1.** Their scope rows are in the MVP #1 tables, but their use cases were taken off MVP #1 and kept for the second release. The saved files disagree and nothing resolves it. Not needed now because Epics 4 and 6 are not built.
- **Bonus and advanced homework** (feature analysis, pitch deck, prototypes, the usability tests). Not being done.
- **Week 5 items** (the CI/CD pipeline and hand-run test scenarios). Not Week 4.
- **Owner-only items:** the "What I Did" and "What I Learned" summary (no AI), sharing and emailing the submission, ticking steps on the Notion checklist, merging pull requests. Claude never writes or edits the summary and never merges.
- **Deleted on 2026-11-25 at the owner's request:** the unrelated immigrant-data-security folder in the course repository. It was never committed. Do not look for it.

## 4. Open decisions
The next session must not decide these alone.
1. **How business rules are coded (part 5 of the plan).** Why it matters: it shapes every ADR and the code layers, and it is the first thing Day 1 needs. Choices: **A**, Transaction Scripts with shared helper functions and Row Level Security as a second lock (simplest; the lecture says rules get copied if they grow); **B**, a Domain Model (more structure, takes longest to learn). Claude's lean, marked as a guess: A, because the two features are simple lists. After a choice, write its ADR.
2. **Which ADRs, beyond the three required.** The approved order says the three required plus business rules and the narrowed scope. Confirm the list before writing.
3. **The main menu.** The Breaks and Paperwork pages sit in a main menu that is not planned. Decide before the circle screens in step 9.
4. **Which migration holds the Epic 1 tables.** The plan says the six foundation tables go in one migration. `care_breaks` and `private_records` are created with it or in a later migration. Decided at step 7.
5. **Private records rule T4.1.4** (visible only to the writer). Still Proposed and open for a lawyer. It matters for the Paperwork page.
6. **Foundation cards and card moves.** The foundation has no Kanban cards. Whether to add any is the owner's call. Claude asks before moving any card.
7. **The † rows** (Supabase region us-east-1, Vercel iad1). Confirm at step 8.
8. **Add `npm ci`, lint and build to the GitHub check?** Today it runs only the architecture gate and the hook tests.
9. **Two small file fixes, waiting for the owner's yes:** line 11 of the steps page names the old repository; the build plan line that says branch protection is not used is out of date.
10. **Build plan and roadmap order.** Decide whether to note in the build plan and roadmap that Epic 1 now runs before Epic 3. They still say Epic 3 first.

## 5. Bridge to the next milestone
| This output | Goes into | Why |
|---|---|---|
| The narrowed scope and the screens for Breaks and Paperwork | ADRs (step 6) and the Database Design Template (step 7) | Tables and ADRs are written only for what is built |
| The Next.js, Vercel and Supabase choices in parts 2 and 3 of the plan | The three required ADRs in docs/adr | Step 6 says one ADR for each big choice |
| The business-rules decision | An ADR, then the code layers in step 9 | Part 5 of the plan is empty until chosen |
| The six foundation tables plus `care_breaks` and `private_records` | Step 7, the Database Design Template and one migration file with access rules on every table | Step 7 says to save the tables as a migration file |
| The BDD scenarios already on the Epic 1 task pages | The security scenarios before each feature (step 9) and the two-account test (step 10) | The build plan says to write secure-behavior scenarios first |
| The Kanban cards for 1.1.1 and 1.2.2 | Moves to In Progress and Done | The course says to move tickets as you work |

## 6. First steps
1. Run `git fetch` in both repositories. Run `gh pr list` in each. If any pull request is open, say so in one line and let the owner decide. The local app folder should be on `main`.
2. Read this report and the files in section 8. Say in a few short sentences where we are, using only the checklist numbers and the seven-day order. Say plainly that Day 1 is next and what is not decided.
3. Ask open decision 1, how business rules are coded, as one A or B with plain trade-offs, a recommendation marked as Claude's, and the source. Wait for the owner's answer.
4. Confirm the ADR list (open decision 2). Then make a new branch in the app repository (never commit to `main`), make `docs/adr`, and write the ADRs one at a time from the template. Show each ADR to the owner before the next. Apply `architectural-decision-records`.
5. With the owner's yes, add the ADR line to the app's `CLAUDE.md`. Run the architecture gate and the hook tests. Open a pull request. The owner merges. Then Day 2.
6. Before the next step in the order, check that the last pull request is merged (`gh pr list --state open`) and say one line if it is not.

## 7. Working rules
Full rules: `caregiving-coordinator/CLAUDE.md`, the project memory index, the app repository's CLAUDE.md, and `Resources/Week_4/Week 4 Reference Report - Figma, Notion and Checklist Review (2026-11-25).md`.
- **Never make anything up.** Name the file or command behind every fact. If not found, say "I did not find this" or "I am guessing."
- **Use only the owner's Build and Launch Checklist numbers.** Say which list a step number belongs to.
- **Say done or not done plainly.** One A or B decision per message. Short, complete sentences with context.
- **Follow the instructions, the Kanban board and the build plan for Week 4.** Check a plan against the checklist, the board and the build plan before presenting it. On 2026-11-30 a draft order missed the Kanban moves and the build plan's security checks, and the owner caught it.
- **Check the roadmap and board before recommending which epic comes first.** On 2026-11-30 Claude recommended Epic 2 first, which went against the owner's approved roadmap (Epic 2 is last).
- **Do not say a file is silent without searching it.** On 2026-11-30 Claude wrongly said "no reminders" was on a task page's "Not included" list, and said it had no build-time estimate without first naming the build plan and roadmap, which do exist.
- **Read all the Week 4 files, not summaries.** The owner asked for this more than once. Do not bring up Week 2 or 3 unless asked. The owner said "we're on week four."
- **Use the ux-ui-design-review skill whenever a screen choice is made** and name the law or guideline with its source. Use accessibility-check once screens are built.
- **Every task gets a new branch and one pull request.** The owner merges. Never run `gh pr merge`. Never commit to `main`.
- **Ask before** Firecrawl, Chrome, the browser pane, changing GitHub settings, or moving a Notion card.
- **Questions get answers, not edits.** One step at a time.
- **The owner writes "What I Did" and "What I Learned."** Claude never writes or edits them.
- **Fake data only. No secret keys in the repository.**
- **No em dashes in submitted work.**
- **Project skills:** `architectural-decision-records` applies to step 6, `enterprise-architecture-standards` to step 5, `security-review` and `owasp-secure-coding-bdd` to step 9. Say which skills were applied or judged not relevant before calling work done.

## 8. Where things live
- **This report's start files:** the Week 4 reference report `Resources/Week_4/Week 4 Reference Report - Figma, Notion and Checklist Review (2026-11-25).md`; the steps page `Resources/Week_4/MY STEPS - Week 4 Build and Launch the App (plain words, 2026-11-18).md`; the checklist `Resources/Week_4/Build and Launch Checklist (Notion copy 2026-11-13).md`. The owner's tick-off copy: https://app.notion.com/p/d929219a469182e580b301c1e92cc0f7
- **Course page (the rubric):** `Resources/Week_4/Week 4 Coding Challenge - Code and Launch a Web App (Notion copy 2026-11-13).md`; class materials `Resources/Week_4/Week 4 - Web Hosting - Weekly Class Materials (Notion copy 2026-11-13).md`.
- **Templates for the next steps:** `Resources/Week_4/Architecture Decision Record (ADR) Template (Notion copy 2026-11-13).md`, `Resources/Week_4/Database Design Template (Notion copy 2026-11-13).md`, `Resources/Week_4/Keep Your App Safe Checklist (Notion copy 2026-11-13).md`, `Resources/Week_4/How to Run Your First Supabase Migration (Notion copy 2026-11-13).md`, `Resources/Week_4/How to Set Up GitHub and Vercel (Notion copy 2026-11-13).md`, `Resources/Week_4/Submission Template (Notion copy 2026-11-13).md`.
- **Teacher's examples (formats only, never copy):** `Resources/Week_4/WEEK 4 Example - Architecture (Notion copy 2026-11-13).md`, the four `WEEK 4 Example - ADRs - ADR-000...` files, and `Resources/Week_4/WEEK 4 Example - Vision and Scope - Hat Check - MVP 1 Requirements (Handoff) (Notion copy 2026-11-13).md`.
- **The architecture plan:** app repository, docs/architecture.md (on `main`, includes the narrowed scope).
- **The owner's specs (originals, course repository):** `caregiving-coordinator/docs/build-plan-nfr-draft-2026-11-12.md`, `caregiving-coordinator/docs/risk-profile.md`, `caregiving-coordinator/docs/clean-deliverables/vision-and-scope-boards-2026-11-10.md`, `caregiving-coordinator/docs/clean-deliverables/release-roadmap-2026-11-11.md`, `caregiving-coordinator/docs/clean-deliverables/non-functional-epics-features-tasks-2026-11-15.md`, `caregiving-coordinator/docs/clean-deliverables/task-pages-epic-1-2026-11-15.md`, `caregiving-coordinator/docs/clean-deliverables/task-flows-epic-1-2026-11-16.md`, `caregiving-coordinator/docs/clean-deliverables/notion-backlog-2026-11-11.md`. Copies are in the app repository under docs/specs.
- **Email research file:** `caregiving-coordinator/docs/sources/build-plan-2026-11-12/01-supabase-auth-smtp.html`.
- **Kanban board (Notion):** https://app.notion.com/p/0579219a469182f1954401f71214631a
- **Class sessions (Google Docs, Gemini notes plus transcript):** 11/2 lecture 1NNkM84x5j-D6_-ylhXRJtmVM6RHkLVmGaBEYXiO99M8; 11/4 (dated Nov 5) 1LPFjae8NNiwAAlKsNmbyGXo1y17I-jHHmTJWRHdOqJk; 11/5 notes only 1_oIES8rcxwsvig_MLQMSWtXlBJv_J9p4oGgHJJFhyhU; 11/7 14nCNoeW1S8wyTnpv9NNdAp-vZgljIc5iCSJtxBHhHec.
- **Earlier handoff (replaced by this one):** `Resources/Week_4/Dog Feeding Reports/dogfood-2026-11-25-handoff-week-4-step-5-epic-1-screens-next.md`
- **Git, course repository** (`LDoomD/AI-Development-Residency`): `main` at 0944c35 before this report. This report is on its own new branch with its own pull request.
- **Git, app repository** (`LDoomD/Week_4_Caregiving-Coordinator`, private): `main` at a2dbbee, includes pull requests 7 and 8. The local folder (`/Users/landodoom/Desktop/Week_4_Caregiving-Coordinator`) is on `main`. No open pull request when checked.
- **Memory notes** (project memory folder): app-repo-and-current-week (updated on 2026-11-30 with the narrowed scope).

## 9. Verification receipt
- **Outcomes and where each came from:** sections 1 and 2. Owner decisions are chat replies on 2026-11-30. Repository facts come from `gh` and `git` output on 2026-11-30. The Kanban facts come from the Notion connector query on 2026-11-30.
- **Checks run:** `check_handoff.py` on this report (result in the chat); `gh pr view` and `gh pr list` in both repositories; `git log` and `git status` in both repositories; the architecture gate and 21 hook tests in the app repository before pull request 8 was opened (gate PASS, 21 of 21).
- **What was read this session, in full:** every Week 4 file in `Resources/Week_4/`, including the Week 4 reference report; the four class sessions' Google Docs (11/2 and 11/7 and the 11/4 one with transcripts; the 11/5 doc has notes only and no transcript); the owner's vision and scope, roadmap, build plan, non-functional list, risk profile, positioning, epics lists, user stories, Epic 1 task pages and flows, Epic 3 flows and feature stories, the Notion backlog file, the remaining-work backlog and the competitive analysis 4 file; the Week 2 course page and templates; the architecture plan.
- **Not checked:**
  - Epic 3 task pages, lines 260 to 690.
  - The Week 2 lecture transcript, the Week 2 Premium page, the Market Research and Pitch Deck templates, and the files in `Resources/Week 2_3/Week 2 & 3_Course Overview_Docs`. The owner said to focus on Week 4.
  - The three master research reports and older market and audience files in `caregiving-coordinator/docs/clean-deliverables`.
  - Videos and pictures in the course pages and the Figma board. No video was watched.
  - Whether the owner's Notion board uses the same status names as the template. Only "Backlog" was seen.
  - The check on app pull request 8.
  - Whether Vercel kept a half-finished project, and whether GitHub Actions is free for this private repository.
  - Prices, free limits or data locations for any email service.
  - Whether the owner ticked steps 2, 3 and 4 on the Notion checklist.
  - The time each build step will take. The day split in section 0 is a proposal.
  - The Gemini notes and transcripts are machine-made and can contain errors.
- **How this prevents drift:** outcomes are tagged Approved or Proposed, the narrowed scope and the seven-day order are saved with their source, the owner-only decisions are listed in section 4, and the working rules name the mistakes the owner corrected today.
