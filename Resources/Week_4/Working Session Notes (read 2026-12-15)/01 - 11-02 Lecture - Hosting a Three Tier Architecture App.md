# Notes: Week 4 lecture, 11-02 (Hosting a three tier architecture app)

Source: Google Drive file 1NNkM84x5j-D6_-ylhXRJtmVM6RHkLVmGaBEYXiO99M8, "AI Development Residency - Lecture - 2026/11/02 16:56 PST - Notes by Gemini". Read with the Google Drive connector on 2026-12-15. Student names are left out. "Morgan" is the teacher.

## 1. What the document is and how much was read

- The file has three parts: (a) Gemini "Quick notes" (lines 1-115), (b) Gemini "Full notes" with summary, next steps and details (lines 117-280), (c) the full computer-made transcript (lines 282-760).
- I read all of it. The text I saved has 759 lines (the brief said about 762). The first transcript timestamp is 00:00:03. The last timestamp heading is 00:54:39, and the file ends with "Transcription ended after 00:57:21". I reached the end. The final sentence is cut off ("I'm going to stop the recording. But I will").
- The document header says "Nov 3, 2026". The file title says 2026/11/02 16:56 PST. I did not check which is right; likely a time zone difference, but that is a guess.
- Gemini warns: "You should review Gemini's notes to make sure they're accurate."
- Important: the Gemini notes describe a demo (an app called "Hat Check", a pitch deck, 25 ADRs, a 900-row data set) that is NOT in the transcript. See section 6.

## 2. Timeline (transcript)

