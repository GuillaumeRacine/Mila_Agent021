# Workflow Phase 3: Run Experiments

## Purpose

Execute pre-registered experiments, capture data systematically, and update project scorecards with results.

## Entry Criteria

- Phase 2 complete: Experiment cards are pre-registered
- Each experiment has defined success / fail / ambiguous criteria
- Test vehicles are built or ready to build

## Exit Criteria

- At least one experiment is complete
- Results are captured as artifacts
- Assumption status is updated
- Pillar scores are updated (pending human confirmation)
- Synthesis Agent has reviewed evidence quality

## Steps

### 1. Build Test Vehicles

**Agent**: Relevant specialist (Desirability / Viability / Feasibility)

For each approved experiment:
- Build the minimum test vehicle specified in the card
- Track build tasks to completion
- Verify the artifact is ready for use

**Output**: Built artifacts (mocks, prototypes, scripts, etc.)

### 2. Execute Experiments

**Agent**: Orchestrator (task management)

- Create tasks and reminders for execution
- Track progress: recruiting, scheduling, building
- Provide quick-capture prompts for data logging
- Flag when timeline is exceeded

**Output**: Ongoing experiment management

### 3. Capture Data

**Agent**: Orchestrator + researcher

During and after experiment execution:
- Log responses, quotes, observations as artifacts
- Tag artifacts to the experiment and assumption
- Apply privacy rules (redact PII if needed)
- Store in project's data directory

**Output**: Evidence artifacts linked to experiments

### 4. Analyze Results

**Agent**: Synthesis Agent

For each completed experiment:
- Compare results against pre-registered criteria
- Determine outcome: success / fail / ambiguous
- Rate confidence in the outcome
- Summarize key findings

**Output**: Experiment result summary

### 5. Update Scorecards

**Agent**: Synthesis Agent

Based on results:
- Propose pillar score deltas (not absolute values)
- Update assumption status
- Note evidence quality level
- Flag contradictions or weak evidence

**Output**: Score update recommendations (human confirms)

## State Transitions

```
[Build] → [Execute] → [Capture] → [Analyze] → [Update Scores]
                                                       │
                                                       ▼
                                            Phase 4: Decision Checkpoint
```

## Data Capture Best Practices

- Log raw observations before interpretations
- Record exact quotes (don't paraphrase in initial capture)
- Note context: who, when, where, how recruited
- Separate what happened from what it means
- Flag surprising or contradictory observations immediately
