# CloudCost — FinOps Analytics Dashboard

A self-hosted FinOps console that unifies AWS, GCP, and Azure spend, detects anomalies, and proposes concrete savings - without sending a single byte of billing data to a third-party SaaS.

![CloudCost overview](screenshots/01-overview.png)

## What it does

CloudCost pulls Cost & Usage Reports from every cloud provider you use, normalises them into a single schema, and surfaces the answers engineers and finance actually want: which service is bleeding money, which deploy caused that spend spike, which reserved instance is about to expire, and where the next $10k of savings is hiding.

## Capabilities

- **Multi-cloud ingest** - AWS CUR (Parquet), GCP BigQuery export, Azure Cost Management API; all into one schema
- **Spend by anything** - service, region, account, team, environment, custom tag - in one query
- **Trend & forecast** - stacked area chart over 90 days, EoM forecast with confidence interval
- **Anomaly detection** - ML-detected spend spikes (z-score > 2.5) with root-cause hint and dollar impact
- **Recommendation engine** - right-sizing, RI / Savings-Plans coverage, unattached EBS, idle load balancers, cold-storage tiering
- **Budgets & alerts** - per-team / per-tag budgets with daily / weekly burn-rate alerts to Telegram, Slack, email
- **Tag hygiene** - surface untagged resources, enforce required tags via Terraform-compatible policy
- **Showback / chargeback reports** - per-team monthly PDF / CSV exports
- **Granularity** - daily by default, hourly available for spike forensics
- **What-if calculator** - "what would last month look like if I switched x to graviton"
- **Read-only IAM** - no write access to any cloud account ever required
- **Self-hosted** - data never leaves your infrastructure

## Architecture

| Layer    | Technology                                              |
|----------|---------------------------------------------------------|
| Frontend | React + Vite, Tailwind, Chart.js                        |
| Backend  | Python (FastAPI) for ingest, ClickHouse for analytics   |
| ML       | Prophet for forecast, IQR / z-score for anomaly         |
| Delivery | Docker Compose; ClickHouse is the only stateful piece   |

## Try it

```bash
docker run -d \
  --name cloudcost \
  -p 8500:8500 \
  -v cloudcost_data:/var/lib/cloudcost \
  -e AWS_ROLE_ARN=arn:aws:iam::123456789012:role/cloudcost-readonly \
  behruzops/cloudcost:latest

# open http://localhost:8500  (first-run wizard guides cloud-account setup)
```

## Status

Active deployments analysing 6-figure monthly cloud spend across AWS + GCP.
Open-source for personal use, commercial license for > 3 cloud accounts.

## Author

**Behruz Shuxratov** - FinOps and observability engineer, Tashkent.
Freelance: cost dashboards, multi-cloud spend audits, reservation purchase guidance.

- Email: behruzshuxratov58@gmail.com
- GitHub: [@behruzops](https://github.com/behruzops)
