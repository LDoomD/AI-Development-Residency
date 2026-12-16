# Handoff: Week 4, finish step 5 with part 4 (the layers) next (2026-12-15, twenty-first report)

Replaced by: `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-15-handoff-week-4-step-5-part-4-next-in-app-repo.md` (report 22, 2026-12-15). Report 22 adds the owner's decision on where files live, what each source is for (Notion, lecture notes, teacher example page, Figma), and links for every document.

Replaces: `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-09-handoff-week-4-step-5-part-4-next.md` (report 20) as the start point. Report 19, `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-09-handoff-week-4-figma-section-reference.md`, is not replaced. It stays as the reference for the teacher's Figma board. What changed since report 20: both pull requests it called open are now merged (app pull request 9 and course pull request 107). The Week 4 class sessions (11/2 lecture, 11/4, 11/5, 11/7) were read in full and saved as notes plus one reference file. The owner was confused by three kinds of numbers and asked for names and links. Every path in this report starts at the top folder of the course repository (`AI Developer Residency `). Paths in the app repository are written in plain text because that repository sits outside this one.

> Paste to start: "Read this handoff report, then the reference file named in section 8. Run git fetch in both repositories. Tell me in a few short, plain sentences where we are. Whenever you say a number, say which document it belongs to: my Notion checklist (steps), the architecture plan docs/architecture.md (parts), or the teacher's Figma board (frames), and give me the link. Then confirm I mean part 4 of the architecture plan, and ask the one A or B for how the scripts reach the database. Short sentences. Name the file or command behind every fact. Never make anything up. Ask before Firecrawl, Chrome or the browser pane. Ask before moving any card on my Notion Kanban board."

## 0. Start here
- **Where we are:** Week 4, building the owner's caregiving app. On the owner's Build and Launch Checklist (14 steps, Notion): steps 1 to 4 are done. **Step 5 ("Architect the app") is not finished.** Step 5 means filling docs/architecture.md. In that file, part 5 (business rules) is filled and merged. **Part 4 (layers), part 7 (four promises) and part 8 (how one request flows) are empty.** Part 9 (ADR list) is filled while writing the ADRs at step 6. No ADR exists yet.
- **What happened this session, in one sentence:** the owner asked for a full review, found that both pull requests were merged and the plan order was unclear to them, asked for the three numbering systems to be named with links, and had all four Week 4 class documents read in full and saved.
- **Next milestone:** fill part 4 of docs/architecture.md, then part 7, then part 8. Then the owner reads the whole plan and says yes. Then step 6 (the ADRs).
- **The owner said "Part four should be first" (2026-12-15).** Report 20 recorded the owner asking "i thought we finished part 4?" Part 4 of the plan is empty. Checklist step 4 is done. Confirm once which one they mean. See section 4, decision 1.
- **How the owner wants answers:** short, plain sentences, one A or B per message, name the document and give a link when you say a number, say done or not done plainly. The owner has ADHD and was confused again today by mixed numbers.

## 1. Locked outcomes
| Outcome | Tag | Where it lives |
|---|---|---|
| **Business rules are coded as Transaction Scripts** (option A). Shared helpers written once. Row Level Security as a second lock. No Domain Model, no Table Module, no separate service layer. | **Approved** (owner, 2026-12-09) | Part 5 of docs/architecture.md on app `main`. Merged in app pull request 9 (`gh pr list`, merged 2026-12-10). |
| The app is a **web app** (Next.js, Material UI, Vercel, Supabase). | **Approved** (owner, 2026-12-09) | `Resources/Week_4/Week 4 Coding Challenge - Code and Launch a Web App (Notion copy 2026-11-13).md`, lines 26, 29, 32, 47, 55, 56 |
| Follow the 14-step checklist in order. No day schedule. | **Approved** (owner, 2026-12-09) | Source: report 20, section 1 |
| The Week 4 build is narrowed to the foundation, the Breaks list (task 1.1.1) and the Paperwork list (task 1.2.2). | **Approved** (owner, 2026-11-30; confirmed 2026-12-09) | Part 10 of docs/architecture.md |
| Use `gh` in the terminal for GitHub. The GitHub plugin is skipped for good. | **Approved** (owner, 2026-12-09) | Source: report 20, section 1 |
| The app repository is the renamed Week 2 repository, `LDoomD/Week_4_Caregiving-Coordinator`, private. This differs from the teacher's "start a new repo" (11/7 01:02:53 and 01:41:17). The owner's choice stands. | **Approved** (owner, 2026-11-19) | `Resources/Week_4/MY STEPS - Week 4 Build and Launch the App (plain words, 2026-11-18).md`, line 11 |
| The Paperwork page is a hand-typed tracker. No scanning, no photo upload, no advice, no reminders. | **Approved** (owner, 2026-11-30) | docs/architecture.md part 2, Epic 1 section |
| Work is always in the owner's checklist order (5, then 6 and on). Inside step 5, fill the plan's parts in this order: 4, 7, 8. | **Proposed** (my reading of the plan file; the owner said part 4 first) | docs/architecture.md, parts 4, 7, 8 |
| Adding scanning or photo upload for paperwork. | **Proposed** (not in the plan; the owner asked a question, not for it) | Source: report 20, section 3 |
| Whether part 4 should say plainly that there is no separate service layer, given the lectures call the service layer its own layer. | **Proposed** (open, see section 4) | Section 2 below |

