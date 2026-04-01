---
name: PM Workflow Orchestrator
description: This skill should be used when the user asks to "start a PM workflow", "work through product stages", "do product discovery", "help me be a product manager", "run the PM pipeline", "work on a product feature end to end", "guide me through PM process", "start with discovery and write a PRD", or any request that involves multiple PM stages together. This skill directs users to the /pm command and explains the orchestration system.
version: 1.0.0
---

# PM Workflow Orchestrator

This skill activates the full Product Manager pipeline. It covers all 5 stages from problem discovery to sprint planning.

## How to Start

Direct the user to run:
```
/pm
```

The `/pm` command will:
1. Ask them to choose an **orchestration mode** (mandatory before anything starts)
2. Ask which **stage** to start from (flexible — can jump to any stage)
3. Collect product/feature context
4. Run through selected stages sequentially, saving all outputs to `_workspace/`

## The 5 Stages

| Stage | Skill | Output File |
|-------|-------|-------------|
| 1. Discovery & Problem Definition | `problem-definition` | `_workspace/01_research.md` |
| 2. Strategy & Prioritization | `pm-strategy` | `_workspace/02_strategy.md` |
| 3. PRD Writing | `writing-prds` | `_workspace/03_prd.md` |
| 4. Execution & User Stories | `pm-execution` | `_workspace/04_user_stories.md` |
| 5. Sprint Planning & Review | `sprint-planning` | `_workspace/05_sprint.md` |

## Orchestration Modes

- **Solo Sprint** — different expert persona at each stage (researcher → strategist → PRD writer → tech analyst → scrum master)
- **Skill Chain** — pure sequential skill execution, no persona switching
- **Domain Deep-Dive** — single Senior PM voice across all stages
- **Multi-Agent Handoff** — reviewer agent validates each stage output before proceeding (up to 2 revision iterations)

## File-Based State Protocol

All stage outputs are saved as markdown files in `_workspace/`. Each stage reads the outputs of all previous stages as context. This means:
- Stages are resumable — if `_workspace/` already has files, `/pm` picks up from where you left off
- You can manually edit any `_workspace/` file to correct or enrich data before the next stage runs
- The full audit trail of decisions is preserved in `_workspace/`

## When NOT to use /pm

For individual stage work only (e.g., "just write a PRD for me"), the specialized skills activate directly:
- `problem-definition` skill — for discovery work only
- `writing-prds` skill — for PRD-only tasks
- `sprint-planning` skill — for sprint planning only
