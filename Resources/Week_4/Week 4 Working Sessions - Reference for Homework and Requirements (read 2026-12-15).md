# Week 4 working sessions: reference for the homework and requirements

Made 2026-12-15. Use this file when you need to know what the teacher (Morgan) said in the Week 4 lecture and working sessions, and how it ties to the Figma board, the checklist and the architecture plan.

## 0. How to use this file, and its limits

**How to use it:** find your question in section 2 (requirements), section 3 (Figma frames), section 4 (architecture plan) or section 5 (ADRs). Each row says which session and timestamp to open. The full notes for each session are in the four files in section 8.

**Limits you must know:**
- The sources are Google Docs made by Gemini (a machine). The notes and the transcripts can contain errors. Gemini's own notice says so.
- I did not read the four Google Docs myself. Four helper readers read them, one each, and wrote the four notes files in section 8. I read all four notes files in full. I did not check the notes line by line against the Google Docs. Each reader said it reached the end of its document.
- The 11/5 session has **no transcript**. It is Gemini's notes only, with no timestamps.
- The videos were not watched.
- Student names are left out. "A student" means a classmate.
- The notes do not say the teacher showed any Figma frame by its title. See section 3.

## 1. The four sessions

| Session | Google Doc id | What was read | How much | Main content |
|---|---|---|---|---|
| 11/2 Lecture, "Hosting a Three Tier Architecture App" | `1NNkM84x5j-D6_-ylhXRJtmVM6RHkLVmGaBEYXiO99M8` | Notes and transcript | 759 lines. Transcript 00:00:03 to 00:54:39. Document says it ended 00:57:21. | The teacher's lecture: restaurant picture, four promises, layers, patterns, ADRs, launch steps |
| 11/4 Working session | `1LPFjae8NNiwAAlKsNmbyGXo1y17I-jHHmTJWRHdOqJk` | Notes and transcript | Transcript 00:00:02 to 00:52:34. Document says it ended 00:55:31. Line count not measured. | Teacher builds an architecture live with Claude, one decision at a time |
| 11/5 Working session | `1_oIES8rcxwsvig_MLQMSWtXlBJv_J9p4oGgHJJFhyhU` | Notes only | 127 lines. No transcript, no timestamps. | Same demo, more decisions: grounding, accuracy, latency |
| 11/7 Working session | `14nCNoeW1S8wyTnpv9NNdAp-vZgljIc5iCSJtxBHhHec` | Notes and transcript | 1,952 lines. Speech 00:00:00 to 02:49:25. Document says it ended 03:28:27. | Three students work out loud. Teacher coaches. Supabase sign-up lessons. |

The teacher's demo app is called "Hat Check" in most places and "Hatch Check" in the 11/5 notes. I take that as a spelling difference.

## 2. The Week 4 requirements, and what the sessions add

The requirements come from the course page (`Resources/Week_4/Week 4 Coding Challenge - Code and Launch a Web App (Notion copy 2026-11-13).md`) and the owner's checklist. The sessions never mention the 14-step checklist by name, a database diagram, Next.js (11/2, 11/4, 11/5), the submission email or a due date. See section 7.

