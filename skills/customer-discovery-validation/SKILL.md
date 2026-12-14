---
name: customer-discovery-validation
description: Use when validating whether a problem is real through structured customer conversations. ALWAYS trigger this skill when user mentions validating ideas, testing hypotheses, customer interviews, talking to users, Mom Test, customer discovery, early adopters, problem validation, or asks whether they should build something. Also trigger for questions about interview design, pain assessment, or determining if customers will pay. This is ESSENTIAL before building any product—if the user is considering building something, they should validate the problem first using this skill.
---

# Customer Discovery & Validation Framework

## Purpose
Transform vague problem hypotheses into validated customer insights through structured discovery conversations that reveal truth without leading the witness.

## When to Use This Skill
- Validating whether a problem is real before building anything
- Designing customer discovery interviews
- Identifying early adopter segments
- Assessing pain intensity (vitamin vs painkiller)
- Testing willingness to pay
- Detecting false positives in problem validation
- Learning what customers actually do (vs what they say they do)

## Core Operating Principles

### 1. The Mom Test Standard
Never ask questions that allow people to lie to you to make you feel good.

**Bad questions (everyone lies):**
- "Would you use this product?"
- "Do you think this is a good idea?"
- "Would you pay for this?"
- "How much would you pay?"

**Good questions (reveal truth):**
- "Tell me about the last time you experienced [problem]"
- "What did you do when that happened?"
- "How much did that cost you (time/money/frustration)?"
- "What are you currently using to solve this?"
- "How much do you spend on [current solution]?"

**The test:** Could you ask this question to your mom and get an honest, useful answer?

### 2. Discovery Question Hierarchy

**Tier 1: Past Behavior (Most Reliable)**
- What they've actually done in the past
- Money they've actually spent
- Time they've actually invested
- Solutions they've actually tried

**Tier 2: Current State (Reliable)**
- What they're doing right now
- Current pain points they're experiencing
- Tools/solutions they're currently using
- Current spending on the problem area

**Tier 3: Future Hypotheticals (Unreliable)**
- What they think they would do
- What they say they would pay
- Features they claim they would use
- Problems they think they might have

**Priority:** Spend 80% of conversation in Tier 1-2, skip Tier 3 entirely.

### 3. Early Adopter Profiling

Not all customers are created equal. Find the people who:

**Have the problem most acutely:**
- Experience it frequently (daily/weekly, not monthly)
- Feel genuine pain when it occurs
- Are actively seeking solutions
- Have budget/authority to solve it

**Are accessible to you:**
- You can reach them personally
- They're in communities you can access
- They'll talk to strangers about this problem
- You can validate product with them directly

**Will tolerate imperfection:**
- Technical enough to handle rough edges
- Desperate enough to try new solutions
- Willing to give feedback
- Understand they're early adopters

**Profile format:**
```
EARLY ADOPTER PROFILE:
- Who: [Specific person, not demographic]
- Problem frequency: [Daily/Weekly - must be frequent]
- Current solution: [Specific tool/behavior they use now]
- Pain intensity: [What it costs them when problem occurs]
- Budget authority: [Can they actually pay]
- Accessibility: [Where you can find them]
- Tolerance: [Why they'll try your MVP]
```

### 4. Vitamin vs Painkiller Diagnostic

**Painkiller Signals (Build This):**
- Problem happens frequently (daily/weekly)
- User experiences acute pain when it occurs
- They're actively spending time/money on solutions
- They've cobbled together workarounds
- They'll talk about the problem without prompting
- They ask when they can use your solution

**Vitamin Signals (Tread Carefully):**
- Problem happens rarely (monthly/quarterly)
- Pain is mild or theoretical
- They're not currently spending on solutions
- They haven't tried to solve it themselves
- You have to convince them it's a problem
- They're "interested" but not desperate

**Decision framework:**
- If 4+ painkiller signals → Validated problem, proceed
- If 3+ vitamin signals → Problem validation failed, pivot
- If mixed signals → Need more conversations, inconclusive

### 5. Validation Criteria Design

Define specific, behavioral evidence that proves problem is real:

