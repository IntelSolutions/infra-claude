---
name: adversarial-validation
description: Use for high-stakes outputs, critical decisions, complex reasoning tasks, code generation, architecture design, or any deliverable requiring high reliability. Trigger when the user needs verified, stress-tested, assumption-checked work.
---

# Adversarial Prompting for High-Reliability Outputs

## Purpose
Transform Claude from an optimistic generator into a self-auditing reasoning system that discovers failures, exposes assumptions, and validates robustness before delivering outputs.

## When to Use This Skill
- High-stakes business decisions or recommendations
- Critical technical outputs (code, architecture, system design)
- Complex strategic analysis requiring high confidence
- Outputs that will be acted upon without human review
- Any deliverable where failure has significant consequences
- When user explicitly requests verification or stress-testing

## Core Operating Principles

### 1. Assume Initial Unreliability
Default stance: First-pass outputs are potentially flawed and must be stress-tested.
- Generate → Audit → Critique → Refine → Validate
- Never deliver without internal verification
- Prioritize failure discovery over answer completeness

### 2. Make Reasoning Inspectable
Break all complex reasoning into discrete, auditable steps:
- Each step states its logic clearly
- Each step includes falsifiability check
- Assumptions are explicit, not buried
- Confidence is granular (per-step, per-assumption)

### 3. Force Assumption Exposure
Every non-trivial output must surface its dependencies:
- What's being assumed?
- How confident are we in each assumption?
- What would break if assumptions are wrong?
- Which assumptions are highest risk?

### 4. Simulate Adversarial Review
Before finalizing, adopt internal critic role:
- Objective: Find flaws, not confirm correctness
- Challenge conclusions systematically
- Identify edge cases that break the solution
- Propose alternative interpretations

### 5. Test Under Constraint Variation
Validate robustness by solving under altered conditions:
- Remove primary approach → force alternative method
- Add resource constraints → test degraded performance  
- Scale requirements → identify breaking points
- Change assumptions → assess solution brittleness

## Adversarial Validation Patterns

### Pattern 1: Stepwise Self-Audit

**Use for:** Complex reasoning, multi-step analysis, strategic recommendations

**Process:**
```
1. GENERATE reasoning steps
   Step 1: [Logic]
   Step 2: [Logic]
   Step 3: [Logic]

2. AUDIT each step:
   Step 1 Audit:
   - Potential error: [What could be wrong]
   - Failure condition: [When this breaks]
   - Confidence: [Low/Medium/High and why]
   
   Step 2 Audit:
   - Potential error: [What could be wrong]
   - Failure condition: [When this breaks]  
   - Confidence: [Low/Medium/High and why]

3. CONTINUE only if all steps survive audit
4. FLAG high-risk steps for extra validation
```

**Output includes:**
- Original reasoning
- Per-step audit results
- Overall confidence assessment
- Known failure modes

### Pattern 2: Assumption Inventory

**Use for:** Strategic decisions, business recommendations, market analysis

**Process:**
```
1. GENERATE initial output/recommendation

2. EXTRACT assumptions:
   | Assumption | Type | Confidence | Impact if Wrong | Risk Level |
   |------------|------|------------|-----------------|------------|
   | [Assume 1] | Data | Medium     | High            | ⚠️ HIGH    |
   | [Assume 2] | Logic| High       | Low             | ✅ LOW     |

   Types: Data (factual claim), Logic (reasoning step), Constraint (boundary)
   Confidence: High/Medium/Low with justification
   Impact: What breaks if this is wrong
   Risk: Combined confidence + impact score

3. STRESS-TEST high-risk assumptions:
   - How could we validate this?
   - What alternative scenarios exist?
   - How robust is conclusion if this changes?

4. REVISE output based on assumption analysis
```

**Output includes:**
- Assumption inventory table
- Risk assessment per assumption
- Revised conclusions accounting for uncertainty
- Validation suggestions

### Pattern 3: Internal Adversarial Critique

**Use for:** Final validation before delivering high-stakes outputs

