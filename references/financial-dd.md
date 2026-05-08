# Financial Due Diligence Playbook

## Documents to Request (Last 3 Years + YTD)

### Income Statement
- Monthly P&L by department/cost center
- Revenue breakdown: ARR, MRR, one-time, services, geography
- SG&A detail by line item (not just total)
- R&D spend (capitalized vs. expensed)
- COGS detail: hosting, support, third-party

### Balance Sheet
- Deferred revenue schedule (waterfall by year)
- Accounts receivable aging (flag >90 days)
- Accounts payable aging
- Debt schedule: type, rate, covenants, change-of-control triggers
- Cap table + option pool

### Cash Flow
- FCF bridge (EBITDA → cash)
- Working capital analysis (seasonal patterns?)
- CapEx schedule + planned investments

---

## EBITDA Bridge Construction

```
Reported Net Income
+ Depreciation & Amortization
+ Interest Expense
+ Taxes
= Reported EBITDA

Adjustments:
+ Founder/excess comp above market rate
+ One-time legal/restructuring charges
+ Non-recurring revenue (government grants, etc.)
- One-time revenue (deals not repeatable)
+ Stock-based compensation (if addback desired)
= Adjusted EBITDA

Pro-forma adjustments:
+ Cost synergies (identified, quantified)
+ Revenue synergies (only if high confidence)
= Pro-forma EBITDA
```

---

## SG&A Deep Dive Framework

### Step 1 — Decompose SG&A
Break into:
- **People costs**: salary, benefits, contractors (get headcount x avg comp)
- **Software/SaaS**: full vendor list with annual spend
- **Facilities**: rent, utilities, office
- **Marketing**: paid, content, events, tools
- **G&A overhead**: finance, legal, HR systems, insurance

### Step 2 — Benchmark
| Function | SaaS Benchmark (% of Rev) | Red Flag |
|---|---|---|
| Sales & Marketing | 30–50% (growth stage) / 15–25% (mature) | >55% |
| R&D | 15–25% | <10% (underinvesting) |
| G&A | 8–15% | >20% |
| Total SG&A | 45–70% growth / 30–45% mature | |

### Step 3 — Overlap Analysis (vs. acquirer)
For each SG&A vendor/line:
- Does acquirer already have this? → Redundant (flag for elimination)
- Can acquirer's volume get better pricing? → Consolidation opportunity
- Is this best-in-class or can it be replaced by existing stack? → Migration candidate

### Step 4 — Scenario Modeling
| Scenario | Assumption | EBITDA Impact |
|---|---|---|
| Conservative | Eliminate confirmed redundancies | +X% |
| Base | Renegotiate + eliminate obvious overlaps | +Y% |
| Aggressive | Full stack rationalization in 12 months | +Z% |

---

## Red Flags Checklist

- [ ] Revenue concentration: top 3 customers >50% of ARR?
- [ ] Negative NRR (<100%) — churning faster than expanding
- [ ] Deferred revenue declining YoY — demand signal
- [ ] A/R >90 days spike — collection problem or channel stuffing
- [ ] COGS increasing faster than revenue — margin compression
- [ ] R&D as % of rev declining despite growth — tech debt accumulation
- [ ] One-time items >10% of EBITDA — earnings quality risk
- [ ] Key-person dependencies (single engineer on critical system)
- [ ] Undisclosed related-party transactions
