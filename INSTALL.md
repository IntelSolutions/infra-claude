# Install

## 1. Check first
Ask the team that runs your environment:
- May files from a public GitHub repo be brought in, and how (clone, or an approved file transfer)?
- Are user-level skills, agents and commands allowed, or does a managed policy block them?
- Does `~/.claude` persist across container rebuilds?
- Is there a managed CLAUDE.md that takes precedence?
- Which models and tools (subagents, web search) are available?

## 2. Get the files
```
git clone https://github.com/<owner>/infra-claude.git
```
or download the zip and copy it in. Read every file before installing (see `docs/vetting-skills.md`).

## 3. Install (user scope: every project)
```
mkdir -p ~/.claude/skills ~/.claude/agents ~/.claude/commands
cp -r infra-claude/skills/* ~/.claude/skills/
cp infra-claude/agents/*.md ~/.claude/agents/
cp infra-claude/commands/*.md ~/.claude/commands/
```
Project scope instead: copy the same folders into `<repo>/.claude/`. Commit them to a shared repo only if your team agrees.

## 4. Conventions
Open `conventions/CLAUDE.md.template`. Merge the rules you want into `~/.claude/CLAUDE.md` (create it if missing; never overwrite an existing one). Fill in the placeholders, especially the model tiers.

## 5. Verify
1. Restart Claude Code.
2. `/skills` (or type `/`) lists the skills; `/agents` lists the three agents; `/handoff` and `/resume` appear as commands.
3. `/memory` shows your CLAUDE.md.
4. Try one skill on a small task, e.g. "use simple-english to rewrite this paragraph".

## 6. Memory
Auto memory starts empty in a new environment. Let it rebuild from your work there; do not copy memory from elsewhere.
