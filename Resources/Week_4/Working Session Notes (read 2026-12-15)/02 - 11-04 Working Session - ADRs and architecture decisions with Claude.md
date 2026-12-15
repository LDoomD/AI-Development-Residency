# 11-04 Working Session: ADRs and architecture decisions with Claude

Source: Google Drive file id 1LPFjae8NNiwAAlKsNmbyGXo1y17I-jHHmTJWRHdOqJk, read with the Drive read_file_content tool on 2026-12-15.

## 1. What the document is and how much I read

- It is a Google Doc titled "AI Development Residency - Working Session - 2026/11/04 16:58 PST - Notes by Gemini". Inside, the date shows as "Nov 5, 2026" (that is the same evening in UTC; the title uses Pacific time).
- It has three parts: (a) Gemini "Quick notes" with a summary and next steps, (b) Gemini "Full notes" with Summary, Decisions, Next steps and Details, (c) the full transcript.
- I did not measure the exact line count. The tool returned the whole text in one piece (about 65 paragraph blocks of transcript text plus the Gemini notes).
- First transcript timestamp: 00:00:02. Last timestamp heading: 00:52:34 (the last speech block). The document ends with the line "Transcription ended after 00:55:31".
- I reached the end. The very last sentence of the document is cut off by the tool ("...might contain errors. People can also change the text after it was cre"). That is only the standard Gemini disclaimer.
- The transcript has gaps: Morgan talks while sharing a screen, and the screen is not in the text. Many timestamp headings are 1 to 3 minutes apart, so each block is a long chunk.

## 2. Timeline

