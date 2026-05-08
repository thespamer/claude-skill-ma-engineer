# Automation Playbook — M&A Data Processing

## Core Philosophy
Any task you do more than twice in a deal → automate it.
Time to first insight > time to build the script.

---

## Spend Categorization via Claude API

```python
import anthropic
import pandas as pd
import json

client = anthropic.Anthropic()

CATEGORIES = [
    "Cloud Infrastructure", "SaaS Tools", "HR & Payroll",
    "Sales & Marketing", "Finance & Legal", "Security",
    "Engineering Tools", "Office & Facilities", "Other"
]

def categorize_spend(df: pd.DataFrame, vendor_col: str, desc_col: str = None) -> pd.DataFrame:
    """
    Categorize a spend CSV using Claude API.
    df must have at least a vendor name column.
    """
    vendors = df[vendor_col].unique().tolist()
    
    prompt = f"""
    Categorize each vendor into exactly one of these categories:
    {CATEGORIES}
    
    Vendors: {json.dumps(vendors)}
    
    Respond as JSON only: {{"VendorName": "Category", ...}}
    """
    
    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=2000,
        messages=[{"role": "user", "content": prompt}]
    )
    
    mapping = json.loads(response.content[0].text)
    df["category"] = df[vendor_col].map(mapping).fillna("Other")
    return df

def pivot_sga_analysis(df: pd.DataFrame) -> pd.DataFrame:
    """Produce SG&A summary with % of total."""
    summary = df.groupby("category")["amount"].sum().reset_index()
    summary["pct_of_total"] = summary["amount"] / summary["amount"].sum() * 100
    summary = summary.sort_values("amount", ascending=False)
    summary["annualized"] = summary["amount"] * 12  # if monthly data
    return summary

# Usage
if __name__ == "__main__":
    df = pd.read_csv("target_spend.csv")  # columns: vendor, amount, month
    df = categorize_spend(df, vendor_col="vendor")
    summary = pivot_sga_analysis(df)
    print(summary)
    summary.to_excel("sga_analysis.xlsx", index=False)
```

---

## Contract Comparison (Two Companies Side-by-Side)

```python
def compare_vendor_stacks(target_df: pd.DataFrame, acquirer_df: pd.DataFrame) -> pd.DataFrame:
    """
    Compare two companies' vendor lists.
    Returns a merged table flagging overlaps and total combined spend.
    """
    target_df = target_df.rename(columns={"annual_value_usd": "target_spend"})
    acquirer_df = acquirer_df.rename(columns={"annual_value_usd": "acquirer_spend"})
    
    merged = pd.merge(
        target_df[["vendor_name", "category", "target_spend"]],
        acquirer_df[["vendor_name", "category", "acquirer_spend"]],
        on=["vendor_name", "category"],
        how="outer"
    ).fillna(0)
    
    merged["overlap"] = (merged["target_spend"] > 0) & (merged["acquirer_spend"] > 0)
    merged["combined_spend"] = merged["target_spend"] + merged["acquirer_spend"]
    merged["savings_potential"] = merged.apply(
        lambda r: min(r["target_spend"], r["acquirer_spend"]) if r["overlap"] else 0, axis=1
    )
    
    total_savings = merged["savings_potential"].sum()
    print(f"💰 Total overlap savings potential: ${total_savings:,.0f}/year")
    return merged.sort_values("combined_spend", ascending=False)
```

---

## Document Summarization Pipeline (VDR → Insights)

```python
def summarize_financial_doc(pdf_path: str) -> dict:
    """Extract key financials from any P&L or financial statement PDF."""
    import pdfplumber
    
    with pdfplumber.open(pdf_path) as pdf:
        text = "\n".join(p.extract_text() or "" for p in pdf.pages[:20])
    
    prompt = """
    From this financial document, extract as JSON:
    {
      "revenue_ltm": 0,
      "gross_profit_ltm": 0,
      "gross_margin_pct": 0,
      "ebitda_ltm": 0,
      "ebitda_margin_pct": 0,
      "total_sga": 0,
      "sga_pct_revenue": 0,
      "arr": 0,
      "yoy_growth_pct": 0,
      "red_flags": [],
      "notes": ""
    }
    If a field is not found, use null.
    """ + f"\n\nDOCUMENT:\n{text[:6000]}"
    
    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=1000,
        messages=[{"role": "user", "content": prompt}]
    )
    return json.loads(response.content[0].text)
```

---

## Output Formats

Always produce at minimum:
1. **Excel/CSV** — for the CFO and bankers
2. **Console summary** — for quick gut-check
3. **Risk-rated list** — 🔴🟡🟢 for deal team prioritization
