# Handoff: Week 4, finish step 5 with part 4 (how the scripts reach the database) next (2026-12-09, twentieth report)

Replaces: `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-09-handoff-week-4-step-6-adrs-next.md` (report 18) as the start point. Report 19, `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-09-handoff-week-4-figma-section-reference.md`, is not replaced. It stays as the reference for the teacher's Figma board. What changed since report 18: the owner picked option A (Transaction Scripts) for business rules, and part 5 of the architecture plan was filled and sent as app pull request 9. The owner confirmed the web app. The Figma Week 4 section was read in full and saved. Every path in this report starts at the top folder of the course repository (`AI Developer Residency `). Paths in the app repository are written in plain text because that repository sits outside this one.

Replaced by: `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-15-handoff-week-4-step-5-part-4-next.md` (report 21) as the start point. Both pull requests named here as open (app 9 and course 107) are now merged.

> Paste to start: "Read this handoff report. Run git fetch in both repositories and tell me whether any pull request is open and whether app pull request 9 is merged. In a few short, plain sentences, say where we are using only my Build and Launch Checklist step numbers. Then ask me which part of the architecture plan I mean by 'part 4', and ask the one A or B for how the scripts reach the database. Short sentences. Name the file or command behind every fact. Never make anything up. Ask before Firecrawl, Chrome or the browser pane. Ask before moving any card on my Notion Kanban board."

## 0. Start here
- **Where we are:** Week 4, building the owner's caregiving app. On the owner's Build and Launch Checklist (14 steps): steps 1 to 4 are done. **Step 5 ("Architect the app") is still not finished.** Part 5 of docs/architecture.md (app repository) is now filled. Parts 4, 7, 8 and 9 still say "To fill together" or "No ADRs exist yet." Step 6 (ADRs) comes after step 5. No ADR is written yet.
- **What happened this session, in one sentence:** the owner checked what the Week 4 homework and the teacher's Figma board require, chose option A for business rules, and the choice was saved to part 5 and sent as app pull request 9.
- **Next milestone:** finish step 5 by filling part 4 (layers), then 7 (the four promises), 8 (how one request flows) and 9 (ADR list, filled while writing the ADRs). Then step 6.
- **Open question for the owner (unanswered):** the owner wrote "i thought we finished part 4?" Part 4 of docs/architecture.md says "To fill together." Checklist step 4 is done. Ask which one they mean. See section 4, decision 1.
- **How the owner wants answers:** short, plain sentences, one A or B per message, name the file behind every fact, say done or not done plainly.

## 1. Locked outcomes
| Outcome | Tag | Where it lives |
|---|---|---|
| **Business rules are coded as Transaction Scripts** (option A): one piece of server code per action, shared helpers written once, Row Level Security as a second lock. No Domain Model, no Table Module, no separate service layer. | **Approved** (owner, 2026-12-09, "let's do plan a" and "yes" to the text) | Source: part 5 of docs/architecture.md on the branch of app pull request 9 |
| The app is a **web app** (Next.js, Material UI, Vercel, Supabase), not a phone app or a desktop program. The owner asked why and whether Week 4 requires it, was shown the course page lines, and said "okay. let's continue." | **Approved** (owner, 2026-12-09) | Source: `Resources/Week_4/Week 4 Coding Challenge - Code and Launch a Web App (Notion copy 2026-11-13).md`, lines 26, 29, 32, 47, 55 and 56 |
| The seven-day order is dropped. Follow the 14-step checklist in order, no day schedule. | **Approved** (owner, 2026-12-09) | Source: report 18, section 1 |
| The Week 4 build is narrowed to the foundation, the Breaks list (task 1.1.1) and the Paperwork list (task 1.2.2). | **Approved** (owner, 2026-11-30; confirmed 2026-12-09) | Source: report 18, section 1; docs/architecture.md part 10 |
| Use `gh` in the terminal for GitHub. The GitHub plugin is skipped for good. | **Approved** (owner, 2026-12-09) | Source: report 18, section 1 |
| The app repository is the renamed Week 2 repository, `LDoomD/Week_4_Caregiving-Coordinator`, private. | **Approved** (owner, 2026-11-19) | Source: report 18, section 1 |
| The Paperwork page is a hand-typed tracker of programs and steps. It has no scanning, no photo or file upload, no advice and no reminders. | **Approved** (owner, 2026-11-30, the Epic 1 screens) | Source: docs/architecture.md part 2, Epic 1 section |
| Adding a scan or photo feature for paperwork. | **Proposed** (not in the plan; the owner asked how a web app could save paperwork; I did not add it) | Section 3 |
| Fill the architecture plan in the order of the board's nine steps (patterns, domain, data source, presentation, network, then ADRs), and put each answer in its matching part. | **Proposed** (my reading of the board) | Source: report 19, section 2, part 5 |

