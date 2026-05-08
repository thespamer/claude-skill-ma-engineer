# Commercial Due Diligence Playbook

> **Purpose:** Financial DD explains what happened. Commercial DD shows what *will* happen.
> Validate the assumptions behind the valuation multiple — not just accept management's projections.

---

## 1. Market Sizing & Growth Validation

### TAM / SAM / SOM Framework
```
TAM (Total Addressable Market)  — the full market if 100% share
SAM (Serviceable Addressable Market) — realistic segment given product + geography
SOM (Serviceable Obtainable Market) — realistic share in 3–5 year horizon

Red flag: Management TAM = "Global software market" ($500B)
Good sign: Management TAM = defined by ICP, pricing band, and geography
```

### How to Validate Market Growth Claims
- Cross-reference management's growth rate claim against:
  - Independent analyst reports (Gartner, IDC, Forrester for tech)
  - Public comparable companies' revenue growth trajectories
  - VC/PE investment activity in the segment (proxy for perceived market growth)
- Flag if projected growth > 2x the documented industry rate without clear justification

---

## 2. Customer Quality & Revenue Durability

### Customer Concentration Risk (PE Standard)
A customer representing more than 10% of revenue is a deal risk unless structurally tied to the product. Concentration across a single segment increases exposure to sector-specific downturns.

```python
import pandas as pd

def customer_concentration_analysis(df: pd.DataFrame,
                                     customer_col: str,
                                     arr_col: str) -> dict:
    """
    Standard PE-grade customer concentration analysis.
    df: one row per customer with ARR/revenue column.
    """
    total_arr = df[arr_col].sum()
    df = df.sort_values(arr_col, ascending=False).copy()
    df["pct_of_arr"] = df[arr_col] / total_arr * 100
    df["cumulative_pct"] = df["pct_of_arr"].cumsum()

    top1  = df.iloc[0][arr_col] / total_arr * 100
    top5  = df.head(5)[arr_col].sum() / total_arr * 100
    top10 = df.head(10)[arr_col].sum() / total_arr * 100

    concentration_risk = (
        "🔴 Critical" if top1 > 20 else
        "🔴 High"     if top5 > 50 else
        "🟡 Medium"   if top10 > 60 else
        "🟢 Low"
    )

    return {
        "total_arr": total_arr,
        "top_1_customer_pct": round(top1, 1),
        "top_5_customers_pct": round(top5, 1),
        "top_10_customers_pct": round(top10, 1),
        "concentration_risk": concentration_risk,
        "top_10_customers": df.head(10)[[customer_col, arr_col, "pct_of_arr"]].to_dict("records")
    }
```

### NRR / GRR Cohort Analysis
```python
def cohort_nrr_analysis(df: pd.DataFrame) -> pd.DataFrame:
    """
    df columns: customer_id, cohort_year, arr_start, arr_current
    Computes NRR per cohort to detect retention degradation in older cohorts.
    """
    df["nrr"] = df["arr_current"] / df["arr_start"] * 100
    cohort_summary = df.groupby("cohort_year").agg(
        customers=("customer_id", "count"),
        starting_arr=("arr_start", "sum"),
        current_arr=("arr_current", "sum"),
        avg_nrr=("nrr", "mean")
    ).reset_index()
    cohort_summary["cohort_nrr"] = cohort_summary["current_arr"] / cohort_summary["starting_arr"] * 100

    # Flag: declining NRR in older cohorts = product-market fit erosion
    cohort_summary["flag"] = cohort_summary["cohort_nrr"].apply(
        lambda x: "🔴 Churn risk" if x < 85 else ("🟡 Watch" if x < 100 else "🟢 Healthy")
    )
    return cohort_summary
```

### Key Revenue Quality Metrics

| Metric | Healthy SaaS | Warning | Critical |
|---|---|---|---|
| Net Revenue Retention (NRR) | >110% | 90–110% | <90% |
| Gross Revenue Retention (GRR) | >85% | 75–85% | <75% |
| Top customer as % of ARR | <10% | 10–20% | >20% |
| Top 5 customers as % of ARR | <30% | 30–50% | >50% |
| Logo churn rate (annual) | <10% | 10–20% | >20% |
| CAC Payback Period | <18 months | 18–36 months | >36 months |

---

## 3. Competitive Positioning & Moat Analysis

### Right to Win Framework
Assess on each dimension: **Strong / Adequate / Weak**

1. **Product differentiation** — What features are genuinely hard to replicate?
   - Configuration complexity → switching costs
   - Integration stickiness → churn resistance
   - Data network effects → value compounds with use

2. **Pricing power** — Can they raise prices? Have they recently?
   - Review price change history vs. churn impact
   - Compare pricing to direct competitors

3. **Win/loss data** — Who do they lose to? Why?
   - Request win/loss reports or CRM data from last 12 months
   - Red flag: losing to free/open-source alternatives → race to zero

4. **New entrant risk** — Is anyone attacking from an adjacent category with a different cost structure?

### Competitive Moat Scorecard (Harvey Balls)
| Dimension | Score (0–4) | Notes |
|---|---|---|
| Switching costs | ○○○○ | |
| Network effects | ○○○○ | |
| IP / patents | ○○○○ | |
| Brand / trust | ○○○○ | |
| Regulatory moat | ○○○○ | |
| Data advantage | ○○○○ | |
| **Total / 24** | | |

---

## 4. Go-to-Market (GTM) Validation

### Sales Pipeline Quality
- Pipeline coverage ratio: healthy = 3x quota
- Stage-by-stage conversion rates (flag if they've never tracked this)
- Average sales cycle length — has it been increasing? (signal of harder market)
- Quota attainment: what % of reps hit quota last year?

### GTM Red Flags
- [ ] ARR concentrated in founder-led deals (not repeatable)
- [ ] Sales team tenure <12 months average (churned institutional knowledge)
- [ ] No documented ICP (Ideal Customer Profile)
- [ ] Pipeline generated mostly inbound — no outbound motion (fragile at scale)
- [ ] NRR expansion driven by price increases on captive customers, not genuine upsell

---

## 5. Commercial DD Output Template

```
COMMERCIAL DILIGENCE SUMMARY
Target: [Company]  |  Analyst: Juliano  |  Date: [Date]

MARKET
  TAM validated: $[X]B  |  Growth rate: [Y]%  |  Source: [Analyst / Comps]
  Management claim vs. validated: [delta]

REVENUE QUALITY
  ARR: $[X]M  |  NRR: [Y]%  |  GRR: [Z]%
  Top customer concentration: [%]
  Cohort health: [improving / stable / deteriorating]

COMPETITIVE MOAT
  Moat score: [X/24]  |  Primary moat: [switching costs / network / IP / none]
  Primary competitor: [Name]  |  Win rate vs. them: [%]

GTM HEALTH
  Pipeline coverage: [X]x  |  Quota attainment: [%]
  Biggest GTM risk: [one sentence]

OVERALL REVENUE DURABILITY: 🟢 Strong / 🟡 Moderate / 🔴 Fragile

KEY RISKS REQUIRING PRICE ADJUSTMENT OR EARNOUT:
  1. [Risk] — Recommended action: [Action]
```
