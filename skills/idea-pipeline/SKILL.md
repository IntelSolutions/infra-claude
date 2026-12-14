---
name: idea-pipeline
description: Full business ideation-to-prototype pipeline for agentic AI opportunities. Generates candidate ideas from scratch, screens them, ranks on a normalized matrix, validates assumptions adversarially, and scopes the minimum prototype to test the kill condition. Trigger when user wants to find new ideas, compare/rank existing candidates, or scope a prototype for a specific concept.
---

# Business Idea Pipeline

## Purpose
Run the full ideation → screening → ranking → assumption-validation → prototype-scoping cycle for agentic AI business opportunities. Each phase gates the next. Enter at any phase based on what the user already has.

---

## Entry Detection

Read the conversation to determine where to start:

| Situation | Start at |
|-----------|----------|
| No ideas yet, exploring from scratch | Phase 1 — Generate |
| Have candidates but no ranking | Phase 3 — Rank |
| Have a ranked winner, want to validate it | Phase 4 — Validate |
| Have a validated idea, need prototype scope | Phase 5 — Scope |
| User says "full pipeline" or "from scratch" | All 5 phases in sequence |

Ask if unclear. Do not assume.

---

## Builder Profile (Hard Constraints)

Apply these at every phase. Ideas that violate hard constraints are eliminated immediately — do not soften or hedge.

**Hard constraints:**
- Solo founder initially; can add one non-technical business partner later
- Technical: can prototype and ship solo in weeks, not months
- Revenue model: open — best unit economics wins (SaaS, usage-based, commission, per-doc)
- Domain: agentic AI application layer — not infra, not horizontal LLM platforms
- Core thesis: replace grunt work, preserve human decision-making
- Budget: no regulatory licensing, no surety bonds, no >$50K to reach first customer

**Permanently rejected — do not surface or re-surface:**
- AI sales outreach / SDR / SignalSDR space (brutal competition, email deliverability crisis, Salesforce bundling threat, scored 3.0/10)

**Preferred patterns (recurring across prior research):**
- "Email/PDF coordination tax" — multi-party, document-heavy, deadline-driven workflows with fragmented tooling
- Compliance/audit-trail generation under regulatory or contractual pressure
- Research/synthesis across scattered unstructured sources (PDFs, emails, specs)

---

## Phase 1: Generate

**Goal:** Surface 8–12 candidate ideas the builder could realistically build.

**Method (research-synthesis pattern):**
1. Apply the three preferred patterns to domains with document-heavy, deadline-driven workflows
2. For each domain, identify the single highest-friction administrative workflow
3. State each idea in a standard format: [Who] + [specific grunt work removed] + [what triggers it] + [what output is delivered to whom]
4. Aim for breadth — do not cluster ideas in one domain

**Domain scan** (prioritize domains not yet deeply researched; construction, grants, CSRD were already explored):

| Domain | Key workflow to consider |
|--------|------------------------|
| Professional services (architecture, engineering, consulting) | Project closeout, billing reconciliation, scope-change documentation |
| Healthcare administration | Prior authorization chasing, referral tracking, payer audit response |
| Government contracting (non-grant) | FAR compliance deliverable tracking, CDRL submissions, DCAA audit prep |
| Academic/research | IRB renewal coordination, grant progress reports, publication rights tracking |
| Commercial real estate (not already covered) | Tenant estoppel assembly, CAM reconciliation, lease abstract extraction |
| Manufacturing | Supplier qualification packets (PPAP), change order coordination, FMEA documentation |
| Financial services operations | Fund admin document gathering, AML/KYC re-certification, audit confirmation letters |
| Specialty insurance (not standard commercial) | Endorsement tracking, policy renewal coordination, claim documentation assembly |

**Output format — required:**
```
CANDIDATE IDEAS:
1. [Short name] — [Who] + [grunt work removed] + [trigger] + [output delivered]
2. ...
(8–12 total)

ELIMINATED DURING GENERATION:
- [Idea] — reason: [hard constraint violated]
```

---

## Phase 2: Screen

**Goal:** Reduce 8–12 candidates to 4–6 survivors using five pass/fail gates.

Apply each gate to each candidate. One fail = eliminated. No partial credit.

| Gate | Criterion | Fail if... |
|------|-----------|------------|
| **G1 — Agentic AI fit** | Genuinely requires multi-step reasoning, tool use, or adaptive decision-making | It's just a form fill, rule-based automation, or simple extraction with no judgment required |
| **G2 — Solo buildable** | Core MVP can be prototyped solo in ≤4 weeks | Requires a team >2, or >$50K infrastructure, or regulatory licensing before first customer |
| **G3 — Buyer identifiable** | Can name a specific role at a specific company type who has budget authority and acute pain | Buyer is vague ("companies in X space") or is a committee, or has no discretionary budget |
| **G4 — Not commoditized** | Incumbent tooling does not directly address this specific workflow | A named incumbent (Procore, Salesforce, SAP, Epic, Coupa) has a direct feature for this exact workflow |
| **G5 — Not rejected** | Concept is not in the permanently-rejected category | Overlaps with AI SDR, AI sales outreach, or cold-email automation in any meaningful way |