## 2. Key findings and data
Checked on 2026-12-09.

| Finding | Source | Confidence |
|---|---|---|
| App pull request 9, "Architecture part 5: business rules are Transaction Scripts," is **open and not merged**. The GitHub check named `checks` finished with SUCCESS. Only docs/architecture.md changed. App `main` is still at a2dbbee. | `gh pr view 9`, `git log origin/main` in the app repository | Authoritative |
| Before opening it, the architecture gate printed PASS ("no architecture violations") and the 21 hook tests passed (21 of 21, run with the tap reporter). | `node .claude/skills/judge-arch/scripts/arch-gate.mjs --root .` and `node --test --test-reporter=tap .claude/skills/judge-arch/test/*.test.mjs` in the app repository | Authoritative |
| Course pull requests 105 (steps page fix) and 106 (report 18) are merged. The course `main` was at 6683c77 after the merge. No course pull request is open. | `gh pr view 106`, `git log`, `gh pr list` | Authoritative |
| The two Figma files and this report are saved on the course branch `week-4-figma-section-reference-2026-12-09` and are **not committed**. No course pull request exists for them yet. | `git status` in the course repository | Authoritative |
| The Week 4 course page requires a web app: a three-tier web app with Next.js and Material UI, hosted on Vercel, data in Supabase, live at a Vercel web address. It does not ban a phone app, and I found no line about native phone apps. I read lines 1 to 80 of that page. | The course page, lines 26, 29, 32, 47, 55, 56 | Authoritative for those lines |
| The teacher's Figma board says: simple rules that stay simple fit Transaction Scripts; an app built only from Transaction Scripts usually does not need a service layer; Transaction Scripts pair with Table or Row Data Gateways at the data source layer; moving to a Domain Model later is possible but painful. | `Resources/Week_4/Week 4 Figma Section - Full Text (Figma board read 2026-12-09).md`, blocks "Three Approaches..." and "Layers of Software Architecture" | Authoritative |
| The board also says a native phone app is right "if people need it on the go, or need the camera, location, or alerts," and describes a Progressive Web App (add to home screen, no app store). I did not find a file where the owner's research says caregivers need those phone features. | The full-text file, blocks "Platforms for App Development" | Authoritative |
| The security paper's Plan 2 says to check care circle membership in the server code that reads the data and to use the database rule as a second check. It does not compare Transaction Script with Domain Model. I read lines 75 and 111 to 121 of 225. | `caregiving-coordinator/docs/security-paper/paper-final-2026-11-19.md` | Authoritative for those lines |
| The plan has no scan, photo, upload or camera feature. A search of docs/architecture.md for those words found nothing in the plan's screens. | `grep` in docs/architecture.md | Authoritative |
| Roles in the plan are "main caregiver" and "invited relative." Breaks: the whole circle can see a break, only the caregiver who made it can add or change it. Paperwork: only the writer can see it, so the main caregiver cannot see a spouse's paperwork. I did not find a rule for what the main caregiver can do to invited relatives, and I did not read the Epic 3 task pages. | docs/architecture.md parts 2 and 6 | Authoritative for those parts |
| The Figma section has 24 blocks, saved word for word in the full-text file (883 lines). The pictures, the "Dev Glossary" block and some "What lives here:" boxes gave no words. | `get_figjam` on node 3089:14568, read in full | Authoritative; pictures not viewed |
| The existing 2026-11-25 reference report already paraphrased the same board and the Notion lecture notes. | `Resources/Week_4/Week 4 Reference Report - Figma, Notion and Checklist Review (2026-11-25).md` | Authoritative |

## 3. Excluded and deferred
- **Scanning or photographing paperwork.** Not in the plan. It would need file storage and extra privacy rules for images. It is a new task and a later release, unless the owner decides otherwise.
- **A native phone app or a Progressive Web App.** The board says a phone app can reuse the same server code and database later. If the owner wants "web now, phone later" recorded, it could get its own ADR. The owner has not asked for it.
- **A separate service layer.** Decided against in part 5 unless a need appears.
- **Epics 2, 4, 5 and 6, Epic 3's build, the four paused Epic 1 tasks, the outside email service, "Forgot password," the second-person join, two-step sign-in, parked ideas, bonus and advanced homework.** Not built in Week 4. Source: report 18, section 3.
- **The GitHub plugin and the seven-day order.** Dropped. Do not bring them back.
- **Remote Control on the owner's phone.** Blocked by the organization's policy ("Remote Control is disabled by your organization's policy"). Not retried. The way to continue on another device is a new session with a handoff report.
- **Owner-only items:** the "What I Did" and "What I Learned" summary (no AI), emailing the submission, ticking Notion checklist steps, merging pull requests. Claude never writes the summary and never merges.

