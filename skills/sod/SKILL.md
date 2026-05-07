---
name: sod
description: Use when starting the day, returning to work after a break, picking up where you left off, catching up after time away, or resuming a project after the prompt cache and context window have been lost (e.g. "good morning, where were we", "let's pick this back up", "catch me up", "/sod").
---

# SOD — Start-of-Day Pickup

Read the most recent EOD handoff in the current project and brief the user on where they left off, so they can decide whether to resume, change direction, or ask questions before continuing.

## Input

Default: read the **most recent file** in `./.eod/` (filenames are `YYYY-MM-DD-HHMMSS.md` so a descending lexical sort = most recent first).

Fallbacks:
1. If `./.eod/` doesn't exist but `./EOD.md` does (legacy from older versions), use that.
2. If neither exists, report: "No handoff found in `<cwd>`. Either you didn't run `/eod` last session, or you're in a different directory." Offer two options: (a) tell me what you want to work on; (b) cd to the right directory and try again. Stop. Do not invent context.

If the user passes an argument (e.g. `/sod .eod/2026-05-07-084600.md` or `/sod docs/handoff.md`), read that file instead.

## Steps

1. **Find the file.** Resolve per the Input section. Tell the user which file you loaded — they may have meant a different one.

2. **Read the handoff in full.** Do not skim. Every section is load-bearing. Pay particular attention to:
   - **Decisions This Session** — settled questions you must not re-debate
   - **Context a Fresh Claude Will Need** — constraints, dead ends, user preferences not in the code
   - **How to Verify You're On Track** — concrete checks to confirm the world matches the handoff

3. **Check the timestamp.** If the handoff is >7 days old, flag this in the briefing — deps may have updated, branches merged, the world moved on.

4. **Verify the state.** Run the checks listed under "How to Verify You're On Track" in the file. If any check fails, note the discrepancy in the briefing — something changed since the handoff was written, and the user needs to know before resuming.

5. **Brief the user in chat.** Use the format below. Do NOT execute the next step yet — the user might redirect, ask questions, or correct stale assumptions first.

6. **Ask for direction.** End with one of:
   - "Ready to start on [next step]?" — if checks pass and the next step is clear
   - "[Discrepancy] — address that first, or proceed anyway?" — if checks revealed drift
   - "[Open question]: <question>. What's the answer?" — if the file's Next Step depends on an unanswered question

## Output (chat briefing)

```
**Picking up from <date in handoff>** (loaded from `<file path>`)

**Goal:** <one-sentence restatement>

**Where we left off**
- <2–4 bullets from "Done This Session" + "Status" — focus on what's load-bearing for the next step, not a full diff>

**Next step:** <the concrete next action from the file>

**Don't forget** (only if the file has a Decisions or Context section worth surfacing)
- <1–3 bullets: settled decisions, dead ends, or user preferences the user should remember before resuming>

**Open questions** (if any)
- <pending decisions the user needs to weigh in on>

**State checks** (only if any failed or are notable)
- <what differed from what the handoff expected>

<closing question — see Step 6>
```

One line per bullet. Don't reproduce the whole file in chat — the human can read it themselves if they want detail. **Do** surface the items from "Decisions" and "Context" that the user should be reminded of *before* resuming — that's the value-add over the user reading the file alone.

## Notes

- Invoked by the user. Do NOT auto-load at session start without permission, even if you notice a `.eod/` folder.
- After the briefing, **wait for the user to direct the next move**. They may want to ask questions, change scope, or proceed. Do not start work on the next step until they confirm.
- Pair with `/eod`. The two skills bookend a work session — `/eod` writes, `/sod` reads.
- If you load a file >7 days old, suggest the user verify whether the work is still relevant before resuming.
- Do not modify, archive, or delete handoff files. The `.eod/` directory is the user's history.
- If the user wants to load a handoff from a different project, just `cd` first or pass the absolute path.

## When NOT to Use

- When the user is starting brand-new work unrelated to existing handoffs — explicit fresh-start signals override the file.
- When the user already has clear direction and just wants Claude to do the thing — don't insist on a briefing.
- For files older than ~30 days — re-reading the code is faster than reconstructing intent from a stale memo.