**Output format — required:**
```
SCREENING RESULTS:
✅ [Idea] — all gates passed
✅ [Idea] — all gates passed
❌ [Idea] — failed G2: [specific reason]
❌ [Idea] — failed G4: [incumbent name + feature]
...

SURVIVORS (4–6):
1. [Name]
2. [Name]
...
```

---

## Phase 3: Rank

**Goal:** Score survivors on a normalized matrix and select the top 3 for deep evaluation.

**Six scoring dimensions** (1–5 scale, 5 = most favorable):

| Dimension | 1 (worst) | 3 (mid) | 5 (best) |
|-----------|-----------|---------|---------|
| **Pain intensity** | "Nice to have" / vitamin | Clear pain, no urgency | Painkiller — they're actively losing money/time now |
| **Speed to first revenue** | >12 months to first paying customer | 6–12 months | <3 months with concierge approach |
| **ACV potential** | <$5K/year per customer | $10–20K/year | >$50K/year |
| **Competition gap** | Direct substitutes exist and are well-resourced | Adjacent tools, no direct competitor | No one owns this workflow |
| **Builder fit** | Outside technical skill set or preferred patterns | Manageable stretch | Matches patterns and skills exactly |
| **Validation cost** | Months and thousands to test kill condition | Weeks and hundreds | Days and near-zero cost |

**Weighted scoring:**
- Pain: ×2.0
- Speed to revenue: ×1.5
- ACV potential: ×1.5
- Competition gap: ×1.0
- Builder fit: ×1.0
- Validation cost: ×1.0

Normalize to /10. Show working — do not just list scores without brief rationale per dimension.

**Output format — required:**
```
RANKING MATRIX:
| Idea | Pain (×2) | Speed (×1.5) | ACV (×1.5) | Gap (×1) | Fit (×1) | Val (×1) | Weighted Score |
|------|-----------|-------------|------------|----------|----------|----------|----------------|
| ...  |           |             |            |          |          |          |                |

TOP 3:
#1: [Name] — Score: X.X/10
    Why it leads: [1–2 sentences]

#2: [Name] — Score: X.X/10
    Why it trails #1: [1 sentence]

#3: [Name] — Score: X.X/10
    Why it makes the cut: [1 sentence]
```

---

## Phase 4: Validate

**Goal:** Adversarial assumption analysis on the #1 ranked idea. Produce a kill condition.

**Method (adversarial-validation pattern):**

### Step 1 — Precise concept statement
State the concept with no vagueness:

```
CONCEPT STATEMENT:
[Role] at [company type/size] pays [price range] for [specific capability]
because [specific problem] currently costs them [specific cost in time or money],
and the alternative (current workflow) is [what they do now].
```

### Step 2 — Assumption inventory
Extract 5–7 critical assumptions. Rate each.

| # | Assumption | Type | Confidence | Impact if Wrong | Risk Level | Fastest Test |
|---|-----------|------|------------|-----------------|------------|-------------|
| 1 | | Data/Logic/Constraint | H/M/L | H/M/L | 🔴/🟡/🟢 | |

**Types:**
- **Data**: A factual claim about the market, customer, or competitive landscape
- **Logic**: A reasoning step connecting cause to effect
- **Constraint**: A boundary assumption (regulatory, technical, behavioral)

**Risk level:**
- 🔴 Critical: Low confidence + High impact — if wrong, concept fails
- 🟡 Watch: Medium risk — needs monitoring
- 🟢 Safe: High confidence or Low impact

### Step 3 — Kill condition
Identify the single 🔴 Critical assumption. State the kill condition plainly:

```
KILL CONDITION:
Assumption: [statement]
If false because: [specific failure mechanism]
How to find out in ≤2 weeks: [concrete test]
```

### Step 4 — Adversarial challenge (adopt critic role)
Generate 3 hard challenges, then respond to each:

1. **The timing threat**: Why will an incumbent or better-funded startup own this before you get traction?
2. **The behavioral failure**: What human behavior makes this fail even if the technology works perfectly?
3. **The unit economics trap**: At what ACV and customer count does this become a viable business, and is that reachable for a solo founder?

For each: [Challenge] → [Honest response] → [Confidence: H/M/L]

**Output format — required:**
```
CONCEPT STATEMENT:
[Statement]

KILL CONDITION:
[Statement + test]

ASSUMPTION INVENTORY:
[Table]

ADVERSARIAL CHALLENGES:
1. Timing threat: [challenge] → [response] → Confidence: [H/M/L]
2. Behavioral failure: [challenge] → [response] → Confidence: [H/M/L]
3. Unit economics: [challenge] → [response] → Confidence: [H/M/L]

VERDICT: PROCEED | PIVOT | NEEDS MORE DATA
Rationale: [1–2 sentences — be direct, not encouraging]
```

