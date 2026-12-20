---
name: vip
description: Close the current work session — summarize, save lasting facts to memory, update workinprogress.md, check git status. USE WHEN end session, close session, /vip, save session, wrap up.
---

# vip — Close work session

Principle: **one fact, one home.** Each piece of information lives in exactly one place; other places point to it. Short index lines, short topic files, a short current status.

## Parallel sessions — mandatory safety rules

Another Claude session may be running at the same time in the same project (same files, same git working tree). This close must never undo, absorb or break the other session's work.

- **Scope = this conversation only.** Summarize, record and commit only what THIS session did. Anything else you see (dirty files, new branches, recent commits) may belong to the other session: mention it, never touch it.
- **Never rewrite a shared file whole.** For `MEMORY.md`, memory files and `workinprogress.md`: re-read the file right before editing, then make targeted `Edit` replacements (never `Write` on an existing file). Only add or change lines about this session's topics. If an Edit fails because the file changed, re-read and retry.
- **Git: commit by explicit path.** Never `git add -A`, `git add .`, `git commit -a`. Use `git commit <path1> <path2> -m "..."` listing only files this session modified.
- **Never touch the shared working tree state.** No `checkout`, `switch`, `stash`, `reset`, `restore`, `clean`, merge or rebase in the main checkout during a vip. If the repo is not on the expected branch, report it.
- **Lock files.** If git says `index.lock` exists, wait a few seconds and retry; never delete the lock.

## Where things go

| Information | Home |
|---|---|
| Lasting fact, decision, user preference, gotcha | One memory topic file + one index line |
| Fact that holds across projects (user, infra) | Global memory `~/.claude/projects/-root/memory/` |
| VPS tool installed or non-obvious usage | One line in `/root/VPS_TOOLS.md` |
| Current state, open work, next step | `workinprogress.md` (current status only) |
| Anything git, the code or CLAUDE.md already records | Nowhere else — do not duplicate |

## Steps

1. **Session summary** — In French: what was done (decisions, fixes, files, branches), blockers and open questions.

2. **Memory** — Project memory is `~/.claude/projects/<project-path-with-dashes>/memory/` (e.g. `-root-Workspace-pvpro`). For each lasting fact from this session:
   - An existing topic file already covers it → update that file (fix what became wrong, do not append a diary).
   - Otherwise → new file `<kebab-slug>.md` with frontmatter (`name`, `description`, `metadata.type`: user | feedback | project | reference), the fact, and for feedback/project a **Why:** and **How to apply:** line. Convert relative dates to absolute.
   - Add or update its index line in `MEMORY.md`: `- [Title](file.md) — hook`. **Hook under 130 characters**, one idea, no details (details live in the topic file).
   - A fact turned out wrong → fix or delete its file and index line.
   - Do not save: session-only details, what git/code/CLAUDE.md already say, raw output of connectors.
   - Old-format index (facts written directly in `MEMORY.md`, no topic files) → add new facts the new way; tell the user the index should be converted (not during the vip).

3. **Size check** — For every index touched:
   ```bash
   M=~/.claude/projects/<project>/memory/MEMORY.md
   wc -c "$M"; awk 'length($0)>130{print NR": "length($0)}' "$M"
   wc -l "$(dirname "$M")"/*.md | awk '$1>200 && $2!="total"'
   ```
   - Index line over 130 characters → append its full text to the end of its topic file under `## Former index note (moved from MEMORY.md on <date>)`, then shorten the line. Nothing is deleted.
   - Index above 18 KB → report it to the user (it is truncated at load beyond ~24 KB: the last memories are silently lost).
   - A topic file over 200 lines → tell the user it should be split or summarized (do not do it during the vip).

4. **workinprogress.md** — If it exists: update the current status with today's date, this session's results and the next concrete step. Replace outdated status lines about this session's topics rather than adding a new block each time. If the file is over 400 lines, tell the user and offer to move sections older than 30 days to `archive/workinprogress-<YYYY-MM>.md` (only with their agreement).

5. **VPS toolbox** — Only if this session installed a tool on the VPS or found a non-obvious way to use one: add or update ONE line in `/root/VPS_TOOLS.md` (re-read first, targeted `Edit`). Then `git -C /root commit /root/VPS_TOOLS.md -m "VPS_TOOLS: <tool>"`.

6. **Uncommitted changes** — Run `git status --short`. Split the list into "mine (this session)" and "not mine — left untouched". Warn about mine that should be committed.

7. **Final message** — Short encouragement in French and the next priority.
