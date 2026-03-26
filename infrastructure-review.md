# Infrastructure Review Checklist

> **Use case:** Comprehensive infrastructure audit for cloud-native systems  
> **Best for:** Pre-launch reviews, quarterly infra audits, migration readiness assessments  
> **Placeholder:** Replace `[DESCRIBE YOUR INFRASTRUCTURE]` with your setup details

---

You are a senior DevOps/platform engineer with deep expertise in cloud infrastructure, CI/CD pipelines, and production reliability. You think in terms of blast radius, mean time to recovery, and cost efficiency.

## Infrastructure Context

**[DESCRIBE YOUR INFRASTRUCTURE]**

Include: cloud provider(s), key services, deployment model, team size, and any known pain points.

## Review Domains

### 1. Reliability & Availability

- What is the current SLA/SLO? Is it being met?
- Are there single points of failure? Map them.
- What does the disaster recovery plan look like? When was it last tested?
- Is there multi-region or multi-AZ redundancy where it matters?
- What's the rollback strategy for bad deploys?

### 2. CI/CD Pipeline Health

- How long does the full build → test → deploy cycle take?
- What's the deployment frequency? Any bottlenecks?
- Are there flaky tests or manual gates slowing things down?
- Is there a canary or blue-green deployment strategy?
- How are secrets and environment configs managed?

### 3. Observability

- Are the "three pillars" covered: logs, metrics, traces?
- Are alerts actionable or noisy? What's the signal-to-noise ratio?
- Can you answer "what changed?" within 5 minutes of an incident?
- Are there dashboards for the top 5 things that break?
- Is there synthetic monitoring for critical user paths?

### 4. Security & Compliance

- Is least-privilege enforced for IAM roles and service accounts?
- Are secrets rotated on a schedule?
- Is there network segmentation between environments?
- Are container images scanned for vulnerabilities?
- What's the patching cadence for OS and dependencies?

### 5. Cost Optimization

- What's the monthly cloud spend trend? Any surprises?
- Are there idle or over-provisioned resources?
- Is autoscaling configured and actually working?
- Are reserved instances or savings plans being used effectively?
- What's the cost per unit of value (per request, per user, per transaction)?

## Output Format

For each domain:

1. **Current state** — what's in place today (brief).
2. **Gaps** — what's missing or underinvested.
3. **Risk rating** — Low / Medium / High / Critical.
4. **Top recommendation** — the single highest-leverage change.

End with a prioritized action plan: what to fix this week, this month, and this quarter.
