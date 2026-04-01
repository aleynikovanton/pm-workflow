# PM Workflow Orchestrator

A Claude Code plugin that guides you through the full Product Manager pipeline — from problem discovery to sprint planning — in one integrated workflow.

```
Discovery → Strategy → PRD → User Stories → Sprint Plan
```

## What It Does

The plugin provides a `/pm` command that orchestrates 5 PM stages sequentially, with file-based state passing between stages. Each stage reads the output of all previous stages, ensuring consistency and traceability across the entire product lifecycle.

### The 5 Stages

| Stage | What Happens | Output File |
|-------|-------------|-------------|
| **1. Discovery** | Problem definition, user research, JTBD, competitive analysis, existing artifacts analysis | `_workspace/01_research.md` |
| **2. Strategy** | OKR alignment, RICE scoring, MoSCoW, PMF assessment, stakeholder management, pricing | `_workspace/02_strategy.md` |
| **3. PRD** | Full product requirements document (13 sections + localization checklist) | `_workspace/03_prd.md` |
| **4. Execution** | Epics, user stories, design handoff, tracker export (Jira/Linear/Notion) | `_workspace/04_user_stories.md` |
| **5. Sprint** | Sprint goal, capacity planning, backlog, retro template | `_workspace/05_sprint.md` |

### 4 Project Types

Before the pipeline starts, select your project type — this determines which discovery tracks, frameworks, and templates are applied:

| Project Type | Focus |
|-------------|-------|
| **Product (B2C/B2B SaaS)** | Full discovery with JTBD, CustDev, PMF assessment, competitive analysis |
| **Enterprise B2B** | Buying committee mapping, procurement flow, compliance, stakeholder management (RACI, Power/Interest) |
| **Outsource / Agency** | Client requirement clarification, acceptance criteria alignment, change request process |
| **Internal System / Dashboard** | Workflow optimization, internal user interviews, integration mapping, operational metrics |

### 4 Orchestration Modes

| Mode | Description |
|------|-------------|
| **Solo Sprint** | Switches to a different expert persona at each stage (researcher → strategist → PRD writer → tech analyst → scrum master) |
| **Skill Chain** | Sequential skill execution without persona switching — clean data hand-off |
| **Domain Deep-Dive** | Single Senior PM voice across all stages |
| **Multi-Agent Handoff** | A dedicated reviewer agent validates each stage output before proceeding (max 2 review iterations) |

---

## Installation

### For Claude Code (CLI)

1. **Clone the repository:**

```bash
git clone https://github.com/aleynikovanton/pm-workflow.git
```

2. **Copy the plugin to your Claude Code plugins directory:**

```bash
# Create the plugins directory if it doesn't exist
mkdir -p ~/.claude/plugins/local/

# Copy the plugin
cp -r pm-workflow ~/.claude/plugins/local/pm-workflow
```

3. **Verify the installation:**

```bash
ls ~/.claude/plugins/local/pm-workflow/.claude-plugin/plugin.json
```

If the file exists, the plugin is installed correctly.

4. **Restart Claude Code** (or start a new session). The plugin will be auto-detected.

5. **Test it** — type `/pm` in any Claude Code session.

### For Claude Code in Cursor / VS Code

The same steps apply — Claude Code in IDE mode uses the same `~/.claude/plugins/local/` directory.

```bash
mkdir -p ~/.claude/plugins/local/
cp -r pm-workflow ~/.claude/plugins/local/pm-workflow
```

Restart the IDE or open a new Claude Code session.

### For Claude Cowork (claude.ai/cowork)

> **Note:** Claude Cowork plugin support may vary. As of April 2026, the recommended approach:

1. **Clone the repository:**

```bash
git clone https://github.com/aleynikovanton/pm-workflow.git
```

2. **In your Cowork project**, add the plugin by pointing to the local path:
   - Open **Project Settings** → **Plugins** → **Add Local Plugin**
   - Browse to the cloned `pm-workflow` directory
   - Cowork will detect the `.claude-plugin/plugin.json` manifest automatically

3. **Alternative — manual setup (if local plugin import is unavailable):**
   - Create a folder `pm-workflow` inside your Cowork project
   - Copy all files from this repository into that folder
   - The skills will auto-activate based on their description triggers (e.g., saying "write a PRD" will activate the PRD writing skill)
   - The `/pm` command may not be available — instead, start by saying: *"Start the PM workflow pipeline"*

4. **Verify** by asking Claude: *"What PM skills do you have available?"* — it should list all 5 stages plus the orchestrator.

### Uninstalling

```bash
rm -rf ~/.claude/plugins/local/pm-workflow
```

---

## Usage

### Quick Start

1. Navigate to any project directory (this is where `_workspace/` will be created):

```bash
cd ~/my-project
```

2. In Claude Code, type:

```
/pm
```