- 00:00:02: Morgan asks everyone to open Claude for desktop (not Claude Code) and start a new chat. A student asks a clarifying question and gets this answer. Morgan says the requirements are for Hatcheck, the app he is building. He will give Claude his ready-made requirements from Notion and "dog food" it. Students building ADHD apps or their own apps should "follow the patterns" and apply the same pattern.
- 00:02:36: He says go to the Notion link with the vision, scope, epics and features. If you have those from week 2, you are ready for the next step: technical architecture and architectural decision records (ADRs). Students must use their own Notion, so he asks them to duplicate the pages.
- 00:05:39: Students duplicate the "week four example" page and a second link from the chat into their own Notion. A third item needed is the lecture notes on architecture. He asks for thumbs up; only two respond, so he asks who is just watching.
- 00:08:03: A student says she is just watching. Morgan lists the steps for the night. He gives Claude the lecture notes using a new agent and says what he wants: build architecture before building, document it in Notion, co-create it, and ask him what to decide.
- 00:10:44: He shows the pattern: give Claude the "dog food", say "Let's co-create together", say "I don't know what I'm doing", ask it to break things down. He then dog foods the homework assignment as well and asks Claude to teach him from the beginning.
- 00:14:06: Claude reads the vision, scope and epics. Morgan asks students to create a page called "backlog" with a blank inline database. Claude will fill it in. He then gives Claude the week 2 and 3 lecture notes as the reference for good acceptance criteria.
- 00:15:37: "Claude's got the dog food." A student asks about a shared file; Morgan says he will reshare it. He tells her to start with the lecture notes, copy the week example into her own Notion, and have Claude write new pages directly in Notion.
- 00:16:57: The file is too large to attach. He says to try the FigJam file instead. Claude has read the references and will now: build the architecture document skeleton in Notion, decide the foundational choices and write ADRs, fill the architecture document section by section, design the database tables and the diagram, then fill the backlog with tasks and acceptance criteria.
- 00:18:50: He says "Don't ever forget to dog food things to Claude" and that Claude follows whatever standards are in the document. He tells Claude he is a visual person and wants not a lot of text. He asks who has actually been studying the architecture lecture material.
- 00:21:29: A student asks whether to make a new backlog or use the one she made. Morgan: for your own project use your own backlog; for the live exercise make a new one so you do not mess up yours. Claude asks him its first question: where should a job seeker's decoded jobs be stored?
- 00:22:43: Claude gives a visual of the architect's journey: decide where the app lives (three tiers and hosting), pick technology (language, database, AI, host), organize the code (software layers), choose the software pattern, design the data, make it reliable, scalable, maintainable and secure, then record it in ADRs. Morgan says this matches the lecture. Step two shows that every web app lives in three places and a request flows left to right.
- 00:24:11: He explains the picture: the app server (domain layer) calls an AI service, not the browser. The server sends a clean package back to the browser. Then Claude's first decision: data storage. Claude points out a conflict: the vision says free, no account, data never leaves the device, but the class homework teaches sign up and login.
- 00:25:30: Morgan says to start with the problem and outcome first. His problem: make it easy to track things in modular pieces, plus easy to ship and maintainable. His decision: no accounts, browser-only. He submits it. Claude is also asking more questions. The ADR has not been written yet.
- 00:26:36: Claude starts writing the decision in Notion. Morgan: "You never have to rely on Cloud's memory ever again." Next Claude shows "what it means in one picture". He asks if the technique is clicking ("We've been doing it for 3 weeks now").
- 00:27:59: He says he must understand what Claude asks so he does not "offload my thinking". Next question from Claude: how the decode engine (domain layer) should work. If he does not know, he asks Claude to explain the implications.
- 00:29:17: Claude gives two options: (a) AI model plus plain keyword matching, then validate both against the framework; (b) keyword only for MVP. Option (b) misses duties worded in unusual ways, and AI could be added later. Morgan is stuck and tells Claude to explain the implications.
- 00:30:31: He tells Claude the problem is accuracy and helping people make informed decisions; if the information is off it is not helpful. He asks Claude to "architect the best way" and to give a slide deck, not text.
- 00:32:09: He says the real process is long: "It's not going to take 20 minutes." Vibe coding might take two minutes, but understanding decisions takes longer.
- 00:33:11: Claude now has guardrails because Morgan said a wrong answer would hurt trust. Morgan: "Always give it the outcome first."
- 00:34:26: A student asks if slides use many credits. Morgan does not know; credits seem to go faster these days. A student ran out twice in a day (5-hour limit), on "4.8 medium".
- 00:36:13 to 00:37:14: More about credits. Another student says Claude wrote her backlog and slides. Morgan says Claude can do anything in Notion but he does not encourage automating everything.
- 00:37:14: Claude's slides arrive on choosing the decode engine. Claude says a confident wrong answer is worse than no answer; accuracy means recall and precision. Morgan agrees.
- 00:38:16 to 00:39:14: Keyword option: strengths and weaknesses. It misses things, can match a word out of context, barely surfaces hidden duties; but it is transparent, always available, never down. He asks Claude what "never down" means.
- 00:40:25: AI plus keyword option: costs money, is slower, can be down, can invent matches if not grounded, must defend against malicious posting text. Strengths: handles messy postings, understands context, surfaces hidden duties. Morgan picks it as stronger. Claude proposes steps (AI suggests duty, quote check, map to a real entry or drop it quietly).
- 00:41:42: Morgan does not accept the steps. He does not want AI to "suggest" duties; he wants it to compare the posting against his data set. He does not want things dropped quietly. His decisions: (1) AI plus keyword workflow, (2) the steps are not good enough, break them down more. Claude explains "down": a service stops working or cannot be reached, like a closed store.
- 00:43:07: He says now he knows the app must be designed for when the AI service is down, a decision for the service layer and domain layer. He does not know how yet but knows the outcome. "Take it one step at a time."
- 00:44:03: A student asks whether she should put acceptance criteria and everything in her tickets. Morgan: yes, "full acceptance criteria, user requirements, technical requirements, all of it".
- 00:46:33: He tells Claude to put each ADR in a separate page under a parent ADR page, and remove them from the architecture page. He says Claude takes shortcuts by default.
- 00:48:05: Claude's next piece: the detailed decode flow (steps from pasting the posting to saving). Morgan asks what "input size caps and injection defense" means and what "read it two ways at the same time" means. He asks for "step by step sequence everything under the hood. Don't skip anything."
- 00:49:31: He also questions "keep only matches with proof quote plus framework, else drop" and asks what drop means. He likes the end of the flow (match percentage and fit per hat, "results with receipts", saved in the browser). He asks Claude to focus on one decision at a time and ask other questions later.
- 00:51:12: He sends all feedback and waits. He shows the first ADR and asks the class how Claude knew the ADR format (context, options, decision, consequences). A student answers: "Because you dogfed". ADR 1 is locked; ADR 2 (how it decodes) is in progress.
- 00:52:34: At time, he asks students to rate 1 to 10 how much the session helped with homework. Three students say they will do it themselves and in the context of their own project. Morgan: "Jump in there and start making your apps." He will see them tomorrow or Saturday. Transcript ends after 00:55:31.

