---
name: Writing PRDs
description: This skill should be used when the user asks to "write a PRD", "create a product requirements document", "write a one-pager", "document product requirements", "create a feature spec", "write product specifications", "define success metrics", "write a dev kickoff doc", "document what we're building and why", "write product brief", or needs to convert a product idea into a formal requirements document. Activates for Stage 3 of the PM pipeline.
version: 2.0.0
---

# Writing PRDs (Product Requirements Documents)

Stage 3 of the PM pipeline. Converts problem definition (Stage 1) and strategy (Stage 2) into a concrete, actionable specification that engineering and design can execute without ambiguity.

---

## When to Write a PRD

| Condition | Document Type |
|-----------|--------------|
| Feature spans more than 1 sprint | Full PRD |
| Multiple teams involved | Full PRD |
| Stakeholder sign-off required | Full PRD |
| Requirements unclear / high uncertainty | Full PRD |
| Small improvement, single sprint, no cross-team work | One-Pager |
| Technical decision requiring engineering input | RFC (Request for Comments) |

---

## Writing Principles

- **Problem before solution** — always lead with the why, never jump straight to what
- **Specific over vague** — "increase retention by 10% in 60 days" not "improve retention"
- **Scope is a feature** — what's out of scope is as important as what's in
- **One North Star** — avoid metric proliferation; one primary metric, rest are guardrails
- **Traceability** — every Functional Requirement links back to a User Story
- **Living document** — version and date every revision; document why decisions changed
- **Write for two audiences** — engineer who implements + executive who approves

---

## Full PRD Template

### Header

```
# [Feature Name] — PRD

Status: Draft / In Review / Approved / Shipped
Author: [PM name]
Date: [date]
Version: 1.0
Links: [Design file] [Tech spec] [Analytics dashboard] [Research doc]
```

---

### Section 1 — TL;DR *(≤3 sentences)*

The elevator pitch. What are we building, for whom, and why now? A stakeholder who reads only this section should understand the value.

---

### Section 2 — Context & Problem

**Problem** *(1–2 sentences — pulled from `_workspace/01_research.md`, do not rewrite from scratch)*
> Who suffers, what happens, why it matters.

**Why now:**
Justification for prioritising this over everything else — data, business goal, urgency, strategic alignment.

**Target audience:**
Specific segment + persona. Example: *"B2B SaaS sales managers (50–500 employees) managing 20+ deals simultaneously."*
Not "all users."

---

### Section 3 — Goals & Metrics

**North Star Metric:** *One number that proves this feature succeeded.*

| Metric | Type | Baseline | Target | Timeframe |
|--------|------|----------|--------|-----------|
| [North Star] | Primary | — | — | 60 days |
| [Guardrail 1] | Must not worsen | — | ≥ current | — |
| [Guardrail 2] | Must not worsen | — | ≥ current | — |

**Guardrail metrics** are metrics the feature must NOT break (e.g., retention, page load time, activation rate).

---

### Section 4 — Solution

**Concept** *(2–3 sentences)*
What we're building and how it solves the problem. No wireframes here — those go in the design file.

**User Journey — Before / After:**

| Step | Before (today, with pain) | After (with new feature) |
|------|---------------------------|--------------------------|
| 1 | [What user does now] | [What user does instead] |
| 2 | ... | ... |

**Alternatives considered and rejected:**
| Alternative | Why rejected |
|-------------|-------------|
| [Option A] | [Reason] |

---

### Section 5 — User Stories *(overview level only — detail in Stage 4)*

| # | User Story | Priority |
|---|------------|----------|
| US-1 | As a [role], I want to [action] so that [outcome] | Must |
| US-2 | As a [role], I want to [action] so that [outcome] | Should |
| US-3 | As a [role], I want to [action] so that [outcome] | Could |

> Full Acceptance Criteria and edge cases are in `_workspace/04_user_stories.md` (Stage 4).

---

### Section 6 — Functional Requirements

Every requirement links to a User Story. MoSCoW applied per requirement.

| # | Requirement | Priority (MoSCoW) | Linked US |
|---|-------------|-------------------|-----------|
| FR-1 | [What the system must do] | Must | US-1 |
| FR-2 | [What the system must do] | Should | US-2 |
| FR-3 | [What the system must do] | Could | US-3 |

**MoSCoW:**
- **Must** — critical for MVP; without this, do not ship
- **Should** — important; include if capacity allows
- **Could** — nice to have; next iteration
- **Won't** — explicitly out of scope this cycle

---

### Section 7 — Non-Functional Requirements

- **Performance:** [e.g., API response < 200ms at 1000 RPS]
- **Security:** [e.g., data encrypted at rest and in transit]
- **Availability:** [e.g., 99.9% uptime SLA]
- **Compatibility:** [browsers, devices, API versions]
- **Accessibility:** [WCAG level, if applicable]

**Localization & Internationalization Checklist** *(fill applicable items)*
- [ ] Supported languages: [list languages for launch and future phases]
- [ ] RTL/LTR requirements: [does the product need right-to-left layout support?]
- [ ] Date/time formats: [ISO 8601, locale-specific, timezone handling]
- [ ] Number/currency formats: [decimal separators, currency symbols, formatting rules]
- [ ] Content localization plan: [who translates, what workflow, what tools (Crowdin, Lokalise, etc.)]
- [ ] String externalization: [all user-facing strings must be in resource files, not hardcoded]
- [ ] Pluralization rules: [languages have different plural forms — specify handling]
- [ ] Media/image localization: [screenshots, illustrations with text, marketing assets]

---

### Section 8 — Acceptance Criteria *(Must-have FRs only)*

Key scenarios for Must-have Functional Requirements. Full AC with all edge cases in Stage 4.

