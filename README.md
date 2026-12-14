# infra-claude

A portable, markdown-only kit for Claude Code: skills, subagents, slash commands and working conventions. No code, no scripts. Built to be copied into a restricted environment in one step.

## Contents

| Folder | What | Install to |
|---|---|---|
| `skills/` | 23 skills (see below) | `~/.claude/skills/` |
| `agents/` | independent-verifier, cold-reviewer, research-worker | `~/.claude/agents/` |
| `commands/` | `/handoff`, `/resume` (STATE.md workflow) | `~/.claude/commands/` |
| `conventions/` | CLAUDE.md, STATE.md and delegation-brief templates | merge by hand |
| `docs/` | workspace audit playbook, vetting third-party skills | read |

## Skills

- **Working method:** fable-method, fable-loop, fable-judge, fable-domain, orchestrate (manual: `/orchestrate <task>`), workflow-conduct, adversarial-validation, recurring-review, prompt-builder
- **Research and strategy:** research-synthesis, strategic-intelligence, fresh-comparison, quote-analyzer, idea-pipeline, customer-discovery-validation, early-traction-execution
- **Writing:** humanizer, simple-english
- **Output design:** non-slop-html, deck-design-rules, website-ship-check

research-synthesis, fresh-comparison and website-ship-check work best with web search; without it they fall back to what you provide.

See `INSTALL.md`.
