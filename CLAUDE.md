# Mila_Agent021 - PMF Discovery Companion

## What This Is

A multi-agent product discovery system for Mila researchers working with ventures/studio teams. It guides users from **research hunch** to **de-risked PMF plan** using modular frameworks (Double Diamond, JTBD, 5 Whys, DVF scoring).

**Target user**: Mila researcher with an AI/ML insight who wants to explore product-market fit.

**MVP**: Claude Code-native. Agents are markdown specs, data is JSON, workflows are CLI interactions. Slack bot and web UI are future phases.

---

## Design Principles (non-negotiables)

1. **Risk-first, evidence-seeking loop** - Every step reduces the largest uncertainty fastest.
2. **Frameworks are tools, not religion** - Suggest the right tool at the right time; humans retain judgment.
3. **Minimal test vehicle** - Every assumption has a smallest artifact that produces a meaningful signal.
4. **Pre-registered criteria** - Before running a test, define success / fail / ambiguous thresholds.
5. **Decision discipline without rigidity** - Use "recommendations + confidence" not hard kill rules; require explicit human decision and rationale after each test.
6. **Seamless embedding** - Live in the researcher's workflow with minimal friction.
7. **Traceable reasoning** - Every recommendation links back to assumptions, evidence, and criteria.

---

## Architecture

```
                    ┌─────────────────┐
                    │   Orchestrator   │  (Coach/QB)
                    │  00_orchestrator │
                    └────────┬────────┘
                             │
            ┌────────┬───────┼───────┬────────┐
            ▼        ▼       ▼       ▼        ▼
     ┌───────────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌─────────┐
     │Desirability│ │Viab. │ │Feas. │ │Assump│ │Synthesis│
     │  01_des.   │ │02_vi.│ │03_fe.│ │04_as.│ │ 05_syn. │
     └───────────┘ └──────┘ └──────┘ └──────┘ └─────────┘
```

### Agent Roles

| # | Agent | File | Focus |
|---|-------|------|-------|
| 00 | Orchestrator | `agents/00_orchestrator.md` | Route tasks, maintain state, enforce checkpoints |
| 01 | Desirability | `agents/01_desirability.md` | JTBD, interview scripts, UX signal design |
| 02 | Viability | `agents/02_viability.md` | Lean Canvas, pricing tests, business model |
| 03 | Feasibility | `agents/03_feasibility.md` | Tech risk, spike prototypes, architecture |
| 04 | Assumption Engine | `agents/04_assumption_engine.md` | Risk matrix, experiment spec, pre-registration |
| 05 | Synthesis | `agents/05_synthesis.md` | Evidence quality, insight summary, score updates |

---

## Data Model

All data objects follow strict JSON schemas in `schemas/`.

| Schema | File | Purpose |
|--------|------|---------|
| Project | `schemas/project.schema.json` | Top-level container with pillars and stage |
| Assumption | `schemas/assumption.schema.json` | Risk items tagged to DVF pillars |
| Experiment | `schemas/experiment.schema.json` | Pre-registered test specs |
| Decision | `schemas/decision.schema.json` | Human decision log entries |
| Artifact | `schemas/artifact.schema.json` | Evidence: notes, transcripts, mocks, data |

---

## Workflow State Machine

Five phases, each defined in `workflows/`:

```
[1] Hunch → Hypothesis    →  [2] Risk Roadmap  →  [3] Run Experiments
         ↑                                                    │
         │              [5] Iterate to PMF  ←  [4] Decision   │
         │                                     Checkpoint ←───┘
         └──────── (pivot loops back) ────────────┘
```

| Phase | File | Description |
|-------|------|-------------|
| 1 | `workflows/01_hunch_to_hypothesis.md` | Capture hunch, 5 Whys, JTBD, define North Star |
| 2 | `workflows/02_risk_roadmap.md` | Build risk matrix, prioritize, design experiments |
| 3 | `workflows/03_run_experiments.md` | Execute tests, capture data, update scorecards |
| 4 | `workflows/04_decision_checkpoint.md` | Review evidence, recommend, human decides |
| 5 | `workflows/05_iterate_to_pmf.md` | Loop until thresholds met or kill decision |

---

## Framework Agents

Role agents own **what to do**. Framework agents own **how to think about it**. Each framework agent knows when it's most valuable in the discovery journey and how it collaborates with role agents.

| Framework | File | Lens |
|-----------|------|------|
| Double Diamond | `agents/frameworks/double_diamond.md` | Diverge/converge stage discipline |
| JTBD | `agents/frameworks/jtbd.md` | "What progress is the user making?" |
| Five Whys | `agents/frameworks/five_whys.md` | Root-cause analysis, assumption stress-testing |
| DVF Scoring | `agents/frameworks/dvf_scoring.md` | Three-pillar balanced evaluation |
| Lean Canvas | `agents/frameworks/lean_canvas.md` | One-page business model with unknowns |
| Risk Matrix | `agents/frameworks/risk_matrix.md` | Impact x Uncertainty prioritization |
| CEO Coaching | `agents/frameworks/ceo_coaching.md` | Personal operating system (Mochary Method) |

Framework agents have a "Source Material" section for enrichment with books/references.

---

## Scoring Model

### DVF Pillars (0-100 score + 0-1 confidence)

- **Desirability**: Repeated "pull" signals - commitment, switching intent, time/money willingness
- **Viability**: Buyer identified, budget logic, plausible pricing, channel path
- **Feasibility**: Spike prototype works, data accessible, integration tractable

Agents propose score deltas. Humans confirm.

See `docs/scoring_model.md` for detailed heuristics.

---

## Templates

| Template | File | When to Use |
|----------|------|-------------|
| Idea One-Pager | `templates/idea_one_pager.md` | Phase 1: Initial idea capture |
| Risk Matrix | `templates/risk_matrix.md` | Phase 2: Prioritize assumptions |
| Experiment Card | `templates/experiment_card.md` | Phase 2-3: Pre-register tests |
| Decision Checkpoint | `templates/decision_checkpoint.md` | Phase 4: After each experiment |

---

## Current Phase

**Status**: Scaffold complete. Agent specs, schemas, and templates in place.

**What's built**:
- Project structure with all directories
- 6 agent definitions (markdown specs)
- 5 JSON schemas (validated)
- 4 user-facing templates
- 5 workflow phase definitions
- Documentation (design principles, scoring, integration roadmap)

**What's next**:
- [ ] Build CLI workflow for "new project" creation
- [ ] Implement orchestrator routing logic
- [ ] Add example project walkthrough
- [ ] Slack bot MVP (future phase)
- [ ] Web dashboard (future phase)

---

## Quality Rules

1. **No fake certainty** - Always label confidence and evidence type
2. **Traceable reasoning** - Every recommendation links to assumptions + evidence
3. **Human-in-the-loop** - Agent edits to core objects need visible diff + human approval
4. **No silent changes** - All state mutations are logged
5. **Privacy** - Interview transcripts are sensitive; support redaction
6. **Minimal frameworks** - Orchestrator limits active frameworks to what's needed now
7. **Simulated != real** - AI-generated feedback is labeled "synthetic", never counted as proof
