# Workflow Phase 5: Iterate to PMF

## Purpose

Continue the discovery loop until the project is either de-risked enough to invest further or killed. Manage the overall arc from initial hypothesis to "ready to scale."

## Entry Criteria

- At least one full cycle (Phases 1-4) is complete
- Decision was "persevere" (with possible scope adjustments)

## Exit Criteria (one of)

- **Scale**: All DVF thresholds met with sufficient confidence
- **Kill**: Core assumption rejected, no viable pivot path
- **Pivot**: Return to Phase 1 with new hypothesis

## Threshold Check

Scale is permitted when:

| Pillar | Score Threshold | Confidence Threshold |
|--------|:--------------:|:-------------------:|
| Desirability | >= [program-set] | >= [program-set] |
| Viability | >= [program-set] | >= [program-set] |
| Feasibility | >= [program-set] | >= [program-set] |

> Thresholds are configured per Mila program. Defaults can be set in project config.

**Important**: PMF is never guaranteed. Meeting thresholds means "de-risked enough to invest further," not "success is certain."

## Iteration Loop

### 1. Re-assess Risk Matrix

**Agent**: Assumption Engine

After each checkpoint:
- Update assumption statuses based on new evidence
- Recalculate risk priorities
- Surface new assumptions discovered during testing
- Remove or downgrade resolved assumptions

### 2. Select Next Risk

**Agent**: Orchestrator

- Identify the new top-priority assumption
- Check: is it in the weakest pillar? (it should be)
- Route to the appropriate specialist agent
- Design next experiment

### 3. Execute and Evaluate

Return to Phase 2 → Phase 3 → Phase 4 cycle.

### 4. Track Convergence

**Agent**: Synthesis Agent

Monitor project health signals:
- Are scores converging upward? (healthy)
- Are scores flat despite experiments? (stalled - redesign experiments)
- Are scores diverging? (contradictory evidence - investigate)
- Is evidence confidence growing? (progress)

**Warning signs**:
- 3+ experiments with no score movement: experiments may not be testing the right things
- High scores but low confidence: feels good but evidence is weak
- Confidence growing but scores low: well-validated bad news (consider pivot/kill)

## Convergence Patterns

```
Healthy:        ████████░░  Score rising, confidence rising
Stalled:        ████░░░░░░  Score flat, experiments not moving needle
False positive: ████████░░  Score high, confidence low (weak evidence)
Time to pivot:  ██░░░░░░░░  Score low, confidence high (validated problem)
```

## When to Recommend Scale

The Orchestrator recommends moving to scale when:
1. All three pillar scores meet program thresholds
2. All three confidence levels meet program thresholds
3. Top remaining risks are manageable (not existential)
4. There's a clear next step (pilot customer, MVP scope, funding ask)

The human still makes the final call.

## When to Recommend Kill

The Orchestrator recommends killing when:
1. A core assumption is rejected with high confidence
2. No viable pivot path exists
3. Multiple pivots have failed to find traction
4. The researcher's conviction has dropped (check in)

Killing is not failure - it's learning. Archive the project with full decision history for future reference.

## Project Archive (on kill or complete)

When a project ends:
- Preserve all experiment cards, decisions, and artifacts
- Write a "lessons learned" summary
- Tag with domain and framework tags for future searchability
- Store in `data/archive/{project_id}/`
