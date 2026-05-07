---
name: eod
description: Use at end-of-day, when signing off, wrapping up a work session, taking a break that may exceed the prompt cache window, or any time the user signals they're stopping and will resume later (e.g. "let's pick this up tomorrow", "ok I'm done for now", "going to bed", "/eod").
---

# EOD — End-of-Day Handoff

Write a handoff file so a fresh Claude session can pick up exactly where this one left off, even after the prompt cache and full conversation context are gone. Capture both *what* the user is working on and the conversational context that would be hard to recover later.

## Output

Default path: `./.eod/<YYYY-MM-DD-HHMMSS>.md` in the current working directory.

Create the `.eod/` directory if it doesn't exist. Use the current local time as the timestamp (zero-pad to seconds). **Each invocation produces a new file — never overwrite a prior handoff.** The folder is the user's chronological history of work sessions.

If the user passes an argument (e.g. `/eod docs/handoff-2026-05-07.md`), use that path verbatim instead — they're explicitly overriding the default.

Backward compatibility: if a top-level `EOD.md` exists (legacy from older versions of this skill), leave it in place but still write the new file in `.eod/`. Mention the legacy file in the chat review so the user can decide whether to migrate it.

## What to Include

The reader is a fresh Claude session with **no memory of this conversation**. Write for them, not for the human user. Be specific. Use absolute file paths or paths relative to cwd. Quote exact identifiers (function names, branch names, commit SHAs, ticket numbers).

Use this exact structure:

```markdown
# EOD Handoff — <YYYY-MM-DD HH:MM>

> **To resume:** In a fresh session in this directory, run `/sod` (recommended — auto-finds the latest handoff and briefs you), or open this file directly and say `Continue from Next Step.` Do not redo work listed under Done.

## Goal
<1–3 sentences: what we're trying to accomplish and why. Include the user-facing motivation, not just the technical task.>

## Status
<2–4 sentences on where we are right now. What's working, what isn't, what's blocked.>

### Done This Session
- <concrete completed item — file/function/decision>
- ...

### In Progress
- <what's started but not finished, with enough detail that a fresh Claude knows what state the work is in>

## Next Step
<The single next concrete action. Be specific enough that a fresh Claude can start typing immediately. If there are 2–3 candidate next steps, list them and say which is preferred and why.>

## Files Touched This Session
- `path/to/file` — <what changed, why>
- ...

## Documentation / Specs Created This Session
- `path/to/doc` — <what it covers, who/what it's for>
- ...
(Omit this section if none.)

## Decisions This Session
Meaningful decisions made during this session, with reasoning and rejected alternatives. Format:
- **<short name>:** chose X because Y. (Considered: Z, rejected because W.)
- ...

This section is *crucial* — it prevents the next session from re-debating settled questions and tells them what alternatives were already weighed. Include implicit decisions too (e.g. "used library A without explicit discussion because existing code already used it"). (Omit if none.)

## Open Questions / Decisions Pending
- <question that needs an answer before proceeding>
- ...
(Omit if none.)

## Context a Fresh Claude Will Need
The code can be re-read; the conversation cannot. Capture anything hard to recover from the code alone:

- **Constraints the user mentioned** — deadlines, dependencies, infra limits, tooling preferences
- **User preferences expressed casually** — style, depth, scope; things you adjusted to but never wrote down
- **Dead ends explored** — "tried X, didn't work because Y, abandoned" (one line each, so the next session doesn't repeat them)
- **Gotchas / surprises** discovered during the session
- **Background context** the user shared about the project, team, or environment
- **Direct user quotes** when paraphrasing would lose intent

Bias toward including this — its absence is the #1 reason resumed sessions feel "off."

## How to Verify You're On Track
<1–3 quick checks the resuming Claude can run to confirm they understand the state correctly — e.g., "running `npm test` should show 14 passing, 1 failing (the one we're fixing)" or "the file `src/x.ts` should have a TODO on line 42">
```

## Steps

1. **Confirm scope.** Identify the active goal. If multiple threads are open, write the handoff for the most recent / most active one and mention the others briefly under Open Questions.

2. **Mine the conversation for non-code context.** Scan back through the session specifically for things that won't be in the code: decisions made and what alternatives were rejected, dead ends explored, user preferences/constraints expressed in passing, gotchas discovered, background the user shared. These go into the Decisions and Context sections. **The code is recoverable; the conversation isn't — this is the most valuable part of the handoff.**

3. **Inventory files.** From the conversation, list every file you wrote, edited, or created this session. Include paths and a one-line summary per file. Do not invent files.

4. **State the next step concretely.** "Continue work" is useless. "Run `npm test`, fix the timeout in `src/auth.test.ts:47`, then re-verify" is useful. If the next step depends on an unanswered question, put the question under Open Questions and state the next step as "answer Q1, then …".

5. **Write the file** to the path resolved in the Output section. Use the structure above verbatim. Omit optional sections that don't apply.

6. **Report back with a chat review.** After writing the file, output a brief review *in the chat* (NOT in the file). Three parts:

   - **Top line:** the output path and the one-line resume command (e.g. `/sod` in this directory).
   - **What you did this session** — 3–7 terse bullets, human-friendly language. One line per bullet. No file paths unless essential. This mirrors "Done This Session" but in the human's voice, not the next-Claude's.
   - **Picking up next time** — bullets covering In Progress items + Open Questions / decisions pending. Same terseness rules.

   The chat review is for the human to feel oriented before stepping away. The file is for the next Claude. Do not duplicate the file in chat — bullets are a digest, not the full document.

## Notes

- Invoked by the user. Do NOT invoke proactively without permission — but you may *suggest* invoking when the user signals end-of-session ("let's stop here", "going to bed").
- The handoff file is for the *next Claude session*, not for the human. Avoid prose intended to make the human feel good about progress; favor density and specificity.
- Do not include secrets, credentials, or tokens, even if they appeared in the session.
- Do not summarize the entire transcript — only what's load-bearing for resuming.
- If the session produced a plan document, link to it; don't duplicate it.

## When NOT to Use

- Mid-task, when the user is actively working — handoff is for *stopping*, not for checkpointing.
- For trivial one-off questions where there's nothing to resume.
- As an alternative to committing code. Handoff files complement git, not replace it.