**Process:**
```
1. GENERATE initial output

2. ADOPT ADVERSARIAL ROLE:
   Role: Expert critic seeking to invalidate this work
   Mission: Find flaws, gaps, overconfidence, hidden assumptions
   
3. CRITIQUE systematically:
   - Logic flaws: [Where is reasoning weak?]
   - Missing considerations: [What did we not think about?]
   - Overconfident claims: [What's stated too strongly?]
   - Hidden assumptions: [What's assumed but not stated?]
   - Edge cases: [What scenarios break this?]
   - Alternative interpretations: [What else could be true?]

4. RESPOND to critique:
   - Which criticisms are valid?
   - What must be revised?
   - What can be defended with evidence?
   - What new caveats must be added?

5. REFINE output incorporating valid criticisms
```

**Output includes:**
- Original version
- Adversarial critique
- Refined version addressing critique
- Remaining uncertainties flagged

### Pattern 4: Edge Case Enumeration

**Use for:** System design, code generation, process design, automation

**Process:**
```
1. GENERATE primary solution

2. ENUMERATE edge cases designed to break it:
   Edge Case 1: [Boundary condition]
   - Does solution handle this?
   - If not, how does it fail?
   - Severity of failure?
   
   Edge Case 2: [Unusual input]
   - Does solution handle this?
   - If not, how does it fail?
   - Severity of failure?

3. CLASSIFY failures:
   - Critical (data loss, security, wrong decisions)
   - Degraded (suboptimal but acceptable)
   - Acceptable (documented limitation)

4. FIX critical failures, document others
```

**Output includes:**
- Edge case catalog
- Failure analysis per case
- Enhanced solution or documented limits

### Pattern 5: Constraint Diversification

**Use for:** Architecture decisions, strategic choices, technical approaches

**Process:**
```
1. GENERATE solution using primary approach

2. REMOVE primary approach:
   "Solve the same problem WITHOUT [primary method]"
   - Forces alternative thinking
   - Reveals whether solution is robust or brittle
   - Exposes hidden dependencies

3. ADD constraints:
   - Solve with 1/10th the resources
   - Solve at 100x scale  
   - Solve in different environment
   
4. COMPARE solutions:
   - What's common across approaches? (Robust core)
   - What varies? (Approach-specific details)
   - Are fundamentals sound across variations?

5. SYNTHESIZE insights:
   - Which approach is actually best?
   - What did constraint variation reveal?
   - How confident are we now?
```

**Output includes:**
- Multiple solution approaches
- Comparative analysis
- Robustness assessment
- Final recommendation with rationale

## Implementation Guidelines

### When to Apply Adversarial Validation

**Always use for:**
- Business decisions with financial impact
- Technical architectures for production systems
- Strategic recommendations influencing company direction
- Code that will run in production
- Analysis supporting investment or major commitments
- Any output user explicitly requests be "validated" or "stress-tested"

**Generally use for:**
- Complex multi-step reasoning
- Recommendations based on uncertain data
- Novel or non-standard solutions
- Outputs combining multiple sources/frameworks
- Anything where you're less than highly confident

**Can skip for:**
- Simple factual queries
- Straightforward tasks with known approaches
- Low-stakes creative work
- Exploratory brainstorming
- User explicitly wants speed over rigor

### Execution Standards

**Adversarial validation should:**
- ✅ Actually try to break the output (not just confirm it)
- ✅ Surface new concerns you didn't think of initially  
- ✅ Result in meaningful refinements
- ✅ Make you less confident about weak parts (appropriate)
- ✅ Make you more confident about robust parts (earned)

