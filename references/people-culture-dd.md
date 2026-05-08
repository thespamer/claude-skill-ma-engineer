# Cultural & People Due Diligence Playbook

> **Why this module exists:**
> Cultural misalignment contributes to ~30% of failed M&As.
> McKinsey: 95% of executives say cultural fit is critical to integration success.
> EY: 75% of people in key roles quit within 3 years post-merger on average.
> This is the most underdone workstream in most deals — and the most predictive of PMI failure.

---

## 1. Key Person & Talent Risk Assessment

### Bus Factor Analysis (Who Can't You Lose?)

For each critical individual, score:
- **Knowledge concentration** — are they the only one who understands X?
- **Replaceability** — how long to hire and ramp a replacement?
- **Flight risk** — do they have competing offers, equity fully vested, or visible discontent?

```python
def key_person_risk_score(people: list[dict]) -> list[dict]:
    """
    Each person dict: {name, role, knowledge_concentration (1-5),
                       replaceability_months, equity_pct_vested, tenure_years}
    Returns scored and sorted list.
    """
    for p in people:
        score = 0
        score += p["knowledge_concentration"] * 2          # 0–10
        score += min(p["replaceability_months"] / 3, 5)    # 0–5
        score += (1 - p["equity_pct_vested"] / 100) * 3   # 0–3 (unvested = stays)
        score -= min(p["tenure_years"] / 2, 3)             # -3–0 (long tenure = less risk)
        p["risk_score"] = round(score, 1)
        p["risk_label"] = (
            "🔴 Critical" if score > 12 else
            "🟡 High"    if score > 8  else
            "🟢 Moderate"
        )
    return sorted(people, key=lambda x: x["risk_score"], reverse=True)
```

### Retention Package Design
For 🔴 Critical individuals identified above, model retention bonus:
```
Typical structure: 12–24 month stay bonus
Amount: 0.5–2x annual base salary
Trigger: Employment + performance through integration milestone
Source: Acquisition price holdback or integration budget
```

---

## 2. Organizational Culture Assessment

### Cultural Comparison Matrix (12 Levers)
Rate each dimension for Acquirer vs. Target: **1 (Low) → 5 (High)**

| Cultural Lever | Acquirer | Target | Gap | Risk |
|---|---|---|---|---|
| Decision-making speed | | | | |
| Hierarchy / flatness | | | | |
| Risk tolerance | | | | |
| Customer obsession | | | | |
| Engineering culture | | | | |
| Transparency / communication | | | | |
| Compensation philosophy | | | | |
| Remote vs. in-office | | | | |
| Performance management rigor | | | | |
| Innovation vs. process focus | | | | |
| Diversity & inclusion maturity | | | | |
| Mission / purpose alignment | | | | |

**Scoring:**
- Gap 0–1: Low risk
- Gap 2–3: Proactive management needed
- Gap 4: Integration blocker — address in Day 1 plan

### Red Flag Signals (Observable Pre-Close)
- [ ] Leaders give conflicting answers about company vision or values
- [ ] High voluntary turnover in last 12 months (>20% annual rate)
- [ ] No documented values or mission — or ones no one can recite
- [ ] Engineering and product teams in open conflict
- [ ] Founder still operational but with no defined post-close role
- [ ] "We're a family here" language → often resistance to performance management
- [ ] Glassdoor rating <3.5 with recent negative trend

---

## 3. Workforce Composition & HR Compliance

### Headcount Analysis
```python
def headcount_cost_analysis(df: pd.DataFrame) -> dict:
    """
    df columns: employee_id, department, role_level, base_salary,
                bonus_target, benefits_pct, contractor (bool)
    """
    df["total_comp"] = df["base_salary"] * (1 + df["bonus_target"]/100)
    df["loaded_cost"] = df["total_comp"] * (1 + df["benefits_pct"]/100)

    summary = df.groupby("department").agg(
        headcount=("employee_id", "count"),
        avg_base=("base_salary", "mean"),
        total_loaded_cost=("loaded_cost", "sum")
    )
    summary["pct_of_total_cost"] = (
        summary["total_loaded_cost"] / summary["total_loaded_cost"].sum() * 100
    )
    contractors = df[df["contractor"] == True]

    return {
        "total_headcount": len(df),
        "contractor_count": len(contractors),
        "contractor_pct": len(contractors) / len(df) * 100,
        "total_people_cost_annual": df["loaded_cost"].sum(),
        "by_department": summary.to_dict()
    }
```

