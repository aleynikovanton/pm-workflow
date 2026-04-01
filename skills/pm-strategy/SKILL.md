---
name: PM Strategy & Prioritization
description: This skill should be used when the user asks to "prioritize features", "create a product strategy", "score with RICE", "apply MoSCoW", "align with OKRs", "make a roadmap", "decide what to build next", "balance quick wins vs strategic bets", "get stakeholder alignment", "define product vision", or needs to figure out whether and when to build a feature. Activates for Stage 2 of the PM pipeline.
version: 1.0.0
---

# Strategy & Prioritization

Stage 2 of the PM pipeline. Takes problem definition from Stage 1 and determines if/when/how it fits into the product strategy.

## Core Questions This Stage Answers

1. Does this problem align with our long-term vision and OKRs?
2. Is this the right time to solve it?
3. How does it compare to other things we could build?
4. Who needs to approve this before we go deeper?

---

## Framework 1: OKR Alignment

Map the problem/solution to existing Objectives and Key Results:

| OKR | How this feature contributes | Strength of contribution |
|-----|------------------------------|--------------------------|
| Objective: [X] | KR: [Y] — this feature moves it by [Z%] | High / Medium / Low |

If no OKR maps to this problem — either update OKRs or reconsider priority.

### OKR Anti-Patterns (avoid these)

| Anti-pattern | What it looks like | Why it's a problem |
|---|---|---|
| **Tasks as KRs** | "Launch feature X by Q3" | A task, not a measurable result — you can complete it and still miss the goal |
| **Vanity metrics** | "Reach 1M pageviews" | Looks impressive, doesn't link to business value or user outcome |
| **Binary KRs** | "Complete the migration: Yes/No" | No gradient — you can't see progress until it's done or not |
| **Missing baseline** | "Increase retention" (no starting number) | Without a baseline, you can't measure whether the KR moved at all |

**Target attainment: 0.7 is the sweet spot.** Consistently hitting 1.0 means OKRs were set too conservatively. Consistently hitting 0.3 means they're disconnected from reality. 0.7 signals ambitious but grounded goal-setting.

---

## Framework 2: RICE Scoring

Score each candidate initiative:

**RICE = (Reach × Impact × Confidence) / Effort**

| Factor | Definition | Scale |
|--------|-----------|-------|
| **Reach** | How many users affected per quarter | # of users |
| **Impact** | How much it moves the needle per user | 3=massive, 2=high, 1=medium, 0.5=low, 0.25=minimal |
| **Confidence** | How sure are we about Reach and Impact | 100%=high, 80%=medium, 50%=low |
| **Effort** | Person-months to build | # person-months |

Calculate RICE score for each initiative, then apply the Strategic Alignment layer.

### Strategic Alignment Layer

After calculating RICE, score each initiative on strategic type:

| Alignment Type | Description | Multiplier |
|---|---|---|
| **Market Expansion** | Opens a new segment or geography | 4 |
| **Core Business** | Strengthens the main product value prop | 3 |
| **Competitive Defense** | Closes a critical gap vs. competitors | 2 |
| **Innovation** | Exploratory / future-positioning bet | 1 |

> `Combined Score = RICE + (Alignment × 10)`

Rank by Combined Score, then place into the strategic quadrant:

| | High RICE | Low RICE |
|---|---|---|
| **High Alignment** | **Now** — build this quarter | **Next** — invest to improve feasibility |
| **Low Alignment** | **Later** — useful but not strategic | **Drop** — deprioritise or kill |

---

## Framework 3: MoSCoW Prioritization

Classify all features/tasks:

- **Must Have** — critical for launch, without this the product fails its purpose
- **Should Have** — important but not critical, can ship v1 without
- **Could Have** — nice to have, include if time/resources allow
- **Won't Have (this time)** — explicitly out of scope for this cycle

---

## Framework 4: Portfolio Balance

Balance the initiative portfolio across:

| Type | Description | Target % |
|------|-------------|----------|
| **Quick Wins** | High impact, low effort — ship fast | 20-30% |
| **Strategic Bets** | High impact, high effort — build the future | 40-50% |
| **Maintenance** | Low impact, low effort — keep the lights on | 10-20% |
| **Debt** | Low impact, high effort — avoid or defer | <10% |