## 3. The method the teacher used with Claude, step by step

1. Opened Claude for desktop (not Claude Code), new chat. Claude writes straight into Notion.
2. Gave Claude the ready-made requirements: the vision, scope, epics and features pages in Notion, from week 2.
3. Gave Claude the lecture notes on architecture (week 2 and 3 notes), the "dog food". He also gave Claude the homework assignment text (00:10:44).
4. Gave Claude a short instruction with these parts: "I am building an application and I need to create technical architecture before I build. Document it all for me in Notion, here is the place, co-create it with me so I know every step, ask me anything we need to decide."
5. Said "I don't know what I'm doing, please break it down and teach me from the beginning."
6. Asked for visuals, not walls of text (picture, then slide deck).
7. Created a blank "backlog" page with an inline database; told Claude to fill it as tasks are confirmed, with proper acceptance criteria, and gave it the lecture notes as the reference for good acceptance criteria.
8. Claude's plan (as Morgan read it at 00:16:57): (a) build the architecture document skeleton in Notion, (b) decide the foundational choices and write ADRs, (c) fill the architecture document section by section, (d) design the database tables and the diagram, (e) fill the backlog with tasks and acceptance criteria.
9. Claude asked one decision at a time. For each, Morgan: (a) states the problem and outcome first; (b) if unsure, asks Claude to explain the implications, strengths and weaknesses, in slides; (c) decides himself ("I don't want to offload my thinking to Claude"); (d) pushes back on parts he disagrees with.
10. Claude logged each decision in Notion as they went. At 00:46:33 Morgan told Claude to put each ADR on its own sub-page under a parent "ADRs" page and take it out of the architecture page.
11. He sent feedback in batches and told Claude to wait and take one decision at a time so nothing is lost (00:49:31, 00:51:12).
12. Layers, patterns, business logic, data: the transcript shows only the start. Claude's visual mentions three tiers, software layers, software pattern, data design, and the four promises (reliable, scalable, maintainable, secure). Hands-on decisions in this session covered: where data lives (data), and how the decode engine works (domain layer/business logic). I did not find the software pattern, layer rules or database tables decided in this recording.

## 4. Instructions, rules, requirements and warnings (with timestamps)