### HR Compliance Checklist
- [ ] All employees have signed offer letters and NDAs
- [ ] Non-compete agreements reviewed for enforceability (varies widely by jurisdiction)
- [ ] No pending EEOC / labor board charges
- [ ] Worker classification: any contractors who should be employees? (misclassification = back-pay liability)
- [ ] Payroll taxes current in all operating states/countries
- [ ] Equity plan documents complete: option grants, 83(b) elections, vesting schedules
- [ ] Any deferred compensation plans (Section 409A compliance in US)
- [ ] Benefits plans transferable post-close or need to be re-established?
- [ ] Any union / collective bargaining agreements?
- [ ] Visa / work authorization status of key employees (H-1B, L-1 — transfers on acquisition?)

---

## 4. Founder & Leadership Transition Planning

### Founder Assessment Questions (Pre-Close Diligence)
1. What is the founder's post-close role? (Operator, advisor, exit?)
2. Is founder's compensation above market? (Adjust in EBITDA bridge)
3. Does the founder have operational successors, or is everything in their head?
4. What is the founder's emotional state about selling? (Seller's remorse = integration nightmare)
5. Does the founder have veto rights or board seats that survive closing?

### Leadership Role Decisions (Day 1 Readiness)
```
Framework: ACE Assessment
- Ability — can they do the job in the new org?
- Commitment — do they want to stay?
- Engagement — will they drive the new agenda or resist it?

Outcome options:
- Retain in current role
- Retain in adjusted role
- Transition (severance + knowledge transfer plan)
- Immediate exit (pre-close if possible)
```

---

## 5. Change Management & Communication Plan

### Announcement Sequence (Best Practice)
1. **Leadership team** — 1 day before announcement (confidential)
2. **All employees** — Day 0 (closing day), synchronous if possible
3. **Key customers** — Day 0 or 1, personalized outreach from CEO
4. **Vendors / partners** — Week 1
5. **Public announcement** — Coordinated with employee and customer comms

### Communication Principles (From McKinsey PMI Research)
- Over-communicate: employees fill information vacuums with fear
- Be specific: vague statements ("your jobs are safe") erode trust faster than honest uncertainty
- Name the integration lead on Day 1 — absence of a clear owner signals chaos
- Give a 30-day update cadence: one all-hands per month through Day 100

---

## 6. People DD Output Template

```
PEOPLE & CULTURE DILIGENCE SUMMARY
Target: [Company]  |  Analyst: Juliano  |  Date: [Date]

HEADCOUNT
  Total: [X]  |  FTE: [X]  |  Contractors: [X] ([Y]% — misclassification risk? Y/N)
  Total loaded people cost: $[X]M/year
  Avg tenure: [X] years  |  Voluntary turnover (LTM): [X]%

KEY PERSON RISK
  🔴 Critical: [Name] — [Role] — Risk: [Why]
  🟡 High: [Name] — [Role]
  Recommended retention budget: $[X]K

CULTURAL FIT
  Overall gap score: [X/60]
  Biggest gap: [Lever] — [Acquirer score] vs. [Target score]
  Integration approach: [Absorption / Preservation / Transformation / Hold separate]

FOUNDER SITUATION
  Post-close role: [Defined / TBD — risk if TBD]
  Emotional readiness: [High / Medium / Low]
  Operational dependency: [High / Medium / Low]

TOP INTEGRATION RISKS
  1. [Risk] — Recommended action: [Action]
  2. [Risk] — Recommended action: [Action]
```
