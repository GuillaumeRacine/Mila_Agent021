# Workflow Phase 4: Decision Checkpoint

## Purpose

Force a structured human decision after each experiment. Prevent drift, ensure accountability, and maintain a traceable decision log.

## Entry Criteria

- At least one experiment is complete with results analyzed
- Synthesis Agent has produced evidence summary
- Pillar scores have been updated

## Exit Criteria

- Human has made an explicit decision (persevere / pivot / pause / kill)
- Rationale is documented
- Decision is logged in the project record
- Next assumption to test is identified (if continuing)

## Steps

### 1. Prepare Evidence Summary

**Agent**: Synthesis Agent

Compile for the decision maker:
- What was tested and what happened
- Evidence quality assessment
- Current DVF scorecards with confidence
- What remains unknown (untested assumptions)
- Contradictory signals (if any)

**Output**: Evidence brief for checkpoint

### 2. Generate Recommendation

**Agent**: Orchestrator

Based on evidence summary:
- Recommend: persevere / pivot / pause / kill
- Explain the weakest pillar and why
- Identify the top remaining risk
- Present the recommendation with confidence level

**Recommendation heuristics**:
- All pillars trending up with evidence: **persevere**
- One pillar rejected with possible alternatives: **pivot**
- Evidence inconclusive, need more data: **pause** (or redesign experiment)
- Core assumption rejected, no pivot path: **kill**

**Output**: Structured recommendation

### 3. Human Decision

**Agent**: None (human action required)

The researcher must:
- Review the evidence summary and recommendation
- Choose: persevere / pivot / pause / kill
- Write a rationale (required, cannot be blank)
- Optionally note scope changes or new insights

**Output**: Completed Decision Checkpoint (`templates/decision_checkpoint.md`)

### 4. Log and Route

**Agent**: Orchestrator

After human decision:
- Create Decision record in project
- Update project state based on decision
- If persevere: route to Phase 2 (next risk) or Phase 5 (threshold check)
- If pivot: return to Phase 1 with modified hypothesis
- If pause: set reminder for re-evaluation
- If kill: archive project with learnings

**Output**: Updated project state, routing to next phase

## State Transitions

```
[Evidence Summary] → [Recommendation] → [Human Decision] → [Log & Route]
                                                                  │
                                              ┌───────────────────┼──────────────┐
                                              ▼                   ▼              ▼
                                        Phase 2/5          Phase 1 (pivot)   Archive (kill)
                                        (persevere)
```

## Decision Discipline Rules

1. **No skipping** - Every completed experiment triggers a checkpoint
2. **No autopilot** - Agent recommends but human decides
3. **Rationale required** - "Because I feel like it" is not enough
4. **Traceable** - Decision links to specific evidence and assumptions
5. **Reversible framing** - "Pause" exists to avoid premature kills when evidence is weak
