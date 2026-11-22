---
name: vip
description: Close the current work session — summarize accomplishments, update MEMORY.md and workinprogress.md, check git status. USE WHEN end session, close session, /vip, save session, wrap up.
---

# vip — Close work session

## Parallel sessions — mandatory safety rules

Another Claude session may be running at the same time in the same project (same files, same git working tree). This close must never undo, absorb or break the other session's work.

- **Scope = this conversation only.** Summarize, record and commit only what THIS session did. Anything else you see (dirty files, new branches, recent commits) may belong to the other session: mention it, never touch it.
- **Never rewrite a shared file whole.** For `MEMORY.md`, memory files and `workinprogress.md`: re-read the file right before editing, then make targeted `Edit` replacements (never `Write` on an existing file). Only add or change lines about this session's topics; never delete or reorder lines you did not write. If an Edit fails because the file changed, re-read and retry — do not overwrite.
- **Git: commit by explicit path.** Never `git add -A`, `git add .`, `git commit -a`. Commit with `git commit <path1> <path2> -m "..."` listing only files this session modified — this ignores anything the other session has staged.
- **Never touch the shared working tree state.** No `git checkout <branch>`, `git switch`, `git stash`, `git reset`, `git restore`, `git clean`, merges or rebases in the main checkout during a vip. If the repo is not on the expected branch, report it instead of switching.
- **Lock files.** If git says `index.lock` exists, wait a few seconds and retry; never delete the lock.
- **Uncommitted changes check.** In step "Untracked files check", split the list into "mine (this session)" and "not mine — probably the other session, left untouched".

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

   **Keep the memory index under its load limit.** The auto-memory index (`~/.claude/projects/<project>/memory/MEMORY.md`) is truncated at load beyond ~24.4 KB: the last lines are silently dropped and those memories are lost to the next session. After updating memory, check it:
   ```bash
   M=~/.claude/projects/<project>/memory/MEMORY.md
   wc -c "$M"; awk 'length($0)>200{print NR": "length($0)}' "$M"
   ```
   - Every index line must stay one short hook (under ~200 characters): `- [Title](file.md) — hook`. The detail lives in the topic file, never in the index.
   - For each line over 200 characters (this exception to "never change lines you did not write" is allowed, because nothing is deleted): first append the full current hook to the end of its topic file under `## Former index note (moved from MEMORY.md on <date>)` (skip if the topic file already contains that text), then replace the index line with a short hook via a targeted `Edit`.
   - Two index lines pointing to the same file → move the second one's text into the topic file and drop that line.
   - Goal: file under 22 KB (headroom). If it is still above after shortening, report it to the user instead of deleting entries.

3. **Update workinprogress.md** — If it exists in the current project, refresh it to reflect current state.

4. **Update the VPS toolbox** — If this session installed a tool on the VPS, or discovered a non-obvious way to use an already installed tool (command, gotcha), add or update ONE line in `/root/VPS_TOOLS.md` (re-read it first, targeted `Edit`, never rewrite it whole). Keep it short: tool name — what it does — key gotcha. Project-specific details stay in the project memory. Then commit it: `git -C /root commit /root/VPS_TOOLS.md -m "VPS_TOOLS: <tool>"`. Skip this step if nothing changed.

5. **Untracked files check** — Run `git status --short` and warn if there are uncommitted changes that should be saved.

6. **Final message** — End with a short encouragement in French and remind of the next priority.