- 00:00:03: Morgan opens in a pirate voice and joke costume. Says the week 4 content is made; links go in the chat.
- 00:01:17: A student does a pirate "R". Morgan says the weekly lessons are in the weekly lesson space. Audio trouble for one student; others could hear.
- 00:02:46: Morgan lists what is in the weekly lesson space: a page of podcasts, a page of five-minute video explainers, a flashcards page, a quizzes page, all in toggles, plus a weekly class materials page. Says "It will not get you lost anymore." Says students can ask NotebookLM what the class is teaching. Says to stay after the lecture to see Hat Check (the app Morgan is making).
- 00:04:04: Morgan plans to show prototypes, how they were made, the pitch deck and the code (after the lecture). This lecture will be shorter than an hour and a half. Students can follow on FigJam or watch the screen. All the lecture content is also in the lecture notes in Notion.
- 00:06:23: Other ways to take in the content: Notion space, podcasts. Recap: week 1 was enterprise AI development vs vibe coding; then a week on product requirements and product management. Now: the "inards" of what makes software "enterprise".
- 00:07:53: Development operations (DevOps) is cut and moved to next week. This week has three topics: technical architecture, development, and network technology. Starts the restaurant (cake) metaphor: ingredients are programming languages, each picked on purpose.
- 00:09:07: The mixing bowl is software patterns ("the equivalent to a UI design for software"). The type of meal is the data architecture (how data lives, is stored, is shared).
- 00:10:22: The head chef is the technical architect. The restaurant owner is the product manager (vision).
- 00:11:35: Line chefs are designers, developers, content people, robots. They follow the requirements. The restaurant manager is the product owner (day-to-day delivery). Wait staff are HTTP requests.
- 00:12:57: Wait staff carry the request from customer to kitchen and the HTTP response back. The customer does not see what went into it. Ovens are servers.
- 00:14:09: Two ovens: a database server and a web server. "You are the head chef" (and owner, maybe manager). "You are not the line chef."
- 00:15:32: "You and Claude are the head chef." This week stays in the requirements milestone and moves into the implement milestone. Requirements part: architecture, software patterns, database architecture, decision records. CI/CD moves to next week.
- 00:16:54: Web hosting and coding come next. A student asks about product manager vs product owner (see 00:18:02).
- 00:18:02: In a restaurant the owner runs the whole business. On a software team that is the product manager. The product owner runs near-term delivery of what the product manager produced.
- 00:19:26: Big takeaway: "you do not need to know code." You need a UX mindset and a product management mindset. A technical architect is problem solving.
- 00:20:55: The order of work: build specs (functional and non-functional requirements, done last week); weeks 2 and 3 pick the technical architecture; document it in architectural decision records; set up the database; code; push code to servers; ship. A great architect knows: what is happening now that must change, the outcomes wanted, how to know you succeeded, and what to commit to first.
- 00:22:15: Examples of problems: "the software is very slow", "can't handle 40 people at once". Then goals, then success metrics. This is the same as the UX process.
- 00:23:34: The UX "user interface" equivalent here is software patterns, software layers and network technology. Without problems, goals and success measures, "you can't make any change."
- 00:25:08: You can learn patterns and layers, or ask a technical expert like Claude, then document it. You also architect the network, server and database, or ask the expert. The three things you must know: the problems, the expected outcomes, and how you will know you succeeded. Steps four through nine will be taught lightly, "just enough to talk developer."
- 00:26:37: It is a formula that is almost always followed. Plan for the rest: dev talk, dog fooding, what "enterprise ready" means, deliverables, ways to develop and document architecture, layers, patterns, business logic.
- 00:27:52: Design system and week 1 internet content come back. Ends with launch steps. Front end = the client device (browser, phone, watch). Back end = servers and where the work happens.
- 00:29:24: Middle layer = APIs (the wait staff). Full stack = front end, back end and middle layer. Some developers only do the middle layer.
- 00:30:36: Dog fooding: have Claude produce a document, then feed it back as the source of truth, in a new chat. Repeat, building more documents.
- 00:31:58: Asks what to feed Claude first if you have nothing. Students say homework, your idea in your own words, templates, lecture notes.
- 00:33:17: "I've literally given you all the dog fooding material." Do not memorize it; feed it to Claude and use judgment like a head chef. If a line cook says a different pattern is right, the architect decides and documents.
- 00:34:24: Enterprise ready means handling volume (example: 10,000 people in a minute), staying safe and easy to change. Four words: maintainability, security, scalability, reliability.
- 00:35:54: Key word is volume. Architect questions: where data lives, where the app lives, what it is built on, how pieces fit, why built this way (must be documented), how to be reliable, secure and scalable, efficient at "a million users". Deliverables are "not the code itself but the decisions."
- 00:37:14: Pick languages on purpose. The pattern must match the "four promises": reliable, scalable, maintainable, secure. Choose the right oven. Produce the right middle layer.
- 00:38:45: Four platforms: web, desktop (Windows, Mac, Linux), native mobile, internet of things. Each needs different code and architecture.
- 00:40:09: The platform choice drives the languages. Web and desktop apps still need a server and database behind the front end.
- 00:41:26: Mobile and desktop apps still need a server. How to document: an architectural decision record (ADR) with status, context, decision, consequences and tradeoffs. "Every time you push code, you do some type of big feature," make an ADR. Shows a real one "from the techfleet network."
- 00:42:39: ADR parts: context, decision, alternatives considered, consequences (example: accepted risk, easier, public and non-personal data). Change the same record over time. The coder checks code against the ADR so it does not go against it. ADRs are the recipes for line chefs. Starts layers.
- 00:44:01: Presentation layer: students say polished screens and prototypes; on the device client side. Other layers affect it.
- 00:45:17: A student tells of a developer saying a layout change was too large in scope. Morgan: the service layer may change, so scope adds up. "Each of these should be completely separate from each other."
- 00:46:37: Service layer = middle layer between presentation and the rest. Domain layer = business logic (the rules in scripts), kept separate so a new presentation layer does not destroy old rules. Data source layer connects business logic to the database; it "never talks to the presentation layer. It only ever talks to the domain layer." Database holds the data. All layers together are the cake.
- 00:48:06: About 12 or 15 software patterns. A reference lists the problem each solves, when to use it, risks, a real example. Pick one that matches the problem. Technical people can help. Business logic must be compartmentalized (simple, complex, very complex setups).
- 00:49:26: Pop quiz: where does business logic live? Domain layer. Do not put it in the presentation layer for enterprise apps. A throwaway concept could.
- 00:50:45: Design systems = UI kits with reusable code behind them. "In this class, you're just going to use material UI." The architect may hand the choice to a UX designer but is accountable.
- 00:52:03: Walk-through of the ADHD budget app request: browser URL, wait staff over the cloud to the server, head chef passes to line cook, server sends a request to the database server (where the data source layer talks to the database), back out to the website loading.
- 00:53:25: The result is layers and patterns working together. "This step would happen first... and this doesn't talk to this." This week: launch a coded version of the ADHD budget app.
- 00:54:39: Web server hosts the files with business logic; database server holds data; they talk like line cooks. Hosting at a data center or at home is a decision; "99% of the time you go to the hosting provider." Launch steps listed in section 3. Ends: "I'm going to stop the recording."
- 00:57:21: Transcription ended.