| Requirement | What the sessions say | Use it for |
|---|---|---|
| Build and launch a three-tier web app (screens, server code, database) | 11/2 00:52:03 walks one request: browser, then the server, then the database, then back. 00:54:39: Vercel is the web server, Supabase is the database server. | Plan part 8 (how one request flows) |
| Architecture comes before code | 11/2 00:20:55: order is specs, technical architecture, ADRs, database setup, code, push, ship. 11/4 00:00:02: "build architecture before building." | Checklist step 5 |
| Teacher's list of four things technical architecture covers | 11/7 00:24:08 to 00:29:39: layers, software patterns, business logic, and the network technology (internet, database, servers). | Check the plan covers all four (section 4) |
| At least three ADRs (Next.js with Material UI, Vercel, Supabase) | The teacher did not say this in any session. A student read it from the homework aloud (11/7 01:04:32). 11/2 00:41:26: make an ADR for every big feature you push. The telehealth student's plan lists three ADRs for Next.js, Vercel and Supabase (11/7 01:39:37). | Checklist step 6 |
| A new ADR for each other big choice | 11/2 00:41:26 and 00:42:39 | Step 6 and step 9 |
| Database design and diagram | 11/4 00:16:57: Claude's plan includes "design the database tables and the diagram." The diagram was not shown being made. | Step 7 |
| Sign up and log in; each person sees only their own data | 11/7 02:02:44 to 02:38:47: a student builds this with Supabase (section 6) | Steps 9 and 10 |
| Row Level Security on every table | 11/7 02:12:16 and 02:44: sign-in token on every request lets Row Level Security limit each person to their own rows | Step 7 and step 9 |
| Material UI | 11/2 00:50:45: "In this class, you're just going to use material UI." | Step 4 (done) and the Material UI ADR |
| Use your own app (Premium) | 11/4 00:00:02: students with their own apps "follow the patterns" and apply them to their own app. | Confirms the owner's track |
| Use Notion and the lecture notes as "dog food" | 11/2 00:30:36, 11/4 00:10:44, 11/7 01:04:32 | How every session starts |
| Live app on Vercel, tickets moved to Done | Not discussed in these sessions | Course page and checklist only |

## 3. How the sessions tie to the Figma board

**Short answer:** the notes show the teacher pointing students to the Figma board (called "FigJam") as the lecture source, but **no note names a frame by its title**. I could not tell from these notes which frame was on screen at any moment. The lecture topics do follow the board's frames, so the board and the lectures cover the same material. The matches below are my reading by topic. They are not stated by the teacher.

**Where the notes mention the board:**
- 11/2 00:04:04: students "can follow on FigJam or watch the screen." All the lecture content is also in the Notion lecture notes.
- 11/4 00:16:57: the file was too large to attach to Claude, so the teacher said to try the FigJam file instead.
- 11/5 (notes only): the teacher planned to put the session prompts in Figma.
- 11/7: the teacher told a student "the lecture notes and the Figjam are the same" (in the 00:24:08 to 00:29:39 stretch). At 00:03:01 he asked to see a student's pitch deck, which is in Figma from week two. That is a different Figma file use.

**Topic match, lecture to board frame.** Frame titles come from `Resources/Week_4/Week 4 Figma Section - Full Text (Figma board read 2026-12-09).md` and report 19 (`Resources/Week_4/Dog Feeding Reports/dogfood-2026-12-09-handoff-week-4-figma-section-reference.md`).

| Lecture moment | Board frame it matches (my reading) | Does the board give more? |
|---|---|---|
| 11/2 00:07:53 to 00:15:32: restaurant picture (ingredients, bowl, head chef, owner, manager, line chefs, wait staff, ovens) | "If Enterprise Architecture were a restaurant" and "What does a Technical Architect do" | Same picture |
| 11/2 00:15:32 and 00:33:17: "You and Claude are the head chef" | "YOU AND CLAUDE ARE THE HEAD CHEFS" | Same line |
| 11/2 00:20:55 to 00:25:08: problems, goals, success measures, then "steps four through nine" taught lightly | "The Language of Change from ProblemOps Applied to Technical Architecture" (the nine-step method) | Yes. The board lists the nine steps with an ADR for each decision. |
| 11/2 00:30:36 to 00:33:17: dog food | "Steps to Produce Literally Anything with Claude Code and Dogfooding" | Yes. Ten steps. |
| 11/2 00:34:24 to 00:37:14: four promises | "What does Enterprise ready mean" | Same four words |
| 11/2 00:38:45 to 00:41:26: four platforms | "Platforms for App Development" | Yes, with a comparison table |
| 11/2 00:41:26 and 00:42:39: ADRs, with a real one from the Tech Fleet network | "Architectural Decision Records" (class setup, example ADR, a real Tech Fleet ADR) | Yes |
| 11/2 00:44:01 to 00:49:26: five layers | "Layers of Software Architecture" | Yes. Adds the five DON'Ts and the service layer note (section 4). |
| 11/2 00:48:06: "about 12 or 15 software patterns" | "Enterprise Software Architecture Patterns" (15 cards) | Yes. The transcript names no pattern. |
| 11/2 00:46:37 and 00:49:26: business logic in the domain layer; simple, complex, very complex | "Three Approaches to Architecting Business Logic in the Domain Layer" | Yes. The transcript does not say "Transaction Script," "Table Module" or "Domain Model." The board does. |
| 11/2 00:50:45: Material UI | "Design Systems" | Yes, much more |
| 11/2 00:52:03: one request, browser to server to database | "How the Web Works" (19-step picture) | Yes |
| 11/2 00:54:39: teacher's 14 launch steps | "In This Class, This Is How You Launch" (14 frames) | See the order difference below |
| 11/2 00:40:09 and 00:54:39: web and desktop apps still need a server and a database; hosting at a data center or at home is a choice, and "99% of the time you go to the hosting provider" | "Web Servers and Database Servers" | Yes |

