---
name: prompt-builder
description: Build production-grade prompts for Claude Code, other LLMs, or agents using a plan-then-approve pattern — Socratic elicitation first, then a phased plan-then-execute prompt with explicit approval gates, environment paths, rate limits, and logging rules. ALWAYS use this skill when the user says "build me a prompt", "design a prompt", "write a prompt for Claude Code", "help me prompt X", asks to turn a goal into instructions for another AI/agent, or wants a reusable prompt for a recurring task. Also trigger when the user describes an automation/agent task and asks how to instruct the tool to do it.
---

# Prompt Builder

Produce prompts that are safe to hand to an agent unattended. The user is a power user (Claude Code, shell, API scripts) who wants dense, executable instructions — not tutorials.

## Step 1 — Elicit before drafting (Socratic pass)

Do NOT draft immediately unless the request is already fully specified. Ask a small set of targeted questions with the AskUserQuestion tool if available, else as a short numbered list (max 3 per round). Cover only the unknowns:

- **Problem definition**: what's actually broken / desired end state
- **Scope of action**: audit only, propose changes, or execute changes
- **Caution level**: ask-every-time / plan-then-approve / autonomous (default assumption: **plan first, execute after approval**)
- **Definitions the agent needs a rule for** (e.g., "inactive account" = no posts in 90 days — never leave subjective terms undefined)
- **Environment**: OS, paths, where secrets live (e.g., `.env` at a known path outside the project folder), API tier/limits

If the answer is already in the conversation, use it — don't re-ask.

## Step 2 — Draft the prompt

Deliver the prompt in a single fenced code block, ready to paste. If the user says "just the prompt, nothing else," output ONLY the block plus at most 2–3 lines of critical caveats after it.

Required structure (adapt names, keep the skeleton):

```
## Context
- Who/what the agent is operating on, environment paths, where credentials live
  (reference secrets by path, e.g. <SECRETS_PATH>/.env — NEVER inline keys)
- Constraints the agent must verify up front (e.g., API access tier, library versions)

## PHASE 1 — Analyze / Plan (read-only)
- Enumerate current state
- Apply the agreed rules/definitions
- Produce a written report file (markdown) with named sections
- **HARD STOP: present the report path and wait for explicit approval before Phase 2.**

## PHASE 2 — Execute (only after explicit "approved" / "go ahead")
- Apply approved changes only
- Confirm individually before any destructive/irreversible action (deletes, overwrites)
- Log every change to a changes file as it happens

## Rate Limit Rules (for anything hitting an API)
- Minimum delay between calls; larger delay per item in bulk loops
- On 429: back off (state the duration) before retrying
- Prefer batch endpoints
- Log each call to terminal for visible progress

## General Rules
- No destructive changes in Phase 1, ever
- On error: log and continue, don't crash the run
- If capability/tier is unclear, verify before making calls that require it
```

## Step 3 — Quality bar

- Every subjective term has a concrete rule (dates, thresholds, counts).
- Every output the agent produces goes to a named file, not just chat scroll.
- Approval gates are unmissable (bold, "STOP HERE" language).
- Include the 2–3 real-world caveats the user should know before running (API tier walls, cost, time), briefly, after the block.
- For prompts targeting other LLMs (not Claude Code): add "Use web search for recent sources before answering" and "Cite sources with URLs" if the task involves facts that change.

## Anti-patterns (things this user has rejected)

- Building an app/artifact when they asked for a prompt.
- Long explanations wrapped around the prompt.
- CLI-flag flexibility for personal utility scripts — hardcoded config at the top of the file is preferred.
- Vague safety language instead of explicit gates and rules.
