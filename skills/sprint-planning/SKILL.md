---
name: Sprint Planning & Review
description: This skill should be used when the user asks to "plan a sprint", "create sprint goals", "estimate sprint capacity", "distribute tasks for the sprint", "do a PM review before development starts", "create a retrospective template", "write a postmortem", "prepare for sprint kickoff", "review all requirements before development", or needs to finalize work for a development sprint and set up review processes. Activates for Stage 5 of the PM pipeline.
version: 1.0.0
---

# Sprint Planning & Review

Stage 5 of the PM pipeline. The final gate before development begins and the framework for measuring outcomes after launch.

---

## Sprint Planning Structure

### 1. Sprint Goal Statement

A single sentence that captures what the team will accomplish and why it matters:
> "By the end of this sprint, we will [deliverable] so that [user/business value]."

A good sprint goal:
- Is achievable in one sprint (1-2 weeks)
- Has a clear definition of "done"
- Connects to a user or business outcome
- Can be communicated to stakeholders in one sentence

### 2. Capacity Planning

| Team Member | Role | Available Days | Capacity (SP) |
|-------------|------|----------------|---------------|
| [Name] | Frontend | 8/10 (2 days PTO) | 16 SP |
| [Name] | Backend | 10/10 | 20 SP |
| [Name] | Design | 7/10 | 14 SP |
| **Total** | | | **50 SP** |

Rule of thumb: 70-80% of theoretical capacity is realistic (meetings, reviews, bugs).

### 3. Story Point Estimation

**Fibonacci Scale:**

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

**Decomposition rules** — split any story that is:
- >13 SP (hard limit)
- Decomposable by: workflow stage / user type / CRUD operation / happy path vs. error path

**Anti-bias practices:**
- Reveal estimates simultaneously (planning poker) — prevents anchoring on the first number heard
- Estimate the worst-case scenario, not the expected case
- If team estimates diverge by ≥2 Fibonacci levels → discuss the gap before committing

### 4. Backlog Refinement Check

Before sprint planning, verify all stories meet the INVEST criteria:
- **I**ndependent — can be developed separately
- **N**egotiable — scope can be adjusted
- **V**aluable — delivers value to user or business
- **E**stimable — team can size it
- **S**mall — fits in one sprint
- **T**estable — has clear acceptance criteria

### 5. Sprint Backlog

| Priority | Story | Est. (SP) | Assignee | Status |
|----------|-------|-----------|----------|--------|
| 1 | [Story 1.1] | 3 | [Dev] | To Do |
| 2 | [Story 1.2] | 5 | [Dev] | To Do |
| ... | | | | |
| **Total** | | **XX SP** | | |

---

## PM Review Checklist

Final consistency and feasibility check before handing off to engineering:

**Requirements Completeness:**
- [ ] All user stories have acceptance criteria
- [ ] All edge cases and error states are documented
- [ ] Design briefs delivered to design team
- [ ] Technical questions answered or flagged
- [ ] Dependencies identified and owners assigned

**Consistency Check:**
- [ ] Stories align with PRD goals (no scope creep)
- [ ] Success metrics are measurable and have a baseline
- [ ] "Won't Have" items are not sneaking back in
- [ ] North Star Metric is still valid

**Feasibility Check:**
- [ ] Engineering has reviewed all stories at high level
- [ ] Capacity is sufficient for planned stories
- [ ] No single story is > 20% of total sprint capacity
- [ ] Risk items have mitigation plans

**Stakeholder Alignment:**
- [ ] Key stakeholders notified of sprint scope
- [ ] Launch date confirmed
- [ ] Marketing / support aware (if customer-facing)

---

## Retrospective Template

Use after sprint completion. Start with data, then move to qualitative discussion.

### Step 1 — Sprint Health Metrics (fill before the retro meeting)

| Metric | Formula | This Sprint | Flag |
|---|---|---|---|
| **Completion Rate** | Closed SP ÷ Planned SP × 100% | % | < 80% ⚠️ |
| **Carry-over Rate** | Stories moved to next sprint ÷ Total stories × 100% | % | > 20% ⚠️ |
| **Unplanned Work %** | Unplanned tasks SP ÷ Total SP × 100% | % | > 15% ⚠️ |
| **Velocity vs. Average** | This sprint SP vs. rolling 3-sprint average | | ±20% ⚠️ |

Flags (⚠️) = discuss root cause in the retro. Don't skip flags even if the sprint "felt fine."

### Step 2 — Qualitative Retro

```markdown
## Sprint [N] Retrospective — [Date]

### Sprint Health
- Completion Rate: [%] | Carry-over: [%] | Unplanned: [%]
- Flags: [list any triggered flags and one-line root cause]

### What went well? (Keep doing)
-

### What didn't go well? (Stop doing)
-

### What should we try? (Start doing)
-

### Action Items
| Action | Owner | Due |
|--------|-------|-----|
| | | |
```

### Step 3 — Experiment for Next Sprint

Based on the retro, define one experiment to run in the next sprint:

```
Experiment: [name]
Hypothesis: If we [change], then [metric] will improve because [reason]
Primary metric: [what we'll measure]
We'll know it worked if: [specific threshold]
```

---

## Postmortem / Launch Review Template

Use 2-4 weeks after feature launch:

```markdown
## Postmortem: [Feature Name] — [Date]

### Launch Summary
- Launch date:
- Rollout: [% of users / feature flag / GA]
- Team: [names]

### Did We Hit Our Goals?
| Metric | Target | Actual | Status |
|--------|--------|--------|--------|
| [North Star] | | | ✅/❌ |
| [Supporting metric] | | | ✅/❌ |

### What Worked
-

### What Didn't Work
-

### Root Cause Analysis (for misses)
-

### Key Learnings
-

### Recommended Next Steps
-
```

---

## Output Format for `_workspace/05_sprint.md`

Use all sections above: sprint goal, capacity plan, backlog table, PM review checklist (completed), and both templates (retrospective + postmortem) pre-filled with the feature context from previous stages.
