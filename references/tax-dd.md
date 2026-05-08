# Tax Due Diligence Playbook

> **Scope:** Identify tax liabilities that affect purchase price, deal structure, and post-close obligations.
> Tax DD is a specialist workstream — always validate findings with a qualified tax advisor.
> This module gives the operator the analytical framework to ask the right questions and quantify exposure.

---

## 1. Asset Purchase vs. Stock Purchase — Tax Decision Matrix

This is one of the most consequential decisions in deal structuring. Tax treatment differs fundamentally.

| Dimension | Asset Purchase | Stock Purchase |
|---|---|---|
| Buyer tax basis | Step-up to fair value → higher depreciation | Carryover basis → no immediate benefit |
| NOL carryforwards | Generally forfeited | Inherited (subject to Section 382 limits) |
| Seller preference | Usually disfavored (ordinary income) | Preferred (capital gains treatment) |
| Hidden liabilities | Buyer can select which to assume | Buyer inherits ALL liabilities (known + unknown) |
| Contract transfers | Each contract needs new assignment | Contracts transfer automatically (but CoC clauses triggered) |
| Complexity | Higher — individual asset transfer | Lower — single ownership transfer |
| Best for buyer when | Target has significant depreciable assets | Target has valuable NOLs or clean liability profile |

**Rule of thumb:** If target has meaningful NOLs and a clean litigation profile → stock purchase. If target has significant depreciable assets and unknown liabilities → asset purchase.

---

## 2. Net Operating Loss (NOL) Carryforward Analysis

NOLs are tax-saving assets that can be acquired — but they come with restrictions.

### IRC Section 382 (US) — Critical for Stock Purchases
When >50% ownership change occurs (which it does in most acquisitions):
- Annual NOL usage is **capped** at: `Equity Value × IRS Long-Term Tax-Exempt Rate`
- Example: Target equity value = $50M, IRS rate = 4% → max NOL use = $2M/year
- This cap can dramatically reduce the value of large NOL positions

### NOL Valuation
```python
def nol_value(nol_balance: float,
              equity_value: float,
              irs_rate: float,
              tax_rate: float,
              discount_rate: float,
              years: int = 10) -> float:
    """
    Estimate NPV of NOL tax shield under Section 382.
    nol_balance: total NOL carryforward ($)
    equity_value: target equity value for Section 382 limit ($)
    irs_rate: IRS long-term tax-exempt rate (e.g., 0.04)
    tax_rate: combined federal + state tax rate (e.g., 0.25)
    discount_rate: buyer's WACC
    """
    annual_limit = equity_value * irs_rate
    annual_shield = min(annual_limit, nol_balance / years) * tax_rate

    npv = sum(annual_shield / (1 + discount_rate)**t for t in range(1, years + 1))
    nol_used = min(annual_limit * years, nol_balance)
    unused_nol = nol_balance - nol_used

    return {
        "nol_balance": nol_balance,
        "annual_limit_section_382": annual_limit,
        "annual_tax_shield": annual_shield,
        "npv_of_nol": round(npv, 0),
        "unused_nol_at_expiry": round(unused_nol, 0)
    }

# Example
result = nol_value(
    nol_balance=30_000_000,   # $30M NOL
    equity_value=50_000_000,  # $50M equity value
    irs_rate=0.04,
    tax_rate=0.25,
    discount_rate=0.12
)
```

### NOL Red Flags
- Prior ownership changes may have already triggered Section 382 limits (check cap table history)
- State NOL rules vary significantly — some states don't conform to federal rules
- NOLs from pre-revenue period of a startup may have limited utility

---

## 3. Tax Returns & Filing Review (Last 3 Years + Open Years)

### Documents to Request
- [ ] Federal income tax returns (3 most recent + all open years)
- [ ] State and local income tax returns for all jurisdictions where company has nexus
- [ ] Payroll tax filings (941s, state equivalents)
- [ ] Sales and use tax filings (by state — especially post-Wayfair for SaaS)
- [ ] Any IRS or state audit correspondence, open disputes, or IDRs (Information Document Requests)
- [ ] Transfer pricing documentation (if any intercompany / cross-border transactions)
- [ ] R&D tax credit calculations and supporting documentation