**Board frames the notes never mention** (topic only, not stated by the teacher): Fowler's ten big lessons ("Technical Architecture Deliverables"), "When Something Breaks," "Section 29" (four areas table), "Milestones and the Development Lifecycle," "Working Sessions This Week," "Deliverables for Code and Launch." For these, the board is the only source. Use the full-text file.

**The three launch orders differ.** All three have 14 items, but the order is not the same:
- **Teacher, spoken (11/2 00:54:39):** accounts, computer check, gather documents, dog food, make the repo, architect, ADRs, database design, code, connect to Supabase with a migration, build features, push to GitHub, push to Vercel, launch.
- **Board frames:** ADRs come last (frame 14), after the live test.
- **Owner's checklist:** ADRs are step 6, before the database tables. The owner decided to follow the checklist in order (report 20, section 1).

So the next step on the Figma question is not urgent. The lectures and the board cover the same topics. A reread of the board is only needed for the frames in the list above that no session discussed.

## 4. Architecture plan: what the sessions say that matters for the next parts

The plan is `docs/architecture.md` in the app repository. Parts 4, 7 and 8 are still empty.

**Part 4, layers (11/2 00:44:01 to 00:49:26, and 11/7 quizzes):**
- Five layers named: presentation, service, domain, data source, database.
- "Each of these should be completely separate from each other." A screen change can push changes into the service layer, so scope grows.
- Service layer: "the middle layer between presentation and the rest" (the teacher also calls the middle layer the APIs and the wait staff). In the quiz at 11/7 00:48:40, "wait staff" (HTTP requests and responses) is the service layer.
- Domain layer: business logic. Kept apart so a new screen does not break old rules.
- Data source layer: connects the domain layer to the database. It "never talks to the presentation layer. It only ever talks to the domain layer."
- Pop quiz, 11/2 00:49:26: business logic lives in the domain layer, not in the presentation layer.
- 11/7: a student said business logic lives on the web server (for example Vercel). The teacher said "Yep."

**A difference to look at, not decided here.** The lectures describe a service layer as a layer of its own. The plan's part 5 says "No separate service layer" for Transaction Scripts, based on the board's text ("an app built only from Transaction Scripts usually does not need one"). The board allows both. The lecture notes do not discuss this case. Whether part 4 should say it plainly is the owner's choice.

**Part 5, pattern:** 11/2 00:48:06 says about 12 to 15 patterns exist, to pick one that matches the problem. No pattern is named in any session. The plan's part 5 covers only business rules. The board's step 4 (patterns) may need a line on the overall shape. This is my reading, not a decision.

**Part 7, four promises:**
- 11/2 00:34:24 and 00:37:14: maintainability, security, scalability, reliability. The pattern must match them.
- 11/7 01:47:23 and 01:44:46: the teacher lists reliability, scalability, **performance** and security. The notes do not resolve the difference. It may be a slip or a transcript error. The plan and the board use "reliable, scalable, maintainable, secure."
- 11/2 00:34:24 gives the size of the test: "10,000 people in a minute."

**Part 8, one request end to end:** 11/2 00:52:03: browser URL, then the request over the cloud to the web server, then the domain logic, then the data source layer, then the database server, and the answer back out to the page. The 11/7 telehealth and research students show a real version: sign-in token on each request, Row Level Security (section 6).

