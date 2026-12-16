# Handoff hook misses

When you ask for a dog feeding / handoff report and the skill doesn't load, tell Claude "it didn't trigger". Claude adds a row here, adds the phrase to `dogfood-handoff-trigger.mjs`, adds it to `dogfood-handoff-trigger.test.mjs`, and runs `node --test .claude/hooks/dogfood-handoff-trigger.test.mjs`.

| Date | What you said (exact words) | Fired? | Fix |
|---|---|---|---|
| 2026-11-06 | "dock fitting report", "dog fitting report", "dark feeding report" (speech-to-text) | Fixed | Added to the hook |
| 2026-11-06 | "doc premium report", "dog cream report" (speech-to-text) | No | Too far from "dog feeding" to match safely. Add only if it keeps happening. |
| 2026-12-15 | "That's a wrap for today, and create a very nicely detailed handoff report. Everything we've done and problems, what was accomplished, and where we left off, and what's next." | Fired, wrong mode | "that's a wrap" and "a wrap for today" were not in the wrap-up list. "where we left off" sent it to receive mode. Added both to the wrap-up list, and an explicit "write/make/give/create ... handoff" now beats receive. |
