# Workflow Phase 2: Risk Roadmap

## Purpose

Prioritize assumptions by risk, select the most critical ones, and design pre-registered experiments to test them.

## Entry Criteria

- Phase 1 complete: North Star hypothesis defined, assumption list created
- At least 3 assumptions tagged to DVF pillars

## Exit Criteria

- Risk matrix is built and sorted by priority
- Top 1-3 assumptions are selected for testing
- Pre-registered experiment cards are created for each
- Each experiment has defined success / fail / ambiguous criteria

## Steps

### 1. Build Risk Matrix

**Agent**: Assumption Engine

For each assumption:
- Rate impact (1-5): How damaging if wrong?
- Rate uncertainty (1-5): How little evidence do we have?
- Calculate priority: impact x uncertainty
- Sort descending by priority

**Output**: Completed Risk Matrix (`templates/risk_matrix.md`)

### 2. Select Top Risks

**Agent**: Orchestrator

From the ranked matrix:
- Select top 1-3 assumptions to test first
- Consider: Can we test multiple with one experiment?
- Consider: Are there dependencies (must test A before B)?
- Communicate selection to researcher for confirmation

**Output**: Prioritized test queue

### 3. Design Experiments

**Agent**: Assumption Engine + relevant specialist

For each selected assumption:
- Choose experiment type (interview, prototype, landing page, etc.)
- Define the minimum test vehicle
- Write the protocol (method, sample, timeline)
- Pre-register success / fail / ambiguous criteria
- Plan data capture

**Output**: Experiment Cards (`templates/experiment_card.md`) - one per assumption

### 4. Validate Experiment Quality

**Agent**: Assumption Engine (self-check)

Before approving experiments:
- Is the test vehicle sufficient to produce a meaningful signal?
- Are success criteria specific enough to judge?
- Is the sample size realistic and meaningful?
- Does the experiment actually test the stated assumption?
- Are criteria defined before execution (not retrofitted)?

**Output**: Approved experiment specs or revision requests

## State Transitions

```
[Risk Matrix] → [Select Top Risks] → [Design Experiments] → [Validate]
                                                                  │
                                                                  ▼
                                                       Phase 3: Run Experiments
```

## Orchestrator Decisions

- If all risks are low: consider whether the project is too safe (obvious) or actually de-risked
- If risks are balanced across pillars: test desirability first (hardest to fake)
- If one pillar dominates: focus there but don't ignore others entirely
- Default experiment order: desirability > viability > feasibility (unless a feasibility risk is binary/fatal)