**FR-1: [Requirement name]**
```
Given: [precondition / context]
When:  [user or system action]
Then:  [expected outcome]
And:   [additional outcome if needed]
```

**Edge cases to cover:**
- What happens on error?
- What shows in the empty state?
- What at boundary/limit values?

---

### Section 9 — Out of Scope

Explicitly list what is NOT included in this version. This prevents scope creep and misaligned expectations.

- [ ] [Feature / scenario] — deferred to next iteration
- [ ] [Integration] — separate project

---

### Section 10 — Dependencies & Risks

**Dependencies:**
| Team / Service | What is needed | Owner | Due |
|----------------|---------------|-------|-----|
| [Team] | [Deliverable] | [Name] | [Date] |

**Risks:**
| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|-----------|
| [Risk 1] | High/Med/Low | High/Med/Low | [Action] |

---

### Section 11 — Open Questions

| Question | Owner | Due | Status |
|----------|-------|-----|--------|
| [Question] | [Name] | [Date] | Open |

All questions must be resolved before Stage 4 begins.

---

### Section 12 — Change History

| Version | Date | Author | Change |
|---------|------|--------|--------|
| 1.0 | — | — | First draft |

---

### Section 13 — Appendix

Links to: research doc (`_workspace/01_research.md`), strategy doc (`_workspace/02_strategy.md`), design files, analytics, competitive analysis.

---

## One-Pager Template *(for small single-sprint features)*

```markdown
## [Feature Name] — One-Pager

**Problem:** [1 sentence]
**Solution:** [1–2 sentences]
**Users affected:** [segment + estimated size]
**Success metric:** [single KPI with target]
**Effort estimate:** [S / M / L / XL]
**MoSCoW breakdown:** Must: [...] / Should: [...] / Won't: [...]
**Target launch / sprint:**
**Open questions:** [list]
```

---

## Dev Kickoff Document *(lightweight handoff for sprint start)*

After PRD is approved, produce a 1-page kickoff doc for the engineering team:

```markdown
## Kickoff: [Feature Name]

**Goal in one sentence:** [why we're doing this]

**What we're building (MVP scope):**
- [Requirement 1]
- [Requirement 2]

**What we're NOT building now:**
- [Item 1]

**Key Acceptance Criteria:**
[Only the most critical Must-have scenarios — no edge cases here]

**Success metric:** [one, measurable]

**Target sprint / deadline:**

**Open questions for the team:**
1. [Question]
```

---

## Acceptance Criteria — Reference Templates

### Base (happy path)
```
Given: user is authenticated and on [page/state]
When:  [user action]
Then:  system does [X]
And:   system also does [Y]
```

### Negative (error path)
```
Given: [condition that makes the action impossible/invalid]
When:  user attempts [action]
Then:  error message "[exact text]" is displayed
And:   user's data is not changed
```

### Edge / Boundary
```
Given: [boundary state — e.g., empty list, max limit reached]
When:  user opens [screen / section]
Then:  [empty state UI with description] is shown
And:   [primary CTA button] is available
```

---

## Definition of Done *(copy into sprint tracker)*

```
Feature is done when:
- [ ] All Acceptance Criteria met
- [ ] Unit tests written and passing
- [ ] Code review completed
- [ ] QA testing passed
- [ ] Design QA approved
- [ ] Feature flag configured (if applicable)
- [ ] Documentation updated (if required)
- [ ] PM accepted feature on staging
```

---

## Roadmap Formats

### Now / Next / Later

| Now (this quarter) | Next (next quarter) | Later (future) |
|--------------------|---------------------|----------------|
| [Feature 1] | [Feature 3] | [Feature 5] |
| [Feature 2] | [Feature 4] | [Feature 6] |

### Thematic Roadmap (by area × quarter)

| Theme | Q1 | Q2 | Q3 | Q4 |
|-------|----|----|----|----|
| Onboarding | | | | |
| Monetisation | | | | |
| Performance | | | | |
| Retention | | | | |

### Roadmap Audience Calibration

Adapt the same roadmap data for different audiences — same content, different framing:

| Audience | What they care about | Adjust your roadmap to show |
|----------|---------------------|----------------------------|
| **Executive / Board** | Business outcomes, ROI, strategic bets | Goals and expected business impact per item; resource requirements |
| **Engineering** | Technical dependencies, sequencing, uncertainty | Technical risks, dependency chains, items that unblock others |
| **Sales / CS** | Customer timelines, competitive positioning | Customer-facing features with release timing; "coming soon" talking points |
| **Design** | UX vision, research needs, design scope | UX-heavy initiatives; which items need discovery before design starts |

### Confidence Levels per Roadmap Item

Add a confidence indicator to every item — especially on Next and Later horizons:

| Confidence | Meaning | How to show it |
|---|---|---|
| 🟢 High | Scoped, funded, team allocated | Specific quarter, named initiative |
| 🟡 Medium | Direction set, details TBD | Quarter range, "subject to discovery" note |
| 🔴 Low | Directional bet, not yet validated | "Later" horizon only, framed as problem not solution |

**Rule:** Never present a 🔴 item to Sales as a commitment. Present it as "a problem we're exploring."

### Rules for a Good Roadmap
- Show **problems and goals**, not just feature names
- Distant horizons = more uncertain → use vaguer labels or ranges
- Update at least once per quarter
- Always explain the **priority rationale**, not just the list

---

## Output — `_workspace/03_prd.md`

Use the Full PRD template above (all 13 sections). Requirements for handoff to Stage 4:
- All Must-have FRs are defined with IDs
- North Star Metric has a baseline and target
- Section 11 (Open Questions) is either empty or every item has an owner and due date
- Change History shows at least version 1.0
