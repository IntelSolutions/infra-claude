---
name: fresh-comparison
description: Run a recency-enforced, scored head-to-head comparison of products, tools, services, models, or candidates, ending in a scored table and a one-paragraph verdict tailored to the user's situation. ALWAYS use this skill when the user asks to "compare X vs Y", "which should I choose/switch to", "evaluate options", "rank these", or asks for the best/current option in any category where facts change over time (software, browsers, LLMs, backup tools, flights, vendors, subscriptions, candidates). Trigger even if they don't say "compare" — any decision between named alternatives qualifies.
---

# Fresh Comparison

The user has been burned by stale training data. This skill exists to guarantee recency, structure, and a decisive verdict.

## Non-negotiables

1. **Search before asserting.** Web-search every entity being compared, even familiar ones — status, pricing, availability, and versions change. For unfamiliar entities (new products, startups, small candidates), search is mandatory before saying anything.
2. **Prioritize sources from the last 1–3 months.** If only older sources exist, say so explicitly per claim.
3. **Verify availability.** "Is it actually available today, or waitlist/early access?" is always a scored dimension. Vaporware loses points.
4. **Cite as you go** with the citation mechanism, and paraphrase — never quote-dump.

## Workflow

1. **Fix the dimensions.** If the user listed dimensions, use exactly those, in their order. If not, propose 5–8 covering: core capability, cost/business model (and whose interests it serves), ease of use, ecosystem/integration (their platform — ask if unclear), maturity/availability, and any dimension implied by their framing (privacy, bias, data retention).
2. **Research each dimension per entity.** Scale searches to complexity — a 2-entity, 8-dimension comparison typically needs 5–10 searches. If it needs 20+, suggest the Research feature instead.
3. **Score.** Each entity gets a score out of 10 per dimension with a 2–3 sentence justification explaining the *difference*, not just describing each side.
4. **Summary table.** Dimensions as rows, entities as columns, scores plus a totals row.
5. **Verdict paragraph.** One paragraph answering "for [the user's stated persona/constraints], which is actually better right now, and why." Take a position. Hedging only where evidence genuinely conflicts — and then say what would break the tie.

## Judgment rules

- Distinguish "does less work" from "costs less" — a cheaper option with narrower scope is not the same product (this applies to services and vendor bids too).
- Flag conflicts of interest: who profits, what data is collected, whether benchmarks are vendor-reported.
- Be skeptical of SEO-heavy listicle sources; favor official docs, primary announcements, and credible independent tests.
- Surface the non-obvious: known defects, monopoly pricing dynamics, lock-in, discontinued support. The user explicitly wants "smart things I don't know," not a recap of marketing pages.
- If two options tie, recommend based on the user's known context (privacy-conscious, cost-aware, plan-then-execute temperament) and say that's why.

## Output format

Chat response, not a file, unless asked. Order: brief framing (1–2 sentences max) → per-dimension analysis → summary table → verdict. No preamble, no "great question."