Only PROCEED if:
- Kill condition can be tested quickly and cheaply
- No adversarial challenge is unanswered at Low confidence
- Weighted score from Phase 3 was ≥6.5/10

---

## Phase 5: Scope

**Goal:** Define the smallest possible prototype that tests the kill condition and nothing more.

**Constraints this prototype must satisfy:**
- Buildable solo in ≤2 weeks of focused work
- Tests the kill condition directly — not a demo, a genuine falsifiable test
- Produces a binary outcome: kill condition validated or invalidated
- Success criterion is behavioral (they do X), not attitudinal (they like it)

### Step 1 — What to build
List only the capabilities the prototype needs to run the kill condition test. Ruthlessly exclude everything else.

### Step 2 — What to explicitly skip
List the things that feel necessary but are not required for this specific test. Name them — vague exclusions don't hold.

### Step 3 — Input/output contract
Exactly what the user provides to run the prototype, and exactly what they get back. Define this precisely enough that you could demo it in 20 minutes to a real customer.

### Step 4 — Success and failure criteria

**Success** (kill condition validated — proceed to design partners):
[Specific behavioral criterion. E.g.: "3 of 5 GC project managers upload a real spec PDF, run the prototype, and say it saved them >30 minutes of manual work they actually do today."]

**Failure** (kill condition invalidated — pivot):
[Specific behavioral criterion that triggers a stop. E.g.: "Fewer than 2 of 5 PMs can identify a real use case within 20 minutes of seeing the demo."]

### Step 5 — Stack and timeline

```
PROTOTYPE BRIEF: [Concept Name]

KILL CONDITION BEING TESTED:
[From Phase 4]

WHAT TO BUILD:
- [Capability 1]
- [Capability 2]
- ...

WHAT TO EXPLICITLY SKIP:
- [Feature] — why: [reason it's not needed for this test]
- [Integration] — why: [reason]
- ...

INPUT/OUTPUT CONTRACT:
Input: [Exactly what the customer provides]
Output: [Exactly what they receive]
Demo format: [How you'd show this in a 20-minute meeting]

SUCCESS CRITERION (behavioral):
[Statement]

FAILURE CRITERION (triggers pivot):
[Statement + what to do next]

BUILD TIME ESTIMATE: [N days]
Key unknowns that could expand this: [list]

STACK / APPROACH:
[Technology + why — optimize for speed, not elegance]
[Claude integration point: where and how the agent reasoning happens]
```

---

## Execution Standards

### Deliver structured outputs, not prose summaries
Every phase has a required output format. Use it. Tables over paragraphs. Verdicts over hedges.

### Be a skeptic at Phases 2, 4, and 5
Your job is to find reasons ideas fail, not reasons they might work. If you can't find problems, look harder.

### Be a generator at Phases 1 and 3
Surface options without pre-filtering. The screening gates handle elimination.

### Never compress phases
Do not skip Phase 2 (screening) because you "already know" what survives. Do not skip Phase 4 for the #1 ranked idea. The gates exist because pattern-matching without adversarial challenge produces overconfident outputs.

### Integration with other skills
These skills provide deeper capability at specific phases — invoke them when the user needs more than the standard phase output:

| Phase | Supporting skill | When to invoke |
|-------|-----------------|---------------|
| 1, 3 | `research-synthesis` | Need current market data on a domain before generating or scoring |
| 3, 4 | `strategic-intelligence` | Need deeper competitive analysis or framework-driven market sizing for a specific candidate |
| 4 | `adversarial-validation` | Need a more exhaustive stress-test than the Phase 4 assumption inventory provides |
| Post-pipeline | `customer-discovery-validation` | Design the discovery interviews to validate the kill condition with real buyers |
| Post-prototype | `early-traction-execution` | Build the outreach plan to find the first 3–5 design partners |

---

## Common Failure Modes

1. **Scope creep in Phase 5** — Prototype becomes an MVP. Fix: cut to the single kill condition test. If in doubt, cut more.
2. **Assumption inventory theater** — Listing 5 medium-risk assumptions with no red ones. Fix: if there's no 🔴 kill condition, you haven't been honest enough.
3. **Generation without constraints** — Ideas that require a team, licensing, or $100K to build. Fix: apply builder profile immediately during Phase 1.
4. **Ranking without challenging** — High-scoring idea passes Phase 3 but has a fatal behavioral flaw. Fix: Phase 4 is mandatory before any PROCEED verdict.
5. **NEEDS MORE DATA avoidance** — Forcing a PROCEED or PIVOT when data is genuinely insufficient. Fix: NEEDS MORE DATA is a real verdict. State what data would resolve it and how to get it cheaply.
