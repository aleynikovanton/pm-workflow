---
name: PM Execution & User Stories
description: This skill should be used when the user asks to "write user stories", "break down the PRD into tasks", "create acceptance criteria", "decompose features for developers", "write a design brief", "create a tech spec brief", "translate requirements for engineering", "define epics and stories", "prepare for development", "create a backlog", or needs to convert a PRD into actionable work items for the development team. Activates for Stage 4 of the PM pipeline.
version: 1.0.0
---

# Execution & User Stories

Stage 4 of the PM pipeline. Translates the PRD into work items that engineering and design can execute.

## The Bridge Role

At this stage, the PM is a translator between business requirements and technical execution. The output must be:
- **Unambiguous** — engineers shouldn't have to guess what done looks like
- **Independent** — stories should be shippable individually where possible
- **Testable** — every story has clear acceptance criteria
- **Sized** — enough context for the team to estimate

---

## Epic → Story → Task Hierarchy

```
Epic (weeks/months)
  └── User Story (days)
        └── Task / Subtask (hours)
```

**Epic:** A large body of work that delivers a major capability.
**User Story:** A unit of value from the user's perspective, deliverable in one sprint.
**Task:** A specific technical implementation step (owned by engineers, not PM).

---

## User Story Format

**Standard format:**
> "As a **[user role]**, I want to **[action/capability]** so that **[benefit/value]**."

**Acceptance Criteria format (Given/When/Then):**
```
Given [precondition/context]
When [user action]
Then [expected system behavior]
And [additional expected behavior]
```

**Definition of Done (global, applies to all stories):**
- [ ] Functionality matches acceptance criteria
- [ ] Unit tests written and passing
- [ ] Design QA approved
- [ ] No new errors in monitoring
- [ ] Product review passed

---

## Estimation Model

### Primary: Fibonacci SP + 3D Estimation

Use Fibonacci Story Points as the primary estimation method across all modes:

| SP | Effort level | Rule |
|----|-------------|------|
| 1 | Few hours — trivial, fully understood | |
| 3 | 1–2 days — small, well-scoped | |
| 5 | 3–5 days — medium complexity, some unknowns | |
| 8 | ~1 week — complex, significant unknowns | |
| 13 | 1–2 weeks — large; consider splitting | |
| **21+** | **Must decompose before sprint planning** | Hard rule — no exceptions |

**3D Estimation Model** *(prevents underestimation)*

Rate each story across three dimensions (1–5):
- **Technical Complexity** — How difficult is the implementation?
- **Domain Complexity** — How well does the team understand this product area?
- **Uncertainty** — How many unknowns remain unresolved?

> **Final SP = max(Technical, Domain, Uncertainty)** — not the average.
> Using the maximum accounts for the worst-case risk dimension and prevents optimism bias.

### Optional: T-shirt Sizing (early rough estimates only)

Use T-shirt sizes (XS/S/M/L/XL) only for initial high-level scoping before detailed estimation. Map to Fibonacci before sprint planning:

| T-shirt | Fibonacci SP | Typical effort |
|---------|-------------|----------------|
| XS | 1 | Few hours |
| S | 3 | 1–2 days |
| M | 5 | 3–5 days |
| L | 8–13 | 1–2 weeks |
| XL | 21+ | Must decompose |

---

## Story Writing Checklist

For each user story, verify:
- [ ] Written from the user's perspective (not technical)
- [ ] Has a clear "so that" — the business/user value is explicit
- [ ] Acceptance criteria are specific and testable
- [ ] Edge cases and error states are covered
- [ ] Dependencies on other stories are noted
- [ ] Fibonacci SP estimate with 3D scoring is included

---

## Technical Considerations Template

For each epic, document for engineers:
```
## Technical Considerations: [Epic Name]

### Data Model Changes
- [New fields, tables, relationships]

### API Changes
- [New endpoints or modifications]

### Performance Considerations
- [Expected load, latency requirements]

### Security & Privacy
- [Data sensitivity, auth requirements]

### Dependencies
- [Other systems, services, or teams]

### Open Technical Questions
- [Questions for engineering to resolve]
```

---

## Design Brief Template

For each epic, document for designers:
```
## Design Brief: [Epic Name]

### User Flow Summary
[Step-by-step narrative of the user journey]

### Key Screens / States
- [Screen 1]: [what it shows, key actions]
- [Screen 2]: ...

### Edge Cases to Design For
- Empty state: [what shows when there's no data]
- Error state: [what shows when something fails]
- Loading state: [what shows while waiting]

### Constraints
- [Technical limitations that affect design]
- [Platform/accessibility requirements]

### Success Criteria for Design
- [What "design done" looks like]
```

---

## Design Handoff & Review Process

### Design Review Milestone

Before engineering starts, design must pass a formal review. Include this as a gate in the sprint planning process.

**Design Review Checklist:**
- [ ] All key screens designed (happy path + edge cases)
- [ ] Empty states, error states, and loading states defined
- [ ] Responsive breakpoints specified (if applicable)
- [ ] Interaction patterns documented (hover, click, transition animations)
- [ ] Accessibility reviewed (contrast ratios, focus states, screen reader labels)
- [ ] Design tokens / component library used consistently
- [ ] Handoff annotations added (spacing, sizing, interaction notes)

### Figma / Design File Structure Guidelines

Recommend this structure for design files to keep handoff clean:

