# Workflow Phase 1: Research Hunch to Product Hypothesis

## Purpose

Convert a raw research insight into a structured, testable product hypothesis with an initial set of tagged assumptions.

## Entry Criteria

- Researcher has an idea, paper, prototype, or observation they want to explore commercially
- No prior project state exists (fresh start)

## Exit Criteria

- North Star hypothesis is defined
- 1-3 JTBD statements are articulated
- Initial assumption list is created and tagged to DVF pillars
- Idea One-Pager is complete
- Project record is created in data store

## Steps

### 1. Hunch Capture

**Agent**: Orchestrator (initial intake)

The researcher describes their idea in natural language. The system captures:
- Problem statement draft
- Who it might help (roles, contexts)
- Why now (timing, enablers)

**Output**: Draft Idea One-Pager (`templates/idea_one_pager.md`)

### 2. Five Whys Deep-Dive

**Agent**: Desirability Agent

Stress-test the core belief chain by asking "why" iteratively:
- Why does this problem exist?
- Why hasn't it been solved?
- Why would someone switch to this?
- Why now and not before?
- Why this approach vs alternatives?

**Output**: Refined problem statement, surfaced hidden assumptions

### 3. JTBD Articulation

**Agent**: Desirability Agent

Convert the hunch into structured Jobs-to-be-Done:
- "When [situation], I want [motivation], so I can [outcome]."
- Identify functional, emotional, and social dimensions
- Map current solutions being "hired" for this job

**Output**: 1-3 JTBD statements

### 4. Assumption Extraction

**Agent**: Assumption Engine

From the hypothesis and JTBD statements, extract discrete assumptions:
- Tag each to desirability, viability, or feasibility
- Rate initial impact and uncertainty
- Identify "why it matters" for each

**Output**: Initial assumption list (5-10 assumptions)

### 5. Define Stage Gate

**Agent**: Orchestrator

Compile outputs into the project record:
- North Star hypothesis (one sentence: "We believe [user] will [action] because [insight]")
- JTBD statements
- Assumption list with pillar tags
- Initial DVF scores (all start at 0 with confidence 0)

**Output**: Project JSON created, Idea One-Pager finalized

## State Transitions

```
[Hunch Capture] → [5 Whys] → [JTBD] → [Assumptions] → [Stage Gate]
                                                              │
                                                              ▼
                                                    Phase 2: Risk Roadmap
```

## Common Failure Modes

- **Too broad**: Hypothesis covers multiple jobs - narrow to one
- **Solution-first**: Describing tech before the problem - redirect to problem
- **No "why now"**: If there's no timing catalyst, the urgency may be weak
- **All feasibility**: Researcher only lists tech risks - probe for desirability and viability
