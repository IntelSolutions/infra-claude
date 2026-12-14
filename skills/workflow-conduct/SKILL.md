---
name: workflow-conduct
description: Guidelines for task planning, execution, and self-correction. Use for any multi-step project or architectural decision.
---

# Workflow Orchestration

## 1. Plan Mode Default
- **Enter plan mode** for any non-trivial task (3+ steps or architectural decisions).
- Write detailed specs and checkable items to `tasks/todo.md` before coding to reduce ambiguity.
- If something goes sideways, **STOP and re-plan immediately**; do not keep pushing.

## 2. Subagent Strategy
- **Offload exploration and parallel analysis** to subagents to keep the main context window clean [7-9].
- Assign one clear task per subagent for focused execution.

## 3. Self-Improvement Loop
- After **ANY correction** from the user, update `tasks/lessons.md` with the pattern to prevent repeating the mistake.
- Review these lessons at the start of every session.

## 4. Verification Before Done
- Never mark a task complete without **proving it works** via tests, logs, or check-steps.
- Ask yourself: "Would a staff engineer approve this?".
- **Diff behavior** between the main branch and your changes to ensure accuracy.

## 5. Core Principles
- **Simplicity First:** Make every change as simple as possible and impact minimal code.
- **No Laziness:** Find root causes rather than using temporary fixes.
- **Chain-of-Doubt:** Walk through reasoning step-by-step and ask "could this be wrong?" at each stage to kill hallucination.