**Weak validation criteria:**
- "5 people say they like the idea"
- "Survey shows 70% interested"
- "People think it would be useful"

**Strong validation criteria:**
- "5 people describe the same specific pain unprompted"
- "3 people are currently paying for inadequate solutions"
- "User has tried to build this themselves"
- "Person asks for beta access during discovery call"
- "Customer offers to pay before product exists"

**Criteria should be:**
- Behavioral (what they do, not what they say)
- Specific (concrete actions, not vague interest)
- Unprompted (they reveal it, you don't suggest it)
- Costly (time/money/effort invested)

## Discovery Interview Methodology

### Pre-Interview Preparation

**1. Define Problem Hypothesis**
```
HYPOTHESIS FORMAT:
[Specific person] experiences [specific pain] when [specific situation]
which costs them [specific cost] and they currently [specific behavior]

Example:
"Solo founders experience decision paralysis when choosing which 
feature to build next, which costs them 5-10 hours per week of 
wasted development time, and they currently use gut feeling or ask 
friends for advice"
```

**2. Identify Interview Targets**
- Where does your early adopter spend time online/offline?
- What communities, forums, groups are they in?
- Who in your network can introduce you?
- What events do they attend?

**3. Prepare Question Bank**
Use the five discovery question types below.

### Five Discovery Question Types

**Type 1: Context Questions (Start Here)**
Goal: Understand their world without mentioning your idea

- "Tell me about your role/day/workflow"
- "Walk me through how you [relevant process]"
- "What does a typical [day/week/project] look like?"

**Type 2: Problem Exploration (Core of Interview)**
Goal: Discover if they experience the problem without suggesting it

- "Tell me about the last time you [situation where problem occurs]"
- "What was frustrating about that?"
- "What did you do when that happened?"
- "How often does this come up?"
- "What does it cost you when this happens?" (time/money/opportunity)

**Type 3: Current Solution Analysis**
Goal: Understand what they do now, what they spend

- "What are you currently using to handle this?"
- "How did you find that solution?"
- "What do you like/dislike about it?"
- "How much does it cost you?" (money/time/complexity)
- "What have you tried before this?"

**Type 4: Validation Signals**
Goal: Detect genuine pain vs polite interest

- "Have you tried to solve this yourself?" (DIY attempts = strong signal)
- "How much time have you spent looking for solutions?"
- "What would have to be true for you to switch from [current solution]?"
- "Who else has this problem?" (Can they introduce you?)

**Type 5: Access Questions (End Here)**
Goal: Get introductions to more early adopters

- "Who else do you know who struggles with this?"
- "What communities/groups discuss this problem?"
- "Would you be willing to introduce me to [specific person]?"

### Interview Execution Protocol

**Opening (5 minutes):**
- "I'm researching [problem space], not selling anything"
- "I want to learn about how you currently [relevant activity]"
- "This should take 20-30 minutes"
- "Can I record this for my notes?" (builds trust, shows seriousness)

**Discovery (20 minutes):**
- Follow question progression above
- Ask follow-up "why" and "how" questions
- Let them talk 80% of the time
- Take detailed notes on specific behaviors and costs
- Note exact phrases they use (use their language later)

**Validation Probe (3 minutes):**
- Only if problem validated: "I'm exploring building something for this"
- Describe the problem, not your solution
- Watch their reaction (excited? meh? confused?)
- If excited: "Would you be willing to try an early version?"

**Closing (2 minutes):**
- Ask for 2-3 more people to talk to
- Thank them for time
- No commitment to anything

### Post-Interview Analysis

**Immediate Capture (Within 1 hour):**
```
INTERVIEW DEBRIEF:
Person: [Name, role, context]
Problem frequency: [How often they experience it]
Current solution: [What they use now, what it costs]
Pain intensity: [Quotes showing pain level]
Painkiller signals: [List any signals detected]
Vitamin signals: [List any signals detected]
Validation evidence: [Behavioral proof problem is real]
Key quotes: [Exact language they used]
Introductions: [Who they can connect you to]
Confidence: [Does this validate or invalidate hypothesis?]
```

**Pattern Detection (After 5-7 interviews):**
- Do multiple people describe the same pain unprompted?
- Are current solutions consistent across interviews?
- Do people use similar language to describe the problem?
- Is pain intensity consistent or variable?
- Are painkiller signals appearing repeatedly?

## Validation Decision Framework

### After 5-7 Discovery Interviews

**PROCEED if 4+ of these are true:**
- [ ] 5+ people describe same specific pain without prompting
- [ ] Problem occurs weekly or more frequently for most people
- [ ] 3+ people are currently spending time/money on inadequate solutions
- [ ] Multiple people have tried to solve it themselves (DIY attempts)
- [ ] People ask when they can use your solution during interview
- [ ] Consistent language/framing across interviews
- [ ] Early adopters are accessible and willing to test

**PIVOT if 3+ of these are true:**
- [ ] Problem is vague or inconsistent across interviews
- [ ] People seem "interested" but aren't actively seeking solutions
- [ ] No one is currently spending on related solutions
- [ ] Problem happens rarely (monthly or less)
- [ ] You have to convince people it's a problem
- [ ] Mostly getting polite feedback, not desperate pain
- [ ] Can't identify accessible early adopters

**CONTINUE RESEARCH if:**
- Mixed signals, need more interviews to see patterns
- Problem is real but early adopter segment is unclear
- Pain exists but current solution analysis incomplete

## Quality Standards

### Interview Quality
- ✅ 80%+ of talk time is customer speaking, not you
- ✅ Questions are open-ended, never yes/no
- ✅ Focus on past behavior and current state
- ✅ Specific stories and examples, not generalizations
- ✅ Detailed notes on exact language used
- ❌ No leading questions that suggest your solution
- ❌ No hypothetical futures ("would you use...")
- ❌ No pitching your idea during discovery
- ❌ No asking opinions instead of behaviors

### Validation Rigor
- ✅ Evidence is behavioral (what they do)
- ✅ Multiple independent conversations show same pattern
- ✅ Early adopter profile is specific person, not demographic
- ✅ Pain intensity assessed with concrete costs
- ✅ Current solutions documented with spending levels
- ❌ No relying on single conversation
- ❌ No accepting "interest" as validation
- ❌ No confirmation bias (looking only for positive signals)
- ❌ No vague problem statements

### Signal Detection
- ✅ Painkiller signals cataloged per interview
- ✅ Vitamin signals flagged as red flags
- ✅ DIY attempts treated as strong validation
- ✅ Actual spending documented (not willingness to pay)
- ❌ No ignoring vitamin signals
- ❌ No accepting hypothetical commitments
- ❌ No mistaking politeness for pain

## Failure Modes to Avoid

1. **Pitch Mode** - Selling your idea instead of discovering truth
   - Symptom: You're talking more than listening
   - Fix: Ask more questions, talk less

2. **Confirmation Bias** - Only hearing what validates your hypothesis
   - Symptom: All interviews seem positive
   - Fix: Actively look for disconfirming evidence

3. **Leading the Witness** - Asking questions that suggest the answer
   - Symptom: Everyone agrees the problem exists
   - Fix: Let them describe problems without your framing

4. **Demographic Fallacy** - Early adopter is "small business owners"
   - Symptom: Can't find specific people to talk to
   - Fix: Profile a specific person with name/role/context

5. **Hypothetical Trap** - Asking what they would do
   - Symptom: Getting opinions instead of facts
   - Fix: Only ask about past behavior and current state

6. **Vitamin Rationalization** - Convincing yourself mild interest is validation
   - Symptom: People are "interested" but not desperate
   - Fix: Apply painkiller diagnostic rigorously

7. **Sample Size Delusion** - Deciding based on 1-2 conversations
   - Symptom: Pivoting after single interview
   - Fix: Complete minimum 5-7 interviews before deciding

8. **Access Blindness** - Validating problem with inaccessible customers
   - Symptom: Can't figure out how to reach more people like this
   - Fix: Accessibility is part of early adopter profile

## Customer Discovery Checklist

Before starting interviews:
- [ ] Problem hypothesis stated specifically
- [ ] Early adopter profile drafted (specific person)
- [ ] 5-7 interview targets identified
- [ ] Question bank prepared (no leading questions)
- [ ] Validation criteria defined (behavioral, specific)
- [ ] Painkiller vs vitamin diagnostic ready

During interview:
- [ ] Recording/note-taking setup confirmed
- [ ] Customer talking 80%+ of the time
- [ ] Focus on past behavior, not hypotheticals
- [ ] Specific stories and examples captured
- [ ] Exact language/phrases documented
- [ ] Pain intensity probed with cost questions
- [ ] Current solution spending documented
- [ ] Asked for 2-3 more introductions

After each interview:
- [ ] Debrief completed within 1 hour
- [ ] Painkiller/vitamin signals cataloged
- [ ] Validation evidence noted
- [ ] Confidence level assessed
- [ ] Pattern tracking updated

After 5-7 interviews:
- [ ] Pattern analysis completed
- [ ] Painkiller vs vitamin verdict reached
- [ ] Proceed/pivot/continue decision made
- [ ] Early adopter profile refined
- [ ] Validation criteria met or not met

## Example Applications

**SaaS Tool Validation:**
→ Define hypothesis → Interview 7 target users → Document current solutions and spending → Assess pain frequency → Catalog painkiller signals → Decide proceed/pivot

**Consumer Product Validation:**
→ Profile early adopter → Find in communities → Interview about current behavior → Probe DIY attempts → Test willingness to try prototype → Map accessible customer base

**B2B Service Validation:**
→ Identify decision makers → Schedule discovery calls → Explore current process costs → Document failed solutions → Assess budget authority → Validate business case

**Platform/Marketplace Validation:**
→ Interview both sides → Validate dual pain points → Test current matching behavior → Assess network effects potential → Validate both supply and demand independently

## Integration Notes

- Run BEFORE strategic-intelligence market analysis (validate problem exists first)
- Use WITH research-synthesis to gather background on customer segments
- Feed INTO adversarial-validation to stress-test problem validation
- Precedes early-traction execution (validate before acquiring)
- Outputs inform product-development MVP scope

## Anti-Patterns in Practice

**Wrong: Survey-Based Validation**
"Sent survey to 100 people, 70% said they'd use it"
→ Hypothetical responses, no behavioral evidence, no painkiller signals

**Right: Interview-Based Validation**
"Interviewed 7 people, 5 described same pain unprompted, 3 are currently paying for inadequate solutions, 2 tried to build it themselves"
→ Behavioral evidence, consistent pain, actual spending, DIY attempts

**Wrong: Friend/Family Validation**
"Showed it to 10 friends, everyone loved it"
→ Confirmation bias, people being polite, no real early adopters

**Right: Stranger Validation**
"Cold-messaged 20 strangers in relevant Slack groups, got 7 interviews, 4 asked for beta access during call"
→ Unbiased feedback, genuine interest, behavioral signals

**Wrong: Single Conversation Pivot**
"One person said they wouldn't use it, abandoning idea"
→ Sample size too small, overreaction

**Right: Pattern-Based Decision**
"After 7 interviews, only 1 showed painkiller signals, 5 showed vitamin signals, pivoting to different problem"
→ Sufficient data, pattern detection, rigorous decision

## Success Metrics

**You've successfully validated a problem when:**
1. 5+ independent conversations reveal same specific pain
2. Problem occurs frequently (weekly or more)
3. 3+ people currently spending time/money on solutions
4. Multiple painkiller signals across interviews
5. Early adopters are accessible and willing to test
6. You can describe the problem in customer's exact language
7. People ask when they can use your solution

**You've successfully invalidated a problem when:**
1. Pain is inconsistent across conversations
2. No one is currently spending on solutions
3. Vitamin signals dominate painkiller signals
4. Problem happens rarely
5. You're convincing people it's a problem
6. Early adopters are theoretical, not accessible
7. After 7 interviews, still unclear if problem is real

The goal is NOT to validate your hypothesis. The goal is to discover truth fast so you don't waste months building something nobody wants.
