# sre-landing-zone

A Day-2 multi-account AWS landing zone evolved from [`sre-reference-app`](https://github.com/JadenRazo/sre-reference-app) — the SRE GameDay project that proved 78-second recovery from a controlled task termination. This sibling repo takes that single-account snapshot and stacks the production posture on top: 5 AWS accounts, Org-wide audit, Pilot-Light DR across regions, edge protection (CloudFront + WAF + Cognito), cross-account auto-stop, and a Lambda-driven cost discipline loop, planned against a $120 AWS credit budget.

Built as the hands-on portfolio for **AWS SAA-C03**, also serves as conceptual prep for **CLF**, **AZ-204** (Azure equivalents documented inline), **CompTIA Cloud+**, and **ISC2 CCSP**.

> **Status (as of 2026-12-05): this environment no longer exists.** It was built
> in May 2026. The AWS organization and every account this repo deployed into
> have since been deleted, so nothing described here is running and none of it
> can be re-checked against live AWS. The table and screenshots below are
> historical records of that build.
>
> **The failover drill did not succeed.** The one captured run never got a
> healthy response from the DR region, and it was not rerun before the
> environment was deleted. No recovery time was measured. See
> [docs/04-failover-drill.md](docs/04-failover-drill.md).
>
> Some items in the prose and diagrams were designed but never built. They are
> listed under [Designed, not built](#designed-not-built). Cloud-changing
> workflows are manual-only.

![Landing Zone Overview](docs/architecture-landing-zone.png)

## Status

| Phase | Title | Evidence captured in May 2026 |
|-------|-------|-------|
| 0 | Multi-account foundation | Org `o-9itq8iim1q`, 4 member accounts, 4 SCPs |
| 1 | Centralized security & observability | Org CloudTrail + GuardDuty + Security Hub + 8 Config rules + Budgets |
| 2 | Migrate sre-reference-app into workloads-dev | VPC + NAT + ALB + ECS Fargate + Secrets Manager + dashboards/alarms |
| 3 | DR — Pilot Light to us-east-1 | DR ALB + ECS @ 0 + ECR replication + DynamoDB Global Table + Route 53 health checks. The failover drill did not recover |
| 4 | Edge, data, and identity | CloudFront `d27jg5do0x332j.cloudfront.net` + WAF (3 rules) + Cognito |
| 5 | Migration write-up + visual artifacts | **complete** — 7 diagrams, 6 R's analysis, blog post, failover drill writeup |
| 6 | Cost discipline & auto-teardown | Tag-based Lambda auto-stop + EventBridge + Cost Anomaly + Tag Policy (created, not attached) |
| 7 | CI/CD — GitHub Actions OIDC | OIDC provider + runner role + static/apply/teardown workflows |

## Designed, not built

These appeared in earlier versions of the docs, or still appear in the generated diagrams, but are either absent from the Terraform or were never shown to work.

| Item | What the repo actually has |
|---|---|
| Working cross-region failover | The standby stack in us-east-1 was applied. The drill did not recover and was not rerun ([docs/04-failover-drill.md](docs/04-failover-drill.md)). |
| Route 53 failover routing | Two health checks and one alarm (`infra/03-dr-pilot-light/route53-healthchecks.tf`). No failover records. |
| S3 Object Lock on the audit bucket | Versioning, KMS encryption, lifecycle rules and a TLS-only bucket policy (`infra/01-security-baseline/log-archive-bucket.tf`). No Object Lock, and `force_destroy = true`. |
| ACM certificate / TLS at the load balancer | The ALB listens on HTTP:80 only. CloudFront uses its default certificate and reaches the origin over HTTP (`infra/04-edge-and-data/cloudfront.tf`). |
| Customer-managed KMS key and rotation for the app secret | One Secrets Manager secret on the AWS-managed key, with no rotation configured (`infra/02-workload-dev/secrets.tf`). |
| VPC Flow Logs | Deferred. See the comment in `infra/02-workload-dev/network.tf`. |
| VPC endpoints instead of NAT | A single NAT Gateway. Endpoints are described as an alternative in `infra/02-workload-dev/README.md`. |
| Tag Policy enforcement | The policy is created through the CLI from a `null_resource` (`infra/06-cost-controls/tag-policy.tf`) and is never attached to a root, OU or account. |
| Required reviewers on apply | `apply.yml` names the `production` GitHub Environment. Its own comment says the job runs without a gate until reviewers are configured, and this repo holds no evidence that they were. |
| Recorded build cost | One early Cost Explorer snapshot with no total ([docs/03-cost-analysis.md](docs/03-cost-analysis.md)). |

The diagrams in `docs/` were generated from the design (`diagrams/architecture.py`) and have not been regenerated. They still show Object Lock, an ACM label and Route 53 failover routes.

---

## Architecture

The full Day-2 picture is four data planes operating in parallel:

### Runtime — workloads-dev (us-west-2)

![Runtime](docs/architecture-runtime.png)

Internet client → CloudFront (with WAF inspecting every request) → ALB → Fargate task in private subnet. Task pulls image from ECR via NAT, fetches `ERROR_RATE` config from Secrets Manager at boot, ships JSON-formatted logs to CloudWatch. Two burn-rate alarms compute `5xx_count / request_count` over 1h and 6h windows against an SLO-derived threshold (Google SRE Workbook pattern).

### Audit — Org-wide

![Security Baseline](docs/architecture-security-baseline.png)

Every API call across all 5 accounts → Org CloudTrail → KMS-encrypted S3 in `log-archive`. Config records resource changes; GuardDuty + Security Hub aggregate threats and compliance posture in `audit-security` (the delegated admin). The `log-archive` account has zero IAM principals beyond the org access role — a workload account compromise can't tamper with the audit trail.

### DR — Pilot Light to us-east-1

![DR](docs/architecture-dr-pilot-light.png)

Standby region has full infrastructure (ALB, ECS task definition, ECR replica, DynamoDB Global Table replica) but `desired_count=0` on the service. The intended failover is a single `aws ecs update-service --desired-count 2`. Route 53 health checks watch both ALBs, but there are no failover records, so nothing redirects traffic. The one drill that was run did not recover, and no time-to-recovery was measured ([docs/04-failover-drill.md](docs/04-failover-drill.md)).

### Edge — CloudFront + WAF + Cognito

![Edge](docs/architecture-edge.png)

CloudFront in front of the ALB with WAF (CommonRuleSet, KnownBadInputs, custom rate limit at 1000 req/5min/IP). Cognito User Pool with Hosted UI provisioned for hypothetical `/admin` route. S3 lifecycle on log-archive bucket: Standard → IA at 30d → Glacier IR at 90d → Deep Archive at 365d.

### Cost discipline

![Cost Controls](docs/architecture-cost-controls.png)

EventBridge cron @ 8 PM PST → Lambda in mgmt → assumes minimal-permission `AutoStopExecutorRole` in workloads-dev → **discovers all ECS services tagged `Environment=dev` and scales each to 0**. The IAM policy is tag-conditioned (`ecs:ResourceTag/Environment = dev`) so a compromised Lambda still can't stop production. Cost Anomaly Detection routes spikes > $5 to the budget-alerts SNS topic. Budgets at $20/$50/$80/$100% forecast thresholds.

### CI/CD — no static keys

![CI/CD](docs/architecture-cicd.png)

The write workflows are designed to assume a federated IAM role via OIDC; the repository contains no static AWS access key. The trust policy gates on `sub = repo:JadenRazo/sre-landing-zone:*`, and the role's inline policy includes an `aws:ResourceOrgID` condition to restrict access to the recorded Organization.

Three workflows, with review and cloud mutation intentionally separated:

- **`plan.yml`** — credential-free PR/default-branch gate: format, backendless init, and validate every phase
- **`apply.yml`** — manual-only, fixed phase choices, typed phase confirmation, and the `production` GitHub Environment
- **`nightly-teardown.yml`** — manual-only until remote state is adopted; typed destructive confirmation and serialized cost-bearing phases

The rationale and operator preflight are in [docs/ci-safety.md](docs/ci-safety.md).

---

## Migration narrative — 6 R's

![Before vs After](docs/architecture-six-rs-before-after.png)

The visible lift is **Replatform** (5 components moved between accounts/regions) and **Refactor** (env var → Secrets Manager). The actual value is in the **new-capability layer** stacked on top: SCPs, audit, DR, edge, cost controls. Full classification table in [docs/02-six-rs-analysis.md](docs/02-six-rs-analysis.md).

---

## Screenshots — apply-time captures

Twelve console captures were committed during the live build. Each is historical evidence of the recorded phase. A planned Cost Explorer capture was never added and is not claimed here.

### Multi-account foundation

The Org tree showing all 5 accounts grouped by OU, plus Identity Center coverage:

![Organizations: 5-account tree](screenshots/01-org-accounts.png)
![Identity Center user assignments](screenshots/02-identity-center.png)

### Audit baseline

Org-wide CloudTrail, GuardDuty delegation, Security Hub findings:

![CloudTrail org trail](screenshots/03-cloudtrail-org-trail.png)
![GuardDuty delegated administrator](screenshots/04-guardduty-delegated.png)
![Security Hub findings](screenshots/05-securityhub-findings.png)

### Cost discipline

Budgets at 4 forecast thresholds, hooked to SNS:

![Budgets](screenshots/06-budget-alerts.png)

### Workload running with real signal

ECS service 1/1 healthy, CloudWatch dashboard with **real metric movement** from the Flask app's intentional 5% errors, both burn-rate alarms in OK state evaluating live data:

![ECS service running](screenshots/07-ecs-service-running.png)
![CloudWatch dashboard with traffic](screenshots/08-cloudwatch-dashboard.png)
![Burn-rate alarms](screenshots/09-burn-rate-alarms.png)

### DR drill — Pilot Light failover (did not recover)

`failover-drill.sh` run against the live build: scaled primary to 0, scaled DR to 2, then polled the DR ALB 20 times. It returned 503 three times, then 502 seventeen times, and never returned 200. Recovery was not demonstrated ([docs/04-failover-drill.md](docs/04-failover-drill.md)):

![Failover drill terminal output](screenshots/10-failover-drill.png)

### Edge stack

CloudFront in front of the ALB and the WAF web ACL with 3 rules:

![CloudFront distribution](screenshots/11-cloudfront-distribution.png)
![WAF rules](screenshots/12-waf-rules.png)

Capture playbook at [docs/screenshots-checklist.md](docs/screenshots-checklist.md).

---

## Cost — May 2026 build ledger

Total spend for the build was not captured. The only Cost Explorer snapshot in [docs/03-cost-analysis.md](docs/03-cost-analysis.md) (taken 2026-05-06, covering 2026-05-01 to 2026-05-06) recorded `Total (Unblended): $null`, and the Budgets screenshot above shows $0.00 used when it was taken. An earlier version of this README gave a figure of about $43. No file or screenshot in this repo supports it. The dollar amounts elsewhere in these docs are design estimates, not billed amounts.

The cost controls that were built:

1. **Tear down between sessions.** `make down` from `infra/02-workload-dev/`, and `terraform destroy` from `infra/03-dr-pilot-light/` and `infra/04-edge-and-data/` (those two phases have no Makefile). Estimated hourly cost drops from ~$0.11 to ~$0.012.
2. **Auto-stop Lambda.** EventBridge fires at 8 PM PST and scales every ECS service tagged `Environment=dev` in workloads-dev to 0. This stops task cost only. The NAT Gateway and load balancers keep billing until they are destroyed.
3. **Cost Anomaly Detection.** Configured to route anomalies of $5 or more to email via the existing SNS topic.
4. **Budgets at four thresholds.** $20 forecast (warning), $50 (concern), $80 (action), $100 (stop).

---

## Repo layout

```
sre-landing-zone/
├── README.md                        # this file
├── diagrams/
│   └── architecture.py              # mingrammer/diagrams generator → 7 PNGs in docs/
├── docs/
│   ├── 00-architecture-before.md    # sre-reference-app starting state
│   ├── 01-architecture-after.md     # this project's end state
│   ├── 02-six-rs-analysis.md        # migration classification per component
│   ├── 03-cost-analysis.md          # cost estimates + one snapshot (no total)
│   ├── 04-failover-drill.md         # Phase 3 drill record (did not recover)
│   ├── 05-migration-blog-post.md    # ~1300-word portfolio post
│   ├── azure-equivalents.md         # AZ-204 cross-reference
│   ├── screenshots-checklist.md     # what to capture, where, when
│   └── architecture-*.png           # 7 generated diagrams
├── screenshots/                     # 12 historical console captures
├── infra/
│   ├── 00-org-bootstrap/            # Org + accounts + SCPs + Identity Center
│   ├── 01-security-baseline/        # CloudTrail + Config + GD + Security Hub
│   ├── 02-workload-dev/             # VPC + ALB + Fargate + Secrets + obs
│   ├── 03-dr-pilot-light/           # us-east-1 standby + R53 + DDB Global
│   ├── 04-edge-and-data/            # CloudFront + WAF + Cognito
│   ├── 06-cost-controls/            # Lambda + EventBridge + anomaly + Tag Policy
│   ├── 07-cicd/                     # GitHub Actions OIDC role
│   └── _backend/                    # backend scaffold; migration not evidenced
└── scripts/
    ├── preflight.sh                 # read-only env check
    └── cost-snapshot.sh             # cost-by-tag dump → docs/03 ledger
```

## How to run this

These commands can create paid resources and, in Phase 0, AWS accounts. First
read [docs/ci-safety.md](docs/ci-safety.md), confirm the current account and
state backend, review a saved plan, and obtain the intended approval. The
examples are not an instruction to apply the full stack unattended.

```bash
# Phase 0 — one-time, hard-to-reverse (creates 4 AWS accounts with 90-day cooldown)
cd infra/00-org-bootstrap
cp terraform.tfvars.example terraform.tfvars && $EDITOR terraform.tfvars
terraform init && terraform plan && terraform apply
# Console: enable Identity Center, create user, then re-apply with -var enable_identity_center_resources=true

# Phase 1 — security baseline (always-on, ~$5–15/mo)
cd ../01-security-baseline
cp terraform.tfvars.example terraform.tfvars && $EDITOR terraform.tfvars   # set alert_email
terraform init && terraform apply

# Phase 6 — cost controls FIRST (protects later phases from leak-overnight)
cd ../06-cost-controls
cp terraform.tfvars.example terraform.tfvars && $EDITOR terraform.tfvars
terraform init && terraform apply

# Phase 2 — workload (cycle up/down per study session)
cd ../02-workload-dev
cp terraform.tfvars.example terraform.tfvars
terraform init && make up
make curl                            # smoke test
make logs                            # tail container logs
# ...do the work...
make down                            # IMPORTANT — destroys NAT + ALB + ECS

# Phases 3, 4: terraform init / plan / apply from each directory.
# There is no Makefile in those phases; tear down with `terraform destroy`.
```

**Critical rule:** at end of every study session, run `make down` in Phase 2 and `terraform destroy` in Phases 3 and 4. NAT Gateway alone is $32/mo if left running.

---

## Cross-certification mapping

Every phase deliberately covers concepts from multiple cert blueprints:

| Phase | CLF | SAA | Cloud+ | CCSP | AZ-204 (conceptual) |
|---|---|---|---|---|---|
| 0 — Org/SCPs/Identity Center | ✓ | ✓✓ | ✓ | ✓✓ | Mgmt Groups + Policy + Entra ID |
| 1 — Audit/security baseline | ✓ | ✓✓ | ✓ | ✓✓✓ | Defender + Activity Log + Sentinel |
| 2 — Workload (private nets, secrets, IAM) | ✓ | ✓✓✓ | ✓✓ | ✓✓ | Container Apps + Private Endpoint + Key Vault |
| 3 — DR Pilot Light | | ✓✓✓ | ✓✓ | ✓ | Site Recovery + Traffic Manager + Cosmos DB |
| 4 — Edge (CloudFront/WAF/Cognito) | ✓ | ✓✓ | ✓ | ✓✓ | Front Door + WAF + Entra External ID |
| 5 — Write-up + 6 R's | ✓ | ✓ | ✓✓ | ✓ | (general migration concepts) |
| 6 — Cost discipline | ✓✓ | ✓ | ✓ | | Cost Management + Functions |
| 7 — CI/CD (OIDC writes, static PR gate, manual apply) | ✓ | ✓✓ | ✓ | ✓✓ | GitHub Actions + Entra federation |

Detailed Azure mappings in [docs/azure-equivalents.md](docs/azure-equivalents.md). SOC 2 / ISO 27001 / Well-Architected control mapping in [docs/06-compliance-mapping.md](docs/06-compliance-mapping.md).

---

## What I'd do differently

In order of impact (full version in [docs/05-migration-blog-post.md](docs/05-migration-blog-post.md)):

1. **Wire cost controls in Phase 0**, not Phase 6. The auto-stop Lambda is so cheap to deploy and so high-leverage that it should be the second thing you build, not the last.
2. **Skip Tag Policy via Terraform** in Phase 0. AWS Tag Policies have a schema gotcha that fights `aws_organizations_policy`. Going direct to `aws organizations create-policy` (as Phase 6 does) works first try.
3. **Push the real workload image earlier.** CloudWatch dashboards and burn-rate alarms only become compelling once the app actually errors at the configured rate. Nginx-as-placeholder ships flat-line green graphs that don't sell the SRE narrative.

---

## Sources

- [AWS SAA-C03 Exam Guide](https://d1.awsstatic.com/training-and-certification/docs-sa-assoc/AWS-Certified-Solutions-Architect-Associate_Exam-Guide_C03.pdf)
- Original [sre-reference-app](https://github.com/JadenRazo/sre-reference-app) — the workload that gets migrated here
- [Google SRE Workbook — alerting on burn rate](https://sre.google/workbook/alerting-on-slos/)
- [AWS Well-Architected Framework — Multi-account strategy](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html)

---

## Security and license

See [SECURITY.md](SECURITY.md) for private vulnerability reporting. Licensed
under the [MIT License](LICENSE).

Built by [Jaden Razo](https://jadenrazo.dev) — SAA-C03 portfolio build, May 2026.
