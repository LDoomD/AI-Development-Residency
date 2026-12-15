# 04 - 11-07 Working Session - students working out loud

Source: Google Drive file id 14nCNoeW1S8wyTnpv9NNdAp-vZgljIc5iCSJtxBHhHec, "AI Development Residency - Working Session - 2026/11/07 08:58 PST - Notes by Gemini". Read in full on 2026-12-15. Student names are left out on purpose. The teacher is called Morgan (named in the document).

## 1. What the document is and how much was read

- It has two parts: Gemini's quick notes (lines 1-289) and the full transcript (lines 290-1952).
- The text file I read had 1,952 lines (the earlier check said about 1,136; the tool's text export is longer, so the line count differs).
- First transcript timestamp: 00:00:00. Last timestamp marker with speech: 02:49:25. The file ends with "Transcription ended after 03:28:27". I did not find any speech after about 02:49:30 other than goodbyes.
- I reached the very end (last line: "This editable transcript was computer generated and might contain errors").
- Format of the session: students share their screen one at a time and work out loud. Morgan coaches, asks quiz questions and lets the group ask questions. Three students presented: one with a media-event app (about 00:00 to 00:59), one with a telehealth app (about 01:00 to 02:00), one with a research-quality tool (about 02:01 to 02:41). Then a round of "what did you learn" (02:42 to 02:49).
- Attachment named in the header: "Claude Prompt from 11/5" (I did not see its contents).

## 2. Timeline

- 00:00:00 First student shares screen. Morgan asks another student to watch the chat and tell the presenter who is asking.
- 00:00:19 Presenter explains the app: for media professionals (creators, journalists, PR teams). Has a "priority feed" for things due in a 24-hour window. Invitations have four RSVP states: pending, accepted, waitlisted, declined. Import by CSV, PDF, screenshot. Built interactive walkthroughs for features.
- 00:03:01 Morgan asks to see the pitch deck (Figma, from week two). One core workflow for three working styles (journalist, photographer, creator). MVP1 is for one person, not a team workspace.
- 00:05:54 MVP1 list: invitation, RSVP fee, credential schedule, priority feed, coverage status, date review.
- 00:07:10 Backlog and success measures. Presenter says the team spent the week on technical decisions and still has a few architecture maps to make.
- 00:08:27 Morgan: start working on your real work and talk out loud, "that'll maximize the time" for production.
- 00:10:30 Presenter builds a prompt for a design tool ("work" in the transcript) from the saved architecture map.
- 00:12:05 A student asks what the prompt is for. Answer: a detailed prompt with requirements plus the architecture map so the tool builds the gallery prototype. Presenter says you must keep reminding AI because "AI will hallucinate."
- 00:14:38 Presenter's map process: map is marked draft, review, or founder-approved with a date. Always makes two versions: a user flow map and an information architecture map.
- 00:16:01 Morgan: next week the class publishes its own apps; they will have "a coded app by the end of next week."
- 00:17:06 Presenter's coding plan: push new requirements, tighten the build plan, decide about a technical spike, then web and phone versions.
- 00:18:40 Interactive walkthrough shown as a way to find edge cases and do QA. Morgan: "If it works for you, I think it's great."
- 00:20:01 Priority feed architecture map shown. Morgan and a student say it is "visual noise." Morgan: it is "owner's choice"; if you work with others you must account for how they read.
- 00:24:08 Pop quiz 1 (open book) to a student: what are the parts of technical architecture? (Answers in section 3.)
- 00:29:39 Back to the presenter: priority feed drill-down user flow map; will approve and lock it, then make a prompt for the walkthrough.
- 00:33:55 Presenter explains the map, review, approve, lock, prototype loop.
- 00:36:17 Versioning: every change makes a new gallery file. Files are only on the laptop so far, not yet pushed to Notion or GitHub.
- 00:38:54 Presenter chooses which files to upload (two maps plus the current gallery). Had to stop and restart because the gallery file was missing.
- 00:42:16 While waiting, Morgan runs pop quizzes (two more students).
- 00:47:10 Pop quiz 2: what do you build before technical architecture? Pop quiz 3: what is the "wait staff" in the restaurant picture? Answer: HTTP requests and responses; layer = service layer.
- 00:51:05 Presenter tests the new prototype. Morgan notes the AI built its own version of what Figma does, but on the laptop, not a public link.
- 00:52:41 Presenter explains numbered QA tags that point back to the Product Requirements Document (PRD).
- 00:55:49 Review of the generated file (screens, states, links, flows, walkthrough steps, future ideas). It is the approved lean MVP file that will go to GitHub. One test did not complete; presenter will fix it.
- 00:58:21 Change log shown (versions, unchanged items, decisions, limits). Morgan: "I like your approach of the change log."
- 00:59:38 Applause. Morgan hands over to the second student (telehealth app). Task: start Week 4 homework from scratch and think out loud.
- 01:01:42 Student reads the homework: three-tier web app, Next.js, Material UI, Vercel, Supabase; week 2 and 3 requirements get built in week 4.
- 01:02:53 Student asks: new repo or the same one? Morgan: "New repo."
- 01:04:32 Dog feeding: Morgan says you can give Claude Notion links ("read these pages. It's easier"). Student reads the goals aloud (see section 5).
- 01:07:50 Student starts a new Claude chat, pastes Notion links (homework, week 3 handoff, lecture notes). Asks Claude to go step by step and explain.
- 01:09:43 Morgan says the lecture notes are in Notion under "student space" and in a second space called "lecture notes."
- 01:11:55 Claude gets 404 on the two Tech Fleet pages because the Notion connector was on a personal workspace. Student reconnects. Morgan: it probably read the public page in the browser instead of through MCP permissions.
- 01:14:16 Student worries about giving Claude permissions. Morgan: "it's a good instinct." Question about claude.md: Morgan says files Claude makes are temporary and can disappear, so store them somewhere permanent.
- 01:15:34 Student explains the real project: a regulated telehealth platform in the UAE that offers online doctor consults and compounded longevity peptides.
- 01:17:25 Claude flags a conflict between "build the whole MVP1 in a week, nothing fake" and a regulated telehealth platform. It offers three options: working vertical slice, full MVP1 attempt, or rescope.
- 01:21:27 Morgan: do not bother with question two if question one is unclear; answer question one. Morgan: lead with the outcome. Student picks the vertical slice.
- 01:22:42 Morgan asks for the outcome first, then asks "what could you do if I wasn't in the room?" and "is there something you can dog food it?" Points to week 2 (product management).
- 01:28:17 Student explains the product must be ready before licensing. Morgan and another student say they trust her judgment.
- 01:32:28 Morgan on memory: Claude has no memory by default; use skills, CI checks (coming next week) and Notion documents to enforce rules permanently.
- 01:34:30 Claude recommends a "walking skeleton": one full patient case end to end. Morgan: without dog food and a clear outcome you would not get an answer this good.
- 01:36:40 Student reads the week's scope: patient side (landing page, disclosure, booking, intake, eligibility, portal) and clinic side (pipeline board, case review, labs, consult notes). Video, payments, and a national health-records link are shown as honest "launch gated" placeholders. Out of scope: hormone TRT pathway, refills, native app.
- 01:38:07 Data residency flag: Supabase free tier may not have a UAE region.
- 01:39:37 Claude's first steps: write the build scope file, three ADRs (Next.js, Vercel, Supabase), design the database schema and diagram, scaffold the app, deploy an empty app to Vercel early, then set up Supabase and the first migration.
- 01:41:17 Claude says to build in a subfolder of the old repo. Morgan: no, start a new repo; "I got to audit it" (Morgan will check where Claude got that).
- 01:43:01 Student asks Claude to create the new repo. Wants Claude to explain the build plan change before making it.
- 01:44:46 Student asks why the scope was too big. Morgan: without Claude it could take nine months to a year; with Claude it is faster but still far more than a week.
- 01:47:23 Morgan lists the four enterprise qualities (section 3).
- 01:49:31 Claude reply on regions: no switch to change region; you must make a new project and move data. Supabase has no UAE region.
- 01:50:51 Morgan: ask for other options if it is a hard requirement; pick the tool you need.
- 01:52:23 Claude explains ADRs and database schema/ERD.
- 01:55:10 Claude created the repo and explains the build plan change (same phases, thinner slice).
- 01:56:32 Student presses "start phase zero" (scope doc, three ADRs, database design).
- 01:57:53 Morgan praises her. Asks "why do you dog food?" and for her advice to others (section 4).
- 02:00:39 Applause. Third student starts (45 minutes).
- 02:01:26 Third student says hosted Supabase is just finished. App: a research quality auditor that checks whether quotes in reports match interview transcripts and the right participant.
- 02:02:44 Prompt: start item nine (sign up and login), read requirements and architecture, explain the first step in at most three plain sentences, use each signed-in user's identity and owner-only RLS, do not commit or push.
- 02:04:15 Morgan asks what Vercel is and what layer it sits in. Student answers (section 3).
- 02:06:01 Claude reads requirements, architecture and ADRs: ordinary requests run as the signed-in user, never a service role.
- 02:07:24 Student works in the terminal (not Claude Desktop) on advice from ChatGPT. Morgan: "Totally cool."
- 02:09:23 Student runs ChatGPT and Claude at the same time; stores questions and answers in Google Docs.
- 02:12:16 Claude's first step: add a server-side Supabase client and a Next.js middleware that refreshes the session on every request so Row Level Security can scope data.
- 02:15:34 Morgan: you are talking to machinery that predicts the next character; "you are the one that makes the calls." Morgan posts a pop quiz question to a student in the chat (and later one to another); no answers shown.
- 02:16:44 Claude fetches the official Supabase docs. It notes the refresh call is now `getClaims`, no code may run between the client creation and that call, and `getUser` is for detecting revocation on the server. It adds `lib/supabase/server.ts` and a middleware helper plus a root middleware. A stale Next build error came from a deleted connection-check page, so it cleared the generated types folder.
- 02:19:55 Claude's next step: sign up and login UI (form plus server actions, sign out). It asks about email confirmation.
- 02:21:48 Claude recommends keeping email confirmation on for the real app, with option to turn off in development.
- 02:23:46 Claude notes Supabase's built-in mail sender is rate limited. Student first says turn it off.
- 02:25:15 ChatGPT says keep it on. Conflicting advice. Student changes mind and tells Claude to keep it on and check if her test address is eligible.
- 02:27:38 Morgan: ask for authoritative evidence.
- 02:32:12 Claude checks docs: the built-in sender only delivers to project team or organization members; others get "email address not authorized"; about two emails per hour per project. Claude fixes its checklist that said "off". The account that created the project is automatically a team member.
- 02:38:47 Takeaway: test with the account email; before launch add a custom SMTP sender. Morgan: ask both AIs for proof.
- 02:39:49 Morgan: AI answers can be cached training data and wrong. 02:41:33 "None of us know."
- 02:41:33 Morgan ends early to bring people back together. Applause.
- 02:42:43 Round of "what did you learn" (section 4). 02:49:25 last student says the lesson is to question both opinions. Morgan: try it, fail, learn.
- 02:49:30 or so Morgan ends the session, "See you Monday." Students say goodbye; two students move to Discord. Transcript ends (stated end 03:28:27, no more speech).

## 3. What the teacher said (answers, rules, warnings)

Technical architecture (pop quiz, 00:24:08 to 00:29:39)
- Student answered: layers, software patterns, business logic. Morgan: "Yes." Fourth part: the network technology (the internet, the database, the servers). Morgan: "You need to architect the network technology, the database, the servers, the ovens, all that."
- Morgan: "All four of those things should be what it covers" (this was about the architecture map). Morgan also said you document technical architecture through ADRs. Morgan told the student to look at the lecture notes and the FigJam ("The lecture notes and the Figjam are the same").
- Morgan: "Nobody gets it out of the gate."
- 00:47:10 Quiz: what do you build before technical architecture? Student: market research, feature comparison, epics, features and tasks. Morgan: "You got it right."
- 00:48:40 Quiz: what is the wait staff in the restaurant picture? Student: HTTP requests and responses (carry the request from the customer's computer to the web server, and carry files and data back; data from the database server always goes through the web server first). Morgan asked "what layer is it?" Answer: the service layer.
- 02:04:15 Quiz on Vercel. Student: a server like a middleman between the presentation layer and the database; takes requests, runs scripts, saves to the database, sends results back; protects the database from direct access. Morgan: "You got it." (Morgan pushed her to name the layer; she said it sits between the presentation layer and the database. The transcript does not show Morgan saying the layer's name.)
- 02:44 A student said (not Morgan) that business logic lives on the web server (for example Vercel). Morgan said "Yep."

Scope and "too big" (01:44:46 to 01:48:24)
- Without Claude, an app at that level "could take nine months to a year." With Claude "it's quicker but it's still way more than a week."
- Enterprise grade: "10,000 people can use it without any type of crazy errors." Four aspects: reliability, scalability, performance and security ("We go over it in week four").
- Morgan: you can build it in a week but it "won't be a business that you can sustain." Ask what the outcome is. A prototype can take a day; a market-ready app needs the process.
- "Trust your instinct" when a partner says it will only take a week.

Repo (01:02:53, 01:41:17)
- Start a new repo for Week 4. Claude's advice to reuse the old repo or use a subfolder was wrong for this course; Morgan said to make a new repo on GitHub and give it to Claude. Morgan said they would audit that claim (it may have come from Tech Fleet docs).

Dog feeding and prompting (01:04:32 to 01:36:40, 01:57:53)
- Give Claude Notion links and say "read these pages."
- Lead with the outcome, not with Claude's options. "Describe to me the outcome." If question one is unknown, do not answer question two.
- Techniques when stuck: address Claude, ask it, or dog food it with earlier weeks (product management was week 2).
- "Collaborators forget five minutes later" (transcript garbled); "get ready to rein it back" to the balance if it drifts.
- Purpose of dog feeding (student's answer, Morgan nodded): gives context, direction, a source of truth and reference; without it outputs are broad.
- "This is the way you will be able to succeed in any situation": dog food it, state the outcome, ask "what do you recommend based on the outcome?"

Memory, skills, hooks (01:32:28 and 01:35)
- Claude has no memory by default. Put in place skills that are enforceable and act as permanent memory, CI checks (learned "this coming week"), and Notion documents that Claude must read each time.
- Skills are not always read (student's complaint). Morgan: "you can engineer it better. You can build things called hooks. But I think it's just the way the models are built."
- Files Claude writes in its own folders may be temporary; store them permanently.

Evidence (02:27:38 to 02:41:33)
- "Give me authoritative evidence." "What authoritative sources are you referring to? Prove it to me."
- Ask both AIs for evidence. An AI that answers from its training data is "inference only" and may be wrong.
- "None of us know. If anybody tells you they know, they're lying to your face." Distrust anyone who says "do it my way."
- Do not treat the AI as a person: "You are the one that makes the calls."

Hosting and tools
- Supabase has no UAE region and cannot change region later without a new project and data move. Morgan: if a hard requirement cannot be met, pick the tool you need; the architecture and process stay the same, "the tool gets swapped out."
- Morgan said it is the student's own free Supabase account, with no special agreement.
- Vercel and the email limits are covered in section 4. I did not find Morgan giving hosting steps (Vercel setup) in this session.
- Notion: lecture notes and the assignment are on the Tech Fleet Notion (student space and lecture notes space).

Other
- Owner's choice for how documents and maps look, but if others read them you must account for them (00:20 to 00:24).
- Morgan liked the change log and the walkthrough as QA methods.
- Do not worry if you have not started; seeing others helps (01:01:42).
- Deadline words: "next week the class is publishing their own apps ... a coded app by the end of next week" (00:16:01 and 00:04 "by the end of next week").
- Morgan said week 4 lessons on enterprise qualities come "in week four."

## 4. What students built, decided, and problems (reusable lessons)

Media-event app student
- Used a chat AI for maps and prompts and a design tool for prototypes. Process: PRD check, architecture map, review, founder approval, lock, prototype with walkthrough.
- Lesson: save a new file for every change; keep a change log; number QA tags that match the PRD. Problem: wrong or missing files uploaded; a test did not finish.

Telehealth student (Week 4 start)
- Decisions: new repo; working end-to-end "walking skeleton" slice; keep the regulated parts as honest launch-gated placeholders; keep non-functional requirements and compliance parts; cut hormone pathways, refills and native app.
- Problems: Notion 404 (wrong workspace connector); Claude suggested using old repo; Supabase has no UAE region (needs a new ADR note and maybe another database tool).
- Advice she gave others (01:58:59): read Claude's output carefully; flag anything unclear; dog food everything (lectures, assignments, research); ask Claude to explain it back; keep checking that it stays on the outcome; it deviates.
- She asked Claude to explain a build plan change before making it, because she does not want Claude to decide for her.

Research-quality tool student (sign-up and login, item nine)
- Already had a hosted Supabase project and code in the repo.
- Used terminal Claude plus ChatGPT as a "trainer"; kept Q and A in Google Docs.
- Step done: added `lib/supabase/server.ts` (server client reads user session from cookies) and Supabase middleware helper plus root middleware (refreshes the auth token on each request). No dependencies, hosted data, or commits changed. Type check was clean.
- Why the session helpers matter: the user token is attached to each request, so Row Level Security (owner only) can limit each researcher to their own reports.
- Docs facts Claude reported: environment variable name is the publishable key; the refresh call is `getClaims`; no code may run between creating the client and that call; `getUser` is for server-side revocation checks. Claude said some pages had code in interactive tabs it could not fetch, and it checked secondary sources too (it flagged "mostly from secondary sources").
- Email confirmation lesson: Supabase built-in email only sends to team members of the project organization (others get "email address not authorized") and is limited to about two emails an hour. Test sign-up with the project owner's email, or add testers under the organization team in the dashboard. Before launch set up a custom SMTP sender. Two AIs gave opposite advice; the fix was to ask for evidence and check the docs.
- Problem noted: Claude's answers are long and hard to read even with a "beginner" line in claude.md.
- Next step listed: build sign up, login and sign out screens with Material UI forms and server actions.

Round of lessons (02:42 to 02:49)
- A student: Row Level Security protects optional account preferences; app only reaches Supabase through Vercel; having no "entries" table means the database cannot hold private content.
- A student: business logic lives on the web server.
- A student: trusted Claude too much, got overloaded; method now is review data tables three rows at a time with an evidence column (one row, then two, then three; four is too many).
- A student: do not panic when Claude says scope is too big; stay outcome based and go step by step.
- A student: nobody knows; question both AIs and verify.

## 5. Adds to or conflicts with the course homework

- Matches the homework list as read aloud by a student at 01:04:32 to 01:06:00: Next.js saved in the repo; Material UI; sign up and log in; each feature saves to Supabase and shows it again; each person sees only their own information; at least three ADRs (one each for Next.js, Vercel, Supabase) plus a new ADR for every other big choice; a database diagram; the app is live on Vercel at a web address; a log out and log back in test. The student also read "build the entire MVP1 this week" and "every epic, feature and task for MVP1 live". Morgan corrected "this week" to "next week" at 01:05, so I understand the build week is the following week (stated by Morgan in the transcript; the exact due date was not said).
- Nothing in the session names the 14-step Build and Launch Checklist; one student mentioned "eight checkpoints" and "item nine" (sign-up and login) of her own checklist. I did not see a due date, submission email, or submission instructions.
- Possible tension: the homework text read aloud says build the entire MVP1. Morgan accepted narrowing to a working slice (walking skeleton) for a very large regulated app and did not say it breaks the rule; he did say "nothing fake" is not satisfied by empty screens (the student's phrase "honestly labeled, launch gated placeholders"). I did not see Morgan state a rule on what is acceptable. Treat this as Morgan not objecting, not as a new rule.
- Adds: new repo; Notion links for dog feeding; evidence habit; ADR for any region or data-residency constraint (Claude advice, not Morgan's rule).
- Adds: the four enterprise promises (reliability, scalability, performance, security) are named as Week 4 content. The user's context lists "reliable, scalable, maintainable, secure"; Morgan said "performance," not "maintainable." Contradiction in wording; I did not resolve it.
- Architecture plan parts mentioned by Morgan: layers, software patterns (business logic), network technology (database, servers), and design system (a student said "design system"); ADRs document them.

## 6. Possible machine errors and things I am unsure about

- "Superbase", "Versel", "Burell", "ls/RLS" and "raw level security" are speech-to-text errors for Supabase, Vercel, Row Level Security.
- "work" and "chat" in the media student's talk likely mean a design tool and ChatGPT; I could not confirm which products.
- "Brazil" (02:44) probably Vercel. "weight staff" is "wait staff." "bill plan" is "build plan." "ethics" is "epics."
- 01:39:37: "NABIT", "ED", "DHA" are UAE health terms heard by speech to text; the student explained NABIDH as the national health records system; "ED" is unclear.
- 01:15:34 "Claude.md saves markdown" answer from Morgan is hedged ("I don't know how that works from a technical standpoint").
- Speaker labels in Gemini's notes and in the transcript do not always match (for example, a student says they "learned a lot about" a name that looks wrong at 02:42). Speaker labels may be wrong in places.
- 01:31:16 "collabor five minutes later" is garbled; my reading ("it forgets five minutes later") is a guess.
- 02:44 Gemini says a breakout session happened; I saw no breakout start in the transcript, only a note that Morgan "bring people back from the working the group" at 02:41:33.
- Gemini's action items about "Question Opinions" and "Review pop quiz" are listed for students; the pop quiz answers for the two students quizzed in chat are not in the transcript.
- I did not use Gemini facts that I could not find in the transcript.
- Gemini notes line 61 says "Vercel acts as a secure middleman"; that is the student's explanation, accepted by Morgan.
- In the transcript I saw spoken pop quizzes for three students, plus chat questions posted to two more.
