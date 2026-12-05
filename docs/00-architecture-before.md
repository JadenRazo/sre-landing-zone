# Architecture (before): single-account sre-reference-app

The starting state — what `sre-reference-app` looked like at the end of its GameDay run, before this project began.

## Topology

- **Single AWS account** (`569239324174`), `us-west-2` only
- **VPC** with public + private subnets across 2 AZs
- **NAT Gateway** in one public subnet (cost driver)
- **ALB** in public subnets, fronting…
- **ECS Fargate** service in private subnets, 2 tasks, 256 CPU / 512 MB
- **ECR** for the app image
- **CloudWatch** for logs and dashboards
- **CloudWatch alarms** for fast-burn (1h @ 14.4×) and slow-burn (6h @ 6×)
- **GitHub Actions** with OIDC role (`sre-app-deploy` IAM user-equivalent role) for CI/CD

## Application

- **Python 3.12 / Flask / Gunicorn**, runs in a `python:3.12-slim` container
- 3 endpoints: `/` (returns 500 ~5% of the time, configurable via `ERROR_RATE` env var), `/health`, `/work`
- Structured JSON logs to stdout → CloudWatch Logs

## Observability

- CloudWatch dashboard (request count, p50/p99 latency, 5xx rate, ECS task count, target group health, CPU)
- Multi-window burn-rate alarms per Google SRE Workbook:
  - **Fast-burn**: `error_rate > 14.4 * SLO_BUDGET` over 1 hour → page
  - **Slow-burn**: `error_rate > 6 * SLO_BUDGET` over 6 hours → ticket
- Demonstrated 78-second recovery from a controlled task-kill, error rate stayed under threshold

## What's missing (and what Phase 2 onward adds)

The "After" column describes what the Terraform in this repo defines. Where an earlier version of this table named something that was never built, the row now says so.

| Capability | Before | After |
|---|---|---|
| Account isolation | None — single account does everything | 4-account Org (mgmt / log-archive / audit-security / workloads-dev/prod) |
| Identity | IAM user with long-lived access keys | IAM Identity Center, federated SSO, no static keys |
| Preventive guardrails | None | 4 SCPs (deny root, deny non-approved regions, require IMDSv2, deny disabling security) |
| Centralized audit | App-level CloudWatch only | Org CloudTrail to KMS-encrypted, versioned S3 in log-archive (Object Lock not configured) |
| Runtime threat detection | None | GuardDuty org-wide |
| Posture management | None | Security Hub + 8 AWS Config managed rules |
| Network egress | NAT Gateway ($32/mo) | Still a single NAT Gateway. VPC Interface Endpoints are written up as an alternative, not built |
| Secrets | `ERROR_RATE` env var | Secrets Manager (AWS-managed key, no rotation configured) |
| Edge | ALB exposed directly | CloudFront + WAF (default CloudFront certificate; no ACM, ALB stays HTTP only) |
| DR | Single-region | Pilot-Light standby in us-east-1 with Route 53 health checks. No failover records, and the failover drill did not recover |
| Cost discipline | Manual destroy | Budgets + EventBridge auto-stop on dev tags |
| Tagging | Ad-hoc | Provider `default_tags`. A Tag Policy is created in Phase 6 but never attached |
