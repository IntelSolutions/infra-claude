# Workspace audit playbook

How to have Claude Code audit a folder, repo or set of configs without changing anything.

1. **Scope it read-only.** State in the prompt: "Read only. Change, move or delete nothing." List the folders in scope and out of scope.
2. **Define what counts as a match** before searching: the exact keywords, file types and patterns, and what is *easy to over-read* (a word that looks like a hit but isn't).
3. **Sweep.** Keyword search first, then open the files that hit. A filename alone is not evidence.
4. **Grade every finding** with a severity (high / medium / low) and a confidence (confirmed / likely / possible), plus the file and line.
5. **State the limits:** what was not searched, what could not be opened, what the sweep cannot see.
6. **Monitoring checks** worth repeating:
   - Diff the rules a session actually followed against the written spec (CLAUDE.md, STATE.md).
   - Keep stop reason, token counts and model id next to each generated artifact so a later audit can tell what produced it.
7. **Report** as one table (finding | severity | confidence | location | fix), most severe first, then the limits.
