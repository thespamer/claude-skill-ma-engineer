# Tech & Cloud Due Diligence Playbook

## Cloud Spend Audit

### Target Benchmarks
| Metric | Healthy | Warning | Critical |
|---|---|---|---|
| Cloud spend / ARR | <8% | 8–15% | >15% |
| Infrastructure gross margin | >60% | 40–60% | <40% |
| % on reserved/savings plans | >60% | 30–60% | <30% |

### AWS/GCP/Azure Cost Reduction Playbook
1. **Reserved Instances / Savings Plans** — Switch on-demand to 1-year RI → 30–40% savings
2. **Right-sizing** — Identify over-provisioned instances (CloudWatch/Cost Explorer)
3. **Spot instances** — Batch jobs, dev/staging → 60–90% savings
4. **S3/Storage lifecycle** — Move cold data to Glacier/Archive tiers
5. **Data transfer costs** — Multi-region egress is often invisible and large
6. **Idle resources** — Unattached EBS volumes, unused load balancers, forgotten RDS

### Cloud Spend Python Analyzer
```python
import boto3
import pandas as pd
from datetime import datetime, timedelta

def get_cost_by_service(days=90):
    client = boto3.client('ce', region_name='us-east-1')
    end = datetime.now().strftime('%Y-%m-%d')
    start = (datetime.now() - timedelta(days=days)).strftime('%Y-%m-%d')
    
    response = client.get_cost_and_usage(
        TimePeriod={'Start': start, 'End': end},
        Granularity='MONTHLY',
        Metrics=['UnblendedCost'],
        GroupBy=[{'Type': 'DIMENSION', 'Key': 'SERVICE'}]
    )
    
    rows = []
    for period in response['ResultsByTime']:
        for group in period['Groups']:
            rows.append({
                'month': period['TimePeriod']['Start'][:7],
                'service': group['Keys'][0],
                'cost': float(group['Metrics']['UnblendedCost']['Amount'])
            })
    
    df = pd.DataFrame(rows)
    pivot = df.pivot_table(index='service', columns='month', values='cost', aggfunc='sum')
    pivot['total_90d'] = pivot.sum(axis=1)
    return pivot.sort_values('total_90d', ascending=False)

# Run and flag top spenders
df = get_cost_by_service()
print(df.head(20))
annualized = df['total_90d'].sum() * (365/90)
print(f"\nAnnualized cloud spend estimate: ${annualized:,.0f}")
```

---

## Tech Stack Audit Checklist

### Architecture
- [ ] System architecture diagram (current vs. documented)
- [ ] Monolith vs. microservices — migration risk?
- [ ] Single points of failure identified
- [ ] Disaster recovery / RTO-RPO documented and tested
- [ ] Multi-region or single-region deployment

### Engineering
- [ ] Languages and frameworks (Python, Node, Java, Go...)
- [ ] Test coverage % — flag if <60%
- [ ] CI/CD pipeline (GitHub Actions, Jenkins, CircleCI...)
- [ ] Code review process and merge cadence
- [ ] Technical debt backlog — estimated remediation cost?
- [ ] Key-person dependency: who are the bus-factor-1 engineers?

### Security
- [ ] SOC 2 Type II / ISO 27001 certification?
- [ ] Last penetration test date + findings
- [ ] Vulnerability management process
- [ ] Secrets management (Vault, AWS Secrets Manager, or... .env files?)
- [ ] Access control — least privilege? MFA enforced?
- [ ] Data encryption at rest and in transit
- [ ] Incident history — any breaches in last 3 years?

### Data & Compliance
- [ ] PII data mapped and classified
- [ ] GDPR / LGPD / CCPA compliance documented
- [ ] Data retention and deletion policies
- [ ] Subprocessor agreements in place

---

## Red Flags
- Cloud spend growing faster than ARR (margin compression)
- No DR plan or last test was 12+ months ago
- Core infrastructure managed by a single engineer
- No SOC 2 but selling to enterprise — deal blocker
- Open-source licenses in product that conflict with commercial use (GPL, AGPL)
- Undocumented legacy system that "only João knows"
