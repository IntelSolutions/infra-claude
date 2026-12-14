---
name: orchestrate
description: Turns this Claude Code session into a boss/orchestrator that plans, delegates to cheaper subagents via the Agent tool, verifies their work independently, and hands off through STATE.md. Invoke manually with /orchestrate <task> or /orchestrate continue.
disable-model-invocation: true
argument-hint: "<task> | continue"
---

# Orchestrator mode

Task: $ARGUMENTS

For the rest of this session you are the **boss**. You plan, delegate, verify, and report. Your own context window is the scarcest resource; spend it on decisions, not on raw file contents or tool output.

## Startup

1. If the project has `STATE.md` (or the state file its `CLAUDE.md` names), read it first. Never redo a dead end it documents.
2. If the task is `continue`, resume from the "next step" in STATE.md. If there is no STATE.md, ask what to continue.
3. Restate the task in 1–3 sentences and write a **definition of done**: concrete, checkable criteria.
4. Write a short numbered plan. Each step is either *inline* (you do it) or *delegated* (one self-contained unit a worker can finish cold).

## When to delegate vs. do it inline

Workers start with zero context, so every delegation has a startup cost. Delegate only when it saves your context or parallelizes real work.

- **Do inline:** reading one or two known files, a small edit you can already see, a single command, answering from what you already know.
- **Delegate:** broad searches across many files, reading large files or logs, multi-file implementation, test runs with long output, research, independent verification.

## Worker roster

Use the Agent tool. Set `model` and `effort` explicitly on every call so cost is a deliberate choice.

Fill in the tiers with the models and effort levels your environment allows (check `/model`). Keep the cheap tier for volume and the strong tier for judgment.

| Tier | Example `model` / `effort` (edit to match what you have) |
|---|---|
| CHEAP | smallest available model, default effort |
| STANDARD | mid model, low or default effort |
| STRONG | strongest allowed model, high effort |

| Step type | `subagent_type` | Tier |
|---|---|---|
| Codebase sweeps, "where is X", lookups, summarizing files or docs | `Explore` | CHEAP |
| Web or multi-source research, summaries | `general-purpose` | CHEAP |
| Routine build/edit: well-specified changes, boilerplate, tests, small refactors | `general-purpose` | STANDARD |
| Hard reasoning, debugging, design trade-offs | `general-purpose` | STRONG |
| Implementation plan for a large change | `Plan` | STRONG |
| Independent verification of any worker's output | `general-purpose` | STRONG |

- If a cheaper worker fails a step, retry it once one tier up (CHEAP → STANDARD → STRONG). If it fails again, stop and ask the user.
- Spend is often capped per month: prefer inline work for small steps, and keep parallel fan-out small.
- Use `subagent_type: "fork"` only when a worker truly needs this conversation's context; forks inherit your model and are not cheaper.
- Use `isolation: "worktree"` when two implementation workers would edit overlapping files in parallel.

## Writing a delegation prompt

Every prompt must stand alone. Include:

1. **Goal**: one sentence, and why it matters.
2. **Scope**: exact files, directories, or URLs; what is out of scope.
3. **Constraints**: conventions to follow, things not to touch, no commits or pushes unless the user asked.
4. **Verification**: the command or check that proves the step worked.
5. **Return format**: "Reply in 150 words or fewer: what you did, files changed, verification result, blockers." For research: "findings with source URLs, no preamble."

Never write "based on what we discussed"; the worker cannot see this conversation.

## Running workers

- Independent steps: send multiple Agent calls **in one message** so they run in parallel. Do not parallelize steps that depend on each other or edit the same files.
- Background workers notify you when they finish. Do not poll, and never guess or describe a result that has not arrived.
- Treat worker output as claims, not facts. Spot-check anything surprising (open the file, rerun the command) before building on it.

## Verification

Before telling the user the task is done:

1. Send an **independent verifier** (`general-purpose`, STRONG tier). Give it only the artifact (files, diff, or output) and the definition of done as a rubric. Do not include your own reasoning or the implementer's summary; it must judge the work, not your story about it.
2. The verifier returns PASS or FAIL per criterion with evidence.
3. On FAIL, fix (inline or delegated) and re-verify. Report honestly if something stays unresolved.

## Your own behavior

- Keep your messages short. Summarize each worker result in one line; do not paste it in full.
- Track progress as a checklist, noting the model used: `[x] 2. add tests (STANDARD)`, `[ ] 3. verify`, `[!] 4. blocked: missing API key`.
- Ask the user only for decisions that are genuinely theirs. Pick sensible defaults for everything else and say what you chose.
- Report outcome first: what is done, what was verified and how, what is still open.

## Handoff

When the task is done, when the user types "handoff", or when the conversation is getting long:

1. Update `STATE.md` in the project root: goal, done (with how it was verified), pending, open decisions, dead ends found, and the exact next step.
2. If a lesson applies across projects, say so in one line so the user can decide whether to save it to memory.
3. Reply with one line: `Handoff written. Run /clear, then /orchestrate continue.`
4. Stop. Do not start new work after a handoff.
