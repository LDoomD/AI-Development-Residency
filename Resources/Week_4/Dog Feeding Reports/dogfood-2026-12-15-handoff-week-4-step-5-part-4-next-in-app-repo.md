# Handoff: Week 4, start part 4 (the layers) of the architecture plan, working in the app repository (2026-12-15, twenty-second report)

Replaces: `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-15-handoff-week-4-step-5-part-4-next.md` (report 21) as the start point. Report 19, `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-09-handoff-week-4-figma-section-reference.md`, is not replaced. It stays as the reference for the Figma board. What changed since report 21: the owner decided where files live (section 1). The owner and I worked out what each source is for: Notion, the lecture notes, the teacher's example page and the Figma board (section 2). I read the whole Figma full-text file. The app repository was switched to `main` and pulled. The owner asked for every number to come with a document name and a link. Every path in backticks starts at the top folder of the course repository (`AI Developer Residency `, the name ends with a space). Paths inside the app repository are written in plain text because that repository sits outside this one.

> Paste to start: "Read the handoff report at /Users/landodoom/Desktop/AI Developer Residency /Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-15-handoff-week-4-step-5-part-4-next-in-app-repo.md (the folder name 'AI Developer Residency ' ends with a space). Then read the files in its section 8. Tell me in a few short, plain sentences where we are. Every time you say a number, say which document it belongs to (my Notion checklist steps, my architecture plan parts, or a Figma frame by its title) and give me the link. Then confirm I mean part 4 of the architecture plan, and ask the one A or B about how the scripts reach the database. Name the file or command behind every fact. Never make anything up. Ask before Firecrawl, Chrome or the browser pane. Ask before moving any card on my Notion Kanban board."

## 0. Start here
- **Where we are:** Week 4, building the owner's caregiving app. On the Notion Build and Launch Checklist (14 steps), steps 1 to 4 are done. **Step 5, "Architect the app," is not finished.** Step 5 means filling the plan file docs/architecture.md in the app repository. In that file, part 5 (business rules) is filled and merged. **Part 4 (layers), part 7 (four promises) and part 8 (how one request flows) are empty.** Part 9 (ADR list) is filled while writing the ADRs at checklist step 6. No ADR exists yet.
- **The owner said "step four" is next.** The owner is right that part 4 is next. It is part 4 of the plan, and it sits inside checklist step 5. Checklist step 4 ("Make the project") is already done. Confirm this once in one line (section 4, decision 1).
- **What happened this session, in one sentence:** the owner found that class notes and reports had been filed in the course repository, so we checked what the Week 4 pages and lectures say about repositories, read the whole Figma text, and agreed that graded work goes in the app repository while notes and reports stay local.
- **Next milestone:** fill part 4, then part 7, then part 8 of docs/architecture.md in the app repository. Then the owner reads the whole plan and says yes. Then checklist step 6 (the ADRs).
- **How the owner wants answers:** short, plain sentences, one A or B per message. Give a direct link for every document you name. Name Figma frames by their title on the board, never by a bare number. Say "checklist step," "plan part" or "Figma frame" every time. On 2026-12-15 the owner was angry twice at numbers and names with no link.

