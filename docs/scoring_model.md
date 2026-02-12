# Scoring Model

## Overview

Every project tracks three pillar scores (Desirability, Viability, Feasibility), each with a score (0-100) and confidence level (0-1).

- **Score** reflects the current direction of evidence (not certainty)
- **Confidence** reflects evidence quality and sample strength

Agents propose score changes. Humans confirm.

## Pillar Definitions

### Desirability (Do people want this?)

Measures evidence that real users have the problem and would adopt the proposed solution.

**Strong signals** (score increases):
- Repeated "pull" signals from potential users
- Commitment behaviors: signup, pre-order, time investment
- Switching intent: would stop using current solution
- Frequency: the job occurs often enough to matter
- Emotional resonance: users describe the problem with intensity

**Weak signals** (score stays flat or decreases):
- "That's interesting" without commitment
- Only the researcher thinks it's a problem
- Users have the problem but don't seek solutions (low urgency)
- Existing solutions are "good enough"

### Viability (Can this be a business?)

Measures evidence that someone will pay, a business model works, and the economics are sustainable.

**Strong signals** (score increases):
- Buyer identified (not just user)
- Budget exists and is accessible
- Plausible pricing with willingness-to-pay evidence
- Viable channel to reach customers
- Competition leaves room for differentiation

**Weak signals** (score stays flat or decreases):
- User interest but no buyer identified
- "I'd pay for that" without commitment
- No clear pricing reference points
- Channel requires massive upfront investment
- Market too small or too competitive

### Feasibility (Can we build this?)

Measures evidence that the technical solution is achievable within realistic constraints.

**Strong signals** (score increases):
- Spike prototype works at acceptable performance
- Required data is accessible and sufficient
- Integration with existing systems is tractable
- Team has (or can acquire) required skills
- Compute and infrastructure costs are manageable

**Weak signals** (score stays flat or decreases):
- Lab results don't transfer to production conditions
- Data access is blocked or insufficient
- Integration complexity is high
- Critical skill gaps with no hiring path
- Regulatory blockers with unclear timelines

## Confidence Scale

| Level | Value | Meaning |
|-------|:-----:|---------|
| None | 0.0 | No evidence at all |
| Anecdotal | 0.1-0.2 | 1-2 data points |
| Weak | 0.2-0.4 | Small sample, indirect evidence |
| Moderate | 0.4-0.6 | Multiple consistent signals |
| Strong | 0.6-0.8 | Pattern confirmed across methods |
| Validated | 0.8-1.0 | Repeated confirmation, high sample |

## Score Update Rules

1. **Agents propose deltas**, not absolute values
   - "+10 to Desirability (4/5 interview subjects showed switching intent)"
   - "-5 to Feasibility (spike prototype latency 3x over threshold)"

2. **Confidence always accompanies score**
   - A +20 with confidence 0.2 means "promising but early"
   - A +5 with confidence 0.8 means "small but reliable"

3. **Human confirms all changes**
   - Agent explains the basis
   - Human can accept, modify, or reject

4. **Scores start at 0 with confidence 0**
   - No assumption of viability, desirability, or feasibility
   - Everything must be earned through evidence

## Example Score Progression

```
Phase 1 (hypothesis):     D: 0 (0.0)  V: 0 (0.0)  F: 0 (0.0)
After 5 interviews:       D: 35 (0.3) V: 0 (0.0)  F: 0 (0.0)
After pricing test:       D: 35 (0.3) V: 25 (0.2) F: 0 (0.0)
After spike prototype:    D: 35 (0.3) V: 25 (0.2) F: 50 (0.5)
After 10 more interviews: D: 55 (0.5) V: 30 (0.3) F: 50 (0.5)
After LOI signed:         D: 55 (0.5) V: 60 (0.6) F: 50 (0.5)
```

## Program Thresholds (configure per Mila program)

Default suggestions (adjust based on program needs):

| Pillar | Minimum Score | Minimum Confidence |
|--------|:------------:|:-----------------:|
| Desirability | 60 | 0.5 |
| Viability | 50 | 0.4 |
| Feasibility | 60 | 0.5 |

Meeting all thresholds = "de-risked enough to invest further" (not "PMF achieved").
