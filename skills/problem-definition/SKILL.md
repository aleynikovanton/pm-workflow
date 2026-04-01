---
name: Problem Definition & Discovery
description: This skill should be used when the user asks to "define the problem", "conduct user research", "run a discovery interview", "find user pain points", "do product discovery", "synthesize user feedback", "create JTBD statements", "validate a hypothesis", "run a custdev interview", "analyse competitors", "build a problem validation survey", "understand what users need", or needs to define and validate the core user problem before jumping to solutions. Activates for Stage 1 of the PM pipeline.
version: 2.0.0
---

# Problem Definition & Discovery

Stage 1 of the PM pipeline. Define and validate the core user problem before any solution or feature discussion begins. The output is a clear, evidenced problem statement — not a feature list.

**Core rule:** Never propose solutions during this stage. Dig until the real problem is understood.

---

## When to Run Discovery

Start here when:
- Writing a PRD for a new feature and the problem is not yet validated
- Unsure whether the problem is real and how painful it is
- Revisiting an existing feature that is underperforming
- A stakeholder brings a feature request without evidence of the underlying need

---

## Part 1 — Qualitative Research (CustDev Interviews)

### Interview Protocol (45–60 min)

**Warm-up (5 min)**
- "Tell me about your role and a typical workday."
- "How long have you been using [product/process]?"

**Problem Exploration (25 min)**
- "Walk me through how you currently handle [task]."
- "What happens when it doesn't work the way you want?"
- "Can you recall a specific recent time? What exactly happened?"
- "How often does this come up? What does it cost you?"
- "What have you tried to fix it?"

**Solutions & Workarounds (15 min)**
- "How do you manage today? What tools or hacks do you use?"
- "What do you like about them? What frustrates you?"
- "If you could change one thing, what would it be?"

**Closing (5 min)**
- "Is there anything important I haven't asked about?"
- "Can you recommend someone else who faces the same problem?" *(snowball sampling)*

### Rules of a Good Interview

- **No solutions** — explore the problem only; never say "what if we built X?"
- **Past behaviour, not hypothetical** — "What did you do last time?" not "Would you use a feature that...?"
- **Silence is fine** — pause after questions; let the person think
- **Dig deeper** — follow every answer with "Can you say more about that?" or "What do you mean by [word]?"
- **5 interviews minimum** before drawing conclusions; patterns emerge by interview 4–5

### Interview Recording Template

```
Respondent: [role, tenure, segment]
Date:
Key pain points:
  1.
  2.
Current workarounds:
  1.
Verbatim quotes:
  "..."
  "..."
Insights (inferred, not stated):
  1.
```

---

## Part 2 — JTBD Synthesis

Convert interview findings into Jobs-to-be-Done statements.

**Format:** "When I [situation/trigger], I want to [action/outcome], so that [deeper motivation]."

**Example:**
> "When I'm preparing for a client call, I want to quickly see the full interaction history, so that I don't ask about things already discussed and appear professional."

Each JTBD has three dimensions — capture all three:

| Dimension | Question to answer | Example |
|-----------|-------------------|---------|
| **Functional** | What task is the user trying to complete? | See interaction history in 10 seconds |
| **Social** | How do they want to appear to others? | Look prepared and professional |
| **Emotional** | How do they want to feel? | Confident, not embarrassed |

Write 2–5 JTBD statements per discovery round. Rate each by:
- **Frequency** — Daily / Weekly / Monthly / Occasionally
- **Severity** — High (blocks work) / Medium (causes frustration) / Low (minor inconvenience)

---

### Job Map — 8-Step Structure (Outcome-Driven Innovation)

For each JTBD, map the full sequence of steps a user goes through to get the job done. Pain and opportunity concentrate in specific steps — not everywhere at once.

