# Handoff: Week 4, step 6 (the ADRs) is merged, next is step 7 (the database tables) in the app repository (2026-12-15, twenty-seventh report)

Replaces: `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-15-handoff-week-4-step-6-color-palette-and-finish-adrs.md` (report 26) as the start point. Reports 25 and 26 still hold the research tables and the history of the color rounds. Report 23, `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-15-handoff-week-4-step-6-adrs-start.md`, still holds the homework list and is not replaced. What changed since report 26: the owner paused the color palette, the remaining ADRs were written, the CLAUDE.md line and plan part 9 were added, the checks ran, and pull request 10 was merged. Every path in backticks starts at the top folder of the course repository (`AI Developer Residency `, the name ends with a space). Paths in the app repository, the scratchpad and Claude's folders are written in plain text.

> Paste to start: "Read the handoff report at /Users/landodoom/Desktop/AI Developer Residency /Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-15-handoff-week-4-step-7-database-tables.md (the folder name 'AI Developer Residency ' ends with a space). Then open every file in its section 8. Tell me in three short, plain sentences where we are. Give me yes or no answers first. Name the source and give me the link for every step, number and requirement. Open every saved source a document cites before you answer, and never tell me you did not open something that is on disk. One question at a time. Never make anything up. Ask before Firecrawl, Chrome or the browser pane. Ask before moving any Notion card or ticking any Notion step."

## 0. Start here
- **Where we are:** Week 4, building the owner's caregiving app. On the Notion Build and Launch Checklist (14 steps), steps 1 to 5 are ticked. **Step 6 (the ADRs) is finished and merged**: pull request 10, merge commit 2cd4a2d, merged 2026-12-16 (UTC) per `gh pr view 10` and `git log origin/main`. The owner has not said they ticked step 6 in Notion. Ticking it is theirs.
- **What step 6 produced:** ten ADRs in docs/adr in the app repository (list in section 1), the line "Read every ADR in docs/adr before making changes, and write a new ADR for every big decision." in the app's CLAUDE.md, and plan part 9 (the decision log) filled in docs/architecture.md.
- **Next milestone:** step 7, the database tables (Database Design Template). It needs `Resources/Week_4/Database Design Template (Notion copy 2026-11-13).md` and plan part 6 in docs/architecture.md. **I have not read the template this session.** Start by reading it. See section 6.
- **The app repository is on the old step branch:** the local branch is still step-6-adr-0001-nextjs-material-ui-2026-12-15, which is merged. Cut a new branch from the freshly fetched main before any new commit (one task, one branch, one pull request).
- **The color palette is paused on purpose.** The owner will come back to it. Do not show palettes unless they raise it.

## 1. Locked outcomes
| Outcome | Tag | Where it lives |
|---|---|---|
| ADRs 0001 to 0006 saved as Accepted (Next.js with Material UI, Vercel, Supabase with Row Level Security, Transaction Scripts, Table Data Gateways, requests through the Vercel server). | **Approved** (owner, earlier in 2026-12-15) | App repository, docs/adr, merged in pull request 10 |
| ADR 0008, Keep screens for showing and asking only, Accepted. | **Approved** (owner: "Save as Accepted") | docs/adr/0008-keep-screens-for-showing-and-asking-only.md |
| ADR 0007, design system theme file with color rules, **Proposed**. The palette is deliberately not chosen. The owner said to complete the design system without picking a palette. The status Proposed was my choice, and the owner did not name a status. | **Approved** to save without a palette. Status **Proposed** | docs/adr/0007-keep-every-design-choice-in-one-theme-file.md |
| ADR 0009, one layered Next.js project on Vercel and no Strategy, Adapter or State Machine pattern for now, **Proposed**. | **Approved** to save as Proposed (owner: "Save as proposed") | docs/adr/0009-build-one-layered-project-on-vercel-with-no-extra-patterns.md |
| ADR 0010, use the default database and Vercel limits and show a plain failure message, **Proposed**. | **Approved** to save as Proposed (owner: "Save as Proposed") | docs/adr/0010-wait-for-the-database-and-show-a-plain-message-on-failure.md |
| No ADR for "two people editing the same thing." Each break has one author and paperwork is private to its writer. | **Approved** (owner explained the break rule and said "Add to parked ideas") | docs/architecture.md, part 9 and part 10 |
| Parked idea: the person who created data decides who may edit it, others can ask permission and the creator gets a notification. Proposed, not built, in no task page. | **Proposed** (owner's own idea, added to parked ideas at their yes) | docs/architecture.md, part 10, "Parked ideas" |
| The CLAUDE.md line about reading ADRs, and plan part 9 (decision log). | **Approved** (owner: "CLAUDE.md and part 9") | App repository CLAUDE.md and docs/architecture.md |
| ADR-0008's Decision now starts "We will" (the board's rule). Meaning unchanged. | **Approved** (owner: "sure we fix") | docs/adr/0008-keep-screens-for-showing-and-asking-only.md |
| Light screens only, no cream background, calm low-saturation background, accessible contrast. | **Approved** (owner, 2026-12-15, chat) | Written into ADR 0007's Context and Decision |
| Everything in report 25, section 1 still stands. | **Approved** | `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-15-handoff-week-4-step-6-finish-adrs-checks-pr.md` |

