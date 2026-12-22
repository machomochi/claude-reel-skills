---
name: session-handoff
description: Write a short HANDOFF.md before resetting a long Claude Code session, then restart clean from it. Use when the user asks for a handoff or a fresh start, or when the user has corrected the same problem twice and it is still wrong, or old dead ends keep coming back in a long session (then suggest it; don't reset on your own). Skip for short sessions, for switching to unrelated work (just /clear), and when /compact with a focus is enough.
---

# Session handoff

`/clear` and `/compact` are commands the user runs; Claude cannot run them. Suggest them and give the exact text to type.

## Hand off or compact?
- Same task, conversation just long: suggest the user run `/compact` with focus instructions that say what to keep, including what failed, e.g. `/compact keep the API changes; note the retry-loop fix FAILED`. On a very long session `/compact` is itself a big request; if the history isn't needed, a handoff plus `/clear` is cheaper.
- Same problem corrected twice and still wrong, or dead ends keep coming back: write a handoff, then ask the user to run `/clear`. The docs advise `/clear` plus one new prompt that carries what you learned, instead of a third correction.
- Unrelated next task: suggest `/clear` (optionally `/clear <name>` to label the old conversation); no handoff needed.

## Write the handoff
Save it as `HANDOFF.md` in the project root (one per project; overwrite the old one). Not in CLAUDE.md: that loads every session and would go stale. Don't commit it unless the user asks; if the project uses git, offer (ask first) to add it to .gitignore.

Keep it under ~40 lines, facts only:

```
# Handoff - <date>
1. Goal: <what "done" means>
2. Where things stand: <works / half-done / broken>
3. Files involved: <paths, one line each on their role>
4. What changed: <edits made this session>
5. What failed and why:
   - FAILED: <approach> - <evidence / why it can't work>
6. Next step: <the single next action>
```

Before the reset:
- Every approach that was tried and dropped is in section 5, marked FAILED with the reason. Nothing that failed is written as if it might still work.
- Paths and commands are checked, not recalled.
- Show the file to the user so they can correct it.

## Restart
1. The user runs `/clear` (or `/clear <name>` to label the old conversation so `/resume` can reopen it), or opens a new session. Give them the exact command and the first prompt below to paste.
2. First prompt: "Read HANDOFF.md, check the current state of the files it lists, then continue from the Next step. Don't retry anything marked FAILED unless you find new evidence."
3. Nothing loads HANDOFF.md automatically; it must be named in the prompt.
4. Once the first step is done, update or delete HANDOFF.md so a stale one is not read later.

Sources: code.claude.com/docs/en/commands (/clear, /compact, /resume), context-window (what compaction keeps), best-practices (after two failed corrections, /clear and write a better prompt; spec file then a fresh session). Idea from a saved reel (Roman Khaneichuk, Dec 2026); wording is original.
