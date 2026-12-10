# Handoff: Week 4 Figma section, full reference for the architecture step (2026-12-09, nineteenth report)

Replaces: none. This report adds to `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-09-handoff-week-4-step-6-adrs-next.md` (report 18), which is still the start point for where the build stands. This report holds what the teacher's Figma board says for Week 4, block by block, and what it means for the open decisions. It also adds to `Resources/Week_4/Week 4 Reference Report - Figma, Notion and Checklist Review (2026-11-25).md`, which paraphrased the same board in 2026-11-25. Every path starts at the top folder of the course repository (`AI Developer Residency `). Paths in the app repository are written in plain text because that repository sits outside this one.

> Paste to start: "Read this handoff report, then the full-text file in section 8 when I ask a question about the Figma board. Run git fetch in both repositories and tell me whether any pull request is open. In a few short, plain sentences, say where we are using only my Build and Launch Checklist step numbers. Never make anything up. Name the file or command behind every fact. Ask before Firecrawl, Chrome or the browser pane. Ask before moving any card on my Notion Kanban board."

## 0. Start here
- **What this report is:** a reference for the owner's Week 4 Figma section ("Section 35" on the board, node 3089:14568). The owner asked on 2026-12-09 to "review every part of the week 4 figma section and write detailed handoff report of everything in the week 4 section in figma so you can reference it when I ask you to."
- **How it was made:** the Figma connector's `get_figjam` tool returned the whole section (2,737 lines). It was turned into plain text and read from the first line to the last. The four tables were pulled out in a second pass. The pictures were not viewed.
- **Where the full text lives:** `Resources/Week_4/Week 4 Figma Section - Full Text (Figma board read 2026-12-09).md` (883 lines). Open it when the owner asks what the board says about something. This report is the map and the meaning. The full-text file is the proof.
- **Where we are on the build:** unchanged from report 18. Steps 1 to 4 of the owner's checklist are done. Step 5 ("Architect the app") is partly written: parts 4, 5, 7, 8 and 9 of docs/architecture.md (app repository) still say "To fill together" or "No ADRs exist yet." Step 6 (ADRs) is after step 5.
- **The question that started this report:** the owner asked "i thought we finished part 4?" Part 4 of docs/architecture.md ("How the code is organized (the layers)") says "To fill together." So it is not finished in that file. The owner may mean checklist step 4 (done), or step 4 of the teacher's nine-step architecture method on the board (choose software patterns). See section 4, decision 2.
- **Next milestone:** finish step 5 by filling the unfilled parts of docs/architecture.md with the owner, one A or B at a time, then write the ADRs (step 6).

## 1. Locked outcomes
Owner decisions are from earlier reports. The board's content is the teacher's teaching material, not the owner's decision.