```
📁 [Feature Name]
├── 📄 Cover — Feature name, status, date, links
├── 📄 User Flow — End-to-end flow diagram
├── 📄 Screens — All screens organized by state
│   ├── Default state
│   ├── Empty state
│   ├── Error state
│   ├── Loading state
│   └── Edge cases
├── 📄 Components — New or modified components (linked to design system)
├── 📄 Responsive — Mobile / Tablet / Desktop variants
└── 📄 Prototype — Interactive prototype link
```

**Naming convention:** `[Feature]-[Screen]-[State]` (e.g., `Checkout-Cart-EmptyState`)

### Design QA Process

After engineering implements the feature, run a Design QA pass:

**Design QA Checklist:**
- [ ] Visual accuracy — pixel-level match to design file
- [ ] Spacing and alignment — matches design tokens
- [ ] Typography — correct fonts, sizes, weights, line heights
- [ ] Colors — match design system tokens (check dark mode if applicable)
- [ ] Interactive states — hover, active, focus, disabled all correct
- [ ] Responsive behavior — tested on mobile, tablet, desktop breakpoints
- [ ] Animations / transitions — timing and easing match spec
- [ ] Edge cases — long text, missing images, empty data render correctly

**Process:**
1. Designer reviews on staging environment
2. Files bugs as "Design QA" labeled tickets
3. Engineering fixes before PM review
4. Designer signs off → ready for PM acceptance

---

## Experiment Design *(for validating solutions before full rollout)*

Use when you want to run an A/B test or phased rollout with measurable success criteria before committing to full development.

### Hypothesis Ladder

Work from belief to measurable prediction before designing the experiment:

1. **Belief** — "Users struggle to discover this feature"
2. **Hypothesis** — "Adding a persistent entry point in the nav will increase discoverability"
3. **Prediction** — "Feature adoption rate will increase by ≥15%"
4. **Metric** — "% of active users who trigger Feature X at least once in 7 days"

### Pre-Commitment Template

Write this **before looking at any results** — this is the primary anti-bias mechanism.

```
Experiment: [name]
Start date: [date] | Minimum run: [N days — must complete before evaluating]

Hypothesis: [one sentence]
Primary metric: [metric] | Baseline: [X%] | MDE: [Y% — minimum detectable effect]
Guardrail metrics: [metric 1], [metric 2] — must NOT worsen

Ship if:    Primary metric lifts ≥ MDE AND all guardrails held
Don't ship: Primary metric shows no meaningful lift OR any guardrail breaks
Extend if:  Direction positive but below MDE (extend max [N] additional days)
Kill if:    Primary metric is negative with statistical significance
```

### Anti-Bias Checks

- **Novelty effect**: plot day-by-day delta (not just aggregate total) — verify lift holds after week 2
- **Calculate MDE before starting**: required sample size must be achievable within the planned timeline
- **Guardrails are non-negotiable**: a primary metric lift does NOT override a broken guardrail metric
- **Pre-commit to interpretation**: agree what "directionally positive but inconclusive" means (in %) before results are in

---

## Tracker Export Formats

After generating user stories, produce an export-ready file that can be imported directly into a project tracker. Ask the user which format they need, or generate all three.

### Option A: Jira CSV Import (`_workspace/04_export_jira.csv`)

```csv
Summary,Issue Type,Description,Priority,Story Points,Epic Link,Labels,Acceptance Criteria
"[Story title]",Story,"As a [role], I want to [action] so that [benefit]",Medium,5,"[Epic name]","backend,api","Given [context], when [action], then [outcome]"
```

**Jira CSV import notes:**
- Summary = story title (max 255 chars)
- Issue Type: Epic, Story, Task, Sub-task
- Priority: Highest, High, Medium, Low, Lowest
- Labels: comma-separated inside quotes
- Story Points: numeric (Fibonacci)

### Option B: Linear-compatible CSV (`_workspace/04_export_linear.csv`)

```csv
Title,Description,Priority,Estimate,Label,Project
"[Story title]","As a [role], I want to [action] so that [benefit]\n\nAcceptance Criteria:\n- Given...",2,5,"Feature","[Project name]"
```

**Linear priority mapping:** 0=No priority, 1=Urgent, 2=High, 3=Medium, 4=Low

### Option C: Notion-compatible Markdown (`_workspace/04_export_notion.md`)

Each story as a structured block with parseable metadata:

```markdown
## [Story Title]

| Property | Value |
|----------|-------|
| Type | Story |
| Epic | [Epic name] |
| Priority | Must Have |
| Story Points | 5 |
| Status | To Do |
| Labels | backend, api |

**Description:**
As a [role], I want to [action] so that [benefit].

**Acceptance Criteria:**
- [ ] Given [context], when [action], then [outcome]
- [ ] Given [context], when [action], then [outcome]

---
```

---

## Output Format for `_workspace/04_user_stories.md`

```markdown
# Stage 4: Execution & User Stories

## Epics Overview
| Epic | Description | Priority | Est. Size |
|------|-------------|----------|-----------|
| [Epic 1] | ... | Must Have | L |

---

## Epic 1: [Name]

### User Stories

**Story 1.1: [Short name]**
As a [role], I want to [action] so that [benefit].

**Acceptance Criteria:**
- Given [context], when [action], then [outcome]
- Given [context], when [action], then [outcome]

**Estimate:** [X] SP (Tech: [1-5], Domain: [1-5], Uncertainty: [1-5])
**Dependencies:** [story IDs or none]

---

[Repeat for each story]

---

## Technical Considerations
[Fill template above for each epic]

## Design Brief
[Fill template above for each epic]

## Risks & Dependencies
- [Risk 1] — Mitigation: [action]
- [Dependency 1] — Owner: [team/person]

## Questions Before Sprint Planning
- [Q1]
```
