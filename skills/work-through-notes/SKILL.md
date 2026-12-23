---
name: work-through-sparks-notes
description: Do the open notes of one Sparks project, tick off what's done, ask the user about decisions, and write one note for what's left. Use when the user says "do all <project> from Sparks", "do the <project> notes", "/sparks <project>" or similar.
---

# Work through Sparks notes

Needs the Sparks MCP server (see [connect-to-sparks](../connect-to-sparks/SKILL.md)). In Claude Code the same
routine is the MCP prompt `/mcp__sparks__work_through_notes <project>`. Its text lives in
`src/lib/mcp/work-prompt.mjs`, so keep the two in step.

1. **Find the notes.** `list_projects`, match the project by name (ignore case, accents, small typos; ask if two fit
   or none does). `list_notes` with that `project`, `done: false`, `on_hold: false`
   (one page at a time: follow the cursor until there are no more), then `get_note` on each one.
   Notes on hold (`#hold`, `#dont-build`) are skipped, and so are held subtasks.
2. **Sort each note**: can do now (code in a repository you can reach, research, writing) / needs a decision from the
   user / only the user can do it (their phone, accounts, real-world tasks).
3. **Do the ones you can**, in that project's repository (open a PR) or as research. Then report on the note:
   - fully done and shipped or verified → `mark_done`, plus a subtask `Done: <what changed> (<link>)`;
   - partly done → a subtask `Status <date>: <what's done> (<link>). Left: <what's left>`, not marked done.
4. **Ask about decisions in chat**: one short question each, with a recommended option. Keep working on the rest.
   Never guess on something that can't be undone.
5. **One note for what's left**: in the same project, `<project>: what's left for you` (update it if it exists).
   One subtask per item that needs the user or wasn't finished, each with the url of its original note.
6. **Link notes**: whenever you mention a Sparks note, in chat or in a note, put its `url` next to its title.
7. **Finish** with a short chat summary: what you did (links), what you asked, and the what's-left note's url.
