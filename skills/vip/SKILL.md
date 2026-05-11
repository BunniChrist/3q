---
name: vip
description: Close the current work session — summarize accomplishments, update MEMORY.md and workinprogress.md, check git status. USE WHEN end session, close session, /vip, save session, wrap up.
---

# vip — Close work session

Perform these steps in order:

1. **Session summary** — List in French:
   - What was accomplished this session (decisions, merges, fixes, prompts created)
   - What changed in the codebase (files modified/created, branches)
   - Any blockers or open questions

2. **Update memory** — Read `/root/Workspace/MEMORY.md` (or the project-scoped equivalent) and update:
   - Move completed items to the appropriate "Completed" section with today's date
   - Update "Next priorities" if they changed
   - Add any new debugging insights discovered
   - Update "Current State" section

3. **Update workinprogress.md** — If it exists in the current project, refresh it to reflect current state.

4. **Untracked files check** — Run `git status --short` and warn if there are uncommitted changes that should be saved.

5. **Final message** — End with a short encouragement in French and remind of the next priority.