| Step | Description | Question to ask |
|------|-------------|----------------|
| **1. Define** | Determine goals and plan the approach | "How does the user decide what they need?" |
| **2. Locate** | Gather inputs and information needed | "How does the user find what they need?" |
| **3. Prepare** | Set up the environment for execution | "What does the user have to set up first?" |
| **4. Confirm** | Verify everything is ready before acting | "How does the user make sure it's correct?" |
| **5. Execute** | Perform the core action of the job | "What is the main action the user takes?" |
| **6. Monitor** | Track progress and check for problems | "How does the user know if it's working?" |
| **7. Modify** | Adjust when something goes wrong | "What does the user do when it fails?" |
| **8. Conclude** | Wrap up and hand off the outcome | "How does the user finish and move on?" |

**How to use the Job Map:**
1. Write the JTBD statement first
2. Walk through each of the 8 steps for that job
3. Mark which steps generate the most complaints / workarounds in interviews
4. Those steps = your highest-opportunity areas

**Opportunity Score (per step):**

> `Opportunity Score = Importance + max(Importance − Satisfaction, 0)`

Rate Importance and Satisfaction on a 1–10 scale (from interviews/survey). Scores ≥ 15 = high-priority opportunity. This formula weights under-served importance more than over-served satisfaction.

| Step | Importance (1–10) | Satisfaction (1–10) | Opportunity Score |
|------|-------------------|--------------------|--------------------|
| Define | | | |
| Locate | | | |
| ... | | | |

---

## Part 2.5 — User Journey Mapping *(Optional — use when the problem spans multiple steps or touchpoints)*

Map the user's end-to-end experience through the problem space to identify where pain concentrates.

**Choose your map type:**

| Type | Use when |
|------|----------|
| **Current State** | Documenting the problem as it exists today (most common in Stage 1) |
| **Future State** | Validating a proposed solution concept |
| **Day-in-the-Life** | Understanding broader context beyond a single task |
| **Service Blueprint** | Mapping frontstage + backstage for complex multi-team services |

**Journey Map Structure:**

| Stage | User Actions | Touchpoints | Thoughts | Emotion (1–5) | Pain Points | Opportunities |
|-------|-------------|-------------|----------|----------------|-------------|---------------|
| [Stage 1] | | | | | | |
| [Stage 2] | | | | | | |

**Emotion scale:** 1 = Angry/Frustrated → 3 = Neutral → 5 = Delighted

**Patterns to identify:**
- **"Valley of Death"** — sustained low emotions across consecutive stages → critical friction zone; address this first
- **"Aha Moment"** — sharp positive emotional spike → amplify this, build toward it faster in the onboarding flow

**Opportunity Priority Score:**

> Priority = (Frequency + Severity + Breadth) × Solvability

Rate each factor 1–5. Scores ≥ 45 = high-priority opportunity to carry into Stage 2 strategy.

List the top 3 scored opportunities before moving to Competitive Analysis.

---

## Part 3 — Competitive Analysis

Understand how the market currently addresses this problem.

### Comparison Table

| Criterion | Our product | Competitor A | Competitor B |
|-----------|-------------|--------------|--------------|
| Key features | | | |
| Target audience | | | |
| Business model | | | |
| UX / ease of use | | | |
| Pricing | | | |
| Weaknesses | | | |

### Sources for Analysis

- **G2, Capterra, Trustpilot** — real user reviews with pain points
- **App Store / Google Play** — ratings, one-star complaints
- **Reddit, niche forums** — unfiltered user opinions without PR filter
- **Changelogs / release notes** — what competitors prioritise and how fast they ship
- **LinkedIn, Glassdoor** — how the company describes itself and its product direction

### What to Look for in Competitor Reviews

- **Repeated complaints** → our opportunity to differentiate
- **What they praise** → table stakes (we must have at minimum)
- **Why users churn** → our retention / acquisition argument

### Competitive Response Tiering

After analysis, classify each finding into one of four response levels:

| Tier | Action | When to use |
|------|--------|-------------|
| **Ignore** | No action needed | Competitor feature targets a different segment entirely |
| **Monitor** | Track quarterly | Could become relevant in 6–12 months if they gain traction |
| **Respond** | Address in next roadmap cycle | Meaningful traction exists; the gap is hurting us now |
| **Lead** | Invest significantly and go further | Core to our differentiation — win here or lose the market |