## 1. Locked outcomes
| Outcome | Tag | Where it lives |
|---|---|---|
| Graded Week 4 work (the plan, ADRs, database migrations, database diagram, SUBMISSION.md) is built in the app repository, `LDoomD/Week_4_Caregiving-Coordinator`. | **Approved** (owner, 2026-12-15, chat) | Chat 2026-12-15. Course requirements: `Resources/Week_4/Week 4 Coding Challenge - Code and Launch a Web App (Notion copy 2026-11-13).md`, lines 94 to 97 |
| Class-session notes, reference files and handoff reports stay **local** in the course folder `Resources/Week_4/`. They are not copied to the app repository. The owner said local, to spend fewer tokens. | **Approved** (owner, 2026-12-15, chat) | Chat 2026-12-15 |
| The new session works in the app repository folder (Desktop, Week_4_Caregiving-Coordinator). | **Approved** (owner, 2026-12-15, chat) | Chat 2026-12-15 |
| Business rules are coded as Transaction Scripts. Shared helpers written once. Row Level Security as a second lock. No Domain Model, no Table Module. | **Approved** (owner, 2026-12-09) | Part 5 of docs/architecture.md on app `main`, merged in app pull request 9. Source: report 21, section 1 |
| The Notion checklist sets the order of work. The Figma board and the lecture notes supply content. The teacher's example page supplies the layout of the plan. | **Proposed** (my reading. The owner said it "makes a lot more sense" but did not formally approve) | Section 2, table "What each source is for" |
| The Figma board "Orlandos AI Dev Residency Work" is a direct copy of the teacher's board. | **Approved as the owner's statement** (owner, 2026-12-15). I did not compare the two boards line by line. | Chat 2026-12-15 |
| ADRs are saved as files in the folder docs/adr in the app repository. At least three are required: Next.js with Material UI, Vercel, Supabase. | **Approved** (course rule, not an owner choice) | `Resources/Week_4/Week 4 Coding Challenge - Code and Launch a Web App (Notion copy 2026-11-13).md`, lines 94 and 105; board text, `Resources/Week_4/Week 4 Figma Section - Full Text (Figma board read 2026-12-09).md`, line 794 |
| Part 4 says plainly: no separate service layer for now, add a thin one later only if a need appears. | **Proposed** (my recommendation; owner has not been asked) | Board text, same file, line 397; part 5 of docs/architecture.md |
| Part 7 uses the board's four promises: reliability, scalability, maintainability, security. | **Proposed** (owner has not been asked) | Source: board text, same file, line 101 |
| Other outcomes from report 21 still stand: web app on Next.js, Material UI, Vercel and Supabase; follow the 14-step checklist in order, no day schedule; the build is narrowed to the foundation, the Breaks list (task 1.1.1) and the Paperwork list (task 1.2.2); use `gh` for GitHub; the Paperwork page is a hand-typed tracker with no scanning. | **Approved** (owner, 2026-11-30 to 2026-12-09) | Source: `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-15-handoff-week-4-step-5-part-4-next.md`, section 1 |

## 2. Key findings and data
Checked on 2026-12-15.

**What each source is for.** This answers "are we following Notion or Figma?"

