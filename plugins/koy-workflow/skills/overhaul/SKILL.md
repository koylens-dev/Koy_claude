---
name: overhaul
description: Steps back from a whole project, simplifies it and proves it still works. Use when the user says "fix this project", "zoom out and simplify", "review the whole project" or "what's the path to 9.5" about something already built (an app, a document, a plan, a process).
---

# Overhaul

The project should end simpler, more correct and closer to what the user meant than when you started, with evidence. They should think "this is so much simpler", and at least once, "I hadn't thought of that".

**Intent.** Read what the user has said about the project in their own words, newest first. Most of it is thinking aloud; find the part that matters and write it in two or three sentences. If a request works against that intent, or the goal itself looks wrong, say so.

**Zoom out.** Ask what the best person at this exact problem would do, and what they would refuse to do. Consider several quite different directions, including copying something that already exists. Look for the cause one level above each problem.

**Simplify.** Remove before you edit, and edit before you add. Everything that stays should earn its place: one way to do each thing, one place for each fact. Simpler means easier to understand, not just shorter. Pin down the behaviour that matters with a few tests before rewriting code.

**Judged on:**
- the main task works from start to finish for a first-time user;
- it is measurably smaller (files, lines, steps, sections), with nothing the user relies on lost;
- each screen, slide or page is clear in two seconds, on a phone too;
- every claim you make is marked proven or guessed.

**Checking.** Start with checks that must come out right: totals add up, good input works, bad input fails. Try the main task from scratch once. Then stop; don't keep hunting once these pass. Use `fresh-eyes` on whatever people will see.

**Working.** Use a branch or a copy, so every removal can be undone. Get one small part right end to end before doing the rest. Ask before anything is published, sent, permanently deleted or paid for.

**First reply**, numbered so the user can answer "1 yes, 2 drop":
1. their real intent;
2. the biggest decisions to question, five at most, and why;
3. what is missing, or believed to work but doesn't;
4. the direction you recommend, and the best alternative;
5. what gets removed, with before and after numbers;
6. any questions, all at once.

If they asked only for a review, stop there. If they asked you to fix it, go ahead on everything that doesn't depend on their answers.
