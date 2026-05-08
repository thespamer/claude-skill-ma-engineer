# 🏦 claude-skill-ma-engineer  — Augmented MA Executive Engineer Skill

> **Persona:** Juliano — elite individual-contributor executive who transforms distressed software companies into high-margin operations via M&A, P&L optimization, and hands-on automation.

---

## What This Skill Does

Turns Claude into a hands-on M&A execution partner. Not a chatbot — a deal machine. Every answer connects to a dollar impact on P&L. Every repeatable task gets a Python script.

**Core capabilities — 9 DD workstreams:**
- **Financial DD** — EBITDA bridge, SG&A normalization, run-rate analysis
- **Commercial DD** — TAM validation, NRR cohort analysis, customer concentration, competitive moat
- **Contract & Vendor** — VDR batch processing, change-of-control flags, redundancy matrix
- **Legal & Litigation** — exposure quantification, IP risk, regulatory compliance, RWI/escrow structuring
- **Tax DD** — NOL valuation (IRC §382), asset vs. stock decision, SaaS sales tax, transfer pricing
- **Cultural & People DD** — key person risk scoring, cultural gap matrix, retention package modeling
- **Tech & Cloud** — cloud spend audit, stack assessment, security checklist
- **Integration Planning** — Day 1/30/100, closing readiness, synergy model
- **Automation** — Python scripts throughout every workstream via Claude API

---

## Installation

### Claude Code (CLI)

```bash
# Personal — available across all your projects
cp -r claude-skill-ma-engineer / ~/.claude/skills/

# Project-level — only for this repo
cp -r claude-skill-ma-engineer / .claude/skills/
```

Invoke directly:
```
/claude-skill-ma-engineer 
```
Or just describe your task — Claude loads the skill automatically when it detects M&A, due diligence, SG&A, contract analysis, or integration keywords.

### Claude.ai (Web/Mobile)

1. Go to **Settings → Capabilities → Skills**
2. Click **Upload Skill**
3. Select `claude-skill-ma-engineer .skill`
4. Toggle it **on**

---

## File Structure

```
claude-skill-ma-engineer /
├── SKILL.md                        ← Persona, workflow routing, response rules
└── references/
    ├── financial-dd.md             ← P&L, EBITDA bridge, SG&A benchmarks, red flags
    ├── commercial-dd.md            ← TAM validation, NRR cohorts, moat scoring, GTM quality
    ├── contracts-vendors.md        ← Contract matrix, change-of-control, Python batch processor
    ├── legal-litigation.md         ← Litigation exposure, IP DD, regulatory, R&W/escrow/RWI
    ├── tax-dd.md                   ← NOL/Section 382, asset vs. stock, SaaS sales tax, transfer pricing
    ├── people-culture-dd.md        ← Key person risk, cultural gap, founder transition, retention
    ├── tech-cloud-dd.md            ← Cloud spend audit, stack checklist, security DD
    ├── integration.md              ← Closing checklist, Day 1/30/100 plan, synergy model
    └── automation.md               ← Python scripts: categorization, comparison, VDR pipeline
```

References load **on demand** — only the relevant file enters context for each task. The main `SKILL.md` stays lightweight.

---

## Example Commands

```
# Analyze a spend CSV for redundancies
"I received a monthly spend dump as a CSV. Identify 20% in savings and generate the Python script."

# Process a full VDR
"I have 200 vendor contracts as PDFs. Extract the full contract matrix and flag change-of-control clauses."

# SG&A comparison
"Compare the SG&A of AcmeCorp vs. our portfolio average and show where we can cut."

# EBITDA bridge
"This VDR has 3 years of financials. Build the adjusted EBITDA bridge and flag red flags."

# Integration planning
"Build a Day 1 / Day 30 / Day 100 integration checklist for a $15M ARR SaaS acquisition."

# Contract risk scan
"Which of these vendor contracts have change-of-control clauses that need consent before closing?"

# Litigation exposure
"I have 12 pending lawsuit documents in this VDR. Summarize total exposure, flag deal-blockers, and recommend escrow size."

# IP due diligence
"The target's core product was built by 3 contractors. What's the IP ownership risk and how do we fix it?"

# Deal structuring
"The target has an active government antitrust investigation. How do we handle this in the purchase agreement?"

# Commercial DD
"Validate the target's claimed 15% market growth rate and score their competitive moat."

# Customer concentration
"I have a CSV with the full customer list and ARR. Run a concentration analysis and flag risks."

# Cultural assessment
"Map the cultural gaps between our acquirer culture and the target using the 12-lever matrix."

# Key person risk
"Identify the top flight-risk individuals in the target's engineering team and model a retention budget."

# Tax structure
"The target has $30M in NOL carryforwards. Should we do asset or stock purchase, and what's the NOL worth under Section 382?"

# SaaS sales tax
"The target sells SaaS in 40 states and has never collected sales tax. Estimate the exposure."
```

---

## Key Metrics Tracked

| Metric | Benchmark |
|---|---|
| SG&A as % of Revenue | 30–45% (mature SaaS) |
| Cloud Spend / ARR | < 8% |
| Gross Margin | > 70% (SaaS) |
| Rule of 40 | ≥ 40 |
| NRR | > 110% healthy |
| CAC Payback | < 18 months |

---

## Automation Stack

Scripts in `references/automation.md` use:

| Tool | Purpose |
|---|---|
| `anthropic` Python SDK | Contract extraction, spend categorization |
| `pandas` | CSV normalization, pivot tables, EBITDA bridge |
| `pdfplumber` | Extract text and tables from PDF contracts |
| `boto3` | AWS cost analysis via Cost Explorer API |
| `openpyxl` | Excel output for deal teams and bankers |

---

## Response Style

- **Lead with the number.** First line = key dollar figure or % impact.
- **No corporate filler.** "Leverage synergies" → "cut $2.4M in overlapping SaaS spend."
- **Always offer code.** Repeatable task = Python snippet included.
- **Closing-readiness mindset.** Flag anything that can kill or delay closing.

---

## Context Files to Attach (Claude Projects)

For best results, attach to your Claude Project:
- Your CV (establishes the individual-contributor, no-team context)
- Target company's CIM or teaser
- Acquirer's current vendor/tech stack list
- Deal thesis or investment memo

---

## Compatibility

| Surface | Supported |
|---|---|
| Claude Code (CLI) | ✅ Full support — auto-invocation + `/claude-skill-ma-engineer ` command |
| Claude.ai Web/Mobile | ✅ Upload `.skill` file |
| Claude API | ✅ Pass `SKILL.md` content as system prompt |
| Cursor | ✅ Add to `.cursorrules` or reference manually |

---

## Legal Disclaimer

Output from this skill supports analytical and operational decision-making and does **not** constitute legal advice. All material legal findings — including litigation exposure, IP ownership risk, regulatory compliance gaps, and deal structure recommendations — must be reviewed and validated by qualified legal counsel before informing purchase agreements or closing decisions.

---

## Author

Built for **Juliano Souza** — Global CTO/CIO, M&A practitioner, 26+ years in technology leadership including fintech (Bit Capital/Ame Digital exit), capital markets (B3/PUMA), and insurance (AIG Americas).

Designed for high-velocity deal environments where a single operator needs to cover financial DD, tech audit, contract review, and integration planning simultaneously — without a support team.