No color palette is approved. Every palette shown on 2026-12-15 was rejected.

## 2. Key findings and data
Checked on 2026-12-15 unless noted.

**What the owner's Figma section says about software patterns.** I read all 645 lines of the section on the owner's board (file key HcDDdEGAnikTImO8v7UPMp, node 3319-5649, "Section 40"). It holds four parts: 13 architecture styles, Layers of Software Architecture, Three Approaches to Business Logic, and Architectural Decision Records.
| Finding | Source | Confidence |
|---|---|---|
| Strategy appears only under the Domain Model card ("Fowler calls these swappable pieces strategies"). We chose Transaction Scripts, so it does not apply. | Owner's Figma section, node 3319-5649 | Authoritative for what the board says |
| Adapter appears only in the Hexagonal (Ports and Adapters) card of that section. | Same | Same |
| State Machine is not in that section. It appears only in the teacher's frames. My saved copy gives no explanation, only the caption. | `Resources/Week_4/Week 4 Figma Section - Full Text (Figma board read 2026-12-09).md`, lines 583 to 591 | Authoritative, thin |
| The board says "keep everything in one place unless you truly have to split it" and "DON'T spread the app across more servers than you need." The Serverless card says "Close to our budgeting app on Vercel." | Same Figma section | Authoritative for what the board says |
| The board says a Decision should be full sentences starting "We will." ADRs 0001 to 0007 and 0009 and 0010 do. ADR 0008 did not and was fixed. | Same Figma section, ADR part | Authoritative |

**Timeout limits used in ADR 0010 (I downloaded both pages with curl and read the text myself).**
| Fact | Source | Confidence |
|---|---|---|
| Supabase default statement limits: anon 3 seconds, authenticated 8 seconds. Dashboard and client queries cap at 60 seconds. | https://supabase.com/docs/guides/database/postgres/timeouts (no date shown on the page) | Authoritative (vendor docs) |
| Vercel Hobby plan function duration: default 300 seconds, maximum 300 seconds, with fluid compute on by default. Vercel terminates a longer run. | https://vercel.com/docs/functions/configuring-functions/duration | Authoritative (vendor docs) |

**Checks run on the merged work.**
| Check | Result |
|---|---|
| `node .claude/skills/judge-arch/scripts/arch-gate.mjs --root .` (app repository) | PASS, no violations, 6 of 17 files evaluated |
| `node --test .claude/skills/judge-arch/test/*.test.mjs` | 21 tests, 21 pass |
| `npm run lint` | exit 0 |
| GitHub check named "checks" on pull request 10 | SUCCESS (source: `gh pr view 10 --json statusCheckRollup`) |

Only markdown changed in pull request 10, so these checks say nothing about the ADR wording.

## 3. Excluded and deferred
- **The color palette.** Paused by the owner on 2026-12-15. It comes back when the owner raises it. When it does, ask for a reference app, site or screenshot they love, then show one large rendered sample at a time. A later ADR will set the palette and build on ADR 0007. Report 26 lists all eight rejected rounds, so do not show them again.
- **A presentation-layer ADR separate from 0008.** Not needed. ADR 0008 is that ADR.
- **An ADR for editing conflicts.** Not written, and not needed in the Week 4 build (section 1).
- **Strategy, Adapter and State Machine patterns.** "No pattern on purpose" in ADR 0009. They come back only when a real need appears, with a new ADR.
- **Dark screens, cream backgrounds, darkening brand colors to pass contrast.** Excluded (report 26, section 3).
- **Plan parts 4, 7 and 8** stay "To fill together" until the owner says (see section 4).
- **Everything excluded in reports 22 to 26** stays excluded: text-message invites, a Notion copy of the plan, owner-only items.
- **Owner-only items:** the "What I Did" and "What I Learned" summary, emailing the submission, ticking Notion steps, merging pull requests.

