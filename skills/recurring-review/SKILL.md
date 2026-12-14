---
name: recurring-review
description: Run a recurring review (weekly report, status check, standing decision, periodic analysis) the same way every time - read STATE.md, refresh inputs, analyze with locked criteria, get an independent verification, then update STATE.md. Use when the user says "run the weekly review", "do the <X> check again", or a task repeats on a schedule.
---

# Recurring review

Use this for any task that repeats: a weekly report, a periodic risk check, a standing pick or decision.

## Steps

1. **Read `STATE.md`** in the project root: the objective, the rules, open failures and last cycle's lessons. Never redo a dead end it records.
2. **Refresh inputs.** Run the project's refresh step (the command or sources named in STATE.md). If it fails, stop, diagnose and report. Never analyze stale data without saying so.
3. **Lock the criteria first.** Write down the weights, thresholds or checklist you will use before you look at this cycle's data. This stops recency bias.
4. **Analyze.** Summarize what changed since the last cycle and what stands out. Apply the locked criteria.
5. **Draft the recommendation or report** with a primary answer and a backup, and the reason for each.
6. **Independent verification.** Send a verifier subagent ONLY the draft and the project's checklist or rubric, not your reasoning. It grades pass/fail per item with evidence. Revise on failure.
7. **Update `STATE.md`:** new verified facts, this cycle's result under "Last session", and any lesson from last cycle's outcome under "Lessons learned".

## Output

A short brief: the situation, the recommendation (plus backup), the verifier's verdict, and what changed in STATE.md.

## Known failure modes (append as found)

- Recency whipsaw: weights chosen after seeing this cycle's data. Step 3 is mandatory.