**Network technology:** the teacher counts it as the fourth part of technical architecture (11/7 00:24:08 to 00:29:39: the internet, the database, the servers). The plan has no part named for it. Part 2 covers the three tiers and where each runs. Check whether that is enough before the owner says yes to the plan.

## 5. ADRs: what the teacher showed and said

- **When:** "every time you push code" with a big feature (11/2 00:41:26).
- **What is in one:** status, context, decision, alternatives considered, consequences and trade-offs (11/2 00:41:26 and 00:42:39). Update the same record over time.
- **Why:** coders check code against the ADR so it does not go against it (11/2 00:42:39). ADRs are "recipes for the line chefs."
- **How the teacher made them with Claude (11/4):**
  1. Open Claude for desktop and start a new chat.
  2. Give it the vision, scope, epics and features, the lecture notes and the homework ("dog food").
  3. Say: build the architecture before building, document it, co-create it, ask me what to decide. Say "I don't know what I'm doing, break it down."
  4. Claude asks **one decision at a time**. The teacher first states the problem and the outcome, asks Claude to explain strengths and weaknesses if unsure, decides himself, and pushes back on parts he does not accept.
  5. Each decision becomes an ADR on its own page. He told Claude to stop putting them on the architecture page, because "it takes shortcuts" and the page gets messy (00:46:33).
  6. Send feedback in batches and take one decision at a time (00:49:31, 00:51:12).