## 2. Key findings and data
Checked on 2026-12-15 unless a date is given.

**The three kinds of numbers (what confused the owner).**

| Document | What its numbers are | Link |
|---|---|---|
| Build and Launch Checklist (Notion, the owner's tick-off copy) | 14 steps | https://app.notion.com/p/d929219a469182e580b301c1e92cc0f7 |
| Architecture plan, the file docs/architecture.md in the app repository | 10 parts | https://github.com/LDoomD/Week_4_Caregiving-Coordinator/blob/main/docs/architecture.md |
| The teacher's Figma board, Week 4 section | Frames, and a nine-step method inside two frames | https://www.figma.com/board/HcDDdEGAnikTImO8v7UPMp/Orlandos-AI-Dev-Residency-Work?node-id=3089-14568 |

I did not test the Figma link. I did not make links to single frames. The frames that matter for part 4 are "Layers of Software Architecture" and "Three Approaches to Architecting Business Logic in the Domain Layer."

**Where things stand.**

| Finding | Source | Confidence |
|---|---|---|
| App pull request 9 and course pull request 107 are merged (2026-12-10). App `main` is at 24df7b6. Course `origin/main` is at 0179ef2. No course pull request is open. | `gh pr list` in both repositories, `git log origin/main` | Authoritative |
| Notion checklist ticks steps 1 to 4 and nothing after. The page was last edited 2026-11-25. | Notion fetch of the checklist copy | Authoritative |
| Notion Kanban board has 11 cards, all in Backlog. No card moved. | Notion query of the board's database | Authoritative |
| In docs/architecture.md on app `main`: part 4 "To fill together"; part 5 filled; part 6 filled; part 7 "To fill together"; part 8 "To fill together"; part 9 "No ADRs exist yet." The folder docs/adr does not exist. | Read of the file from `origin/main`, all 260 lines | Authoritative |
| Report 20 passes `check_handoff.py`. It is the newest report on GitHub `main`. Reports on `origin/main` from 2026-12-09 are 18, 19 and 20. | `check_handoff.py`, `git ls-tree` | Authoritative |
| The owner referred to "the handoff report on GitHub I directed you to." I could not tell which report that means. I compared report 20 only to the skill's template (all ten sections present). | Chat 2026-12-15 | Open |

**What the four Week 4 class sessions say (full detail in the reference file, section 8).**

| Finding | Source | Confidence |
|---|---|---|
| The teacher names five layers: presentation, service, domain, data source, database. They must stay separate. The data source layer talks only to the domain layer. Business logic lives in the domain layer. The service layer is the middle layer (HTTP requests and responses, the "wait staff"). | 11/2 lecture, 00:44:01 to 00:49:26; 11/7 quizzes at 00:47:10 and 00:48:40 | Credible secondary (machine transcript) |
| **A difference to decide.** The lectures treat the service layer as its own layer. Part 5 of the plan says "No separate service layer," based on the board's text. The board allows both. | Reference file, section 4; part 5 of docs/architecture.md | My reading |
| The teacher lists four parts of technical architecture: layers, software patterns, business logic, and network technology (the internet, the database, the servers). The plan has no part with that name. Part 2 covers the three tiers. Whether that is enough is unchecked. | 11/7 00:24:08 to 00:29:39 | Credible secondary |
| Four promises: 11/2 says maintainability, security, scalability, reliability. 11/7 says reliability, scalability, **performance** and security. Not resolved. Part 7 of the plan uses the first set. | 11/2 00:34:24; 11/7 01:47:23 | Credible secondary |
| No session names a software pattern. About 12 to 15 exist (11/2 00:48:06). No session says "at least three ADRs," a diagram requirement, a due date or the 14-step checklist. | The four notes files | Credible secondary |
| The three launch orders differ: the teacher's spoken list (ADRs seventh), the board's 14 frames (ADRs last), and the owner's checklist (ADRs sixth). The owner follows the checklist. | Reference file, section 3 | Credible secondary |
| Teacher's ADR method: one decision at a time, outcome first, options with strengths and weaknesses, the human decides, one page per ADR, and "It's not going to take 20 minutes." | 11/4 00:32:09 to 00:49:31 | Credible secondary |
| Build lessons from a student (not checked against Supabase's own pages): refresh the sign-in with a server-side client and middleware so Row Level Security works; ordinary requests never use the service role key; Supabase's built-in email goes only to team members, about two an hour. | 11/7 02:12:16 to 02:38:47 | Estimate until checked |
| The Figma board and the lectures cover the same topics. No note names a frame by title. Frames no session discussed: Fowler's ten lessons, "When Something Breaks," the three business-logic approaches by name, and some others listed in the reference file. | Reference file, section 3 | My reading |
| 11/5 has Gemini's notes only, no transcript. 11/2 Gemini notes mention a pitch deck, 25 ADRs and a 900-row data set that are not in the transcript. | Notes files 01 and 03 | Authoritative for what the files hold |

## 3. Excluded and deferred
- **Scanning or photographing paperwork.** Not in the plan. A later release unless the owner decides otherwise.
- **A native phone app or a Progressive Web App.** Not asked for.
- **A separate service layer.** Decided against in part 5 unless a need appears. The difference with the lectures is an open decision (section 4), not a reversal.
- **Epics 2, 4, 5 and 6, Epic 3's build, the four paused Epic 1 tasks, the outside email service, "Forgot password," the second-person join, two-step sign-in, parked ideas, bonus and advanced homework.** Not built in Week 4. Source: report 18, section 3.
- **The GitHub plugin and the seven-day order.** Dropped. Do not bring them back.
- **Remote Control on the owner's phone.** Blocked by the organization's policy. The way to continue is a new session with this report.
- **Watching the class videos, and the NotebookLM links.** Not done. The owner chose never to use NotebookLM for research.
- **Owner-only items:** the "What I Did" and "What I Learned" summary (no AI), emailing the submission, ticking Notion checklist steps, merging pull requests. Claude never writes the summary and never merges.

## 4. Open decisions
The next session must not decide these alone.
1. **Confirm "part 4."** The owner said "Part four should be first" but has not confirmed after hearing that part 4 of the plan is empty and checklist step 4 is done. Ask once, using the three-numbers table in section 2.
2. **How the scripts reach the database (part 4, and a layer ADR).** The board pairs Transaction Scripts with simple database helpers called gateways (Table Data Gateway or Row Data Gateway). The owner has not been asked. Ask as one A or B with plain trade-offs and a recommendation marked as mine. I did not read the pages on the two gateways beyond the board's text. Supabase's own query tools may change the choice. I am guessing and have not checked.
3. **Should part 4 say plainly "no separate service layer"?** The lectures treat the service layer as its own layer. Part 5 says none is needed. Ask after decision 2.
4. **Is part 2 enough for the network technology the teacher counts as the fourth part?** Check before the owner approves the plan. The board's nine-step method has a "network" step (step 8). Part 8 (one request) may cover it.
5. **Which wording for the four promises in part 7:** "maintainable" (11/2, the board) or "performance" (11/7). Ask when part 7 comes up.
6. **Which ADRs beyond the three required** (Next.js with Material UI, Vercel, Supabase). Candidates: business rules (decided, needs writing), how scripts reach the database, region or data location, email confirmation. Confirm the list before writing.
7. **Do the helper patterns (Strategy, Adapter, State Machine) apply?** No answer found. Ask when the board's step 4 comes up.
8. **What the main caregiver can do to invited relatives.** Not found. Read the Epic 3 task pages first. Inviting is not built in Week 4.
9. **Whether to add scanning or photo upload for paperwork.** Do not add it without a clear yes.
10. **Whether to commit the new files and open a course pull request.** The reference file and the four notes files are untracked on the old branch `week-4-figma-section-reference-2026-12-09`, which is already merged. Ask once. Use a new branch and one pull request. The owner merges.
11. **Which "handoff report on GitHub" the owner meant.** Ask for the link or file name.
12. **The remaining open decisions from report 18, section 4** are unchanged: how the teacher opens the private repository (before step 14), which Kanban status to use, the main menu, which migration holds the Epic 1 tables, private-records rule T4.1.4, the † rows, whether to add `npm ci`, lint and build to the GitHub check, the stale build plan line about branch protection, the Epic 1 versus Epic 3 order note, and the course due date.

## 5. Bridge to the next milestone
| This output | Goes into | Why |
|---|---|---|
| The board's "Layers of Software Architecture" and the teacher's five layers (11/2) | Part 4 of docs/architecture.md | Part 4 is next and empty |
| Part 5 (Transaction Scripts) and the board's gateway pairing | Part 4, and an ADR on how scripts reach the database | Decision 2 |
| The four promises (11/2, board) and the sources named in part 7 (T4, T5, T6, risk profile) | Part 7 | Part 7 is empty |
| The 11/2 request walk-through and the board's "How the Web Works" | Part 8 | Part 8 is empty |
| The teacher's ADR method (11/4) and the ADR template | Step 6, docs/adr (does not exist yet, app repository) and part 9 | One ADR per big decision |
| The student's Supabase lessons (11/7) | Steps 7 to 9, verify against Supabase's own pages first | Sign-in, Row Level Security, email limits |

## 6. First steps
1. Run `git fetch` in both repositories. Say in one line whether any pull request is open. The course folder is on the merged branch `week-4-figma-section-reference-2026-12-09` with untracked files (the reference file and four notes files). Do not discard them. The app folder (/Users/landodoom/Desktop/Week_4_Caregiving-Coordinator) was on the merged pull request 9 branch. Check `git status` there, then, with the owner's yes, `git switch main` and `git pull --ff-only`.
2. Read this report, then the reference file in section 8. Say in a few short sentences where we are. Name the document each number belongs to and give the link.
3. Ask decision 1 (confirm part 4). Then ask decision 2 (A or B on gateways). One question per message.
4. After the answers, fill part 4 on a new branch in the app repository (never `main`). Show the text to the owner before saving. Cover the layers, and say how decisions 3 and 4 are handled. Run `node .claude/skills/judge-arch/scripts/arch-gate.mjs --root .` and the hook tests (`node --test --test-reporter=tap .claude/skills/judge-arch/test/*.test.mjs`). Open a pull request with `gh pr create`. The owner merges.
5. Continue with part 7, then part 8, one at a time, using the board text in `Resources/Week_4/Week 4 Figma Section - Full Text (Figma board read 2026-12-09).md` and the reference file.
6. When step 5 is done and the owner says yes to the whole plan, write the ADRs one at a time from `Resources/Week_4/Architecture Decision Record (ADR) Template (Notion copy 2026-11-13).md`. Apply `architectural-decision-records`. Make docs/adr in the app repository. With the owner's yes, add the ADR line to the app's CLAUDE.md.
7. Before the next checklist step, check that the last pull request is merged and say one line if it is not.

## 7. Working rules
Full rules: `caregiving-coordinator/CLAUDE.md`, the project memory index, report 18 section 7 and report 20 section 7.
- **Never make anything up.** Name the file or command behind every fact. If not found, say "I did not find this" or "I am guessing."
- **Say which document every number belongs to, and give the link.** On 2026-12-15 I wrote "5, then 7, then 8" and mixed checklist steps with plan parts. The owner could not follow it. Name the document: checklist step, plan part, or board frame.
- **Never say a part is finished if the file still says "To fill together."**
- **Read the newest saved report first.** Check `git fetch` and `gh pr list` before saying a pull request is open.
- **One A or B decision per message.** Short, complete sentences. Show text to the owner before saving it.
- **Every task gets a new branch and one pull request.** The owner merges. Never run `gh pr merge`. Never commit to `main`.
- **Ask before** Firecrawl, Chrome, the browser pane, changing GitHub settings, or moving a Notion card.
- **Questions get answers, not edits.** Do not write a report unless asked.
- **The owner writes "What I Did" and "What I Learned."** Claude never writes them.
- **Fake data only. No secret keys. No em dashes in submitted work.**
- **Skills:** `enterprise-architecture-standards` for step 5, `architectural-decision-records` for step 6, `security-review` and `owasp-secure-coding-bdd` for step 9. Say which skills were applied or judged not relevant before calling work done.

## 8. Where things live
- **Reference file for the class sessions (read this):** `Resources/Week_4/Week 4 Working Sessions - Reference for Homework and Requirements (read 2026-12-15).md`.
- **The four detailed notes files:** in the folder `Resources/Week_4/Working Session Notes (read 2026-12-15)/`. Their names start with 01 (11/2 lecture), 02 (11/4), 03 (11/5, notes only) and 04 (11/7). Open the one the owner asks about.
- **Report 19 and the full Figma text:** `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-09-handoff-week-4-figma-section-reference.md` and `Resources/Week_4/Week 4 Figma Section - Full Text (Figma board read 2026-12-09).md`.
- **Earlier reports:** `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-09-handoff-week-4-step-5-part-4-next.md` (report 20, replaced by this one), `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-09-handoff-week-4-step-6-adrs-next.md` (report 18) and `Resources/Week_4/Week 4 Reference Report - Figma, Notion and Checklist Review (2026-11-25).md`.
- **The course page, steps page and checklist:** `Resources/Week_4/Week 4 Coding Challenge - Code and Launch a Web App (Notion copy 2026-11-13).md`, `Resources/Week_4/MY STEPS - Week 4 Build and Launch the App (plain words, 2026-11-18).md`, `Resources/Week_4/Build and Launch Checklist (Notion copy 2026-11-13).md`. The owner's tick-off copy: https://app.notion.com/p/d929219a469182e580b301c1e92cc0f7
- **Templates and teacher examples:** `Resources/Week_4/Architecture Decision Record (ADR) Template (Notion copy 2026-11-13).md`, `Resources/Week_4/Database Design Template (Notion copy 2026-11-13).md`, `Resources/Week_4/WEEK 4 Example - Architecture (Notion copy 2026-11-13).md` (formats only, never copy).
- **The security paper:** `caregiving-coordinator/docs/security-paper/paper-final-2026-11-19.md`.
- **The architecture plan:** app repository, docs/architecture.md, on `main`. Part 5 is filled. Parts 4, 7, 8 and 9 are unfilled. Specs copies: app repository, docs/specs.
- **Class Google Docs** (opened with the Google Drive connector; ids are in the reference file, section 1).
- **Kanban board (Notion):** https://app.notion.com/p/0579219a469182f1954401f71214631a (11 cards, all Backlog).
- **The board:** https://www.figma.com/board/HcDDdEGAnikTImO8v7UPMp/Orlandos-AI-Dev-Residency-Work?node-id=3089-14568
- **Git, course repository** (`LDoomD/AI-Development-Residency`, public): `origin/main` at 0179ef2. The local folder is on the merged branch `week-4-figma-section-reference-2026-12-09`. Untracked and not committed: the reference file, the notes folder, and this report.
- **Git, app repository** (`LDoomD/Week_4_Caregiving-Coordinator`, private): `main` at 24df7b6. docs/adr does not exist yet.
- **Memory notes:** app-repo-and-current-week has not been updated for the Transaction Scripts decision. Ask the owner before updating memory.

## 9. Verification receipt
- **Outcomes and where each came from:** owner decisions come from chat on 2026-12-09 and 2026-12-15 and from reports 18 to 20. Repository facts come from `gh` and `git` run on 2026-12-15. Notion facts come from the Notion connector on 2026-12-15. The plan's state comes from a full read of docs/architecture.md on `origin/main`. The class-session findings come from four notes files I read in full, written by helper readers from the Google Docs.
- **Checks run:** `git fetch` and `gh pr list` in both repositories; `git ls-tree` on course `origin/main`; Notion fetch of the checklist and the Kanban board; `check_handoff.py` on report 20 (PASS) and on this report (result in the chat).
- **Not checked:**
  - **I did not read the four Google Docs myself.** Helper readers did. I did not check their notes line by line against the documents.
  - The class videos were not watched. The 11/5 session has no transcript.
  - The pictures on the Figma board, and whether the Figma link works.
  - Supabase's own pages (the student's sign-in and email lessons are unverified).
  - The Epic 3 task pages, so what the main caregiver can do to invited relatives is unknown.
  - Which report the owner meant by "the handoff report on GitHub."
  - Whether the owner's phone can reach any session. Remote Control is blocked.
  - The "Not checked" items in reports 18, 19 and 20 still apply.
- **How this prevents drift:** outcomes are tagged Approved or Proposed, excluded work is listed in section 3, owner-only decisions are listed in section 4, and the working rules name the mistake made today (mixed numbering).
