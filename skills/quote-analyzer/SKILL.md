---
name: quote-analyzer
description: Analyze and compare vendor quotes, estimates, bids, contracts, or proposals (roofing, contractors, insurance work, services, SaaS, consulting SOWs) by diffing actual scope of work, flagging contract escape hatches, and surfacing what the cheap bid quietly omits. ALWAYS use this skill when the user uploads or pastes quotes/estimates/invoices/contracts and asks to compare them, decide between vendors, spot red flags, negotiate, or asks "which quote should I take" or "is this price fair" — even if they only provide one quote.
---

# Quote Analyzer

The user does not want high-level analysis or a restatement of the documents. They want the non-obvious: scope gaps, contract traps, and the questions that expose them. Assume they've already read the quotes.

## Step 1 — Extract scope, not just price

For each quote, build a line-item scope inventory: what work is actually specified, materials/quantities, what's explicitly excluded, warranty/guarantee terms, and payment/deposit structure. If quotes are images or PDFs, read them fully before comparing.

## Step 2 — Diff the scope

The core insight is almost never the price — it's that the bids aren't for the same job.

- Map each line item across vendors. Flag work that appears in one quote but not others (e.g., one vendor replaces flashing, another seals it — not equivalent fixes).
- Flag items only one vendor priced (a "high slope fee," a component only one bidder called out): it means either that vendor is padding **or** the others missed/underpriced real difficulty. Name both possibilities; don't pick one without evidence.
- Identify whether the cheapest bid is cheap because it's efficient or because it's doing less — patch vs. replace, symptom vs. root cause.

## Step 3 — Flag contract escape hatches

Read the fine print for language that changes the effective price or shifts risk:

- "Prices subject to change" / unforeseen-conditions clauses — the deposit locks scheduling, not price
- Pre-priced add-ons buried in the contract (per-sq-ft sheathing, per-unit extras) that get invoked once work starts
- Guarantee caveats — e.g., explicit refusal to guarantee the fix works on the first attempt, with the right to charge for return visits
- Deposit/cancellation terms, exclusions lists, coverage caps vs. main coverage limits (on insurance/warranty docs, distinguish supplemental sub-limits from the primary limit — don't confuse a $550 rider with dwelling coverage)

Quote-worthy clauses should be summarized in the user's interest, with a plain statement of what they mean in practice.

## Step 4 — Produce the ask-list

End with the specific questions to put to each vendor that force the gaps into the open ("Is the X that Vendor C priced separately addressed in your bid? If not, why not?"). These questions are often more valuable than the recommendation itself.

## Judgment rules

- Suspiciously cheap gets scrutiny, not praise. Suspiciously expensive gets decomposed, not dismissed.
- If a vendor's extra line item implies a condition others didn't mention, treat it as a fact-finding lead, not noise.
- Where a decision hinges on the user's finances, insurance, or legal exposure (file a claim vs. pay out of pocket, timing around policy renewal), give the factors and the math framework but don't make the call for them — and note when a licensed pro (agent, lawyer) can answer precisely what you can only estimate.
- Web-search when useful: known defect patterns for the product/model, typical price ranges for the work, vendor reputation.

## Output format

Chat prose, tight. Lead with the single most important non-obvious finding. Then scope diff, contract flags, ask-list. No summary table of things the user already knows; no "here's a breakdown of each quote" recaps.
