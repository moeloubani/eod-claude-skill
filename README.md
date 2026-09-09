# eod / sod

Two paired Claude skills for ending and resuming work sessions cleanly.

- **`/eod`** — at the end of a session, write a self-contained handoff to `.eod/<timestamp>.md`. The file captures what you did, where you are, the exact next step, and the conversational context (decisions, dead ends, user preferences) that's hard to recover from code alone.
- **`/sod`** — at the start of a session, read the most recent handoff and brief you on where you left off before continuing.

Each `/eod` run creates a new timestamped file, so `.eod/` becomes a chronological history of your work sessions in that project.

## Why

Claude's prompt cache expires after a period of inactivity. Walk away for lunch, come back, and the next session starts cold — slower, more expensive, and the model has to reconstruct context from scratch. `eod` / `sod` capture the load-bearing state *before* you walk away and replay it to the next session in a digestible form.

How long you have depends on how you sign in:

- **Claude subscription** — the main conversation gets a 1-hour cache by default.
- **API key or cloud provider** — 5 minutes by default. Set `promptCacheTtl` to `"1h"` in `settings.json` (or `CLAUDE_CODE_PROMPT_CACHE_TTL=1h`) to match the subscription behaviour. Requires Claude Code v2.1.242 or later.

Either way, the cache is only half the problem. The conversation is the part that's hardest to recover: code lives in files, but decisions, rejected alternatives, dead ends, and casual user preferences only live in chat. The skills explicitly mine for that context, and the handoff file is what survives.

## Install

### Claude Code (CLI, Desktop app, IDE plugins)

This repo is both a marketplace and the single plugin in it. Add the marketplace, then install the plugin:

```
/plugin marketplace add moeloubani/eod-claude-skill
/plugin install eod@eod-claude-skill
```

After install, both `/eod` and `/sod` are available in any session.

### Claude.ai (web)

Skills must be uploaded individually. For each skill (`eod` and `sod`):

1. Download `plugins/eod/skills/<name>/SKILL.md` from this repo.
2. Place it in a folder named `<name>/` so the structure is `<name>/SKILL.md`.
3. Zip: `zip -r <name>.zip <name>/`
4. In Claude.ai, go to **Settings → Customize → Skills → Upload a skill** and upload the zip.

Repeat for both. Once uploaded, type `/eod` or `/sod` in chat (or use natural-language triggers like "let's wrap up" / "where were we").

## Use

### End a session

```
/eod
```

Writes `./.eod/<YYYY-MM-DD-HHMMSS>.md`. Pass a path to override:

```
/eod docs/handoff.md
```

After writing, Claude prints a short chat review with what you did and what's left to pick up next time.

### Resume a session

```
/sod
```

Reads the most recent file in `./.eod/` and briefs you. Pass a specific file to load a different handoff:

```
/sod .eod/2026-05-07-084600.md
```

`/sod` will not start work on the next step until you confirm — it briefs first, waits for direction.

## What gets written

Each `.eod/<timestamp>.md` contains:

- **Goal** — what you're working on and why
- **Status** — where you are, what's blocked
- **Done This Session** — completed items
- **In Progress** — work started but not finished
- **Next Step** — the single next concrete action
- **Files Touched** — paths + one-line summary
- **Documentation Created** — paths to specs/docs (if any)
- **Decisions This Session** — meaningful decisions with reasoning and rejected alternatives
- **Open Questions / Decisions Pending** — what needs answering
- **Context a Fresh Claude Will Need** — constraints, dead ends, user preferences expressed in chat
- **How to Verify You're On Track** — quick state-checks the resuming Claude can run

The Decisions and Context sections are the conversation's payload — the parts that would otherwise vanish when the session ends.

## History

`.eod/` is a hidden folder by design — it stays out of `ls` but is easy to inspect:

```
ls -la .eod/
cat .eod/$(ls .eod | tail -1)   # show the most recent
```

You can git-track the folder, gitignore it, or grep it for past decisions — it's a journal of your work in that project.

## Notes

- Handoff files are written for the *next Claude session*, not for you. They favor density over prose.
- Secrets and credentials are excluded even if they appeared in the session.
- `/eod` complements git — commit your code separately. Handoff files capture *intent and state*, not the diff.
- `/sod` does not auto-execute the next step; it briefs and waits for your confirmation.
- Either skill can take a path argument to read or write a non-default file.

## License

MIT