- 00:00:02: Open Claude for desktop and a new chat.
- 00:02:36: "Just follow the patterns that we're going through in class" and apply them to your own app. The next step after week 2's vision, scope, epics, features is technical architecture and ADRs.
- 00:05:39: Duplicate the week four example page and the second linked page into your own Notion; also need the architecture lecture notes.
- 00:10:44: The pattern: give Claude the references, say "co-create", say you do not know, ask it to break things down. "With that pattern, you can literally do whatever your heart desires."
- 00:14:06: Make a new blank backlog page with an inline database for the exercise.
- 00:18:50: "Don't ever forget to dog food things to Claude." "Whatever standards are in the document, that's the standard that it follows."
- 00:21:29: For your own project, use your own backlog; do not use it in the live exercise.
- 00:27:59: You must understand what Claude asks. Do not offload your thinking.
- 00:32:09: A real architecture session "is not going to take 20 minutes."
- 00:33:11: "Always give it the outcome first. What's the problem that you're trying to solve? What's the outcome?"
- 00:38:16: Accuracy has two parts: recall (find real duties) and precision (do not invent).
- 00:44:03: Tickets need "full acceptance criteria, user requirements, technical requirements, all of it"; also user stories, problems, test scope, test goals, use cases for success criteria. Claude can generate these if given the problem and outcome.
- 00:46:33: Claude "takes shortcuts" by default. ADRs go on separate pages under an ADR parent page, not inside the architecture page. Morgan says the cluttered version is "messy for product management".
- 00:49:31: One decision at a time; send feedback in batches.
- 00:52:34: Homework is called "homework four" in the Gemini notes (the transcript says "your homework").
- What "good" looks like (from Morgan's actions): decisions start from a stated problem and outcome; options come with strengths and weaknesses; the human picks and can reject Claude's steps; every decision is saved as an ADR with context, options, decision, consequences; the app is designed for when a service is down.

## 5. What Claude proposed, and what the teacher picked

| Topic | Claude proposed | Morgan picked and why |
|---|---|---|
| Layers and network | Three tiers; request flows left to right; browser to app server (domain layer) to AI service; app server calls the AI, not the browser; clean package back to browser | Accepted as shown (00:24:11). Not changed. |
| Data storage | Options: no login, accounts with sign up and login, or free accounts now and more later. Claude flagged the clash between vision and homework | Account-free, browser-only. Why: easy to track things in modular pieces, easy to ship, maintainable (00:25:30). It "is different than your homework". |
| Decode engine (domain layer) | Keyword only for MVP, or AI plus keywords validated against the framework | AI plus keywords. Why: accuracy matters most; messy postings, hidden duties. |
| Decode steps | AI suggests duty, quote check, map to standard entry or drop quietly | Rejected as written. He wants AI to compare the posting to his own data set, not suggest; dislikes "drop quietly". Needs more breakdown. Marked "needs further discussion" by Gemini. |
| AI service down | Claude explained "down" | Morgan will design for the AI being down (service and domain layers), how not decided. |
| Decode flow | Paste title and posting in browser (no account); clean and check input size caps and injection defense; read two ways; keep matches with proof quote; score and verdict (match percent and fit per hat); show results with receipts; save in browser | He agrees with the start and end; questions the middle steps; asks Claude to explain and be step by step. |
| ADRs | ADR 1 locked (data storage). ADR 2 (how it decodes) in progress | ADRs on sub-pages under an ADR parent page. |
| Software pattern, database tables, hosting choice | Listed in Claude's journey but not decided in this recording | I did not find these decided here. |

## 6. Adds to or contradicts the course homework

Compared with the Week 4 checklist you gave me (14 steps; at least three ADRs for Next.js with Material UI, Vercel and Supabase; database diagram; live Vercel app). I did not re-open the checklist in this task, so I use only what you wrote.

- Adds: a working method (dog food Claude with the vision, scope, epics, features, lecture notes and homework; ask it to co-create and teach; record each decision as its own ADR sub-page in Notion; backlog tickets with full acceptance criteria).
- Contradiction, said by Morgan: his own app skips accounts, "different than your homework" (00:25:30). The homework teaches sign up and login. He says students should apply the pattern to their own apps; he does not say to drop sign-in for them.
- Not mentioned in this recording: Next.js, Material UI, Vercel, Supabase, a live Vercel app, the 14-step checklist, or "at least three ADRs". Morgan's ADRs here are about data storage and the decode engine, not those technology choices.
- Gemini's next steps say: duplicate the Notion page, create a backlog database, include acceptance criteria, implement the architecture design with Claude and document foundational choices and ADRs in Notion.
- Database tables and the diagram are named in Claude's plan (00:16:57) but not shown being done.

## 7. Possible machine errors and things I am unsure about

- Speaker names are wrong at times: Gemini notes say "Lando C" asked a question at the start; the transcript also says "Cloud" for Claude many times, "dogfed/dog food" spellings vary, "Raw ra", "cloth", "Figjam".
- "Hatcheck" is also written "hatch check" and "Hat Check"; "hat" (as in "wear many hats") seems to mean the job duty or role category, but I am not certain.
- "4.8 medium" (00:36:13) is probably a model name said aloud; unclear.
- "Weight staff" at 00:24:11 looks like a mishearing; meaning unclear (maybe "wait staff" like a waiter, matching the server comparison).
- "AI proposes evidence dis" at 00:40:25 is cut off; I cannot tell what it was.
- "Maria Gutin" and others: Gemini and transcript spellings differ in places ("Amanda, have a good night" at 00:34:26 is a name I cannot match).
- Gemini's notes say "homework four"; the transcript only says "homework". The Gemini note about "Figjam files could be used if file sharing hit size limits" matches 00:16:57.
- Gemini listed "AI plus keyword" as "Needs further discussion" and "account-free" as "Aligned". These labels come from Gemini, not from Morgan's words.
- The date mismatch (11/04 Pacific, Nov 5 UTC) is real in the document.
- The last sentence of the document is cut by the tool.
