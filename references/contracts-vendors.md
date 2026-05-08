# Contract & Vendor Analysis Playbook

## Contract Extraction Matrix

For every contract, extract these fields into a structured table:

| Field | Notes |
|---|---|
| Vendor Name | Exact legal name |
| Category | SaaS / Infrastructure / Services / Legal / HR / Marketing |
| Annual Value (ACV) | Normalize to annual if monthly/multi-year |
| Contract Start | |
| Contract End | |
| Auto-Renew? | Yes/No + notice period (e.g., 60 days before) |
| Change-of-Control Clause | Yes/No — requires consent? assignment allowed? |
| Termination Clause | For convenience? For cause only? Penalty? |
| Key SLAs | Uptime, support response, etc. |
| Redundancy Flag | Does acquirer have equivalent? |
| Risk Rating | 🟢 Low / 🟡 Medium / 🔴 High |

---

## Change-of-Control Clause Deep Dive

**Why it matters:** Some contracts auto-terminate or require vendor consent when the company is acquired. Failing to get consent = contract breach at closing.

**Extraction prompt for Claude API:**
```python
prompt = f"""
Review this contract and answer:
1. Is there a change-of-control clause? Quote the exact language.
2. Does it require vendor consent for assignment?
3. Does it auto-terminate on change of control?
4. Is there a penalty or fee for termination?
5. What is the notice period required?
Respond as JSON: {{"change_of_control": bool, "requires_consent": bool, 
"auto_terminates": bool, "penalty": str, "notice_days": int, "quote": str}}
"""
```

---

## Vendor Redundancy Analysis

### Categories to check for overlap

| Category | Common Tools (Target) | Check if Acquirer Has |
|---|---|---|
| CRM | Salesforce, HubSpot, Pipedrive | ✓ |
| HR/Payroll | ADP, Gusto, Rippling, Workday | ✓ |
| Finance/ERP | NetSuite, QuickBooks, Sage | ✓ |
| Cloud Infra | AWS, GCP, Azure | Compare accounts |
| Monitoring | Datadog, New Relic, Grafana | ✓ |
| Security | CrowdStrike, Okta, SentinelOne | ✓ |
| Collaboration | Slack, Teams, Google Workspace | ✓ |
| CI/CD | GitHub, GitLab, CircleCI | ✓ |
| Support | Zendesk, Intercom, Freshdesk | ✓ |
| Marketing | HubSpot, Marketo, Mailchimp | ✓ |

---

## Python Script: Contract Batch Processor via Claude API

```python
import anthropic
import pandas as pd
import json
from pathlib import Path
import pdfplumber

client = anthropic.Anthropic()

EXTRACTION_PROMPT = """
Analyze this vendor contract and extract the following as JSON only (no markdown):
{
  "vendor_name": "",
  "category": "",  // SaaS | Infrastructure | Services | HR | Legal | Marketing | Other
  "annual_value_usd": 0,
  "contract_end_date": "",
  "auto_renew": false,
  "auto_renew_notice_days": 0,
  "change_of_control_clause": false,
  "requires_consent": false,
  "termination_for_convenience": false,
  "termination_penalty_usd": 0,
  "risk_rating": "",  // Low | Medium | High
  "risk_reason": ""
}
"""

def extract_text_from_pdf(pdf_path: str) -> str:
    with pdfplumber.open(pdf_path) as pdf:
        return "\n".join(page.extract_text() or "" for page in pdf.pages)

def analyze_contract(text: str) -> dict:
    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=1000,
        messages=[{
            "role": "user",
            "content": EXTRACTION_PROMPT + "\n\nCONTRACT TEXT:\n" + text[:8000]
        }]
    )
    return json.loads(response.content[0].text)

def process_vdr(folder_path: str) -> pd.DataFrame:
    results = []
    for pdf in Path(folder_path).glob("*.pdf"):
        print(f"Processing: {pdf.name}")
        text = extract_text_from_pdf(str(pdf))
        data = analyze_contract(text)
        data["filename"] = pdf.name
        results.append(data)
    
    df = pd.DataFrame(results)
    df = df.sort_values("annual_value_usd", ascending=False)
    return df

def generate_savings_report(df: pd.DataFrame, acquirer_stack: list) -> pd.DataFrame:
    """Flag redundancies against acquirer's existing stack."""
    df["redundant"] = df["vendor_name"].str.lower().apply(
        lambda v: any(s.lower() in v for s in acquirer_stack)
    )
    redundant_spend = df[df["redundant"]]["annual_value_usd"].sum()
    print(f"\n💰 Potential annual savings from redundancies: ${redundant_spend:,.0f}")
    return df

# Usage
if __name__ == "__main__":
    acquirer_existing = ["Salesforce", "AWS", "Okta", "Datadog", "Slack"]
    df = process_vdr("./vdr_contracts/")
    df = generate_savings_report(df, acquirer_existing)
    df.to_excel("contract_matrix.xlsx", index=False)
    print(df[["vendor_name", "category", "annual_value_usd", "redundant", "risk_rating"]])
```

---

## Negotiation Leverage Points

When acquirer has 50+ portfolio companies:
1. **Volume consolidation** — "We spend $X across 50 companies on this category. We'll standardize on you if you give us enterprise pricing."
2. **Competitive threat** — Always get competing quotes before renewal negotiations
3. **Multi-year lock-in trade** — Offer 3-year commit in exchange for 25-30% discount
4. **Change-of-control as leverage** — "We need your consent anyway; let's renegotiate as part of that conversation."