**Critical discipline:** If a competitor does NOT have a feature — investigate **why** before assuming they're behind. It may be a deliberate positioning choice, a technical constraint, or a signal that demand simply doesn't exist at scale. The absence of a feature is a data point, not a gap.

### Competitor Signal Tracker

Monitor five signal types continuously — not just during discovery sprints:

| Signal Type | What to track | Where to look |
|-------------|--------------|---------------|
| **Product** | New features, changelog, App Store updates, version releases | Official blog, release notes, App Store |
| **Pricing** | Plan changes, new tiers, promotions, bundling shifts | Pricing page, web archive snapshots |
| **Marketing** | New landing pages, repositioning, ad campaigns, keyword targeting | SimilarWeb, SpyFu, LinkedIn ads |
| **Hiring** | Open roles → reveals investment direction (e.g., ML Engineer = AI bet) | LinkedIn Jobs, Glassdoor |
| **Customer** | Reviews, churned customer posts, support community topics | G2, Reddit, Twitter/X, churned user interviews |

**Classification — for each signal, decide:**
- **Reactive** — a gap we need to close because it's hurting us now
- **Proactive** — an area where we can move first before they do

**Critical rule:** Talk to churned users specifically. Successful customers never experience the failure modes that cause churn — only churned users reveal those. One churned-user interview is worth ten happy-user interviews for competitive intelligence.

---

## Part 4 — Quantitative Research

Validate that the problem is widespread, not anecdotal.

### Product Analytics — Key Questions

- How often do users encounter this situation? (event frequency)
- What % of users complete the current flow? (funnel conversion)
- Where is the highest drop-off point?
- Which segment suffers most? (cohort breakdown)

### Survey Design Rules

- One idea per question — never combine two thoughts
- Avoid leading questions: instead of "How much does X bother you?" use "Rate X from 1–5"
- Ask about past behaviour, not hypothetical intent
- Always include one open-ended question at the end

### Problem Validation Survey Template

```
1. How often do you [describe the situation]?
   (Daily / Several times a week / Weekly / Rarely)

2. How much of a problem is this for you?
   (1 = Not a problem, 5 = Serious problem)

3. How do you currently handle this? [open-ended]

4. What would change for you if this problem didn't exist? [open-ended]
```

**NPS baseline (if applicable):** "On a scale of 0–10, how likely are you to recommend [product] to a colleague?" — Detractors (0–6) often name the core problem in follow-up.

---

## Part 5 — Synthesis: Known / Assumed / Unknown

After qualitative and quantitative research, map confidence levels explicitly. This keeps the team honest about what is evidence vs belief.

| What we KNOW (evidence + source) | What we ASSUME (no data yet) | What we DON'T KNOW (open question) |
|----------------------------------|------------------------------|-------------------------------------|
| [Fact — interview / analytics] | [Assumption to validate] | [Question to answer before PRD] |

---

## Part 5.5 — Assumption Mapping

Map and prioritise your assumptions before writing hypotheses. This keeps the team honest about what's evidence vs belief — and flags critical risks before they reach the PRD.

### 4-Category Framework

| Category | Question | Example assumption |
|----------|----------|--------------------|
| **Desirability** | Do users actually want this? | "Sales reps want AI-generated call summaries" |
| **Feasibility** | Can we build it technically? | "We can process audio in <2 seconds on current infra" |
| **Viability** | Does it make business sense? | "Users will pay $20/mo more for this feature" |
| **Usability** | Can users figure out how to use it? | "Reps will adopt the new flow without training" |

### Assumption Prioritisation

For each assumption, score:
- **Impact** (1–5): How badly does the project fail if this assumption is wrong?
- **Confidence** (1–5): How sure are we right now?

> `Priority = Impact − Confidence`

Higher Priority score = validate first. Negative score = low risk, can proceed.