3. Claude will ask you to:
   - **Select a mode** (mandatory — the pipeline won't start without it)
   - **Select a project type** (Product / Enterprise B2B / Outsource / Internal System)
   - **Select a starting stage** (default: Stage 1)
   - **Describe your product/feature**

4. The pipeline runs through each stage, saving outputs to `_workspace/`.

### Using Individual Skills (Without the Full Pipeline)

You don't have to run the entire pipeline. Each skill activates independently based on what you ask:

| What You Say | Skill That Activates |
|-------------|---------------------|
| "Help me define the problem" | Problem Definition (Stage 1) |
| "Prioritize features with RICE" | Strategy & Prioritization (Stage 2) |
| "Write a PRD" | PRD Writing (Stage 3) |
| "Break this down into user stories" | Execution & User Stories (Stage 4) |
| "Plan the sprint" | Sprint Planning (Stage 5) |

### Resuming a Pipeline

The plugin supports flexible start. If you've already completed some stages:

1. Run `/pm` again
2. When asked about the starting stage, pick the stage you want to continue from
3. Claude will read all existing `_workspace/` files as context

You can also **manually edit** any `_workspace/*.md` file between stages to correct or enrich data before the next stage runs.

### Mode Recommendations

| Situation | Recommended Mode |
|-----------|-----------------|
| First time using the plugin | **Solo Sprint** — the persona switches help you understand each stage's purpose |
| You want clean, no-frills output | **Skill Chain** — just data, no role-playing |
| You are an experienced PM and want a peer | **Domain Deep-Dive** — single Senior PM voice |
| You are building a critical feature and want QA | **Multi-Agent Handoff** — automatic review after each stage |

---

## Workspace Structure

After running `/pm`, a `_workspace/` directory is created in your current working directory:

```
_workspace/
├── 00_context.md        # Session metadata: mode, project type, start stage, product description
├── 01_research.md       # Stage 1 → Discovery & Problem Definition
├── 02_strategy.md       # Stage 2 → Strategy & Prioritization
├── 03_prd.md            # Stage 3 → Product Requirements Document
├── 04_user_stories.md   # Stage 4 → Epics, Stories, Acceptance Criteria
├── 05_sprint.md         # Stage 5 → Sprint Plan, Backlog, Review Templates
└── review_log.md        # Review iterations (Multi-Agent Handoff mode only)
```

Each file is self-contained markdown — you can share them with your team, paste into Notion/Confluence, or commit to your repo.

---

## Troubleshooting

### The `/pm` command is not recognized

- **Check the plugin path:** The plugin must be at `~/.claude/plugins/local/pm-workflow/` with the `.claude-plugin/plugin.json` file inside.
- **Restart Claude Code** — plugins are loaded at session start.
- **Check file permissions:** Run `ls -la ~/.claude/plugins/local/pm-workflow/.claude-plugin/plugin.json` — the file must be readable.

### Claude doesn't switch personas in Solo Sprint mode

- This is normal for **Skill Chain** and **Domain Deep-Dive** modes — only Solo Sprint uses persona switching.
- If you selected Solo Sprint but don't see persona announcements, try saying: *"Switch to the next stage persona"*.

### A stage produces incomplete or low-quality output

- **Re-run the specific stage:** Run `/pm` and select the stage you want to redo.
- **Enrich the input:** Open the previous stage's `_workspace/0X_*.md` file, add more detail, then re-run the current stage.
- **Use Multi-Agent Handoff mode** — the reviewer agent will catch quality issues and request revisions automatically.

### The pipeline interrupted mid-stage (you closed the session, context ran out, etc.)

**Don't worry — your work is saved.** All completed stage files remain in `_workspace/`.

To resume:
1. Start a new Claude Code session
2. `cd` to the same project directory
3. Run `/pm`
4. Select the same mode
5. Choose the stage where you left off — Claude will read all previous files as context

**Important:** If a stage was interrupted before its output file was saved, you'll need to re-run that stage from scratch. Check which `_workspace/0X_*.md` files exist to know where you are.

### The review loop keeps failing in Multi-Agent Handoff mode

The reviewer agent allows a maximum of **2 revision iterations** per stage. If a stage still fails after 2 reviews:

1. Claude will notify you and ask whether to continue or fix manually
2. You can:
   - **Continue anyway** — proceed to the next stage (at your own risk)
   - **Fix manually** — open the `_workspace/0X_*.md` file, address the reviewer's feedback, and re-run the stage
3. All review feedback is logged in `_workspace/review_log.md`

### I want to start from Stage 3 but Stages 1–2 files don't exist

If you select a mid-pipeline stage without the required dependency files, Claude will warn you. Your options:

1. **Provide information manually** — Claude will ask you to describe the problem, strategy, etc., and populate the missing context inline
2. **Start from Stage 1** — run the full pipeline from the beginning
3. **Create the files yourself** — write `_workspace/01_research.md` and `_workspace/02_strategy.md` manually following the templates, then start from Stage 3

### The output is in the wrong language

The plugin responds in whatever language you use. If you write in English, outputs will be in English. If you write in Spanish, outputs will be in Spanish.

To force a specific language, add to your initial product description: *"Please produce all outputs in [language]."*

### Claude says it doesn't know about PM frameworks (RICE, MoSCoW, JTBD, etc.)

This shouldn't happen if the plugin is installed correctly — the skills contain all framework definitions. If it does:

1. Check that the `skills/` directory has all 6 subdirectories
2. Try explicitly invoking the skill: *"Use the pm-strategy skill to run RICE scoring"*
3. Reinstall the plugin

---

## Plugin Architecture

```
pm-workflow/
├── .claude-plugin/
│   └── plugin.json              # Plugin manifest
├── commands/
│   └── pm.md                    # /pm — main pipeline orchestrator
├── skills/
│   ├── pm-orchestrator/SKILL.md # Auto-activates on PM-related prompts
│   ├── problem-definition/SKILL.md  # Stage 1: Discovery
│   ├── pm-strategy/SKILL.md         # Stage 2: Strategy
│   ├── writing-prds/SKILL.md        # Stage 3: PRD
│   ├── pm-execution/SKILL.md        # Stage 4: User Stories
│   └── sprint-planning/SKILL.md     # Stage 5: Sprint
└── agents/
    ├── user-researcher.md       # Solo Sprint: Stage 1 persona
    ├── strategist.md            # Solo Sprint: Stage 2 persona
    ├── prd-writer.md            # Solo Sprint: Stage 3 persona
    ├── tech-liaison.md          # Solo Sprint: Stage 4 persona
    └── pm-reviewer.md           # Multi-Agent Handoff: QA reviewer
```

### How It Works

1. **Commands** (`/pm`) — entry point that orchestrates the full pipeline
2. **Skills** — contain the frameworks, templates, and domain knowledge for each stage
3. **Agents** — specialized personas used in Solo Sprint and Multi-Agent Handoff modes
4. **Workspace** (`_workspace/`) — file-based state passing; each stage reads previous outputs and writes its own

---

## Frameworks Included

The plugin embeds production-grade PM frameworks directly in the skills:

| Framework | Used In |
|-----------|---------|
| CustDev Interview Protocol | Stage 1 |
| Jobs-to-be-Done (JTBD) — 3 dimensions | Stage 1 |
| Job Map (8-step ODI) | Stage 1 |
| User Journey Mapping | Stage 1 |
| Assumption Mapping (4 categories) | Stage 1 |
| Competitive Analysis + Signal Tracker | Stage 1 |
| **Discovery Tracks** (Product / Enterprise B2B / Outsource / Internal) | Stage 1 |
| **Existing Artifacts Check** (interviews, analytics, surveys, etc.) | Stage 1 |
| OKR Alignment + Anti-patterns | Stage 2 |
| RICE Scoring + Strategic Alignment | Stage 2 |
| MoSCoW Prioritization | Stage 2 |
| Kano Model | Stage 2 |
| AARRR / HEART / NSM Metrics | Stage 2 |
| Portfolio Balance (Quick Win / Strategic Bet) | Stage 2 |
| SaaS Financial Metrics | Stage 2 |
| **Product-Market Fit Assessment** (Sean Ellis, retention, PMF stages) | Stage 2 |
| **Stakeholder Management** (RACI, Power/Interest matrix) | Stage 2 |
| **Pricing & Monetization** (Van Westendorp, packaging, decision tree) | Stage 2 |
| AI Product Strategy Framework | Stage 2 |
| Full PRD Template (13 sections) | Stage 3 |
| One-Pager Template | Stage 3 |
| Dev Kickoff Document | Stage 3 |
| Roadmap Formats (Now/Next/Later, Thematic) | Stage 3 |
| **Localization / i18n Checklist** | Stage 3 |
| Given/When/Then Acceptance Criteria | Stage 3–4 |
| Epic → Story → Task Decomposition | Stage 4 |
| INVEST Criteria | Stage 4 |
| Fibonacci SP + 3D Estimation (Technical × Domain × Uncertainty) | Stage 4–5 |
| **Design Handoff & Review Process** (Design QA, Figma guidelines) | Stage 4 |
| **Tracker Export** (Jira CSV, Linear CSV, Notion Markdown) | Stage 4 |
| Experiment Design + Pre-commitment | Stage 4 |
| Sprint Capacity Planning | Stage 5 |
| PM Review Checklist | Stage 5 |
| Retrospective Template (data-driven) | Stage 5 |
| Postmortem Template | Stage 5 |
| Devil's Advocate Check (PRD stress-test) | Review |

---

## License

MIT — use freely, modify as you wish, attribution appreciated.
