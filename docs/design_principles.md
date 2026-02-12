# Design Principles

These are non-negotiable constraints that govern how the system behaves. Every feature, agent behavior, and workflow step must be consistent with these principles.

## 1. Risk-First, Evidence-Seeking Loop

Every step in the system exists to reduce the largest uncertainty fastest. The system prioritizes assumptions by risk (impact x uncertainty) and always tests the riskiest one first.

**Implication**: The Orchestrator never lets a researcher work on low-priority assumptions while high-priority ones remain untested.

## 2. Frameworks Are Tools, Not Religion

The system suggests the right framework at the right time (JTBD for desirability, Lean Canvas for viability, spike prototypes for feasibility). But frameworks are servants, not masters. If a researcher has a better approach, the system accommodates it.

**Implication**: No framework is mandatory. The Orchestrator limits active frameworks to the minimum needed for the current risk.

## 3. Minimal Test Vehicle

Every assumption has a smallest artifact that can produce a meaningful signal. The system always pushes toward the minimum viable experiment - not the most thorough one.

**Implication**: If a landing page can test demand, don't build a prototype. If 5 interviews can validate a pain point, don't survey 500.

## 4. Pre-Registered Criteria

Before running any test, success, failure, and ambiguous outcomes are defined. This prevents moving goalposts after seeing results.

**Implication**: The Orchestrator blocks experiment execution until criteria are specified. Criteria cannot be modified after data collection begins.

## 5. Decision Discipline Without Rigidity

The system uses "recommendations + confidence" rather than hard kill rules. It requires an explicit human decision and rationale after each test, but it never forces a specific outcome.

**Implication**: The agent recommends; the human decides. Every decision requires written rationale.

## 6. Seamless Embedding

The companion lives in the researcher's existing workflow with minimal friction. It should feel like a helpful co-pilot, not another tool to learn.

**Implication**: Start with CLI/Claude Code integration. Future: Slack bot for quick capture, web dashboard for scorecards. Never force tool-switching mid-flow.

## 7. Traceable Reasoning

Every recommendation links back to specific assumptions, evidence, and criteria. No black-box decisions.

**Implication**: All outputs reference their inputs. Score changes cite experiments. Decisions cite evidence. The full chain is always auditable.