## 4. Open decisions
The next session must not decide these alone. Ask one at a time.
1. **Step 7 first question.** After reading the Database Design Template and plan part 6, ask how the owner wants to work through it. I did not read either this session.
2. **ADR 0007, 0009 and 0010 are Proposed.** Ask whether to accept them, and whether to soften the sentence "we choose the colors for contrast and consistency, not for a claimed emotion" (report 25, decision 1, still open).
3. **ADR 0001's extra option** ("Next.js with a different screen kit"). Claude added it. Still not decided (report 25, decision 9).
4. **Plan parts 4, 7 and 8.** Part 4 (the layers and the gateway folder), part 7 (the four promises) and part 8 (how one request flows) are still blank. ADR 0005 and ADR 0010 point at them.
5. **Commit the loose files in the course repository** on a new branch with one pull request (reports 22 to 27, the six lecture board files and the ADR 0007 draft). Ask first. Section 8 has the state.
6. **Bring back `invest-task-scoping`.** I moved it out with other personal skills earlier and restored only `dogfooding-handoff`. The owner never answered. Ask once.
7. **The Notion skills, nonprofits plugin and GitHub plugin** are still loaded and cannot be switched off with my tools. Ask only if the owner raises context size again. Report 26 has the detail.
8. **Copy the wrap-up skill into the app repository?** The owner's wrap-up skill is in the course repository (`.claude/skills/wrap-up/SKILL.md`) and does not load in sessions started in the app repository. Ask whether to copy it, or to start wrap-up sessions from the course repository. Its reflection questions must stay in the owner's own words.
9. **The course due date** (the page says Nov 16) and the **scope gap** (the course page says the whole MVP #1, the owner chose the narrow build). Do not raise again unless asked.

## 5. Bridge to the next milestone
| This output | Goes into | Why |
|---|---|---|
| ADR 0003 (Supabase with Row Level Security on every table, US East, free plan, fake data) | Step 7 tables and the first migration | Every table needs access rules |
| Plan part 6 (the six foundation tables, Epic 1 tables `care_breaks` and `private_records`) | The Database Design Template | The plan says the columns are "settled at checklist step 7" |
| ADR 0005 (one gateway per table) | The gateway folder, plan part 4 | The folder name is not chosen yet |
| ADR 0010 (8-second authenticated limit) | Step 7 and later query design | Queries must finish inside Supabase's limit |
| The owner's rules for breaks (one author) and paperwork (private to the writer) | Row Level Security rules per table | Plan part 2, tasks 1.1.1 and 1.2.2 |

## 6. First steps
1. In the app repository (Desktop, Week_4_Caregiving-Coordinator), run `git status --short`, `git fetch origin`, `git log --oneline origin/main -3` and `gh pr list`. Confirm pull request 10 is merged and no pull request is open. Do not commit on the old branch.
2. Read this report. Tell the owner in three short sentences where we are, with a source for each.
3. Read `Resources/Week_4/Database Design Template (Notion copy 2026-11-13).md`, plan part 6 in docs/architecture.md, `Resources/Week_4/MY STEPS - Week 4 Build and Launch the App (plain words, 2026-11-18).md` (the step 7 entry) and `Resources/Week_4/Build and Launch Checklist (Notion copy 2026-11-13).md`. Open every source before you answer.
4. Ask the owner open decision 1, one question. Cut a new branch from the fresh main, named for step 7 and dated, only after the owner says to start.
5. Before any pull request: run the architecture gate and the hook tests, apply `engineering-quality-check`, and `judge-arch` if code or schema is added. Say which skills were applied or judged not relevant. Step 7 adds schema, so also consider `security-review`, `owasp-secure-coding-bdd`, `data-lifecycle-compliance` and `test-strategy`, and say which apply. Never commit to `main`. The owner merges.

## 7. Working rules
Full rules: the app repository's CLAUDE.md (shown at session start, now with the ADR line) and the Claude memory index (plain path in section 8).
- **Short answers.** One to three sentences, then one question. The owner gets frustrated by long, jargon-heavy replies. They said "I'm completely lost" when I used terms like "optimistic locking" and "software patterns" without explaining. Explain the first time, in one plain line, and say why you are suggesting something.
- **Do what the owner asked, fully.** When they say to review a link or section, read all of it and say which part you read.
- **Every claim gets a source.** Open every cited source yourself. An agent's report is not enough. I downloaded the Vercel and Supabase pages myself to check the subagent's numbers.
- **Mark guesses.** Say "my opinion" or "I am guessing" for anything not in a file.
- **Never edit an accepted ADR's decision.** Write a new ADR that supersedes it. A wording fix that does not change the decision needs the owner's yes.
- **Do not narrow a step silently.** I treated the "software patterns" ADR as only Strategy, Adapter and State Machine. The board also lists 13 architecture styles. The owner caught it.
- **Look at the result yourself** before publishing visuals (the color rounds failed this).
- **One task, one branch, one pull request.** The owner merges. Never commit to `main`.
- **Ask before** Firecrawl, Chrome, the browser pane, changing GitHub settings, moving a Notion card or ticking a Notion step.
- **The owner writes** "What I Did" and "What I Learned." Claude never does.

## 8. Where things live
Read these at the start of the next session, in this order.
1. **This report:** `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-15-handoff-week-4-step-7-database-tables.md`.
2. **Report 26 and report 25:** `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-15-handoff-week-4-step-6-color-palette-and-finish-adrs.md` and `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-15-handoff-week-4-step-6-finish-adrs-checks-pr.md`. Report 26 has the color rounds. Report 25 has the research tables.
3. **The step 7 sources:** `Resources/Week_4/Database Design Template (Notion copy 2026-11-13).md`, `Resources/Week_4/MY STEPS - Week 4 Build and Launch the App (plain words, 2026-11-18).md` and `Resources/Week_4/Build and Launch Checklist (Notion copy 2026-11-13).md`.
4. **The plan:** app repository, docs/architecture.md (read all of it; part 6 matters most for step 7; part 9 lists the ADRs; part 10 holds the open decisions and parked ideas).
5. **The ten ADRs:** app repository, docs/adr, 0001 to 0010 (now on main).
6. **The Figma board text:** `Resources/Week_4/Week 4 Figma Section - Full Text (Figma board read 2026-12-09).md` and the six lecture board files in `Resources/Week_4/` named "Week 4 Lecture Board - 1" to "6".
7. **Claude memory notes** (plain path: /Users/landodoom/.claude/projects/-Users-landodoom-Desktop-Week-4-Caregiving-Coordinator/memory/): MEMORY.md and four notes, including project-color-palette-deferred.md, written this session.
- **Git, app repository** (`LDoomD/Week_4_Caregiving-Coordinator`): pull request 10 merged into main as 2cd4a2d. The local checkout is still on the merged branch step-6-adr-0001-nextjs-material-ui-2026-12-15. The folder .memsearch/ is untracked and not ours.
- **Git, course repository** (`LDoomD/AI-Development-Residency`): on the branch week-4-handoff-report-22-2026-12-15. Uncommitted at the last `git status`: an edit to the step-5 part-4 report, reports 23 to 26 plus this one, the six lecture board files and the ADR 0007 draft. Commit only if the owner says so.
- **ADR 0007 draft in the course folder:** `Resources/Week_4/ADR 0007 Draft - Design System Theme File (not saved in app repo, 2026-12-15).md` is now out of date. The saved ADR 0007 in the app repository adds the owner's design rules and the deferred palette. The saved file wins.
- **Changes outside the repositories (from earlier in the day):** four connectors were switched off and 38 personal skills sit in ~/.claude/skills-disabled. Report 26, section 8 has the detail.
- **Hook fix (2026-12-15, after this report's main work):** the handoff hook `.claude/hooks/dogfood-handoff-trigger.mjs` in the course repository now treats "that's a wrap" and "a wrap for today" as wrap-up, and an explicit "create a handoff" beats "where we left off." `node --test .claude/hooks/dogfood-handoff-trigger.test.mjs` shows 35 of 35 pass. The file `~/.claude/hooks/dogfood-handoff-trigger.mjs` is a link to it. Uncommitted.
- **Temporary files:** the downloaded docs pages are in /private/tmp/claude-501/s/251941045014/scratchpad/docs1/ and may be cleared on reboot. The Figma tool result is in the Claude project folder and is not needed.

## 9. Verification receipt
- **Outcomes and where each came from:** owner decisions come from their chat messages on 2026-12-15 and are quoted in section 1. The merge comes from `gh pr view 10` and `git log origin/main`. The check results come from commands run in the app repository (section 2). The Figma facts come from the 645-line section I read through the Figma connector.
- **Checks run:** the architecture gate, the hook tests and lint (results in section 2). `engineering-quality-check` was applied and its verdict was "Ready after small fixes" (the README line, fixed). `check_handoff.py` on this report (result in the chat).
- **Skills judged not relevant:** `judge-arch`'s fresh-context review (no code added or moved), `accessibility-check`, `security-review` and the others (no screens or code yet).
- **Not checked:**
  - **Step 7 sources.** I did not read the Database Design Template, the checklist's step 7 entry or MY STEPS this session.
  - **The ADR wording.** The gate and lint check code, not the text of the ADRs.
  - **The GitHub file** `software-architecture-styles.md` that the Serverless card cites. I did not open it.
  - **Lecture boards 1 and 3 to 6.** I searched them for pattern terms and found nothing, but did not read them in full this session.
  - **Free-plan limits.** I did not check whether the Vercel and Supabase free plans change the limits in ADR 0010.
  - **The Vercel page's last-updated date.** The Supabase page shows none.
  - **Whether the owner ticked Notion step 6.** I did not look and must not tick it.
  - **The "Not checked" items in reports 18 to 26 still apply.**
- **How this prevents drift:** outcomes are tagged Approved or Proposed, the paused palette and rejected rounds are listed so they are not reopened, owner-only decisions are in section 4, and the first steps start by reading the step 7 sources before asking anything.