| Outcome | Tag | Where it lives |
|---|---|---|
| Follow the 14-step Build and Launch Checklist in order. No day schedule. | **Approved** (owner, 2026-12-09) | Report 18, section 1 (Source: this report and report 18) |
| The Week 4 build is narrowed to the foundation, the Breaks list (task 1.1.1) and the Paperwork list (task 1.2.2). | **Approved** (owner, 2026-11-30; confirmed 2026-12-09) | Report 18, section 1 (Source: this report and report 18) |
| Use `gh` in the terminal for GitHub. Skip the GitHub plugin. | **Approved** (owner, 2026-12-09) | Report 18, section 1 (Source: this report and report 18) |
| The Figma board's Week 4 section is the teacher's lecture material. The owner follows it as the guide for how to architect. | **Approved** (the owner asked for it as the reference, 2026-12-09) | `Resources/Week_4/Week 4 Figma Section - Full Text (Figma board read 2026-12-09).md` (Source: this report and report 18) |
| The board's examples all use the ADHD Budget App. The owner builds the caregiving app (Premium track). | **Approved** | Course page, "Premium Residency Objective," in `Resources/Week_4/Week 4 Coding Challenge - Code and Launch a Web App (Notion copy 2026-11-13).md` (Source: this report and report 18) |
| How business rules are coded: A (Transaction Scripts) or B (Domain Model). | **Proposed** (open, the owner has not answered) | Section 4, decision 1 (Source: this report and report 18) |
| The order to fill docs/architecture.md: patterns, domain layer, data source layer, presentation layer, network, then ADRs. | **Proposed** (my reading of the board's nine steps) | Section 2, part 5 (Source: this report and report 18) |

## 2. Key findings and data
What the Figma section contains. Source for every row: the full-text file named in section 0 and the Figma connector read on 2026-12-09.

The section has these blocks, in the board's own order, with node ids so each can be opened on the board:

| Block on the board (node id) | What it holds | Matters for the owner's build? |
|---|---|---|
| Web Servers and Database Servers (3079:9291) | What a web server and a database server are, in plain words. Where servers live: hosted by a company or hosted yourself. A table comparing the two. In this class Vercel runs the web server and Supabase runs the database server and handles accounts and sign-in. | Yes: step 8 and step 11 (Source: full-text file) |
| Technical Architecture Deliverables (3079:9313) | Fowler's ten big lessons on enterprise architecture (see section 2, part 1). Why the architect invests early in a rigorous foundation. | Yes: shapes every part of docs/architecture.md (Source: full-text file) |
| What does "Enterprise ready" mean (3079:9602) | The four promises: reliable, scalable, maintainable, secure. | Yes: part 7 of docs/architecture.md (Source: full-text file) |
| What does a Technical Architect do (3079:9612) | The architect is the head chef. The owner is the architect, Claude is the developer. | Yes: role rule (Source: full-text file) |
| If Enterprise Architecture were a restaurant (3079:9631) | The restaurant metaphor: ingredients, mixed ingredients, ovens, cake, wait staff, owner, manager, line chefs. | Background only (Source: full-text file) |
| Section 29 (3079:10033) | A table of the four areas covered this week. "We are covering the green circles this week." | Background (Source: full-text file) |
| Milestones and the Development Lifecycle (3079:10080) | Which milestone deliverables come in which week. "We are here" marks Coding Architecture. | Background (Source: full-text file) |
| Let's talk "Developer" (3079:10254) | A "Dev Glossary" link or embed. No words came through. | Not read (Source: full-text file) |
| Enterprise Software Architecture Patterns (3079:10261) | 15 pattern cards: Monolith, Modular Monolith, Microservices, Event-Driven, Serverless, Layered, Hexagonal, SOA, CQRS, Event Sourcing, DDD, Space-Based, Pipeline, Microkernel, Cell-Based. Each has the problem, when to use, risks, an example. | Yes: Figma method step 4 (Source: full-text file) |
| Design Systems (3079:10473) | What a design system is, what Material UI is, a design-versus-code table, how the theme works, how to use Material UI with Claude Code. | Yes: ADR for Next.js with Material UI (Source: full-text file) |
| Layers of Software Architecture (3079:10523) | The four layers (presentation, service, domain, data source) and the database, five "DON'Ts," the cake picture. | Yes: part 4 of docs/architecture.md (Source: full-text file) |
| Three Approaches to Architecting Business Logic in the Domain Layer (3079:10607) | Domain Model, Table Module, Transaction Script, and "Which approach fits your rules?" | **Yes: decision 1** (Source: full-text file) |
| How to Get from Idea To Ship (3079:10824) | Seven steps (labels only on the board; the words are in the Notion lecture notes). | Background (Source: full-text file) |
| The Language of Change from ProblemOps Applied to Technical Architecture (3079:10842) | The nine-step method to architect an app, and a ProblemOps widget and link. | **Yes: the order of step 5** (Source: full-text file) |
| YOU AND CLAUDE ARE THE HEAD CHEFS (3079:10964) | Which hats the owner wears. | Role rule (Source: full-text file) |
| Steps to Produce Literally Anything with Claude Code and Dogfooding | The dog feeding method in ten steps (write idea, ask where to start, save a document, new chat with documents, read first, one part at a time, ask for sources, find mistakes, ask Claude to teach, save as new document). | Already how the owner works (Source: full-text file) |
| How the Web Works | Two-tier versus three-tier; a 19-step picture of a request from the browser to Vercel to Supabase and back. | Yes: part 8 of docs/architecture.md (Source: full-text file) |
| In This Class, This Is How You Launch | 14 launch frames (see section 2, part 6). | Yes: the whole build (Source: full-text file) |
| When Something Breaks | Where to look first; browser, Vercel and Supabase troubleshooting; how to ask Claude for help. | Yes: steps 10 to 13 (Source: full-text file) |
| Architectural Decision Records | What an ADR is, why, how stored, what goes on it, a class setup, an example ADR, a real Tech Fleet ADR. | **Yes: step 6** (Source: full-text file) |
| Section 30 | What we are doing, summary, Standard and Premium objectives, link to the full rubric. | Background (Source: full-text file) |
| Deliverables for Code and Launch | Architecture, Code and Launch lists (see section 2, part 7). | Yes (Source: full-text file) |
| Working Sessions This Week | The class schedule (see section 2, part 8). | Background (Source: full-text file) |
| Platforms for App Development | Web, desktop, native mobile and Internet of Things apps, and a 6-column comparison table. | Background (Source: full-text file) |

### What the board says, in detail
Paraphrased from the full-text file. Quotes are short. Open the full-text file for the exact wording.

#### Part 1. Fowler's big lessons (block "Tech Architecture Tips")
Ten lessons from Martin Fowler's book. The ones that bear on the owner's choices:
- **Split the system into layers.** Presentation, domain (business rules), data source. "The domain and data layers must never depend on the presentation layer."
- **Protect the business rules above all.** Keep them free of the screen, the web and the database so they can be tested.
- **Start simple. Earn complexity.** Use the simplest thing that works until a concrete force pushes you to a richer option.
- **Every choice is a trade-off.** Name the forces, then pick the option whose strengths match them.
- **Architecture is the decisions that are hard to change.** Spend care there.
- **Guard shared data from day one.** Many people touching the same data risks one edit erasing another.
- **Write down the why.** Use ADRs stored, maintained and checked against when new code ships.
- **Do not distribute your objects.** Keep the app in one process when you can.
- The other lessons: what makes enterprise software hard is the data, bridging objects and tables is most of the work, measure performance and do not guess.

#### Part 2. Layers (block "Layers of Software Architecture")
- **Presentation layer:** what people see and use. It passes requests down.
- **Service layer:** the front door for each action (signing up, saving a form). It checks who is asking and whether they are allowed. It runs every step of an action and undoes the steps already run if one fails. In many apps these front doors are API routes. The board says Fowler treats it as the top of the domain layer.
- **Domain layer:** the business rules. It does not care how the screen looks or how data is stored.
- **Data source layer:** saves and gets back information from the database.
- **When a service layer is needed:** "An app built only from Transaction Scripts usually does not need one, because each script already acts as the front door for its own action." Keep it as thin as possible and add it only when the app needs it. It is most useful on top of a Table Module or a Domain Model.
- **Quick test:** imagine adding a phone app next to the website. Anything you would have to copy over is a business rule hiding in the wrong layer.
- **Layers are not machines.** A layer is how code is organized. A tier is usually a machine. Keep everything in one place unless you truly must split.
- **Five DON'Ts:** put the app's rules in the screens; let the rules or data depend on the screens; spread the app across more servers than needed; write the same rule in two places; let the screen talk to the database directly.

#### Part 3. Three approaches to business logic (block 3079:10607)
| Approach | Organizes the code around | Best for | Effort to start | As rules grow | Paired with (Source: full-text file) |
|---|---|---|---|---|---|
| Transaction Script | Each action a person can take | Simple rules | Lowest | Rules get copied and tangled | Table Data Gateway or Row Data Gateway (Source: full-text file) |
| Table Module | Each table in the database | In-between rules, built with table-based tools (such as many Microsoft .NET tools) | Low if the tools are built around tables | Better, but falls back to if-this-then-that | Table Data Gateway (Source: full-text file) |
| Domain Model | Each real thing in the business | Complex or growing rules | Highest | Grows by adding new pieces | Active Record (simple model) or Data Mapper (rich model) (Source: full-text file) |

- **Transaction Script, "good when":** the rules are simple and will stay simple; you want something quick that anyone can follow; each action can be handled start to finish on its own. **"Watch out":** the same rule gets copied into several places and the copies drift apart.
- **Domain Model, "watch out":** it takes the longest to learn ("Fowler says it can take months to feel natural"). Saving objects to a database takes extra work that "does not pay off for simple rules."
- **Choosing in practice (board's words, shortened):** start with the simplest approach that fits today's rules, and keep an eye on where the rules are heading. You can mix them. If you start with Transaction Scripts and they tangle, move toward a Domain Model. Going the other way is rarely worth it. Moving from Transaction Script to Domain Model later "is painful," so Fowler suggests choosing early. The team matters.
- **"Which approach fits your rules?" (the board's own rubric):**
  - *Simple business logic:* "Your rules are simple, and they will stay simple." The board's example for the budgeting app: add a transaction, show how much is left, start every budget over on the first of the month. Usually best: Transaction Script.
  - *More complex:* the rules are in between and the tools are organized around tables. Usually best: Table Module.
  - *Very complex:* "Your rules are complex, or they keep growing." The board's example: budgets start over on different schedules, unspent money rolls over, two people can share one budget, reminders depend on how fast someone is spending. Usually best: Domain Model.
  - The board says nobody knows how to measure complexity. Experienced people make a judgment call. "If you start simple and your code begins to tangle as the rules grow, that is the signal to move toward a Domain Model."
- **A leftover name:** three frames in this block still say "Focus Funds," which looks like an earlier name of the example app. The same frames also say "ADHD Budget App."

#### Part 4. Software patterns (15 cards, block 3079:10261)
Cards 1 to 7 (Monolith, Modular Monolith, Microservices, Event-Driven, Serverless, Layered, Hexagonal) are "the core shapes to learn first." Cards 8 on are more advanced. "A real app usually mixes several of these." The Serverless card says "(Close to our budgeting app on Vercel.)" The Layered card says it fits "a simple, steady app." The Monolith card says to use it "when you are starting a brand new app with a small team." Every card lists the problem, when to use, the risks and an example. The cards are sourced to the TechFleet Enterprise Software AI Skills repository (enterprise-architecture-standards, references/software-architecture-styles.md).

#### Part 5. The nine-step method (block "The Language of Change ... Applied to Technical Architecture")
The board gives the method in three groups. **Steps 1 to 3** are about the problem: what is happening now (problem statements), what outcomes we need (goals and needs, including speed, privacy, many users and change), and how we will know we succeeded (success measurements). **Steps 4 to 9** turn those into decisions, "one ADR for each decision." The board does not print the step numbers next to every frame. The numbering below follows two cross-references on the board: the data source frame says "Match it to your step 5 choice," and the patterns frame says "starting with the layers in steps 5 to 7." It is my reading of the board.

| Step | Frame | What you produce (Source: full-text file) |
|---|---|---|
| 4 | Choose the appropriate software patterns | A list of patterns, the problem each solves, and an ADR for each. Helpers: one job many ways, use Strategy; talking to an outside service, use Adapter; something that moves through stages, use State Machine. "Pick the simplest choice that meets the needs," or choose no pattern on purpose. (Source: full-text file) |
| 5 | Architect the domain layer | How the business rules are organized, and an ADR. Simple rules, Transaction Scripts; in-between on table tools, Table Modules; complex or growing, Domain Model. Add a thin Service Layer only if a need calls for it. (Source: full-text file) |
| 6 | Architect the data source layer | How the app reaches the database, and an ADR. Match step 5: Transaction Scripts with Gateways; Table Modules with Table Data Gateway; simple Domain Model with Active Record; complex Domain Model with Data Mapper. (Source: full-text file) |
| 7 | Architect the presentation layer | Technical requirements for the screens, and an ADR. Keep business rules out of the screens, build for speed, never let the screen talk to the database directly. (Source: full-text file) |
| 8 | Architect the network | A diagram of where each layer runs and how they talk, and an ADR. Screens in the browser, server code on Vercel, database on Supabase. Use HTTPS. Keep secret keys on the server. Put the server and database in the same region. Decide timeouts and what happens when a call fails. (Source: full-text file) |
| 9 | Plan for real use and write down why | ADRs in docs/adr. Decide what happens when two people edit the same thing. Keep the app in one place unless a need forces a split. Treat each decision as an assumption and test the riskiest first. When a decision changes, write a new ADR that replaces the old one. (Source: full-text file) |

#### Part 6. The 14 launch frames ("In This Class, This Is How You Launch")
Accounts and tools: (1) free Vercel and Supabase accounts; (2) check Node.js; (3) gather saved documents. Build on the computer: (4) make the project and a GitHub repository; (5) architect the app (tier 1 screens, tier 2 server code, tier 3 database; save the plan in the repository before any code); (6) design the tables, save a migration, turn on access rules for every table; (7) connect the app to Supabase; (8) build one feature at a time, starting with sign-up and sign-in, with a new ADR before any new big choice; (9) run and test on the computer, check that one person cannot see another's information. Launch: (10) connect GitHub to Vercel and add the Supabase keys; (11) push and let Vercel publish; (12) test the live app and check the free-plan limits; (13) save what you learned; (14) write the ADRs, make docs/adr, add the CLAUDE.md line, one ADR per big choice. The owner's own checklist numbers the same work as 14 steps with the ADRs at step 6. Use the owner's numbers. Frame (4) says "a new GitHub repository." The course page says to use the Week 2 repository. The owner decided on the Week 2 repository (renamed).

#### Part 7. ADRs on the board
Each ADR is one short file in docs/adr, numbered like `0001-use-nextjs-with-material-ui.md`. The board's list of parts: title, date and status (proposed, accepted, replaced), context, options with good and bad parts, decision, consequences. Another frame lists the four Nygard parts (Status, Context, Decision, Consequences) and says to write the decision as full sentences that start "We will." Status words: Proposed, Accepted, Deprecated, Superseded. Never erase an old ADR. Do not keep the only copy in a chat, Notion, Google Docs, FigJam or on one computer. Add the line to CLAUDE.md: "Read every ADR in docs/adr before making changes, and write a new ADR for every big decision." The board shows one class example and one real ADR from the Tech Fleet Network platform (ADR-0001, SPF as single source of truth).

#### Part 8. Deliverables and the class schedule
- **Deliverables for Code and Launch:** Architecture: ADRs in docs/adr, database design, software layer design, software pattern design. Code: a Next.js app with Material UI, Vercel and Supabase set up, every MVP #1 feature working, code files in a new GitHub repository, a documented README. Launch: code pushed to GitHub, the database on Supabase, a live URL on Vercel, the Submission Template.
- **The board says "Software layer design" and "Software pattern design" are Architecture deliverables.** The course page's basic homework list names ADRs and a database diagram but not those two by name. That is the same note the 2026-11-25 reference report made.
- **Working sessions:** Monday lecture; Tuesday repeat; Wednesday Morgan leads (ADR, technical architecture, Vercel, GitHub, Supabase setup); Thursday repeat of Wednesday; Saturday students lead (prototyping, coding, GitHub push, Supabase publish, Vercel publish). The board gives no dates.

#### Part 9. Other things on the board
- **Hosting:** hosting with a provider is the least complex and least expensive; self-hosting is the most. Neither is secure or private by default; both "can make" it so.
- **App platforms:** web, progressive web, desktop, native mobile and Internet of Things apps. This class builds a web app.
- **Troubleshooting:** a 400 means a problem with the request, 401 not logged in, 403 not allowed, 404 not found, 500s mean the server code broke. Vercel keeps logs for 1 hour on the free plan. A Supabase access rule can hide rows with no error. A free Supabase project that is not used pauses; click "Resume project." (Source: the full-text file, blocks "When Something Breaks.")

## 3. Excluded and deferred
- **The pictures on the board.** Not viewed. Ask the owner before taking screenshots of the board.
- **The board's examples for the ADHD Budget App.** Teaching examples only. The owner builds the caregiving app.
- **Advanced patterns (cards 8 on), the Progressive Web App, desktop, native mobile and Internet of Things apps.** Not part of the Week 4 build. The board says the class builds a web app.
- **Everything report 18 excluded:** Epics 2, 4, 5, 6, the four paused Epic 1 tasks, the outside email service, parked ideas, bonus homework, the GitHub plugin and the seven-day order. Source: report 18, section 3.

## 4. Open decisions
The next session must not decide these alone. The other open decisions (teacher access to the private repository, Kanban status, main menu, migration, T4.1.4, † rows, CI additions, build plan lines, course due date) are listed in report 18, section 4. They are unchanged.
1. **How business rules are coded (A or B).** The owner has not answered. What the board and the paper say, so the owner can decide on evidence:
   - **The board's rubric points to A.** Its "simple rules" example (add an item, show what is left, start over on a date) is a list the user types and the app shows back. Report 18 records that the Breaks list and Paperwork list are hand-typed records with no advice or reminders. Report 18 is the source for that. I did not re-read the screen text in docs/architecture.md part 2 in this pass.
   - **The board's "very complex" row has a warning sign:** "two people can share one budget." The caregiving app shares notes between circle members later (Epic 3, not built in Week 4). That is my reading. It is a reason to write the choice as an ADR that says when to move to B.
   - **The board says moving from A to B later is possible but painful.** Going from B to A is "rarely worth it."
   - **A pairs with Gateways** at the data source layer (step 6 on the board). **No service layer is needed** for an app built only from Transaction Scripts.
   - **The security paper** (`caregiving-coordinator/docs/security-paper/paper-final-2026-11-19.md`, lines 75, 113 and 115 read) says to check care circle membership in the server code that reads the data and to use the database rule as a second check. A and B can both do that. The paper does not compare A and B.
   - **Claude's lean, marked as my judgment:** A. The owner picks.
2. **What "part 4" means.** Four things carry the number 4: checklist step 4 (done), part 4 of docs/architecture.md (layers, unfilled), step 4 of the board's nine-step method (choose software patterns, nothing written for it), and the board's own "Steps 4 to 9" label. Ask the owner which one they mean before saying anything is finished.
3. **Whether to follow the board's nine-step order** (patterns, domain, data source, presentation, network, ADRs) when filling docs/architecture.md, or keep the file's own part order (4 layers, 5 pattern, 7 promises, 8 request flow, 9 ADRs). **Proposed:** follow the board's order for the decisions, and map each answer into the part of the file it belongs to.
4. **Does the app need any of the three helper patterns** (Strategy, Adapter, State Machine)? I did not find an answer in the files I read. Do not assume. Ask when step 4 of the board's method comes up.
5. **Add a thin service layer or not.** The board says only if a need calls for it. Decide after decision 1.

## 5. Bridge to the next milestone
| This output | Goes into | Why |
|---|---|---|
| Board part 5, step 4 (patterns) | docs/architecture.md part 5, and the pattern ADR | Part 5 is titled "Software pattern" and is empty |
| Board part 3 and step 5 (business logic) | docs/architecture.md part 5, and the business-rules ADR | Decision 1 |
| Board part 2 (layers) and steps 6 and 7 | docs/architecture.md part 4, and the layer ADRs | Part 4 is empty |
| Board "Enterprise ready" four promises | docs/architecture.md part 7 (sources named in the file: T4, T5, T6 and the risk profile) | Part 7 is empty |
| Board "How the Web Works" and step 8 (network) | docs/architecture.md part 8 | Part 8 is empty |
| Board step 9 and the ADR blocks | Step 6 of the owner's checklist, docs/adr | One ADR per decision, then the CLAUDE.md line |
| Board's three required ADRs (Next.js with Material UI, Vercel, Supabase) | docs/adr | Step 6 and basic homework items 10 and 11 |

## 6. First steps
1. In the course repository run `git fetch`, switch to `main` and run `git pull --ff-only`. In both repositories run `gh pr list --state open`. Say in one line if any pull request is open, including the pull request for this report.
2. Read this report. Say in a few short sentences where we are, using only the owner's checklist step numbers.
3. Answer the owner's "part 4" question first (decision 2). Do not say "finished" for any part of docs/architecture.md that still reads "To fill together."
4. Ask decision 1 as one A or B with the board's evidence from section 4. Wait for the answer.
5. After the answer, fill the matching part of docs/architecture.md on a new branch in the app repository (never on `main`). Show the text to the owner before saving. One part at a time.
6. Write each ADR after its decision, one at a time (step 6), from the template in `Resources/Week_4/Architecture Decision Record (ADR) Template (Notion copy 2026-11-13).md`. Apply `architectural-decision-records`.
7. Before the next checklist step, check that the last pull request is merged and say one line if it is not.

## 7. Working rules
Full rules: `caregiving-coordinator/CLAUDE.md`, the project memory index, and report 18, section 7.
- **Never make anything up.** Name the file or command behind every fact. If not found, say "I did not find this" or "I am guessing."
- **Read the saved reports before answering.** On 2026-12-09 I repeated report 18's wording that "step 6 is next" while step 5 was unfinished, and I did not open the 2026-11-25 reference report that already covered this Figma section. Read the saved records first.
- **Name which numbering a step belongs to** (the owner's checklist, docs/architecture.md parts, the board's nine steps, or the How-To guide's Parts A and B).
- **One A or B decision per message.** Short, complete sentences with context.
- **Questions get answers, not edits.**
- **Ask before** Firecrawl, Chrome, the browser pane, changing GitHub settings, or moving a Notion card.
- **The owner writes "What I Did" and "What I Learned."** Claude never writes them.
- **No em dashes in submitted work. Fake data only. No secret keys.**

## 8. Where things live
- **The full Figma text:** `Resources/Week_4/Week 4 Figma Section - Full Text (Figma board read 2026-12-09).md`.
- **The board:** https://www.figma.com/board/HcDDdEGAnikTImO8v7UPMp/Orlandos-AI-Dev-Residency-Work?node-id=3089-14568 (FigJam, file key `HcDDdEGAnikTImO8v7UPMp`, node 3089:14568).
- **Earlier paraphrase of the same board plus the Notion lecture notes:** `Resources/Week_4/Week 4 Reference Report - Figma, Notion and Checklist Review (2026-11-25).md`. Its section 5.3 has the same nine steps. Its section 6 lists what the Notion notes have that the Figma text lacked.
- **Where the build stands (start point):** `Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-09-handoff-week-4-step-6-adrs-next.md`.
- **The course page:** `Resources/Week_4/Week 4 Coding Challenge - Code and Launch a Web App (Notion copy 2026-11-13).md`.
- **The owner's steps page and checklist:** `Resources/Week_4/MY STEPS - Week 4 Build and Launch the App (plain words, 2026-11-18).md` and `Resources/Week_4/Build and Launch Checklist (Notion copy 2026-11-13).md`.
- **The ADR template and the teacher's example ADRs:** `Resources/Week_4/Architecture Decision Record (ADR) Template (Notion copy 2026-11-13).md` and the four `WEEK 4 Example - ADRs - ADR-000...` files in `Resources/Week_4/`. The teacher's example architecture is `Resources/Week_4/WEEK 4 Example - Architecture (Notion copy 2026-11-13).md`.
- **The security paper:** `caregiving-coordinator/docs/security-paper/paper-final-2026-11-19.md`.
- **The architecture plan:** app repository, docs/architecture.md (on `main`). Parts 4, 5, 7, 8 and 9 are unfilled.
- **Git, course repository:** this report and the full-text file are on the branch `week-4-figma-section-reference-2026-12-09` with their own pull request. The owner merges.
- **Git, app repository** (`LDoomD/Week_4_Caregiving-Coordinator`, private): `main` at a2dbbee, checked 2026-12-09. No open pull request.

## 9. Verification receipt
- **Outcomes and where each came from:** the board contents come from the Figma connector's `get_figjam` read on 2026-12-09, saved to a plain-text file and read in full. Owner decisions come from report 18 and chat on 2026-12-09. Build status comes from `grep` of docs/architecture.md headings and the "Status" line on 2026-12-09.
- **Checks run:** `get_figjam` on node 3089:14568; two scripts to convert the output to text and to extract the four tables; a full read of the text from line 1 to line 1181; a read of lines 86 to 170 of the 2026-11-25 reference report; a read of the Week 4 course page, lines 1 to 80; a read of lines 75 and 111 to 121 of the security paper; `check_handoff.py` on this report (result in the chat).
- **Not checked:**
  - **The pictures on the board.** No screenshot was taken. The cake drawing, the request diagram, the Chrome, Vercel and Supabase screenshots, the ProblemOps and GitHub widgets and the media block were not viewed. Some boxes titled "What lives here:" and the "Dev Glossary" block gave no words.
  - **The step numbers on the nine-step method.** The board does not print them next to each frame. Section 2, part 5 is my reading from two cross-references.
  - **Whether the board matches the Notion lecture notes today.** The 2026-11-25 report compared them. I did not compare them again.
  - **The rest of the security paper** (only lines 75 and 111 to 121 were read this session, plus search hits) and the rest of docs/architecture.md part 2 (only headings and the open-decisions section were read).
  - **Other parts of the Figma file** outside node 3089:14568.
  - The "Not checked" items in report 18 still apply.
- **How this prevents drift:** the board's rubric and the owner's decisions are kept apart (section 1), the numbering confusion is named (section 4, decision 2), and the full text is saved so no answer about the board has to come from memory.
