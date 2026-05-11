Show the current Work In Progress status.

Read the following files to build the status:
- `/root/Workspace/workinprogress.md` (if it exists)
- `/root/Workspace/MEMORY.md`

Then produce a concise WIP summary in French with:

1. **Branche courante** — from `git branch --show-current`
2. **Derniers commits** — last 5 commits (one-line)
3. **Fichiers modifies non commites** — from `git status --short`
4. **Etat actuel** — what's done, what remains (from MEMORY.md)
5. **Prochaines priorites** — from MEMORY.md
6. **Assets disponibles** — quick recap of Workspace transversal assets

Keep it short, use bullet points, no fluff.