| Assumption | Category | Impact (1–5) | Confidence (1–5) | Priority | Action |
|------------|----------|--------------|------------------|----------|--------|
| [Assumption] | Desirability | | | | Validate / Proceed |

### 🚨 CRITICAL Flag

> If **Impact ≥ 4** AND **Confidence ≤ 2** → **STOP. Validate this assumption before writing the PRD.**

A CRITICAL assumption that turns out wrong will invalidate the entire solution. No amount of good execution rescues a wrong assumption.

**Validation methods by category:**

| Category | Fast validation method |
|----------|----------------------|
| Desirability | 3–5 user interviews, fake door test, landing page with signup |
| Feasibility | Technical spike (1–3 days), proof of concept |
| Viability | Pricing survey (Van Westendorp), willingness-to-pay interview |
| Usability | Paper prototype test, 5-second test, moderated walkthrough |

---

## Part 6 — Hypotheses & Problem Statement

### Testable Hypothesis Format

For each key assumption from the table above:
> "We believe that **[user segment]** experiences **[problem]** because **[assumption]**. We'll know this is true if **[measurable signal]**."

Example:
> "We believe that sales reps lose deals in follow-ups because they lack a quick view of prior interactions. We'll know this is true if >60% of surveyed reps report spending 5+ minutes searching history before calls."

### Problem Statement Template

Synthesise everything into one statement:
> "Users who **[context]** struggle to **[obstacle]** when trying to **[goal]**, which results in **[negative outcome — user + business]**."

This statement should be:
- Grounded in evidence (at least one interview + one data point)
- Focused on ONE core problem (not a list)
- Free of solution language ("they need a button that...")

### Scope Definition — What This Problem Is NOT

Explicitly list what this discovery effort does NOT cover. This prevents scope creep before the PRD even starts.

---

## Gate Conditions — When to Move to Stage 2

Only proceed to Strategy & Prioritization when ALL of the following are true:

- [ ] Minimum 5 interviews conducted — patterns are repeating
- [ ] At least one quantitative data point (survey, analytics, support tickets)
- [ ] Problem Statement is written and reviewed
- [ ] Target audience is specific (not "all users")
- [ ] Known / Assumed / Unknown table is filled
- [ ] At least one testable hypothesis is formulated
- [ ] Competitive context is documented (even if brief)

If any condition is unmet, continue research or explicitly note the gap as a risk in `00_context.md`.

---

## Output Format — `_workspace/01_research.md`

```markdown
# Stage 1: Discovery & Problem Definition

## Problem Statement
[One statement using the template above — evidence-backed]

## Target Users
- Primary segment: [who + size estimate]
- Secondary segment: [who]

## JTBD Statements
1. When [situation], I want to [outcome], so that [motivation]
   — Frequency: Daily/Weekly | Severity: High/Medium/Low
2. ...

## Key Pain Points
- [Pain point 1] — Severity: High | Frequency: Daily
  Evidence: [interview quote or data source]
- ...

## Verbatim Quotes
- "[Exact quote]" — [role, context]
- ...

## Competitive Landscape
| Criterion | Our product | Competitor A | Competitor B |
|-----------|-------------|--------------|--------------|
| ... | | | |

Key insight from competitor analysis:
- Opportunity: [repeated complaint in competitor reviews]
- Table stakes: [what competitors do well that we must match]

## Quantitative Signal
- [Metric / survey result / analytics finding]
- Sample size: [N]

## Known / Assumed / Unknown
| Known | Assumed | Unknown |
|-------|---------|---------|
| ... | ... | ... |

## Hypotheses to Validate
1. We believe [X] because [Y]. Signal: [Z]
2. ...

## Out of Scope (This Problem Is NOT)
- [Out of scope item 1]
- ...

## Gate Conditions Status
- [x] 5+ interviews conducted
- [x] Quantitative data point exists
- [x] Problem Statement written
- [ ] ... (list any unmet conditions as risks)

## Recommended Next Steps Before Stage 2
- [Any remaining validation actions]
```