| Source | Its job | What it controls for us | Link |
|---|---|---|---|
| Notion homework page, "Week 4 Coding Challenge" | What is required | The deliverables and the rules | https://tech-fleet-community-dao.notion.site/Week-4-Coding-Challenge-Code-and-Launch-a-Web-App-for-People-with-ADHD-to-Budget-f4b1a3bddce583c1a1ed0161a0078312 |
| Notion "Build and Launch Checklist" (owner's tick-off copy) | The order of work, 14 steps | We follow this. Steps 1 to 4 are ticked. | https://app.notion.com/p/d929219a469182e580b301c1e92cc0f7 |
| Notion "WEEK 4 Example - Architecture" (teacher's example) | The layout of the plan | docs/architecture.md copies its 10 parts. Its part 4 says: "Presentation, domain (the business rules), and data layers. The one rule that matters most: the business rules never depend on the screen or the web." | https://app.notion.com/p/00e9219a46918328addd81a17880900c |
| Figma board, section "Section 35" | What to put inside each part | The wording for parts 4, 7 and 8, and the nine-step method | https://www.figma.com/board/HcDDdEGAnikTImO8v7UPMp/Orlandos-AI-Dev-Residency-Work?node-id=3089-14568 |
| Notion "Week 4 - Web Coding Lecture Notes" | The same lecture material as the teacher's Figma board | Its header says it is a word-for-word copy of the Week 4 row of the teacher's FigJam board | https://app.notion.com/p/7eb9219a469182888be281b0505f49c8 |

Source for the third row: `Resources/Week_4/WEEK 4 Example - Architecture (Notion copy 2026-11-13).md`, lines 35 to 39. Source for the last row: `Resources/Week_4/Week 4 - Web Coding Lecture Notes (Notion copy 2026-11-13).md`, line 9. Source for the Checklist and homework rows: `Resources/Week_4/Build and Launch Checklist (Notion copy 2026-11-13).md` and the course page.

The teacher's own FigJam board, "Fall 2026 AI Development Residency, Class Lecture and Working Sessions," is a second board: https://www.figma.com/board/mqryoCyR9mAw3v6kyDlmes/Fall-2026-AI-Development-Residency---Class-Lecture-an-Working-Sessions?node-id=2192-3744 (Source: lecture notes file, line 23). I did not open it. I did not compare it with the owner's board.

**Other Notion pages.**

| Page | Link |
|---|---|
| Build and Launch Checklist (Notion copy, saved file's source) | https://app.notion.com/p/7b19219a469183899c040148cd01d130 |
| Owner's copy of the homework page | https://app.notion.com/p/1169219a469182f2991f8174d94f2e4a |
| WEEK 4 Example (teacher's whole example) | https://app.notion.com/p/0b19219a46918222b19c0101d77d3f17 |
| WEEK 4 Example - ADRs | https://app.notion.com/p/0f29219a4691835c8077816bf784f9ef |
| Architecture Decision Record (ADR) Template | https://app.notion.com/p/78e9219a46918245a06e01228acef443 |
| Kanban board (11 cards, all Backlog) | https://app.notion.com/p/0579219a469182f1954401f71214631a |

**Which Figma frame feeds which plan part.** Frame links use the file key and the frame's node id from report 19. I did not test them.

| Figma frame (title on the board) | Feeds | Link |
|---|---|---|
| Layers of Software Architecture | Plan part 4 | https://www.figma.com/board/HcDDdEGAnikTImO8v7UPMp/Orlandos-AI-Dev-Residency-Work?node-id=3079-10523 |
| The Language of Change from ProblemOps Applied to Technical Architecture (nine-step method, including "Architect the presentation layer," "Architect the data source layer," "Architect the domain layer," "Architect the network") | Plan parts 4, 5 and 8, and ADRs | https://www.figma.com/board/HcDDdEGAnikTImO8v7UPMp/Orlandos-AI-Dev-Residency-Work?node-id=3079-10842 |
| What does "Enterprise ready" mean to the Technical Architect? | Plan part 7 | https://www.figma.com/board/HcDDdEGAnikTImO8v7UPMp/Orlandos-AI-Dev-Residency-Work?node-id=3079-9602 |
| Three Approaches to Architecting Business Logic in the Domain Layer | Plan part 5 (done) | https://www.figma.com/board/HcDDdEGAnikTImO8v7UPMp/Orlandos-AI-Dev-Residency-Work?node-id=3079-10607 |
| Web Servers and Database Servers | Plan part 2 (done) | https://www.figma.com/board/HcDDdEGAnikTImO8v7UPMp/Orlandos-AI-Dev-Residency-Work?node-id=3079-9291 |
| "ADHD BUDGET APP on the Internet," inside the section "How the Web Works" | Plan part 8 | No frame link found. Open the section link above and look for the title. |
| Architectural Decision Records | Checklist step 6 | No frame link found. Same. |

Source for node ids: `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-09-handoff-week-4-figma-section-reference.md`, section 2 table.

**The plan file, part by part.** File: https://github.com/LDoomD/Week_4_Caregiving-Coordinator/blob/main/docs/architecture.md (Source: full read of the file, 260 lines, `origin/main`).

| Plan part | State | Line link |
|---|---|---|
| 1. What we're building | Filled | https://github.com/LDoomD/Week_4_Caregiving-Coordinator/blob/main/docs/architecture.md#L15 |
| 2. Where the app lives (three tiers) | Filled | https://github.com/LDoomD/Week_4_Caregiving-Coordinator/blob/main/docs/architecture.md#L33 |
| 3. Technology decisions | Filled | https://github.com/LDoomD/Week_4_Caregiving-Coordinator/blob/main/docs/architecture.md#L140 |
| **4. How the code is organized (the layers)** | **Empty ("To fill together")** | https://github.com/LDoomD/Week_4_Caregiving-Coordinator/blob/main/docs/architecture.md#L155 |
| 5. Software pattern, with the business-rules choice | Filled | https://github.com/LDoomD/Week_4_Caregiving-Coordinator/blob/main/docs/architecture.md#L159 |
| 6. Data architecture | Filled | https://github.com/LDoomD/Week_4_Caregiving-Coordinator/blob/main/docs/architecture.md#L182 |
| **7. The four enterprise promises** | **Empty** | https://github.com/LDoomD/Week_4_Caregiving-Coordinator/blob/main/docs/architecture.md#L213 |
| **8. How one request flows end to end** | **Empty** | https://github.com/LDoomD/Week_4_Caregiving-Coordinator/blob/main/docs/architecture.md#L222 |
| 9. Decision log (ADRs) | "No ADRs exist yet." Filled at step 6. | https://github.com/LDoomD/Week_4_Caregiving-Coordinator/blob/main/docs/architecture.md#L226 |
| 10. Open decisions | Filled | https://github.com/LDoomD/Week_4_Caregiving-Coordinator/blob/main/docs/architecture.md#L230 |

**What the Figma text says (I read the whole file, lines 1 to 884).** The file: `Resources/Week_4/Week 4 Figma Section - Full Text (Figma board read 2026-12-09).md`. Its header says the pictures on the board were not captured, and the "What lives here:" lists inside the layer boxes did not come through.

| Finding | Source | Confidence |
|---|---|---|
| The board's cake picture lists five layers: Presentation, Service, Domain, Data Source, Database. Its own heading says "four layers." | Same file, lines 404 to 410 | Authoritative |
| A layer is a group of code with one job. Each layer uses only the layer below it. The domain and data source layers must never depend on the presentation layer. A layer is about how code is organized. A tier is a separate machine. | Same file, line 397 | Authoritative |
| On the service layer: "An app built only from Transaction Scripts usually does not need one, because each script already acts as the front door for its own action." Fowler's advice is to keep it as thin as possible and add it only when needed. This fits part 5 and removes most of the difference noted in report 21. | Same file, line 397 | Authoritative |
| Five "DON'T" rules: no business rules in the screens; the rules and data must not depend on the screens; do not spread the app across more servers than needed; do not write the same rule in two places; do not let the screen talk to the database directly. | Same file, lines 398 to 403 | Authoritative |
| Nine-step method, frame "Architect the data source layer": "Match it to your step 5 choice: Transaction Scripts → Gateways." The produced item is "how the app reaches the database, and an ADR." The board says gateways are "Table Data Gateway or Row Data Gateway." | Same file, lines 559 to 563 and line 501 | Authoritative |
| Frame "Architect the presentation layer": keep business rules out of the screens, never let the screen talk to the database directly. Produces technical requirements and an ADR. | Same file, line 558 | Authoritative |
| Frame "Architect the domain layer": add a thin Service Layer on top only if a need calls for it. Simple rules lead to Transaction Scripts. | Same file, lines 573 to 576 | Authoritative |
| Frame "Architect the network": decide where each layer runs (screens in the browser, server code on Vercel, database on Supabase). Draw how a request moves from browser to server to database and back. Use HTTPS. Keep secret keys on the server. Put the server and database in the same region. Decide how long to wait and what to do when a call fails. Produces a diagram and an ADR. | Same file, line 582 | Authoritative |
| Frame "Choose the appropriate software patterns": helper patterns named are Strategy (one job, many ways), Adapter (talking to an outside service) and State Machine (something that moves through stages). Produces a list of patterns and an ADR for each. | Same file, lines 584 to 591 | Authoritative |
| The four promises: reliability, scalability, maintainability, security. | Same file, line 101 | Authoritative |
| Request flow for part 8: the browser asks, DNS finds the server, the web server on Vercel runs a script and sends a SQL query to the database server on Supabase, the database returns the result, the web server sends the HTTP response, and the browser shows the page. | Same file, lines 705 to 713 | Authoritative |
| The board says not to keep the only copy of an ADR in Notion, Google Docs, FigJam or on your own computer. ADRs go in docs/adr in the repository. | Same file, line 794 | Authoritative |
| The board lists "Code files in a new GitHub repo" under Code. | Same file, line 828 | Authoritative |
| The Figma board does not describe the Row Data Gateway beyond its name. I did not find a description of it in this file. The Table Data Gateway is described as "a helper that runs the database queries and hands back the record sets." | Same file, line 484 | Authoritative |

**What the lectures say about Figma versus Notion** (from the notes files, not the raw transcripts).

| Finding | Source | Confidence |
|---|---|---|
| 11/4, 00:16:57: the lecture file is too large to attach, so Morgan says to try the FigJam file instead. | `Resources/Week_4/Working Session Notes (read 2026-12-15)/02 - 11-04 Working Session - ADRs and architecture decisions with Claude.md`, line 23 | Credible secondary |
| 11/5: Morgan will post the session prompts in Figma, so people who miss a session can catch up. | `Resources/Week_4/Working Session Notes (read 2026-12-15)/03 - 11-05 Working Session - ADRs and architecture decisions with Claude.md`, lines 26 and 41 | Credible secondary |
| 11/7: Morgan tells a student that the lecture notes and the FigJam are the same. | `Resources/Week_4/Working Session Notes (read 2026-12-15)/04 - 11-07 Working Session - students working out loud.md`, line 94 | Credible secondary |
| Morgan has students give Claude Notion links ("read these pages"). On 11/4 he builds the architecture document and the ADRs in Notion. The 11/5 notes say the demo wrote ADRs in Notion while also saying ADRs travel with the code, and "these two statements are not reconciled." The homework page and the board say the repository. Follow the repository. | Notes 02 line 18 and line 60; notes 03 line 69; notes 04 line 111 | Credible secondary |
| About repositories: the homework page says "Use this same repository. Do not make a new one." Morgan said "New repo" on 11/7 (01:02:53 and 01:41:17). The board says "a new GitHub repo." The owner's repository was created 2026-11-16 as the Week 2 repository and then renamed, so it fits both readings. | Course page, line 36; notes 04 lines 42, 58, 108; board text line 828; `Resources/Week_4/MY STEPS - Week 4 Build and Launch the App (plain words, 2026-11-18).md`, line 11 | Credible secondary |

**State of the repositories (2026-12-15).**

| Item | State | Source |
|---|---|---|
| App repository, local folder Desktop, Week_4_Caregiving-Coordinator | Switched to `main` and pulled with `git pull --ff-only`. Now at 24df7b6 (merge of app pull request 9). No uncommitted changes. No new branch made. docs/adr does not exist yet. | `git status`, `git switch main`, `git pull --ff-only` run on 2026-12-15 |
| Course repository, `LDoomD/AI-Development-Residency` | Course pull request 108 (the four notes files, the reference file, report 21 and a "Replaced by" line on report 20) was merged on 2026-12-15. `origin/main` is at b76ee7e. | Source: `gh pr view 108`, `git log origin/main` |
| Course folder, local | On the branch `week-4-handoff-report-22-2026-12-15`, made from `origin/main`. This report 22 and the "Replaced by" line on report 21 are committed on it. The branch was pushed and a course pull request was opened for it. The owner merges it. Check with `gh pr list` whether it is merged. | Source: `git status -sb`, `git log` |

## 3. Excluded and deferred
- **Everything listed in section 3 of report 21 stays excluded:** scanning or photographing paperwork, a native phone app, Epics 2, 4, 5 and 6, the four paused Epic 1 tasks, outside email service, "Forgot password," two-step sign-in, parked ideas, the GitHub plugin, the seven-day order, Remote Control on the owner's phone, class videos and NotebookLM. Source: `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-15-handoff-week-4-step-5-part-4-next.md`, section 3.
- **Copying class notes, the reference file or reports into the app repository.** The owner said keep them local (2026-12-15). They do not come back unless the owner asks.
- **Reading the raw class transcripts and watching the videos.** Not done. The notes files stand in for them.
- **Owner-only items:** the "What I Did" and "What I Learned" summary (no AI), emailing the submission, ticking Notion checklist steps, merging pull requests. Claude never writes the summary and never merges.

## 4. Open decisions
The next session must not decide these alone. Ask one at a time.

1. **Confirm which "part 4" the owner means.** Why it matters: the owner said "step four" is next. Checklist step 4 ("Make the project") is already done. Part 4 of the plan (the layers) is empty. Choices: part 4 of the plan (my reading, and the work that is next) or something else. After the answer: if it is the plan's part 4, go to decision 2.
2. **How the scripts reach the database (part 4, and an ADR).** Why it matters: it sets how the Transaction Scripts from part 5 talk to Supabase, and it decides the shape of the code. The board says "Transaction Scripts → Gateways" and names two kinds: Table Data Gateway (one helper per table that runs the queries) and Row Data Gateway. The board does not describe the Row Data Gateway. Ask as one A or B between the two, in plain words. Say which part of the choice comes from the board and which from outside knowledge. Do not recommend until part 6 of docs/architecture.md (the tables) has been read. If the owner wants no named gateway, record that as an ADR too. After the answer: write the choice into part 4 and plan an ADR.
3. **Whether part 4 says plainly "no separate service layer for now."** Why it matters: the teacher's lectures call the service layer its own layer (report 21, section 2). The board says an app built only from Transaction Scripts usually does not need one. Choices: A, say it plainly and add a thin one later only if a need appears (my recommendation); B, draw all five layers including a thin service layer now. After the answer: write it into part 4. If B, part 5 needs a small edit.
4. **Is part 2 enough for network technology?** Why it matters: the teacher counts network technology as a fourth part of technical architecture. The board's "Architect the network" frame wants a diagram of where each layer runs and an ADR. Check whether part 2 and part 8 together cover it. If not, ask the owner whether to add the diagram to part 8.
5. **Wording for the four promises in part 7.** The board says reliability, scalability, maintainability, security. The 11/7 session said "performance" in place of one of them. Recommend the board's wording. Ask when part 7 comes up.
6. **Which ADRs beyond the three required** (Next.js with Material UI, Vercel, Supabase). Candidates: business rules (decided, needs writing), how scripts reach the database, the network and region choice, email confirmation. Confirm the list before step 6.
7. **Do the helper patterns Strategy, Adapter and State Machine apply to the Week 4 build?** No answer found. Ask when the board's pattern frame comes up.
8. **What the main caregiver can do to invited relatives.** Not found. Read the Epic 3 task pages first. Inviting is not built in Week 4.
9. **Merging the course pull request for this report.** The owner said yes to committing it and opening the pull request (2026-12-15). It is the owner's to merge. Check `gh pr list` and say one line if it is still open.
10. **Items 11 and 12 of report 21, section 4** are unchanged. These are: which "handoff report on GitHub" the owner meant, and the leftover decisions from report 18 (private repository access for the teacher, Kanban status, main menu, migration for Epic 1 tables, the † rows, GitHub check steps, the stale branch-protection line, the Epic 1 versus Epic 3 order note, the course due date).

## 5. Bridge to the next milestone
| This output | Goes into | Why |
|---|---|---|
| Figma frame "Layers of Software Architecture" (the five layers, the golden rule, the five DON'Ts) and the teacher's part 4 line | Part 4 of docs/architecture.md | Part 4 is next and empty |
| Figma frames "Architect the presentation layer," "Architect the data source layer" and "Architect the domain layer" | Part 4, and ADRs for the data source choice | The board says each layer decision produces an ADR |
| The answer to decision 2 (gateways) | Part 4 and an ADR | The board says "Transaction Scripts → Gateways" |
| Figma frame "What does Enterprise ready mean" and the sources named in part 7 (T4, T5, T6 in docs/specs and docs/risk-profile.md) | Part 7 | Part 7 is empty |
| Figma frame "ADHD BUDGET APP on the Internet" and the frame "Architect the network" | Part 8 | Part 8 is empty. The network frame also asks for a diagram. |
| The teacher's ADR method (11/4) and the ADR template | Checklist step 6, docs/adr (does not exist yet) and part 9 | One ADR per big decision |
| The student's Supabase lessons (11/7) | Checklist steps 7 to 9, after checking Supabase's own pages | Sign-in, Row Level Security, email limits |

## 6. First steps
1. Open the session in the app repository folder (Desktop, Week_4_Caregiving-Coordinator). Run `git fetch` and `git status`. Confirm `main` is at 24df7b6 or newer and clean. Run `gh pr list` in both repositories and say in one line whether any pull request is open. Check whether the course branch for this report has been pushed and merged (section 8). Do not discard anything.
2. Read this report. Read the app repository's own CLAUDE.md and README.md (not read this session) and all of docs/architecture.md. Read the Figma text file named in section 2, lines 389 to 410, 554 to 591 and 101. Read the reference file in section 8. Optional: grep the Notion lecture notes for "Gateway" and "Layers of Software Architecture" (the file is over 2,300 lines and was not read in full).
3. Tell the owner in a few short sentences where we are. Name the document each number belongs to and give the link from section 2.
4. Ask decision 1 in one line. Then ask decision 2 as one A or B.
5. After the answers, make a new branch in the app repository (never `main`). Draft part 4 and show the text to the owner before saving. Cover the layers, and say how decisions 3 and 4 are handled. Run the architecture gate and the hook tests the app's CLAUDE.md names (report 21 listed `node .claude/skills/judge-arch/scripts/arch-gate.mjs --root .` and `node --test --test-reporter=tap .claude/skills/judge-arch/test/*.test.mjs`; confirm them in the app's CLAUDE.md). Open a pull request with `gh pr create`. The owner merges. Never run `gh pr merge`.
6. Continue with part 7, then part 8, one at a time, in the same loop.
7. When the owner says yes to the whole plan, they tick checklist step 5 in Notion. Then write the ADRs one at a time from the ADR template, with the `architectural-decision-records` skill, in docs/adr (make the folder). With the owner's yes, add the ADR line to the app's CLAUDE.md. The board gives the line: "Read every ADR in docs/adr before making changes, and write a new ADR for every big decision."
8. Before moving to the next checklist step, check that the last pull request is merged. Say one line if it is not.

## 7. Working rules
Full rules: `caregiving-coordinator/CLAUDE.md` (course folder), the app repository's own CLAUDE.md (not read this session), the project memory index, and report 21 section 7.
- **Never make anything up.** Name the file or command behind every fact. If it is not found, say "I did not find this" or "I am guessing."
- **Say which document every number belongs to, and give a direct link.** Use the words "checklist step" (Notion), "plan part" (docs/architecture.md) and "Figma frame" (by its title on the board). Never write a bare "step 5" or "part 4." The owner was angry twice on 2026-12-15 at unsourced numbers. Tables the owner reads need a link column.
- **Say which repository a file is in.** The app repository holds graded work. The course folder holds notes, references and reports.
- **Never say a part is finished if the file still says "To fill together."**
- **One A or B decision per message.** Short, complete sentences. Show text before saving it.
- **Every task gets a new branch and one pull request.** The owner merges. Never commit to `main`. Never run `gh pr merge`.
- **Read the newest saved report first. Run `git fetch` and `gh pr list` before saying a pull request is open.**
- **Ask before** Firecrawl, Chrome, the browser pane, changing GitHub settings, or moving a Notion card.
- **Questions get answers, not edits.** Do not write a report unless asked.
- **The owner writes "What I Did" and "What I Learned."** Claude never writes them.
- **Fake data only. No secret keys. No em dashes in submitted work.**
- **Skills:** `enterprise-architecture-standards` for plan parts 4, 7 and 8, `architectural-decision-records` for step 6, `security-review` and `owasp-secure-coding-bdd` for the build steps. Say which skills were applied or judged not relevant before calling work done.

## 8. Where things live
- **This report:** `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-15-handoff-week-4-step-5-part-4-next-in-app-repo.md`.
- **Reference file for the class sessions (read this):** `Resources/Week_4/Week 4 Working Sessions - Reference for Homework and Requirements (read 2026-12-15).md`.
- **The four detailed notes files:** in the folder `Resources/Week_4/Working Session Notes (read 2026-12-15)/`. Names start with 01 (11/2 lecture), 02 (11/4), 03 (11/5, Gemini notes only), 04 (11/7).
- **Full Figma text:** `Resources/Week_4/Week 4 Figma Section - Full Text (Figma board read 2026-12-09).md`. **Figma map report:** `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-09-handoff-week-4-figma-section-reference.md`.
- **Notion copies saved locally:** `Resources/Week_4/Week 4 Coding Challenge - Code and Launch a Web App (Notion copy 2026-11-13).md`, `Resources/Week_4/Build and Launch Checklist (Notion copy 2026-11-13).md`, `Resources/Week_4/Week 4 - Web Coding Lecture Notes (Notion copy 2026-11-13).md`, `Resources/Week_4/WEEK 4 Example - Architecture (Notion copy 2026-11-13).md`, `Resources/Week_4/Architecture Decision Record (ADR) Template (Notion copy 2026-11-13).md`, `Resources/Week_4/Database Design Template (Notion copy 2026-11-13).md`. The owner's plain-word steps page: `Resources/Week_4/MY STEPS - Week 4 Build and Launch the App (plain words, 2026-11-18).md`.
- **Earlier reports:** report 21 (`Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-15-handoff-week-4-step-5-part-4-next.md`, replaced by this one), report 20 (`Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-09-handoff-week-4-step-5-part-4-next.md`) and report 18 (`Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-09-handoff-week-4-step-6-adrs-next.md`).
- **The architecture plan:** app repository, docs/architecture.md, on `main` at 24df7b6. Spec copies: app repository, docs/specs. Risk profile: app repository, docs/risk-profile.md.
- **Course folder CLAUDE.md and memory index:** `caregiving-coordinator/CLAUDE.md` and the memory index named in it.
- **Git, app repository** (`LDoomD/Week_4_Caregiving-Coordinator`, private): `main` at 24df7b6, clean. docs/adr does not exist yet.
- **Git, course repository** (`LDoomD/AI-Development-Residency`, public): local branch `week-4-handoff-report-22-2026-12-15`, one commit, pushed, with a course pull request opened for it (owner merges; run `gh pr list`). It holds this report 22 and the "Replaced by" line on report 21. Course pull request 108 is merged.
- **Memory:** the note `app-repo-and-current-week` does not yet record the Transaction Scripts decision or today's decisions on where files live. Ask the owner before updating memory.

## 9. Verification receipt
- **Outcomes and where each came from:** owner decisions are from chat on 2026-12-09 and 2026-12-15 and from reports 18 to 21. Repository facts come from `git` and `gh` run on 2026-12-15. The Figma findings come from a full read of the saved Figma text file (lines 1 to 884). The lecture findings come from the four notes files, which I read in full earlier today, and from a search of them for FigJam, Figma, Notion, repo and GitHub. The plan's state comes from a full read of docs/architecture.md on `origin/main`.
- **Checks run:** `git status`, `git fetch --prune`, `git switch main` and `git pull --ff-only` in the app repository (result: `main` at 24df7b6). A grep of the Week 4 Notion copies and the notes for repository, Figma and Notion words. A full read of the Figma text file. `check_handoff.py` on this report (result in the chat).
- **Not checked:**
  - **The Notion links and Figma links in this report were not opened.** They come from saved files. The frame links were built from the file key and node ids and are untested.
  - **I did not compare the owner's Figma board with the teacher's board.** The owner says it is a direct copy.
  - **I did not read the Notion lecture notes in full** (over 2,300 lines), nor the Weekly Class Materials page, nor "How to Set Up GitHub and Vercel." I only searched them.
  - **I did not read the four Google Docs myself.** Helper readers wrote the notes. I did not check them line by line.
  - **I did not read the app repository's own CLAUDE.md or README.md** this session. The hook and gate commands in section 6 come from report 21.
  - The pictures on the Figma board were not captured. The class videos were not watched. The 11/5 session has no transcript.
  - Supabase's own pages (the student's sign-in and email lessons are unverified).
  - The "Not checked" items in reports 18 to 21 still apply.
- **How this prevents drift:** outcomes are tagged Approved or Proposed, the three kinds of numbers are named with links, excluded work is listed in section 3, owner-only decisions are in section 4, and the first step makes the next session confirm "part 4" before drafting.