### Key Areas to Scrutinize
1. **Book vs. tax income gap** — large unexplained differences → aggressive accounting or errors
2. **Deferred tax liabilities** — will these accelerate post-close?
3. **R&D credit claims** — are they documented and defensible under IRC Section 41?
4. **State nexus** — does company have undisclosed economic nexus in states they're not filing?
5. **Sales tax exposure** (SaaS) — many states now tax SaaS; check if company has collected and remitted

---

## 4. Transfer Pricing (International / Multi-Entity)

Applies when target has entities in multiple countries or intercompany transactions.

### Red Flags
- Intercompany transactions priced without contemporaneous documentation
- IP held in low-tax jurisdiction with royalties charged to operating entity (BEPS scrutiny)
- Management fees charged between entities without documented service agreements
- Cost-sharing arrangements not properly documented under Treas. Reg. §1.482-7

### Risk Quantification
Transfer pricing adjustments can be massive — flag any intercompany flows >$1M/year for specialist review.

---

## 5. SaaS-Specific Tax Issues

### Sales Tax on Software (Post-Wayfair, 2018)
- Physical nexus no longer required for sales tax obligation
- Economic nexus thresholds vary by state (typically $100K revenue or 200 transactions)
- SaaS taxability varies by state: fully taxable (TX, NY), not taxable (CA on some SaaS), partially taxable
- **Exposure formula:** `[Revenue per state] × [% taxable] × [State rate] × [Years uncollected]`
- Voluntary Disclosure Agreements (VDAs) can limit back-period exposure — often worth pursuing pre-close

### Payroll Tax (Remote Work / Work-from-Anywhere)
Post-pandemic: many SaaS companies have employees in states where they haven't established payroll tax accounts.
- Each remote employee can create nexus AND payroll tax withholding obligations
- Request list of all employee work locations and cross-reference with payroll filings

---

## 6. Tax Structuring Opportunities (Value Creation)

### Step-Up in Asset Basis (Asset Deal or 338(h)(10) Election)
- In an asset deal, buyer gets stepped-up basis → increased depreciation/amortization
- Reduces future taxable income → meaningful NPV benefit
- Model impact: `[Fair value - Book value] × [Tax rate] / [Discount rate]`

### Purchase Price Allocation (ASC 805)
Tax treatment of each asset class affects post-close deductions:
| Asset Class | Amortization Period |
|---|---|
| Class I: Cash | Immediate |
| Class V: Equipment | 5–7 years (MACRS) |
| Class VI: Patents, IP | 15 years (IRC §197) |
| Class VII: Goodwill | 15 years (IRC §197) |
| Customer lists | 15 years (IRC §197) |

Negotiating more value to shorter-lived assets = faster tax deductions for buyer.

---

## 7. Tax DD Output Template

```
TAX DILIGENCE SUMMARY
Target: [Company]  |  Analyst: Juliano  |  Date: [Date]

DEAL STRUCTURE RECOMMENDATION
  Preferred structure: [Asset / Stock / 338(h)(10) election]
  Primary reason: [Tax basis step-up / NOL preservation / Liability isolation]

TAX ATTRIBUTES
  NOL carryforward: $[X]M
  Section 382 annual limit: $[X]M/year → NPV of NOL: $[X]M
  R&D credits: $[X]M (defensibility: High / Medium / Low)

KEY EXPOSURES IDENTIFIED
  Sales tax (uncollected, [X] states): $[X]M estimated
  Payroll nexus (unregistered states): $[X]M estimated
  Transfer pricing risk: None / Low / Medium → $[X]M
  Open audits / IRS correspondence: [describe]

TOTAL QUANTIFIED TAX EXPOSURE: $[X]M
RECOMMENDED TREATMENT: [Price reduction / Tax indemnity in SPA / Escrow / RWI tax endorsement]
```