## 4. Open decisions
The next session must not decide these alone.
1. **Which "part 4" the owner means.** Four things carry the number 4: checklist step 4 (done), part 4 of docs/architecture.md (layers, unfilled), step 4 of the board's nine-step method (choose software patterns, nothing written), and the board's "Steps 4 to 9" label. Ask before saying any part is finished.
2. **How the scripts reach the database (part 4, and a layer ADR).** The board pairs Transaction Scripts with simple database helpers called gateways (Table Data Gateway or Row Data Gateway). I have not asked the owner yet. Ask it as one A or B with plain trade-offs and a recommendation marked as mine. I did not read the Table Data Gateway or Row Data Gateway pages beyond the board's own text. Supabase's own query tools may change the choice. I am guessing and have not checked.
3. **Which ADRs beyond the three required** (Next.js with Material UI, Vercel, Supabase). The earlier proposal was to add business rules, now decided, and the narrowed scope. Confirm the list before writing.
4. **Do the helper patterns (Strategy, Adapter, State Machine) apply to this app?** I did not find an answer in the files I read. Ask when step 4 of the board's method comes up.
5. **What the main caregiver can do to invited relatives.** Not found. Read the Epic 3 task pages before answering the owner. Inviting is not built in Week 4.
6. **Whether to add scanning or photo upload for paperwork.** The owner raised it as a question, not as a request. Do not add it without a clear yes.
7. **Whether to open a course pull request for the two Figma files and this report.** The owner has not answered. Ask once at the start. The owner merges.
8. **The remaining open decisions from report 18, section 4** are unchanged: how the teacher opens the private repository (before step 14), which Kanban status to use, the main menu, which migration holds the Epic 1 tables, private-records rule T4.1.4, the † rows, whether to add `npm ci`, lint and build to the GitHub check, the stale build plan line about branch protection, the Epic 1 versus Epic 3 order note, and the course due date.

## 5. Bridge to the next milestone
| This output | Goes into | Why |
|---|---|---|
| Part 5 (Transaction Scripts) | The business-rules ADR (step 6) and the code in step 9 | Step 6 says one ADR per big choice |
| The board's gateway pairing | Part 4 and an ADR on how the scripts reach the database | Part 4 is the next unfilled part |
| The board's four promises | Part 7 (sources named in the file: T4, T5, T6 and the risk profile) | Part 7 is unfilled |
| The board's request flow and the network step | Part 8 and a diagram | Part 8 is unfilled |
| The three required ADRs, the business-rules ADR and the layer ADR | docs/adr (does not exist yet, app repository) and part 9 | Step 6 |
| The six foundation tables plus `care_breaks` and `private_records` | Step 7, one migration file with access rules on every table | Step 7 |

## 6. First steps
1. In the course repository run `git fetch`. Check that the local folder is on branch `week-4-figma-section-reference-2026-12-09` with the files uncommitted, or on `main`. Do not discard those files. In both repositories run `gh pr list --state open`. Say in one line whether app pull request 9 is merged. If it is not merged, say so and let the owner decide.
2. Read this report. Say in a few short sentences where we are, using only checklist step numbers. Say plainly that step 5 is not finished and that part 4 is next.
3. Ask which "part 4" the owner means (decision 1). Then ask the A or B on gateways (decision 2). One question per message.
4. After the answer, fill part 4 on a new branch in the app repository (never `main`). Show the text to the owner before saving. Run the architecture gate and the hook tests. Open a pull request with `gh pr create`. The owner merges.
5. Continue with parts 7 and 8, one at a time, using the board's text in `Resources/Week_4/Week 4 Figma Section - Full Text (Figma board read 2026-12-09).md`.
6. When step 5 is done and the owner says so, write the ADRs one at a time from `Resources/Week_4/Architecture Decision Record (ADR) Template (Notion copy 2026-11-13).md`. Apply `architectural-decision-records`. With the owner's yes, add the ADR line to the app's CLAUDE.md.
7. Before the next checklist step, check that the last pull request is merged and say one line if it is not.

