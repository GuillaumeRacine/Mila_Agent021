# Integration Roadmap

## Current Phase: CLI / Claude Code Native

The MVP runs entirely within Claude Code. Agent specs are markdown files, data is JSON, workflows are conversational.

**What works now**:
- Agent definitions guide Claude Code behavior
- JSON schemas validate data objects
- Templates are filled collaboratively
- Workflows are followed conversationally
- Data stored as JSON files in `data/`

**Limitations**:
- No persistent state between sessions (must re-load project)
- No automated notifications or reminders
- No multi-user access
- Manual data entry

---

## Phase 2: Slack Bot MVP

**Goal**: Bring the companion into the researcher's daily workflow.

### Commands
- `/new-idea` - Opens short form, creates project + one-pager
- `/top-risk` - Shows the current top-priority assumption
- `/log-interview` - Quick capture for interview notes
- `/new-experiment` - Create an experiment card
- `/checkpoint` - Trigger a decision checkpoint
- `/status` - Show project scorecards

### Features
- Daily "nudge" message: top risk + suggested next smallest step
- Quick capture buttons (add note, log result, open checkpoint)
- Thread per project for context preservation
- Store all Slack messages as artifacts

### Technical Requirements
- Slack API integration (Bot token + OAuth)
- Persistent storage (SQLite or Postgres)
- Agent runner (Python/Node process)
- Webhook handling for interactive components

---

## Phase 3: Web Dashboard

**Goal**: Visual project overview for researchers and program managers.

### Views
- **Project dashboard**: Double Diamond stage, DVF scorecards, confidence levels
- **Risk matrix**: Interactive, sorted by priority, with drill-down
- **Experiment pipeline**: Kanban board (not started / running / complete)
- **Decision timeline**: Chronological history of all checkpoints
- **Evidence ledger**: What we know / don't know / contradictions

### Technical Options
- Next.js + React for frontend
- API layer over the same data store
- Read-only initially, then editing capabilities
- Authentication for multi-user access

---

## Phase 4: Notion / Obsidian Sync

**Goal**: Source-of-truth integration for teams that use Notion or Obsidian.

### Capabilities
- Two-way sync for templates and artifacts
- Auto-update scorecards in Notion/Obsidian pages
- Backlinks between experiments, assumptions, and decisions
- Export project state as a Notion database or Obsidian vault

---

## Phase 5: Advanced Features

- **Persona simulator**: AI-generated objections and scenarios (labeled synthetic)
- **Cross-project analytics**: Compare velocity and outcomes across Mila projects
- **Calendar integration**: Auto-schedule interviews and checkpoints
- **GitHub integration**: Link spike prototypes to experiment cards
- **Email/meeting note capture**: Auto-extract evidence from communications

---

## Technical Architecture (target state)

```
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│  Slack Bot   │  │  Web UI      │  │  CLI         │
└──────┬──────┘  └──────┬──────┘  └──────┬──────┘
       │                │                │
       └────────────────┼────────────────┘
                        │
                 ┌──────▼──────┐
                 │  API Layer   │
                 │  (FastAPI)   │
                 └──────┬──────┘
                        │
              ┌─────────┼─────────┐
              │         │         │
       ┌──────▼──┐ ┌────▼───┐ ┌──▼──────┐
       │ Agent    │ │ Data   │ │ Artifact│
       │ Runner   │ │ Store  │ │ Store   │
       └─────────┘ └────────┘ └─────────┘
```
