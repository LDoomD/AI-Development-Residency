# 11-05 Working Session: ADRs and architecture decisions with Claude

Source: Google Drive file id 1_oIES8rcxwsvig_MLQMSWtXlBJv_J9p4oGgHJJFhyhU, titled "AI Development Residency - Working Session - 2026/11/05 08:58 PST - Notes by Gemini". Read on 2026-12-15 with the Google Drive connector.

## 1. What the document is

- It is Gemini's automatic meeting notes. It is not a transcript.
- Sections, in order:
  - "Quick notes": a short summary (title, date, guest list, one-line summary, four short topic headings, and "Next steps").
  - "Full notes": the guest list again, a link to the meeting recording, then "Summary", "Next steps" and "Details" (nine short paragraphs).
- The document points to a recording (a Drive link) but the recording text is not in the document.
- I did NOT find a transcript. There are no timestamps anywhere in the notes. The word "transcript" does not appear in the file.
- How much I read: the connector's text copy, then a plain-text download of the file (127 lines, 9,744 characters). I reached the very end (the last line is Gemini's survey link). The first connector read cut off the last word only; the download shows the full ending.
- The app is spelled "Hatch Check" / "hatch check" in the notes. The task brief wrote "Hat Check". The notes may be a spelling error from the machine. I use the notes' spelling.
- Names in the notes are written in Gemini's text. The notes say Gemini's notes should be checked for accuracy.

## 2. Everything the notes record, in order (no timestamps exist)

Quick notes:
- Title: Dog fooding Claude for technical architecture with shared outcomes and locked decisions. Date: Nov 5, 2026.
- Dogfooding workflow: Morgan fed lecture notes and previous homework straight to Claude.
- Claude makes technical architecture documents and ADRs that stay in sync with the codebase.
- Outcome-based prompting: aim prompts at UX outcomes and accuracy, not at technical solutions.
- Morgan told Claude to skeptically audit its own architecture decisions to find gaps.
- Decisions for Hatch Check: user data stays in the browser and never leaves the device; an AI reader and a keyword matcher run in parallel for accuracy; grounding means the AI must give exact quotes and proof from job postings before results show.
- Next steps (Morgan): share the session prompts by putting them in Figma; make a "late joiner" guide (step-by-step agenda or summary).

Full notes, Summary:
- Dog fooding helps co-create architecture documents using structured references and clear desired outcomes.
- Locked: user data stays in the browser while an AI agent reads postings to make results.
- Takeaways: keep asking Claude to explain terms; keep prompts outcome-based.

Full notes, Details (nine paragraphs):
1. Dog fooding: Morgan feeds Claude homework and lecture notes to co-create technical architecture documentation in Notion. Demo app: Hatch Check. Structured references plus clear outcomes mean you do not start from scratch. A student (Lando C in the notes) asked if the report given to Claude must hold the newest deliverables. Morgan said yes, it must, for Claude to work well.
2. Resetting Claude: after a break, give it the Week 4 lecture notes, homework and earlier outcomes to rebuild a recap slide deck. Tell Claude to co-create everything and help you learn, not decide alone, so you keep control of the direction.
3. Hatch Check overview: open source, free, no accounts, shows hidden requirements in job postings. Two decisions locked: user data stays in the browser and never leaves the device; an AI agent reads postings and keywords to make results. Next: finish the "decode flow" fine print and write it into the architecture document.
4. Options and terms: architecture lives in ADRs that travel with the code. Claude gave options for decision one: run the AI reader and keyword matcher in parallel, or run the AI first. A student (Jasmine S) was confused by terms like parallel processing and the roles of the two readers. Morgan said to ask Claude to explain in plain words. Answer: the keyword matcher scans for known words from a framework; the AI reader catches duties written in other words; they cover each other's weak spots.
5. Accuracy: Morgan set the main UX outcome as 100% accuracy and told Claude to prioritize accuracy over a specific technical path. A student asked how to be sure Claude really does it; Morgan said demand proof and evidence, do not trust blindly. Claude said accuracy is recall (find all real duties) and precision (shown duties are real). Keywords alone: low recall, high precision. AI alone: high recall, low precision. Agreed: use AI, keywords and grounding together.
6. Three buckets and grounding: Morgan updated decision two to a fully open, interview-ready view where a job seeker sees what is present, missing and extra compared with a framework. This changes the architecture. Decision three locked "grounding": the AI must give real quotes and proof from the posting before results are accepted. Morgan repeated: give outcomes, not technical solutions.
7. Latency and privacy cost: latency is the wait between using the app and seeing results; privacy cost is whether an action exposes personal data about the user. A student said goals should be fast and private. Morgan told Claude to lock that in before updating Notion with the new ADRs.
8. Audit and catch-up: Morgan told students to skeptically audit Claude's ADRs for mistakes and gaps. A student said it was hard to catch up after stepping away because prompts and agendas were not easy to reach. Morgan promised to post prompts in Figma and look at agendas for late joiners.
9. Reflections: one student learned to keep asking Claude to explain terms, keep outcome-based prompts, and audit for gaps. Two students learned to highlight Claude's output and reply to that part instead of copy and paste. One student learned how to shape summaries so Claude's speed does not overwhelm. One student noted to ask Claude about unfamiliar dev terms.