## 3. Instructions, rules, requirements and warnings from the teacher

- 00:02:46: Use the weekly lesson content (podcasts, explainers, flashcards, quizzes, class materials). Ask NotebookLM if lost.
- 00:19:26: "you do not need to know code." Be UX-minded and product-minded.
- 00:20:55 and 00:25:08: Know three things: the problems, the expected outcomes, how you will know you succeeded. Describe the problem, the business goals, the success measurements, then steps four to nine.
- 00:20:55: Order: specs, technical architecture, ADRs, database setup, coding, push to servers, ship.
- 00:33:17: Do not memorize; dog food the materials to Claude. Practice "judgment and orchestration like a head chef." Document the decision and the pattern ("Document it. Go.").
- 00:34:24 and 00:37:14: Software must meet four promises: maintainability, security, scalability, reliability. The pattern chosen must match them.
- 00:35:54: Architect's deliverable is the decisions, not the code. "architectural decisions have to be documented and stored and reused."
- 00:41:26: Make an ADR "every time you push code" with a big feature. ADR holds status, context, decision, alternatives, consequences and tradeoffs.
- 00:42:39: Coders must check against the ADR and "don't deviate." Teacher says this can be enforced.
- 00:46:37: Keep layers separate. Business logic goes in the domain layer. The data source layer talks only to the domain layer.
- 00:49:26: Do not put business logic in the presentation layer for an enterprise product.
- 00:50:45: Use Material UI as the design system in this class.
- 00:52:03: The architect is "accountable for the architecture" even when work is handed to others.
- 00:54:39: Launch steps: (1) free accounts on Vercel (web server) and Supabase (data server); (2) get the computer ready with Claude, state outcome and problem; (3) gather documents; (4) dog food documents to Claude; (5) make the project repo; (6) ask Claude to help architect the app; (7) write decisions as ADRs; (8) Claude helps design the database from the software patterns; (9) create the code; (10) connect the code to Supabase, "called a migration"; (11) build features; (12) push to GitHub; (13) push GitHub code to Vercel; (14) launch the web server. "that's what you're going to do this week."
- 00:54:39: Use the lecture materials to dog food Claude.
- No grading rules or due dates were said in the transcript. I did not find any statement about what "good" looks like for grading. The nearest are the four promises and the ADR check.

## 4. Examples and recommendations

Layers (00:44:01 to 00:49:26)
- Five layers named: presentation, service, domain, data source, database. Presentation is on the user device. Service is the middle layer (APIs). Domain holds business logic. Data source connects domain to the database. Database stores data.
- Each should be "completely separate." A UI change can force service layer changes, so scope grows.

Patterns (00:09:07, 00:48:06)
- Patterns are the "mixing bowl." About 12 to 15 exist. For each, check the problem it solves, when to use it, risks, a real example. No specific pattern name was given in the transcript.

Business logic (00:46:37, 00:49:26)
- Lives in the domain layer. Complex "if the user clicks this then do that" rules are the example of complex logic. Setup depends on how complex the rules are.

Data architecture (00:09:07)
- The "meal plan." Decides how data lives, is stored and is shared. Designed like a UI.