## 7. Working rules
Full rules: `caregiving-coordinator/CLAUDE.md`, the project memory index, and report 18, section 7.
- **Never make anything up.** Name the file or command behind every fact. If not found, say "I did not find this" or "I am guessing."
- **Read saved reports before answering.** On 2026-12-09 I said "step 6 is next" while step 5 was unfinished (I repeated report 18's wording), and I did not open the 2026-11-25 reference report that already covered the Figma board. Read the records first.
- **Never say a part is finished if the file still says "To fill together."**
- **Name which numbering a step belongs to** (the owner's checklist, the parts of docs/architecture.md, the board's nine steps, or the How-To guide's Parts A and B).
- **One A or B decision per message.** Short, complete sentences with context. Show text to the owner before saving it.
- **Every task gets a new branch and one pull request.** The owner merges. Never run `gh pr merge`. Never commit to `main`.
- **Ask before** Firecrawl, Chrome, the browser pane, changing GitHub settings, or moving a Notion card.
- **Questions get answers, not edits.** One step at a time.
- **The owner writes "What I Did" and "What I Learned."** Claude never writes them.
- **Fake data only. No secret keys. No em dashes in submitted work.**
- **Skills:** `architectural-decision-records` for step 6, `enterprise-architecture-standards` for step 5, `security-review` and `owasp-secure-coding-bdd` for step 9. Say which skills were applied or judged not relevant before calling work done.

## 8. Where things live
- **Report 19 (Figma reference) and the full Figma text:** `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-09-handoff-week-4-figma-section-reference.md` and `Resources/Week_4/Week 4 Figma Section - Full Text (Figma board read 2026-12-09).md`.
- **The board:** https://www.figma.com/board/HcDDdEGAnikTImO8v7UPMp/Orlandos-AI-Dev-Residency-Work?node-id=3089-14568
- **Earlier reports:** `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-09-handoff-week-4-step-6-adrs-next.md` (report 18, replaced by this one) and `Resources/Week_4/Week 4 Reference Report - Figma, Notion and Checklist Review (2026-11-25).md`.
- **The course page, steps page and checklist:** `Resources/Week_4/Week 4 Coding Challenge - Code and Launch a Web App (Notion copy 2026-11-13).md`, `Resources/Week_4/MY STEPS - Week 4 Build and Launch the App (plain words, 2026-11-18).md`, `Resources/Week_4/Build and Launch Checklist (Notion copy 2026-11-13).md`. The owner's tick-off copy: https://app.notion.com/p/d929219a469182e580b301c1e92cc0f7
- **Templates and teacher examples:** `Resources/Week_4/Architecture Decision Record (ADR) Template (Notion copy 2026-11-13).md`, `Resources/Week_4/Database Design Template (Notion copy 2026-11-13).md`, `Resources/Week_4/WEEK 4 Example - Architecture (Notion copy 2026-11-13).md` (formats only, never copy).
- **The security paper:** `caregiving-coordinator/docs/security-paper/paper-final-2026-11-19.md`.
- **The architecture plan:** app repository, docs/architecture.md. Part 5 is filled on the branch of app pull request 9. Parts 4, 7, 8 and 9 are unfilled. Specs copies: app repository, docs/specs.
- **Kanban board (Notion):** https://app.notion.com/p/0579219a469182f1954401f71214631a (11 cards, all Backlog, "In Progress" status exists, no card moved).
- **Git, course repository** (`LDoomD/AI-Development-Residency`, public): `main` at 6683c77 after pull request 106. The local folder is on branch `week-4-figma-section-reference-2026-12-09` with three uncommitted files (the two Figma files and this report).
- **Git, app repository** (`LDoomD/Week_4_Caregiving-Coordinator`, private): `main` at a2dbbee. The local folder is /Users/landodoom/Desktop/Week_4_Caregiving-Coordinator, on branch `step-5-business-rules-transaction-scripts-2026-12-09` (pull request 9, open, check passed). docs/adr does not exist yet.
- **Memory notes** (project memory folder): app-repo-and-current-week (not updated this session for the Transaction Scripts decision) and reference-github-plugin-needs-token.
- **Sign-ins:** the built-in browser pane was signed in to Supabase and Vercel earlier on 2026-12-09. Ask before using it.

## 9. Verification receipt
- **Outcomes and where each came from:** owner decisions are chat replies on 2026-12-09. Repository facts come from `gh`, `git`, the architecture gate and the hook tests run on 2026-12-09. The board contents come from the Figma connector read on 2026-12-09. The plan's contents come from `grep` and reads of docs/architecture.md.
- **Checks run:** `gh pr view 9`, `gh pr view 106`, `gh pr list` in both repositories, `git status`, the architecture gate, the hook tests (21 of 21), `check_handoff.py` on this report (result in the chat).
- **Not checked:**
  - The Epic 3 task pages, so what the main caregiver can do to invited relatives is unknown.
  - The pictures on the Figma board, and whether the board matches the Notion lecture notes today.
  - The rest of the security paper and the rest of the Week 4 course page (only the lines named in section 2 were read).
  - Whether the owner's phone or any device can reach this session. Remote Control is blocked.
  - The "Not checked" items in reports 18 and 19 still apply.
- **How this prevents drift:** outcomes are tagged Approved or Proposed, dropped and excluded work is listed in section 3, owner-only decisions are listed in section 4, and the working rules name the mistake corrected today.