## 3. Decisions the teacher locked in the demo, and why

Method: state the outcome you want, let Claude list options, ask it to explain terms, then lock each choice and record it as an ADR.
- Decision 0 (privacy): user data stays in the browser, never leaves the device. The notes give no reason beyond privacy. (Notes say so in the "Quick notes" and "Details".)
- Decision 1 (how to read a posting): run the AI reader and the keyword matcher in parallel. Why: each covers the other's weak spot. Keywords find known words from the framework; AI finds duties written in different words. The notes say the group agreed on AI + keywords + grounding. The notes do not clearly say the parallel option was chosen over "AI first" in those exact words; the Quick notes say "in parallel".
- Accuracy defined as recall plus precision. Outcome: "100% accuracy". Why: keywords alone miss duties; AI alone may show false ones.
- Decision 2 (what the user sees): a transparent three-bucket view: present, missing, extra, compared with a framework. Why: interview-ready and open to the job seeker. It changed the architecture.
- Decision 3 (grounding): AI must give real quotes and proof from the posting before a result is accepted. Why: trust, and it checks the AI's output.
- Latency and privacy cost: defined, and the goals "fast" and "preserves privacy" were to be locked before updating the Notion ADRs. The notes do not give numbers (no seconds, no limits).

## 4. Instructions, rules and warnings

- Feed Claude your lecture notes and your latest homework; the report must hold the newest deliverables.
- Tell Claude to co-create and help you learn, not make decisions alone.
- Give outcomes (UX outcomes, accuracy), not technical solutions.
- Ask Claude to explain any term you do not know, in plain language.
- Demand proof and evidence; do not trust blindly.
- Skeptically audit Claude's ADRs for mistakes and gaps.
- Architecture decisions live in ADRs that travel with the code (Morgan's words in the notes).
- Tip from students: highlight part of Claude's reply and answer that part.
- No homework due date or grading rule is stated in these notes.

## 5. Adds to or contradicts the course homework (14-step checklist; 3+ ADRs; database diagram; live Vercel app)

- Adds: a method for making ADRs (outcome first, options, term check, lock, audit). Supports the "at least three ADRs" idea: the demo locked about three or four decisions (privacy in browser, parallel readers, three-bucket view, grounding).
- Adds: ADRs written in Notion in the demo. The notes also say they travel with the code. These two statements are not reconciled in the notes.
- Adds: grounding, recall and precision, latency and privacy cost as things to define.
- Does not mention: the 14-step checklist, a database diagram, Vercel, Supabase, Next.js, or any deadline. I did not find these in the notes. Not a contradiction, only silent.
- Hatch Check keeps data in the browser with no accounts. A caregiving app with shared logins and a database (Supabase) is different; the notes do not address that. This is my observation, not from the notes.

## 6. What I am unsure about

- No transcript, so exact words, order, timing and who said what cannot be checked. Gemini's own notice says to verify the notes.
- Names may be machine errors (for example "Hatch Check" vs "Hat Check", and "B" as a speaker).
- Whether the parallel option was formally chosen over "AI first" is only stated briefly.
- "Decode flow fine print" is not explained.
- The recording (Drive link in the document) was not opened.