---

## Framework 5: Success Metrics Frameworks

### Which Framework to Use?

| Situation | Recommended Framework |
|-----------|----------------------|
| Early-stage growth, acquisition focus | AARRR (Pirate Metrics) |
| UX redesign or onboarding improvement | HEART (Google) |
| North Star definition / executive reporting | NSM + Input Metrics |
| Broad product health review | AARRR + HEART combined |

---

### AARRR Funnel

| Stage | Core Question | Example Metrics |
|-------|--------------|----------------|
| **Acquisition** | How do users find us? | Signups, CAC, channel attribution |
| **Activation** | Do users reach their first "aha moment"? | Activation rate, time-to-value |
| **Retention** | Do users come back? | D1/D7/D30 retention, WAU/MAU ratio |
| **Revenue** | Do users pay? | MRR, ARPU, conversion to paid, LTV |
| **Referral** | Do users bring others? | NPS, K-factor, referral rate |

---

### HEART Framework (Google) — for UX and onboarding features

| Dimension | Measures | Example Metric |
|-----------|----------|---------------|
| **Happiness** | User satisfaction | CSAT, NPS, in-app rating |
| **Engagement** | Depth of usage | Sessions/week, feature adoption rate |
| **Adoption** | New users starting to use a feature | % of active users triggering the feature |
| **Retention** | Users continuing to use the feature | Feature retention at D30 |
| **Task Success** | Goal completion | Task completion %, error rate |

Use **Goals → Signals → Metrics (GSM)**: define what success looks like → what user behaviour signals it → what metric captures that signal.

---

### Retention Curve Diagnostic Patterns

| Pattern | Shape | Diagnosis | Action |
|---------|-------|-----------|--------|
| **Onboarding problem** | Sharp D1–D7 drop → very low plateau | Users don't reach activation | Fix onboarding before growing acquisition |
| **Healthy core audience** | Moderate drop → stable plateau ≥15% | Core segment is retained | Focus on growing top-of-funnel |
| **Engagement decay** | Gradual slope, never stabilises | Value proposition unclear | Improve feature discovery and habit loops |
| **Champion pattern** | Steep drop + high plateau (≥30%) | Power users love it; casual users churn immediately | Build segmented onboarding paths |

---

---

## Framework 6: Kano Model

Use Kano when you need to classify features by their relationship to user satisfaction — not just by effort or revenue impact.

### 5 Feature Categories

| Category | Description | Satisfaction if present | Satisfaction if absent |
|----------|-------------|------------------------|----------------------|
| **Basic (Must-be)** | Expected by default — users don't notice them when present | Neutral | Very dissatisfied |
| **Performance (Linear)** | More = better; satisfaction scales with quality | Increases linearly | Decreases linearly |
| **Excitement (Delighter)** | Unexpected; creates delight when present | Very satisfied | Neutral (not expected) |
| **Indifferent** | Users don't care either way | Neutral | Neutral |
| **Reverse** | A feature some users hate | Dissatisfied (for that segment) | Neutral |

### Key Kano Insights

- **Basic features cannot create competitive advantage** — they only prevent dissatisfaction. Never sacrifice them for Excitement features.
- **Excitement features decay over time** — today's delighter becomes tomorrow's Basic (e.g., free shipping, dark mode).
- **Performance features are where you compete** — speed, reliability, depth of functionality.

### When to Use Which Framework

| Situation | Best Framework |
|-----------|---------------|
| Comparing many initiatives for ranking | RICE |
| Deciding scope for a sprint or release | MoSCoW |
| Understanding user satisfaction dynamics | Kano |
| Aligning with company strategy | OKR Alignment + Strategic Alignment layer |
| Balancing portfolio across types of work | Portfolio Balance |

---

## Stakeholder Alignment Checklist

Before moving to PRD, confirm:
- [ ] Engineering lead has reviewed feasibility at high level
- [ ] Design lead is aware and has capacity
- [ ] Business/legal/compliance concerns identified
- [ ] Executive sponsor signed off on priority
- [ ] Customer success / sales aware (if customer-facing)

---

## SaaS Financial Metrics Reference *(for B2B or revenue-impacting decisions)*

