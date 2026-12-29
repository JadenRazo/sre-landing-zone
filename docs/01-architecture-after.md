# Architecture (after): multi-account landing zone

The end-state — what `sre-landing-zone` looks like after Phases 0–6 are applied. This describes the May 2026 build. The environment has since been deleted.

[![Five AWS accounts in one organization, with the guardrails on the Workloads and Security units and the audit bucket in the log-archive account](diagrams/organization.png)](diagrams/organization.svg)

## Topology summary

| Layer | Component |
|---|---|
| Org | AWS Organization, 5 accounts (mgmt + log-archive + audit-security + workloads-dev + workloads-prod), 4 SCPs at OU level. The Workloads unit gets all four, the Security unit gets three (no IMDSv2 rule), the management account is exempt |
| Identity | IAM Identity Center in us-west-2 with 4 permission sets: AdminAccess, PowerUserAccess, ReadOnlyAccess, BillingOnly |
| Audit | Org CloudTrail to KMS-encrypted S3 in log-archive (versioning + lifecycle to Glacier Deep Archive at 365d; no Object Lock) |
| Security | GuardDuty + Security Hub delegated to audit-security, AFSBP + CIS standards, AWS Config aggregator. The recorder and its 8 managed rules exist only in the management account |
| Workload (active) | workloads-dev us-west-2: VPC 10.0.0.0/16, ALB, ECS Fargate, ECR, Secrets Manager, CloudWatch dashboard + 2 burn-rate alarms (no notification action is set) |
| DR (standby) | workloads-dev us-east-1: VPC 10.20.0.0/16, ALB warm, ECS @ 0 tasks, ECR replica, DynamoDB Global Table, Route 53 health checks |
| Edge | CloudFront (PriceClass_100) + WAF (CommonRuleSet, KnownBadInputs, RateLimit 1k/5min) + Cognito User Pool with Hosted UI |
| Cost | EventBridge → Lambda auto-stop (cross-account assume-role), Cost Anomaly Detection (CUSTOM monitor), Budgets at 20/50/80/100% |

## The data planes

### Audit data plane

The picture above shows this path.

Every API call across all 5 accounts → Org CloudTrail → S3 in log-archive (KMS-encrypted, lifecycle-tiered). Config records resource state changes; GuardDuty + Security Hub aggregate threat findings + compliance posture in audit-security. **The log-archive account has no IAM principals beyond the org admin role** — that's intentional. Compromise of any workload account doesn't compromise the audit trail.

### Runtime data plane

[![The workload in us-west-2 behind CloudFront and WAF, and the standby region us-east-1 with its service at zero tasks](diagrams/runtime.png)](diagrams/runtime.svg)

Internet → CloudFront (with WAF inspecting every request) → ALB → ECS Fargate task in private subnet. Task pulls image from ECR, fetches the `ERROR_RATE` config from Secrets Manager at boot, ships JSON logs to CloudWatch. Burn-rate alarms compute error_rate from ALB request metrics.

### DR data plane

The standby region is on the right of the picture above. The drill itself:

[![Timeline of the drill on 6 May 2026. Twenty checks of the standby load balancer return 503 three times and then 502 seventeen times, never 200](diagrams/failover-drill.png)](diagrams/failover-drill.svg)

Pilot Light pattern. us-west-2 is active. us-east-1 has full infrastructure provisioned (ALB, ECS task definition) but ECS service runs at `desired_count=0`. Intended failover = `aws ecs update-service --desired-count 2`. The one drill that was run did not recover ([04-failover-drill.md](04-failover-drill.md)). Route 53 health checks watch both ALBs; failover record swap is the one piece needing a real domain (we run health checks but don't currently route).

### Cost-control data plane

[![Five lanes: static checks, manual apply, manual teardown, the nightly stop and the spending warnings](diagrams/delivery-and-cost.png)](diagrams/delivery-and-cost.svg)

The nightly stop is lane 4 and the warnings are lane 5.

EventBridge cron @ 8 PM PST → Lambda → assumes `AutoStopExecutorRole` in workloads-dev → scales every ECS service tagged `Environment=dev` to 0. Lambda's mgmt-side role has `sts:AssumeRole` on the executor role plus basic Lambda logging; the executor role has `ecs:UpdateService` on services tagged `Environment=dev`, plus read-only list/describe. Cost Anomaly Detection (CUSTOM monitor scoped to the project's tag) routes anomalies > $5 to the existing budget-alerts SNS topic.

### Edge data plane

The edge is at the top of the runtime picture.

CloudFront fronts the ALB. WAF (in us-east-1 — required by AWS for CloudFront-attached web ACLs) inspects each request: managed rules block OWASP Top 10 patterns + known bad inputs, custom rule rate-limits per IP. Cognito User Pool exists for hypothetical `/admin` route gating; it has a Hosted UI but was never connected to the application. The load balancer also accepts traffic that does not come through CloudFront. S3 lifecycle on the log-archive bucket tiers data Standard → IA → Glacier IR → Deep Archive.
