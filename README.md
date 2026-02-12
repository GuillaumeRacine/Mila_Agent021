# Mila Agent021 - PMF Discovery Companion

A multi-agent system that guides Mila researchers from **research hunch** to **de-risked product-market fit plan**.

## The Problem

Researchers at Mila (and similar AI labs) often have powerful technical insights but lack a systematic way to validate whether those insights can become viable products. The gap between "interesting research" and "people will pay for this" is where most ideas die - not from bad science, but from untested assumptions.

## How It Works

Agent021 is a structured discovery companion that uses modular frameworks (Double Diamond, JTBD, DVF scoring) with experiment-driven learning loops.

```
Research Hunch
     │
     ▼
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  1. Hypothesis   │────▶│  2. Risk Roadmap  │────▶│ 3. Experiments  │
│  (5 Whys, JTBD) │     │  (Impact x Uncert)│     │ (Pre-registered)│
└─────────────────┘     └──────────────────┘     └────────┬────────┘
                                                          │
                              ┌────────────────┐          │
                              │ 5. Iterate or  │◀─────────┤
                              │    Ship        │          │
                              └────────────────┘   ┌──────▼────────┐
                                                   │ 4. Decision   │
                                                   │  Checkpoint   │
                                                   └───────────────┘
```

### Core Loop

1. **Capture** your research insight as a testable hypothesis
2. **Map** assumptions across Desirability, Viability, and Feasibility
3. **Prioritize** by risk (impact x uncertainty)
4. **Test** with the smallest possible experiment
5. **Decide** with evidence: persevere, pivot, pause, or kill
6. **Repeat** until de-risked enough to invest

## Architecture

Six specialized agents, each defined as a markdown spec:

| Agent | Role |
|-------|------|
| **Orchestrator** | Routes tasks, maintains state, enforces checkpoints |
| **Desirability** | JTBD analysis, interview scripts, UX signal design |
| **Viability** | Lean Canvas, pricing tests, business model validation |
| **Feasibility** | Tech risk assessment, spike prototypes, architecture |
| **Assumption Engine** | Risk matrix, experiment design, pre-registration |
| **Synthesis** | Evidence quality, insight aggregation, score updates |

## Project Structure

```
Mila_Agent021/
├── agents/          # Agent definitions (markdown specs)
├── schemas/         # JSON schemas for data model
├── templates/       # User-facing markdown templates
├── workflows/       # Workflow state machine definitions
├── data/            # Project data (gitignored)
├── examples/        # Example walkthroughs
├── docs/            # Extended documentation
└── scripts/         # Utility scripts
```

## Getting Started

### Prerequisites

- Claude Code CLI
- Python 3.10+ (for future scripts)

### Quick Start

1. Clone the repo:
   ```bash
   git clone https://github.com/GuillaumeRacine/Mila_Agent021.git
   cd Mila_Agent021
   ```

2. Open with Claude Code:
   ```bash
   claude
   ```

3. Start a new discovery project:
   - Fill out `templates/idea_one_pager.md` with your research insight
   - The orchestrator agent will guide you through the rest

### Current Phase: MVP Scaffold

The system is currently Claude Code-native: agents are markdown specs, data is JSON, workflows are CLI interactions. Future phases will add:

- Slack bot integration
- Web dashboard with scorecards
- Notion/Obsidian sync

## Key Concepts

- **DVF Scoring**: Every project tracks Desirability, Viability, and Feasibility scores (0-100) with confidence levels (0-1)
- **Pre-registration**: Before running any test, define success/fail/ambiguous thresholds
- **Decision Discipline**: After every experiment, the system forces a checkpoint - no silent drift
- **Minimal Test Vehicle**: Always find the smallest artifact that produces a meaningful signal

## Contributing

This is an early-stage project. Contributions welcome:

1. Fork the repo
2. Create a feature branch
3. Submit a PR with clear description

## License

MIT License. See [LICENSE](LICENSE) for details.