Data source and network (00:52:03, 00:54:39)
- Request path: browser URL, middle layer over the cloud, web server, data source layer, database server, response back. Web server hosts business logic files; database server holds data; they are two separate things. Hosting in a data center or at home is possible; usually use a hosting provider.

ADRs (00:41:26, 00:42:39)
- Parts: status, context, decision, alternatives, consequences. Example consequences: accepted risk, easier, public and non-personal. Versioned and updated over time.

Supabase and Vercel (00:54:39)
- Vercel is the web server; Supabase is the database server. Both have free accounts. Connect code to Supabase by a "migration." Push to GitHub, then GitHub to Vercel.

Material UI (00:50:45)
- A design system with reusable code; chosen for this class.

Gemini notes only (not in the transcript, see section 6): Material UI prototypes made with Claude; 25 ADRs pushed to GitHub with the code; database design for up to 10 million requests; Claude connected to Notion and Figma as sources of truth; a 1,000-job CSV for synonym mapping.

## 5. Contradictions or additions to the course homework

Compared with the Build and Launch Checklist (14 steps; at least three ADRs for Next.js with Material UI, Vercel, Supabase; database diagram; live Vercel app). I did not open the checklist in this task; I used only the points in the brief.
- Adds: the teacher's launch list has 14 items (see section 3), the same count. It does not name Next.js. It does not name a database diagram. It does not say "at least three ADRs." I did not find those in the transcript.
- Fits: ADRs, Supabase, Vercel, Material UI, GitHub, migration, live launch all appear.
- Adds: ADRs should be made "every time you push code" with a big feature, and coders check code against them. That suggests more than three over time. Also, ADRs need alternatives considered and consequences.
- Adds: the four promises (reliable, scalable, maintainable, secure) must drive the pattern choice. Layers must be separate; business logic belongs in the domain layer; data source talks only to the domain layer.
- Adds: start from problem, goals and success metrics before choosing architecture.
- Different: the teacher's example app is the ADHD budget app; the student uses a caregiving app (course example only).
- Different: CI/CD and DevOps were moved to next week, so not part of this week.
- The word "migration" is used for connecting code to Supabase. The teacher did not say what a migration contains.

## 6. Possible machine errors and doubts

- Gemini's "Quick notes" and "Details" talk about Hat Check, a pitch deck, 25 ADRs, 900 rows, 10 million requests, a CSV of 1,000 jobs and Notion/Figma links. The transcript tab never contains these. It only says Hat Check will be shown after the lecture. The notes probably came from the second recording (the file lists "Recording" and "Recording 2"), but I cannot confirm. Treat those details as unverified.
- Gemini notes name a student as building a "native mobile app" and a task "Morgan: Finish Coding"; not in the transcript. Likely wrong. The "Next steps" list is the teacher's launch steps written as tasks for the group.
- Gemini notes mention a pop quiz answer by a student; matches the transcript (domain layer).
- Opening line "Die, ladies" is likely "Ahoy". "Lionus Torvald's locker" is Linus Torvalds. "Davy Jones's locker" is correct.
- "weight staff" means wait staff. "inards" means innards. "Verscell/Berscell" is Vercel. "Subase/Superbase" is Supabase. "Claudia" at 00:31:58 is probably Claude. "HTTP requests are wait staff" is the teacher's own metaphor.
- 00:22:15: "There's 14 UX people in the room" is as written; the number may be wrong.
- 00:44:01: A student's "Append." (said twice) is unclear; the Gemini notes say it was "frontend", which is a guess.
- 00:33:17 and 00:32: One student's answer "work" was heard as homework by the teacher.
- 00:38:45: "What we know to be true is devices" is garbled; the teacher means "platforms."
- 00:52:03: "ones and zeros" for the URL is the teacher's joke or a transcript glitch; unclear.
- 00:54:39: "check thing check to see if this thing" is garbled. "Superbase called a migration" means Supabase migration.
- The doc says "Nov 3" while the file title says 11/02 PST. Gemini also says the transcript "might contain errors."
- The pirate costume talk (00:00:03 to 00:04:04) and audio trouble are small talk with no course content.
