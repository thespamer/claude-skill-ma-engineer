# Legal Due Diligence, Litigation & Risk Allocation Playbook

> **Scope of this module:** Identify legal liabilities that affect valuation, deal structure,
> and closing risk. This is NOT a substitute for legal counsel — it is the operator's
> analytical framework to quantify exposure, flag deal-breakers early, and structure
> protective mechanisms into the purchase agreement before lawyers finalize terms.

---

## 1. Corporate & Governance Review

### Documents to Request
- [ ] Certificate of incorporation, articles, bylaws (current + all amendments)
- [ ] Cap table: shareholders, option pool, warrants, convertible notes
- [ ] Board and shareholder meeting minutes (last 3 years)
- [ ] Shareholder agreements, voting agreements, drag-along/tag-along rights
- [ ] Any rights of first refusal or co-sale agreements
- [ ] List of subsidiaries and their jurisdictions of incorporation

### Red Flags
- Undisclosed share classes with veto or liquidation preferences
- Minority shareholders with blocking rights that could obstruct the deal
- Missing board approvals for material decisions
- Subsidiaries in high-risk jurisdictions (sanctions, high litigation exposure)

---

## 2. Litigation & Contingent Liabilities

### Documents to Request (Bloomberg Law / ABA Standard)

**Active litigation:**
- [ ] List of all pending or threatened lawsuits, domestic and foreign
- [ ] Government investigations (antitrust, SEC, labor, environmental, data privacy)
- [ ] Orders, injunctions, decrees, or judgments currently binding on the company
- [ ] Arbitration proceedings in progress

**Resolved litigation:**
- [ ] Settlements from last 5 years + copies of settlement agreements
- [ ] Waivers of statute of limitations or time extensions
- [ ] Any ongoing monitoring obligations from past consent decrees

**Contingent liabilities (off-balance-sheet):**
- [ ] Guarantees issued on behalf of third parties
- [ ] Indemnification obligations to former officers/directors
- [ ] Product liability claims (pending or historical pattern)
- [ ] Customer SLA penalties or service credit obligations
- [ ] Environmental or regulatory cleanup liabilities

### Litigation Risk Rating Matrix

| Exposure Type | Quantification Method | Deal Impact |
|---|---|---|
| Active lawsuit < $500K | Reserve on balance sheet | Minor |
| Active lawsuit > deal-material | Price reduction or escrow holdback | Major |
| Government investigation | Carve-out + indemnity | Potential deal-breaker |
| Pattern of SLA breaches | Run-rate penalty analysis | NRR / revenue quality risk |
| Tax litigation | Tax DD cross-reference | Price adjustment |
| Employment/labor claims | Headcount analysis | Integration cost |

### Python: Litigation Exposure Summarizer
```python
import anthropic
import json

client = anthropic.Anthropic()

LITIGATION_PROMPT = """
Analyze this legal document (lawsuit filing, settlement, or legal notice) and extract as JSON:
{
  "case_type": "",          // Employment | IP | Contract | Regulatory | Tax | Other
  "status": "",             // Active | Threatened | Settled | Closed
  "claimant": "",
  "claim_summary": "",
  "claimed_amount_usd": 0,  // 0 if not specified
  "estimated_exposure_usd": 0,  // your estimate based on context
  "change_of_control_impact": false,  // does suit accelerate or terminate on CoC?
  "deal_blocker_risk": "",  // None | Low | Medium | High | Critical
  "recommended_action": ""  // e.g. "Escrow holdback", "Price reduction", "Carve-out"
}
"""

def analyze_litigation(text: str) -> dict:
    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=800,
        messages=[{
            "role": "user",
            "content": LITIGATION_PROMPT + f"\n\nDOCUMENT:\n{text[:6000]}"
        }]
    )
    return json.loads(response.content[0].text)

def total_exposure(cases: list[dict]) -> dict:
    active = [c for c in cases if c["status"] == "Active"]
    threatened = [c for c in cases if c["status"] == "Threatened"]
    total = sum(c["estimated_exposure_usd"] for c in active + threatened)
    blockers = [c for c in cases if c["deal_blocker_risk"] in ("High", "Critical")]
    return {
        "total_exposure_usd": total,
        "active_cases": len(active),
        "threatened_cases": len(threatened),
        "deal_blockers": len(blockers),
        "blocker_details": [c["claim_summary"] for c in blockers]
    }
```

---

## 3. Intellectual Property Due Diligence

### Checklist
- [ ] Patent portfolio: registered, pending, lapsed — confirm ownership (assigned to company, not founder personally)
- [ ] Trademarks: registered in all operating jurisdictions?
- [ ] Copyrights: software code ownership confirmed? (work-for-hire agreements with contractors)
- [ ] Trade secrets: documented, protected by NDAs with employees and contractors?
- [ ] Open-source license audit: any GPL/AGPL code in the product? (commercial use restrictions)
- [ ] Third-party licenses: runtime dependencies, APIs, data licenses — transferable on change of control?
- [ ] Domain names: owned by company or founder personally?

### IP Red Flags (Deal-Breakers)
- Founder never formally assigned IP to the company at incorporation
- AGPL-licensed component in a commercial SaaS product (viral license risk)
- Key patent contested or in IPR (inter partes review) proceedings
- Customer data used in ML training without explicit license in ToS

---

## 4. Regulatory & Compliance Review