- **Good decisions in the demo:** start from a stated problem and outcome; options with strengths and weaknesses; the human picks and can reject Claude's steps ("I don't want to offload my thinking"); design for what happens when a service is down (11/4 00:43:07).
- **Examples of decisions in the demo (not ours):** data stored in the browser with no accounts; reading a posting with AI plus keywords; a three-bucket result view; "grounding" (the AI must give a real quote); latency and privacy cost (11/4 and 11/5).
- **Where ADRs live:** in the demo they were in Notion. The course page says `docs/adr` in the repository. The 11/5 notes say ADRs "travel with the code" and also show Notion pages, and do not reconcile the two. Follow the course page and the checklist: `docs/adr`.
- **Time:** "It's not going to take 20 minutes" (11/4 00:32:09).
- **Check the ADRs yourself:** the teacher told students to skeptically audit Claude's ADRs for mistakes and gaps (11/5 notes).
- **Extra ADR ideas from the sessions, not decided:** a data-location or region choice (the telehealth student found Supabase's free tier had no region she needed and Claude advised a new ADR note, 11/7 01:49:31; the plan already lists the Supabase region as unconfirmed in part 10) and the email confirmation choice (section 6).

## 6. Building lessons for steps 8 and 9 (from the 11/7 research-tool student)

These come from a student's session with Claude. I have not checked them against Supabase's own pages. Treat them as leads to verify when we build.
- Add a server-side Supabase client that reads the signed-in person from cookies, and a Next.js middleware that refreshes the sign-in on every request. This lets Row Level Security limit each person to their own rows (11/7 02:12:16, 02:16:44).
- Claude reported from the Supabase docs: the refresh call is now `getClaims`; no code may run between creating the client and that call; `getUser` is for checking on the server whether a sign-in was revoked. Claude said part of this came from secondary sources (11/7 02:16:44).
- Ordinary requests run as the signed-in person, never with the service role key (11/7 02:06:01). The plan's part 2 already says the admin key is not needed for the foundation screens.
- **Email confirmation:** Supabase's built-in email sender sends only to project team or organization members and only about two emails an hour. Others get "email address not authorized." Test with the project owner's email, or add testers under the organization team. Add a custom email sender before launch (11/7 02:23:46 to 02:38:47). The plan already turns email confirmation off for Week 4 and requires it on before real data (part 3, decided 2026-11-25).
- Two AI tools gave opposite advice. The fix was to ask each for authoritative evidence and check the docs (11/7 02:25:15 to 02:41:33).
- Supabase region cannot be switched later. You make a new project and move the data (11/7 01:49:31).
- Telehealth student: build a thin "walking skeleton," one full case end to end. Claude's list: scope file, three ADRs, database design and diagram, scaffold the app, deploy an empty app to Vercel early, then set up Supabase and the first migration (11/7 01:39:37).

## 7. Rules and habits the teacher stressed

- **Outcome first.** "Always give it the outcome first" (11/4 00:33:11). If question one is unclear, do not answer question two (11/7 01:21:27).
- **One decision at a time.** (11/4 00:49:31)
- **Do not offload your thinking.** Understand what Claude asks (11/4 00:27:59). "You are the one that makes the calls" (11/7 02:15:34).
- **Dog food every time.** Feed Claude the saved documents. "Don't ever forget to dog food things to Claude" (11/4 00:18:50). Notion links work: "read these pages" (11/7 01:04:32).
- **Claude forgets.** Use skills, CI checks (next week) and Notion documents as permanent memory. Files Claude makes in its own folders can be temporary (11/7 01:32:28, 01:14:16). Skills are not always read. Hooks can help (11/7 01:35).
- **Demand evidence.** "Give me authoritative evidence." "None of us know" (11/7 02:27:38 to 02:41:33).
- **Do not panic at "too big."** Without Claude, a large app takes "nine months to a year." With Claude it is faster, but "way more than a week" (11/7 01:44:46). Stay outcome based and go step by step.
- **Tickets need full detail:** full acceptance criteria, user and technical requirements, user stories, problems, test scope and goals, use cases (11/4 00:44:03).
- **The architect is accountable** for the architecture even when work is handed off (11/2 00:52:03).
- **Repository:** at 11/7 01:02:53 and 01:41:17 the teacher told a student to start a **new repo** for Week 4. The course page says to reuse the Week 2 repository. The owner decided on 2026-11-19 to use the renamed Week 2 repository, `Week_4_Caregiving-Coordinator`. This is a known difference, and the owner's choice stands (also noted in `Resources/Week_4/Week 4 Reference Report - Figma, Notion and Checklist Review (2026-11-25).md`, section 11.4).
- **Scope:** the teacher did not object when a student narrowed a very large app to a working slice with honest "launch gated" placeholders. The notes say this is not a stated rule (11/7 01:36:40 to 01:48:24). The owner's own narrowing (foundation, Breaks, Paperwork) was decided 2026-11-30.

## 8. Not found, and the files behind this reference

**I did not find, in any of the four sessions:** the 14-step Build and Launch Checklist by name; "at least three ADRs" said by the teacher; a database diagram requirement; the submission email or steps; a due date (11/7 00:16:01: students will have "a coded app by the end of next week"; the course page says due Nov 16); what a "migration" contains (11/2 00:54:39 only names it); any pattern by name; anything about caregiving, health data or private records.

**Gemini items not in the transcript (11/2):** Hat Check details, 25 ADRs, a 900-row data set, 10 million requests, a 1,000-job CSV, Notion and Figma links. Treat them as unverified (notes file 01, section 6).

**Files:**
- `Resources/Week_4/Working Session Notes (read 2026-12-15)/01 - 11-02 Lecture - Hosting a Three Tier Architecture App.md` (132 lines)
- `Resources/Week_4/Working Session Notes (read 2026-12-15)/02 - 11-04 Working Session - ADRs and architecture decisions with Claude.md` (117 lines)
- `Resources/Week_4/Working Session Notes (read 2026-12-15)/03 - 11-05 Working Session - ADRs and architecture decisions with Claude.md` (80 lines)
- `Resources/Week_4/Working Session Notes (read 2026-12-15)/04 - 11-07 Working Session - students working out loud.md` (193 lines)
- Earlier summary of the same sessions: `Resources/Week_4/Week 4 Reference Report - Figma, Notion and Checklist Review (2026-11-25).md`, section 11.
- Course page, checklist, steps page: `Resources/Week_4/Week 4 Coding Challenge - Code and Launch a Web App (Notion copy 2026-11-13).md`, `Resources/Week_4/Build and Launch Checklist (Notion copy 2026-11-13).md`, `Resources/Week_4/MY STEPS - Week 4 Build and Launch the App (plain words, 2026-11-18).md`.
- Figma full text: `Resources/Week_4/Week 4 Figma Section - Full Text (Figma board read 2026-12-09).md`.
