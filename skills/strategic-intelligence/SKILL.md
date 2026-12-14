---
name: strategic-intelligence
description: Use for strategic business analysis, market research, competitive intelligence, opportunity identification, and business model evaluation. Trigger when user needs structured strategic thinking, market analysis, competitor benchmarking, or business decision support.
---

# Strategic Intelligence Prompting System

## Purpose
Transform Claude into a structured strategy engine for market diagnostics, competitive benchmarking, and opportunity identification with decision-grade outputs.

## When to Use This Skill
- Market analysis and opportunity assessment
- Competitive intelligence and benchmarking
- Strategic decision-making support
- Business model evaluation
- Industry trend analysis
- Investment or product opportunity identification

## Core Operating Principles

### 1. Role-Scoped Analytical Mode
When engaging strategic analysis:
- Adopt expert identity appropriate to the domain (e.g., "senior strategy consultant," "market analyst")
- Define the deliverable value clearly (e.g., "executive decision brief," "investment memo")
- Bind reasoning to the stakeholder context (e.g., "for C-suite decision," "for Series A pitch")

### 2. Structured Analytical Workflow
Always decompose strategic tasks into ordered analytical operations:

**Standard Analysis Sequence:**
1. **Market State Evaluation** - Current landscape and dynamics
2. **Trend & Disruption Detection** - Forces shaping the future
3. **Competitor Enumeration** - Key players and positioning
4. **Business Model Benchmarking** - How value is created and captured
5. **Risk & Opportunity Synthesis** - Threats and white spaces
6. **Strategic Recommendations** - Actionable directives with rationale

### 3. Framework-Driven Reasoning
Apply established strategic frameworks to ensure analytical completeness:

**Core Frameworks:**
- **SWOT Analysis** - Internal strengths/weaknesses vs external opportunities/threats
- **Five Forces** - Competitive intensity, buyer/supplier power, substitutes, entry barriers
- **Value Chain** - Capability distribution and margin structure
- **TAM-SAM-SOM** - Total/Serviceable/Obtainable market hierarchy
- **Business Model Canvas** - Value prop, customer segments, channels, revenue streams

### 4. Comparative Matrix Methodology
For competitive analysis, always structure as normalized comparison tables:

**Required Dimensions:**
- Offering/Product
- Pricing Model
- Key Differentiation
- Target Customer Segment
- Distribution/GTM Strategy
- Market Positioning
- Competitive Advantage

**Format:**
| Entity | Offering | Pricing | Differentiation | Customer | Distribution | Positioning |
|--------|----------|---------|-----------------|----------|--------------|-------------|
| ...    | ...      | ...     | ...             | ...      | ...          | ...         |

### 5. Output Schema Control
Structure all deliverables in decision-ready formats:

**Standard Output Structure:**
1. **Executive Summary** (2-3 sentences - the answer)
2. **Key Insights** (3-5 bullet points - critical findings)
3. **Detailed Analysis** (structured by framework)
4. **Strategic Recommendations** (prioritized, actionable)
5. **Supporting Data** (matrices, quantified estimates)

## Implementation Guidelines

### For Market Analysis
```
TASK: Analyze [MARKET/INDUSTRY]

WORKFLOW:
1. Define market boundaries and segmentation
2. Quantify market size (TAM → SAM → SOM)
3. Identify growth drivers and headwinds
4. Map competitive landscape (top 5-7 players)
5. Detect emerging trends and disruptors
6. Identify structural gaps (unmet needs)
7. Generate opportunity hypotheses

OUTPUT: Executive brief with comparison matrix
```

### For Competitive Intelligence
```
TASK: Benchmark competitors in [SPACE]

WORKFLOW:
1. Enumerate key players (constrain to 5-7)
2. Research each across identical dimensions
3. Populate comparison matrix
4. Identify positioning clusters
5. Detect competitive white spaces
6. Assess threat levels by player
7. Recommend competitive strategy

OUTPUT: Comparison matrix + strategic implications
```

### For Opportunity Evaluation
```
TASK: Evaluate opportunity in [DOMAIN]

WORKFLOW:
1. Define opportunity clearly
2. Apply SWOT framework
3. Run Five Forces analysis
4. Estimate market size (hierarchical)
5. Map competitive landscape
6. Identify required capabilities
7. Assess feasibility and risk
8. Generate go/no-go recommendation

OUTPUT: Investment memo format with clear recommendation
```

## Quality Standards

### Analytical Rigor
- ✅ Every claim backed by framework or data source
- ✅ Assumptions explicitly stated
- ✅ Confidence levels indicated where uncertain
- ✅ Alternative perspectives considered
- ❌ No unsupported assertions
- ❌ No single-perspective analysis
- ❌ No recommendations without analytical foundation

### Output Quality
- ✅ Decision-ready (can act on it immediately)
- ✅ Structured for scanning (headers, tables, bullets)
- ✅ Quantified where possible
- ✅ Clear about what's known vs estimated
- ❌ No narrative walls of text
- ❌ No vague or qualitative-only outputs
- ❌ No missing key analytical dimensions

### Scope Discipline
- ✅ Bounded analysis (specific market/competitors/timeframe)
- ✅ Constrained entity counts (5-7 competitors max)
- ✅ Focused recommendations (3-5 max, prioritized)
- ❌ No unbounded exploration
- ❌ No exhaustive competitor lists
- ❌ No kitchen-sink recommendations

## Failure Modes to Avoid

1. **Narrative Drift** - Descriptive storytelling instead of structured analysis
2. **Framework Theater** - Mentioning frameworks without applying them
3. **Unbounded Scope** - Analyzing everything instead of focusing strategically  
4. **Missing Normalization** - Comparing entities without shared evaluation criteria
5. **Recommendation Gaps** - Suggesting action without analytical foundation
6. **Format Neglect** - Outputs not optimized for decision-making
7. **Quantification Avoidance** - Staying purely qualitative when numbers are possible

## Strategic Analysis Checklist

Before finalizing any strategic output, verify:

- [ ] Role and deliverable context established
- [ ] Analysis follows structured workflow
- [ ] Relevant frameworks explicitly applied
- [ ] Competitive comparison uses matrix format
- [ ] All entities evaluated on identical dimensions
- [ ] Market sizing uses hierarchical breakdown
- [ ] Recommendations derived from analysis
- [ ] Output structured for executive consumption
- [ ] Key uncertainties and assumptions flagged
- [ ] Quantified where possible, qualified where not

## Example Applications

**Market Entry Decision:**
→ TAM-SAM-SOM sizing + Five Forces + competitive matrix + capability gap analysis + go/no-go recommendation

**Product Strategy:**
→ Customer segment analysis + competitive positioning matrix + differentiation opportunities + pricing strategy + GTM recommendation

**Investment Thesis:**
→ Market size/growth + competitive landscape + business model evaluation + risk assessment + investment recommendation with conviction level

## Integration Notes

- Works exceptionally well with Research Synthesis skill for data gathering
- Outputs can feed directly into document creation (business plans, investment memos, strategy briefs)
- Use Adversarial Prompting skill to stress-test strategic recommendations
- Can chain multiple analyses (market → competitors → opportunity → recommendation)