### General (All Deals)
- [ ] Business licenses and permits: current and valid in all operating jurisdictions?
- [ ] Data privacy: GDPR / CCPA / LGPD compliance documentation
- [ ] Export controls: ITAR, EAR — especially if any US government contracts or international customers
- [ ] Anti-bribery: FCPA/UK Bribery Act compliance (any international operations?)
- [ ] SOC 2 / ISO 27001 / PCI DSS: required by enterprise customers? current certification?

### Industry-Specific Triggers
| Industry | Additional Requirements |
|---|---|
| Fintech / Payments | PCI DSS, money transmitter licenses, BACEN/SEC registration |
| Healthcare / HealthTech | HIPAA, FDA software classification (SaMD?) |
| Defense / GovTech | FedRAMP, ITAR, CMMC |
| Insurance | State insurance licenses, admitted carrier relationships |
| Financial Services | SEC/FINRA registration, broker-dealer licenses |

---

## 5. Employment & HR Legal Risks

### Key Documents
- [ ] Employment agreements for all C-suite and key engineers
- [ ] Non-compete and non-solicit agreements (enforceable in target's jurisdiction?)
- [ ] Independent contractor agreements (misclassification risk?)
- [ ] Equity / option plan + vesting schedules + acceleration triggers on change of control
- [ ] Deferred compensation plans (Section 409A compliance in US deals)
- [ ] Any pending EEOC charges, labor disputes, wrongful termination suits
- [ ] Union/collective bargaining agreements (rare in tech, but check)

### Misclassification Risk (Contractors → Employees)
Back-pay exposure formula:
```
Estimated liability = # of misclassified contractors
                    × avg annual comp
                    × (benefits + payroll taxes ≈ 30%)
                    × years of misclassification
```

---

## 6. Risk Allocation in Deal Structure

### The Three Tools (Market Practice 2024–2025)

**A. Escrow / Holdback**
- Standard: 10–15% of purchase price, held 12–18 months
- Per SRS Acquiom (2023): 90% of deals had at least one escrow; >50% had two or more
- Use multiple escrows to isolate specific risks (e.g., one for general R&W, one for known tax dispute)
- Buyer-controlled holdback = simpler but seller-unfriendly

**B. Representations & Warranties Insurance (RWI)**
- Buy-side RWI: buyer recovers from insurer, not seller — increasingly standard
- Eliminates or reduces escrow (makes deal more attractive to seller)
- Typical premium: 2–4% of policy limit
- Coverage gaps: tax, environmental, pension, forward-looking statements, known issues → need separate treatment
- Survival period extended vs. escrow (often 6 years for fundamental reps)

**C. Earnouts**
- Portion of purchase price contingent on post-close performance (revenue, EBITDA)
- Use when: valuation gap, key-person dependency, unproven growth thesis
- Risk: post-close disputes are extremely common — define metrics precisely

### Recommended Deal Structure by Litigation Exposure

| Litigation Exposure | Recommended Structure |
|---|---|
| Clean (no material issues) | RWI + small general escrow (5%) |
| One known lawsuit < $1M | RWI + specific escrow for that claim |
| Multiple active suits | Price reduction + indemnity carve-out + larger escrow (15%+) |
| Government investigation | Conditional closing (resolve first) or walk-away |
| Systemic IP issues | Deal-breaker or full asset purchase (avoid inheriting liabilities) |

---

## 7. Key Contract Risk in Legal DD

### Change-of-Control Clauses — Deal-Blocker List

Contracts that can kill or delay closing if consent is not obtained:
- Top customer contracts (>10% of ARR) with CoC termination right
- Key SaaS vendor licenses (especially if product is built on them)
- Government contracts (always require novation approval)
- Lease agreements (landlord consent typically required)
- Loan/credit agreements (lender consent, potential acceleration of debt)
- Exclusivity agreements with resellers or channel partners

### Contract Review Priority Order
1. 🔴 Revenue-material customer contracts (top 10 by ARR)
2. 🔴 Any government or regulated-entity contracts
3. 🔴 Debt / credit facilities
4. 🟡 Key vendor/SaaS agreements (infrastructure, payments, identity)
5. 🟡 IP licenses (in-bound and out-bound)
6. 🟢 Standard vendor contracts without CoC clauses

---

## 8. Legal DD Output: Deal Memo Template

```
LEGAL DUE DILIGENCE SUMMARY
Target: [Company]  |  Date: [Date]  |  Analyst: Juliano

DEAL-BREAKERS (must resolve before closing)
  1. [Issue] — Exposure: $[X] — Recommended: [Action]

HIGH-RISK ITEMS (price adjustment or escrow required)
  1. [Issue] — Exposure: $[X] — Recommended: [Action]

MEDIUM-RISK ITEMS (reps & warranties coverage sufficient)
  1. [Issue]

TOTAL CONTINGENT EXPOSURE (unresolved):  $[X]
RECOMMENDED ESCROW HOLDBACK:            $[X] ([Y]% of purchase price)
RECOMMENDED RWI:                        Yes / No / Evaluate
RECOMMENDED EARNOUT:                    Yes / No
```

---

## Disclaimer

This module provides an analytical framework for M&A operators. Output from this skill
does **not** constitute legal advice. Material findings must be reviewed and validated
by qualified legal counsel before informing deal terms, purchase agreements, or closing decisions.
