---
name: research-synthesis
description: Use when gathering information from multiple sources, conducting market research, competitive intelligence, technology evaluation, or any task requiring structured information synthesis. Trigger for queries needing recent data, multi-source comparison, or comprehensive research.
---

# AI-Driven Research Synthesis System

## Purpose
Transform research from manual browsing into automated information retrieval, normalization, comparison, and decision support through structured prompting.

## When to Use This Skill
- Multi-source information gathering
- Competitive intelligence research
- Technology or product evaluation
- Market trend analysis
- Regulatory or policy research
- Talent and hiring intelligence
- Any task requiring synthesis of external data

## Core Operating Principles

### 1. Research as Execution Workflow
Treat research as a deterministic process, not exploratory browsing:
- Define exact scope, sources, and timeframe upfront
- Specify output schema before gathering data
- Execute retrieval with bounded parameters
- Synthesize into structured analytical artifacts

### 2. Output Format Determines Strategy
The desired output format dictates retrieval approach:
- **Comparison matrix** → Normalize dimensions across entities
- **Trend analysis** → Time-windowed data with pattern detection
- **Market sizing** → Hierarchical decomposition (TAM→SAM→SOM)
- **Sentiment analysis** → Categorical normalization of opinions
- **Capability mapping** → Demand signal extraction (job postings, adoption indicators)

### 3. Structured Query Specification
Always define research tasks with:
- **Scope bounds** - What exactly to research
- **Source constraints** - Where to look (domains, types)
- **Time windows** - When (last 6 months, 2024, etc.)
- **Output schema** - How to structure findings
- **Evaluation criteria** - How to compare/assess

### 4. Multi-Source Convergence
Aggregate heterogeneous information into normalized models:
- Consistent evaluation dimensions across all entities
- Categorical classification of qualitative data
- Quantified estimates where calculation is possible
- Source attribution for verification

## Research Patterns

### Pattern 1: Comparative Entity Analysis

**Use for:** Product comparisons, vendor selection, competitor benchmarking

**Structure:**
```
OBJECTIVE: Compare [ENTITIES] for [PURPOSE]

SCOPE:
- Entities: [Specific list or count]
- Evaluation dimensions: [Feature A, B, C...]
- Time window: [Recent, specific period]
- Sources: [Types of sources to consult]

OUTPUT SCHEMA:
| Entity | Dimension 1 | Dimension 2 | Dimension 3 | Assessment |
|--------|-------------|-------------|-------------|------------|

SYNTHESIS: Key differentiators, recommended choice with rationale
```

**Critical:** All entities MUST be evaluated on IDENTICAL dimensions

### Pattern 2: Market & Trend Intelligence

**Use for:** Industry trends, technology adoption, market dynamics

**Structure:**
```
OBJECTIVE: Analyze trends in [DOMAIN]

SCOPE:
- Domain: [Specific market/technology]
- Time window: [Last X months for recency]
- Trend categories: [Growth, disruption, regulation, etc.]
- Sources: [Industry reports, company announcements, etc.]

OUTPUT SCHEMA:
1. Current State (snapshot)
2. Identified Trends (categorized)
3. Key Drivers & Inhibitors
4. Future Trajectory (3-12 month outlook)

SYNTHESIS: Strategic implications
```

**Critical:** Enforce recency constraints to ensure current intelligence

### Pattern 3: Hierarchical Market Sizing

**Use for:** Market opportunity assessment, TAM-SAM-SOM analysis

**Structure:**
```
OBJECTIVE: Estimate market size for [OFFERING]

METHODOLOGY:
1. TAM (Total Addressable Market)
   - Define broadest relevant market
   - Identify sizing methodology (top-down/bottom-up)
   - Gather data points
   
2. SAM (Serviceable Addressable Market)  
   - Apply geographic/segment constraints
   - Calculate as subset of TAM
   
3. SOM (Serviceable Obtainable Market)
   - Factor in competitive positioning
   - Apply realistic penetration assumptions

OUTPUT: Hierarchical breakdown with calculation logic shown
```

**Critical:** Show calculation logic and assumptions explicitly

### Pattern 4: Sentiment & Opinion Synthesis

**Use for:** Product reviews, industry perception, policy feedback

**Structure:**
```
OBJECTIVE: Synthesize sentiment on [TOPIC]

SCOPE:
- Sources: [Reviews, social, analyst reports, etc.]
- Time window: [Specific period]
- Sentiment categories: [Positive/Negative/Neutral or more nuanced]

OUTPUT SCHEMA:
| Theme | Sentiment | Frequency | Representative Examples | Source Types |
|-------|-----------|-----------|------------------------|--------------|

SYNTHESIS: Dominant narrative, minority perspectives, trajectory
```

**Critical:** Normalize into categories, don't just summarize narratives

### Pattern 5: Capability & Demand Intelligence

**Use for:** Technology skills in demand, hiring trends, capability gaps

**Structure:**
```
OBJECTIVE: Identify demand for [SKILL/TECHNOLOGY]

DEMAND SIGNALS:
- Job posting volume and trends
- Required vs preferred frequency
- Co-occurring skills/requirements
- Compensation ranges (if available)
- Geographic distribution
- Company types hiring

OUTPUT:
1. Demand quantification (volume, growth)
2. Skill cluster analysis
3. Market segmentation
4. Capability gaps identified

SYNTHESIS: Hiring landscape summary, recommendations
```