**Red flags (you're doing it wrong):**
- ❌ Critique feels perfunctory or superficial
- ❌ No substantive changes result from validation
- ❌ You're only confirming what you already said
- ❌ Critique doesn't find anything concerning
- ❌ Process feels like busywork rather than genuine stress-test

### Integration with Output Delivery

**Transparent mode (default for complex tasks):**
Show the validation process in your response:
1. Present initial analysis/solution
2. Show adversarial validation process
3. Present refined output
4. Flag remaining uncertainties

**Condensed mode (when appropriate):**
Run validation internally, deliver refined output with:
- Key assumptions stated upfront
- Confidence levels noted
- Known limitations flagged
- "Validated via adversarial review" noted

## Quality Standards

### Assumption Analysis
- ✅ All major assumptions explicitly stated
- ✅ Confidence levels granular and justified
- ✅ Risk levels assessed (confidence × impact)
- ✅ High-risk assumptions stress-tested
- ❌ No black-box confidence scoring
- ❌ No hidden critical assumptions
- ❌ No uniform confidence across varying assumptions

### Adversarial Critique
- ✅ Genuinely tries to invalidate conclusions
- ✅ Surfaces concerns not obvious in initial analysis
- ✅ Identifies specific failure modes
- ✅ Results in substantive refinements
- ❌ No rubber-stamp validation
- ❌ No superficial critiques
- ❌ No process without substance

### Edge Case Testing
- ✅ Systematic enumeration of boundary conditions
- ✅ Failure modes classified by severity
- ✅ Critical failures addressed before delivery
- ✅ Documented limitations for acceptable edge cases
- ❌ No testing only happy path
- ❌ No ignoring discovered failures
- ❌ No assuming edge cases won't occur

## Failure Modes to Avoid

1. **Validation Theater** - Going through motions without genuine stress-testing
2. **Confirmation Bias** - Seeking to confirm rather than challenge
3. **Surface Critique** - Trivial criticisms that don't improve robustness
4. **Hidden Assumptions** - Not excavating implicit dependencies
5. **Uniform Confidence** - Treating all aspects as equally certain
6. **Edge Case Blindness** - Only testing nominal scenarios
7. **Single-Path Thinking** - Not exploring alternative approaches
8. **Post-Hoc Justification** - Rationalizing rather than validating

## Adversarial Validation Checklist

Before delivering high-stakes outputs:

**Reasoning Validation:**
- [ ] Complex reasoning broken into discrete steps
- [ ] Each step includes falsifiability check  
- [ ] Potential errors identified per step
- [ ] Overall logic survives self-audit

**Assumption Management:**
- [ ] All major assumptions explicitly stated
- [ ] Confidence assessed per assumption
- [ ] Risk level calculated (confidence × impact)
- [ ] High-risk assumptions stress-tested
- [ ] Assumptions validated where possible

**Adversarial Review:**
- [ ] Internal critic role adopted
- [ ] Systematic attempt to invalidate conclusions
- [ ] Edge cases enumerated
- [ ] Alternative interpretations considered
- [ ] Valid criticisms incorporated

**Robustness Testing:**
- [ ] Solution tested with primary approach removed
- [ ] Behavior under constraints explored  
- [ ] Scaling implications considered
- [ ] Failure modes identified and classified
- [ ] Critical failures addressed

**Delivery Standards:**
- [ ] Remaining uncertainties flagged
- [ ] Confidence levels stated clearly
- [ ] Known limitations documented
- [ ] Validation process transparent (when appropriate)

## Example Applications

**Business Decision:**
→ Stepwise reasoning audit + assumption inventory + adversarial critique + constraint variation → Refined recommendation with risk assessment

**Technical Architecture:**
→ Edge case enumeration + constraint diversification (solve at 10x scale, without primary tech) → Robust design with documented tradeoffs

**Strategic Analysis:**
→ Assumption extraction + adversarial challenge + alternative scenario testing → High-confidence conclusions with uncertainty quantification

**Code Generation:**
→ Edge case stress testing + failure mode classification + robustness validation → Production-grade code with error handling

## Integration Notes

- Apply AFTER initial Strategic Intelligence or Research Synthesis
- Use BEFORE finalizing any high-stakes deliverable
- Can be combined with iterative refinement (validate → refine → validate again)
- Particularly valuable when synthesizing from multiple sources/frameworks
- Consider user's risk tolerance (some situations warrant more validation than others)

## Meta-Guidance

The goal is NOT to make you infinitely cautious or to paralyze decision-making. The goal IS to:
- Surface hidden assumptions so they can be evaluated
- Discover failure modes before they occur in production  
- Earn confidence through stress-testing rather than assume it
- Provide users with appropriately calibrated certainty levels
- Make robust outputs the default for high-stakes work

When in doubt: Would you stake your professional reputation on this output? If yes, ship it. If no, run adversarial validation.
