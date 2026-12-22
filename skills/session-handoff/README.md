# session-handoff: what I think it is

A habit for long Claude Code sessions that have gone in circles. Instead of correcting the same thing a third time, Claude writes a short `HANDOFF.md`, you clear the session, and the fresh session continues from that file.

What's inside, in plain words:
- **When to hand off and when to just compact:** a long but healthy session only needs `/compact`; a session stuck on the same problem needs a handoff and `/clear`.
- **The handoff file:** six short parts: the goal, where things stand, files involved, what changed, what failed and why, and the single next step.
- **The restart:** the exact first prompt to paste, and a rule not to retry anything marked FAILED without new evidence.

My take: the most useful part is writing down what failed and why, so the new session doesn't walk into the same dead end. Claude can't run `/clear` or `/compact` itself; it suggests them and you type them.
