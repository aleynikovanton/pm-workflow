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

## Story Writing Checklist

For each user story, verify:
- [ ] Written from the user's perspective (not technical)
- [ ] Has a clear "so that" — the business/user value is explicit
- [ ] Acceptance criteria are specific and testable
- [ ] Edge cases and error states are covered
- [ ] Dependencies on other stories are noted
- [ ] T-shirt size estimate is included (XS/S/M/L/XL)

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

**T-shirt size:** S/M/L/XL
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