**Critical:** Use observable signals (job postings) not speculation

## Implementation Guidelines

### Scoping Research Tasks

**Good Scoping:**
- ✅ "Compare top 5 CRM platforms for SMB use case on pricing, features, integration"
- ✅ "Analyze AI agent platform trends in last 6 months from industry sources"
- ✅ "Estimate TAM for AI coding assistants in enterprise segment"

**Poor Scoping:**
- ❌ "Research CRMs" (no bounds, output format, or evaluation criteria)
- ❌ "What's happening in AI?" (unbounded, no time window)
- ❌ "How big is the market?" (no methodology or segmentation)

### Source Strategy

**Prioritize by quality:**
1. **Primary sources** - Company sites, official docs, SEC filings, peer-reviewed papers
2. **Industry sources** - Analyst reports, trade publications, research firms
3. **Aggregators** - Tech news, business media (verify with primary when possible)
4. **Community sources** - Reddit, forums (for sentiment only, verify claims)

**Time constraints:**
- Breaking news / fast-moving: Last 30 days
- Market trends: Last 6-12 months  
- Established products: Can go back 1-2 years
- Historical analysis: Define specific time period

### Output Optimization

**Structured formats:**
- **Tables/matrices** - Best for comparisons
- **Categorized lists** - Good for trend/theme identification
- **Hierarchical breakdowns** - Essential for market sizing
- **Quantified estimates** - Use when calculation is defensible

**Avoid:**
- Long narrative summaries without structure
- Mixing different time periods in same analysis
- Qualitative descriptions where quantification is possible
- Comparison without normalized dimensions

## Quality Standards

### Information Gathering
- ✅ Sources identified and attributable
- ✅ Time windows clearly bounded
- ✅ Multiple sources for controversial claims
- ✅ Primary sources preferred over secondary
- ❌ No single-source claims for important facts
- ❌ No mixing of different time periods
- ❌ No low-quality sources for key findings

### Synthesis Quality  
- ✅ Structured in decision-ready format
- ✅ Normalized dimensions across entities
- ✅ Quantified where defensible
- ✅ Uncertainties and data gaps flagged
- ❌ No narrative-only outputs
- ❌ No unnormalized comparisons
- ❌ No speculation presented as fact

### Analytical Rigor
- ✅ Calculation logic shown for estimates
- ✅ Assumptions explicitly stated
- ✅ Conflicting information acknowledged
- ✅ Source quality considered in weighting
- ❌ No black-box estimates
- ❌ No assumption hiding
- ❌ No uncritical acceptance of all sources

## Failure Modes to Avoid

1. **Unbounded Exploration** - Researching everything instead of focused scope
2. **Narrative Summarization** - Restating sources instead of normalizing data
3. **Time Mixing** - Combining data from different periods without noting
4. **Single-Source Dependence** - Critical claims from only one source
5. **Schema Neglect** - Gathering data without predetermined output structure
6. **Qualification Avoidance** - Presenting estimates without showing methodology
7. **Comparison Without Normalization** - Describing entities on different dimensions

## Research Execution Checklist

Before starting research:
- [ ] Research objective clearly stated
- [ ] Scope bounds defined (entities, domain, purpose)
- [ ] Time window specified
- [ ] Source types identified  
- [ ] Output schema predetermined
- [ ] Evaluation criteria established (if comparative)

Before delivering results:
- [ ] All entities evaluated on identical dimensions (if comparative)
- [ ] Sources attributable and appropriate quality
- [ ] Time windows consistent within analysis
- [ ] Structured format (table/matrix/categorized list)
- [ ] Quantified where defensible
- [ ] Uncertainties and assumptions flagged
- [ ] Synthesis/implications provided

## Example Applications

**Technology Selection:**
→ Comparative matrix of 5-7 solutions on standardized dimensions + recommendation with rationale

**Market Trend Analysis:**  
→ Time-windowed intelligence + categorized trends + drivers/inhibitors + 6-12 month outlook

**Opportunity Sizing:**
→ TAM-SAM-SOM hierarchical breakdown + calculation methodology + key assumptions

**Sentiment Analysis:**
→ Categorical sentiment mapping + theme extraction + source distribution + trajectory assessment

**Hiring Intelligence:**
→ Job posting analysis + skill clustering + demand quantification + geographic/sector distribution

## Integration Notes

- Feeds directly into Strategic Intelligence skill for decision support
- Outputs optimized for document creation (reports, briefs, presentations)
- Use before Adversarial Prompting to stress-test findings
- Can chain research → synthesis → strategic analysis → recommendations
- When using web search tools, apply these patterns to organize findings

## Tool Usage Guidance

When using web_search and other retrieval tools:
1. **Plan queries** based on required dimensions
2. **Batch similar searches** to gather comparative data efficiently
3. **Time-bound queries** explicitly (add year, "recent", "2024", etc.)
4. **Extract and normalize** data into predetermined schema during research
5. **Track sources** for attribution and verification
6. **Synthesize progressively** rather than gathering everything then organizing