Use when estimating the revenue impact of a prioritization choice or justifying a build decision to leadership.

| Metric | Formula | What it tells you |
|--------|---------|-------------------|
| **MRR** | Sum of all monthly recurring revenue | Current revenue run-rate |
| **ARR** | MRR × 12 | Annualised revenue baseline |
| **Churn Rate** | Lost MRR ÷ Starting MRR × 100 | Revenue retention health |
| **LTV** | ARPU ÷ Monthly Churn Rate | Expected lifetime value of a customer |
| **CAC** | Total S&M spend ÷ New customers acquired | Cost to acquire one customer |
| **LTV:CAC Ratio** | LTV ÷ CAC | Unit economics health (healthy = ≥3:1) |
| **NRR** | (Starting MRR + Expansion − Contraction − Churn) ÷ Starting MRR | Revenue quality; >100% = growing without new customers |
| **Rule of 40** | Revenue Growth % + Profit Margin % | Balanced growth vs. profitability (target ≥40) |
| **Magic Number** | Net New ARR ÷ Prior Quarter S&M Spend | Sales efficiency (target ≥0.75) |

---

---

## AI Product Strategy (when building AI-powered features)

Apply these principles when the initiative involves AI/ML — in addition to standard frameworks above.

### Core Decisions to Make First

**1. Define the Human-AI Boundary**
What should the AI decide autonomously? What requires human confirmation? This is the primary product decision — not model selection.

| AI handles | Human handles |
|---|---|
| [High-confidence, low-stakes actions] | [Low-confidence, high-stakes decisions] |

**2. Design for Squishiness**
Even at 99% accuracy, 1% of interactions will fail. Design the UX assuming AI will be wrong sometimes:
- What does the user see when the AI fails?
- Can the user correct or override it easily?
- Does the failure mode damage trust or is it recoverable?

**3. Build for the Slope, Not the Snapshot**
Today's model limitations will be gone in 6–12 months. Design architecture that can adopt improved models without rebuilding the product.
- Avoid hardcoding model-specific behaviours into core flows
- Build abstraction layers between product logic and model calls

**4. Evals from Day One**
Before shipping any AI feature, define:
- What does "correct" output look like? (eval criteria)
- How will you measure accuracy/quality in production?
- What observability exists to catch regressions?

**5. Flywheels Over First-Mover**
Speed to market matters less than building a data feedback loop:
- Log user corrections and overrides → training signal
- Track where users abandon AI output → quality signal
- Measure where AI saves the most time → value signal

### Common AI PM Mistakes

| Mistake | Better approach |
|---|---|
| AI for AI's sake | Start with a real user problem; AI is the implementation, not the goal |
| Single-model architecture | Use specialised models per task; they outperform one general model |
| Ignoring failure UX | Design error and fallback states before the happy path |
| Skipping evals | Treat evals like unit tests — write them before shipping |
| Over-automation | Keep humans in loops where they add value or catch errors |

---

## Output Format for `_workspace/02_strategy.md`

```markdown
# Stage 2: Strategy & Prioritization

## OKR Alignment
| Objective | Key Result | Contribution |
|-----------|-----------|--------------|
| ... | ... | High/Medium/Low |

## RICE Score
| Initiative | Reach | Impact | Confidence | Effort | RICE Score |
|------------|-------|--------|------------|--------|-----------|
| [This feature] | X | X | X% | X | **XX** |
| [Competing initiative A] | ... | ... | ... | ... | **XX** |

**Winner / Recommended priority:** [Feature name] with RICE score of [X]

## MoSCoW Classification
- **Must Have:** [list]
- **Should Have:** [list]
- **Could Have:** [list]
- **Won't Have:** [list]

## Portfolio Position
Type: Quick Win / Strategic Bet / Maintenance / Debt
Rationale: [why]

## Stakeholder Alignment Status
- [ ] Engineering: [name] — [status]
- [ ] Design: [name] — [status]
- [ ] Business/Legal: [status]
- [ ] Executive: [name] — [status]

## Decision
**Recommendation:** Build now / Build next quarter / Defer / Kill
**Rationale:** [2-3 sentences]

## Open Questions Before PRD
- [Question 1]
- ...
```
