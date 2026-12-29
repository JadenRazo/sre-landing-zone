# sre-landing-zone

[![terraform static](https://github.com/JadenRazo/sre-landing-zone/actions/workflows/plan.yml/badge.svg)](https://github.com/JadenRazo/sre-landing-zone/actions/workflows/plan.yml)

A multi-account AWS landing zone in Terraform, built and run in May 2026 around the small Flask service from
[sre-reference-app](https://github.com/JadenRazo/sre-reference-app). It adds separate accounts, organization-wide
guardrails and audit logs, a standby region, an edge layer and cost controls.

[![Five AWS accounts in one organization. An engineer signs in through IAM Identity Center. Service control policies apply to the Workloads unit, and three of the four also apply to the Security unit. CloudTrail and AWS Config write to an encrypted bucket in the log-archive account. GuardDuty, Security Hub and the Config aggregator run in audit-security.](https://cdn.jsdelivr.net/gh/JadenRazo/sre-landing-zone@10d4e64d593abc66ede152d48984253136bb399e/docs/diagrams/organization.png)](docs/diagrams/organization.svg)

> **This environment no longer exists.** The AWS organization and every account it deployed into have been deleted
> (status as of 2026-12-05). Nothing described here is running, and none of it can be checked again against live AWS.
>
> **The failover drill did not succeed.** The one captured run never got a healthy answer from the standby region.
> No recovery time was measured, and the drill was not repeated.
>
> **Total spend was not captured.** Dollar amounts in these docs are estimates.
>
> Some parts were designed but never built. They are listed under [Designed, not built](#designed-not-built).

## At a glance

- **Five accounts, four guardrails.** Service control policies deny the root user, other regions, switching off audit
  services, and old instance metadata calls ([scps.tf](infra/00-org-bootstrap/scps.tf)).
- **Audit logs in their own account.** An organization trail writes to a versioned, KMS-encrypted bucket that no
  workload account owns ([cloudtrail.tf](infra/01-security-baseline/cloudtrail.tf)).
- **A failed drill, kept on record.** What was run, what came back, the likely cause and what a second run would need
  ([drill record](docs/04-failover-drill.md)).
- **A nightly stop limited by tag.** The role behind it can only scale ECS services tagged `Environment=dev`
  ([auto-stop-iam.tf](infra/06-cost-controls/auto-stop-iam.tf)).
- **Pull requests need no cloud access.** Nine Terraform stacks are formatted and validated without state or
  credentials ([plan.yml](.github/workflows/plan.yml)).

## Architecture

### Accounts and guardrails

| Account | Unit | What it holds |
| --- | --- | --- |
| management | none, exempt from the guardrails | Organization, IAM Identity Center, organization trail, AWS Config with 8 rules, budgets, nightly stop |
| log-archive | Security | The audit bucket and its KMS key |
| audit-security | Security | Delegated administrator for GuardDuty and Security Hub, Config aggregator |
| workloads-dev | Workloads | The application, its edge and its standby region |
| workloads-prod | Workloads | Empty. The account was created and nothing was deployed |

The Workloads unit gets all four policies. The Security unit gets three, without the instance metadata rule. The Sandbox
unit had no accounts and no policies.

### Application, edge and standby region

[![Runtime in the workloads-dev account. Clients reach CloudFront with WAF over HTTPS, then a load balancer over plain HTTP, then one Fargate task in private subnets. A NAT gateway carries outbound traffic. The standby region us-east-1 has its own load balancer and the same service at zero tasks. Route 53 only runs health checks.](https://cdn.jsdelivr.net/gh/JadenRazo/sre-landing-zone@10d4e64d593abc66ede152d48984253136bb399e/docs/diagrams/runtime.png)](docs/diagrams/runtime.svg)

| Part | What it does |
| --- | --- |
| CloudFront and WAF | Ends HTTPS, applies two AWS managed rule sets and a limit of 1,000 requests in 5 minutes per address |
| Load balancer | Takes HTTP on port 80 and checks `/health` |
| Fargate task | One Flask task in private subnets. It fails 5% of requests on purpose, so the charts have something to show |
| Secrets Manager | Gives the task its `ERROR_RATE` value at start |
| CloudWatch | JSON logs, a dashboard, and burn-rate alarms over 1 hour and 6 hours, based on the [Google SRE Workbook](https://sre.google/workbook/alerting-on-slos/) |
| Standby region | A load balancer kept ready, the same service at 0 tasks, a copy of the image and a copy of the flag table |

[docs/01-architecture-after.md](docs/01-architecture-after.md) goes through each part.

## The failover drill

[![Timeline of the drill on 6 May 2026. The main region is scaled to zero at 23:24:01 UTC and the standby region to two tasks at 23:24:03. Twenty checks of the standby load balancer return 503 three times and then 502 seventeen times, never 200.](https://cdn.jsdelivr.net/gh/JadenRazo/sre-landing-zone@10d4e64d593abc66ede152d48984253136bb399e/docs/diagrams/failover-drill.png)](docs/diagrams/failover-drill.svg)

1. The script confirmed that the main region answered 200, then scaled it to 0 tasks.
2. It scaled the standby service from 0 tasks to 2.
3. It checked the standby load balancer 20 times, about 15 seconds apart. It got 503 three times, then 502 seventeen
   times ([terminal capture](screenshots/10-failover-drill.png)).
4. It then started to put both regions back.

The most likely cause is a port mismatch: the standby stack expects port 80 unless told otherwise, and the application
listens on 8080. This is not confirmed, because the applied value and the task logs were not kept. The script also
printed "Drill complete" after this result. It now reports the failure and exits 1.

## How changes and cost are controlled

[![Five lanes. Pull requests are formatted and validated without AWS access. Apply runs one phase by hand through GitHub OIDC. Teardown of the costly phases is started by hand. A nightly rule scales tagged development services to zero. Budgets and anomaly detection send email.](https://cdn.jsdelivr.net/gh/JadenRazo/sre-landing-zone@10d4e64d593abc66ede152d48984253136bb399e/docs/diagrams/delivery-and-cost.png)](docs/diagrams/delivery-and-cost.svg)

1. **Check.** Every pull request formats and validates all nine stacks. It does not produce a live plan.
2. **Apply.** Started by hand for one phase, with the phase path typed again. It signs in through GitHub OIDC, so no AWS
   key is stored.
3. **Tear down.** Started by hand with a typed phrase. It removes the edge, the standby region and the workload in turn.
4. **Stop at night.** At 04:00 UTC a Lambda function scales services tagged `Environment=dev` to 0. The NAT gateway and
   load balancers keep billing until they are destroyed.
5. **Warn.** Budget forecasts at 20, 50, 80 and 100 USD and cost jumps of 5 USD or more go to one email address.

Neither cloud-changing workflow has finished a run on GitHub. The only apply run, on 7 May 2026, was cancelled after one
phase failed, and teardown was never started there. The reasons for this design are in [docs/ci-safety.md](docs/ci-safety.md).

## What was built, phase by phase

| Phase | What it creates | Evidence from May 2026 |
| --- | --- | --- |
| [00](infra/00-org-bootstrap/README.md) Organization | 4 member accounts, 3 units, 4 policies, 4 permission sets | [Accounts](screenshots/01-org-accounts.png), [sign-in](screenshots/02-identity-center.png) |
| [01](infra/01-security-baseline/README.md) Security baseline | Organization trail, Config, GuardDuty, Security Hub, budgets | [Trail](screenshots/03-cloudtrail-org-trail.png), [GuardDuty](screenshots/04-guardduty-delegated.png), [findings](screenshots/05-securityhub-findings.png), [budgets](screenshots/06-budget-alerts.png) |
| [02](infra/02-workload-dev/README.md) Workload | VPC, load balancer, Fargate service, secret, dashboard, 2 alarms | [Service](screenshots/07-ecs-service-running.png), [dashboard](screenshots/08-cloudwatch-dashboard.png), [alarms](screenshots/09-burn-rate-alarms.png) |
| [03](infra/03-dr-pilot-light/README.md) Standby region | Second load balancer, service at 0 tasks, image and table copies, health checks | [Failed drill](screenshots/10-failover-drill.png) |
| [04](infra/04-edge-and-data/README.md) Edge | CloudFront, WAF with 3 rules, a Cognito user pool | [CloudFront](screenshots/11-cloudfront-distribution.png), [WAF](screenshots/12-waf-rules.png) |
| [06](infra/06-cost-controls/README.md) Cost controls | Nightly stop, anomaly detection, an unattached Tag Policy | No capture |
| [07](infra/07-cicd/README.md) CI/CD | GitHub OIDC provider and the Terraform runner role | No capture |
| [08](infra/08-dns-delegation/README.md) DNS | A Route 53 zone for a delegated subdomain | No capture |
| [_backend](infra/_backend/README.md) State | Bucket and lock table for shared state | Moving the state is not evidenced |

Phase 05 was the writing: these documents and the pictures.

[![CloudWatch dashboard of the service on 6 May 2026, with request count, 5xx responses, latency and one running task](https://cdn.jsdelivr.net/gh/JadenRazo/sre-landing-zone@10d4e64d593abc66ede152d48984253136bb399e/screenshots/08-cloudwatch-dashboard.png)](screenshots/08-cloudwatch-dashboard.png)

The dashboard on 6 May 2026, under generated traffic. The 5xx line is the error rate that the application produces on purpose.

## Designed, not built

These appeared in earlier versions of the docs or pictures. They are missing from the Terraform, or were never shown to work.

| Item | What the repository has |
| --- | --- |
| Working failover to the second region | The standby stack was applied. The drill did not recover and was not repeated ([record](docs/04-failover-drill.md)). |
| Route 53 failover routing | Two health checks and one alarm (`infra/03-dr-pilot-light/route53-healthchecks.tf`). No failover records. |
| S3 Object Lock on the audit bucket | Versioning, KMS encryption, lifecycle rules and a TLS-only bucket policy (`infra/01-security-baseline/log-archive-bucket.tf`). No Object Lock, and `force_destroy = true`. |
| ACM certificate, TLS at the load balancer | The load balancer listens on HTTP port 80 only. CloudFront uses its default certificate and reaches it over HTTP (`infra/04-edge-and-data/cloudfront.tf`). |
| Own KMS key and rotation for the application secret | One secret on the AWS-managed key, with no rotation (`infra/02-workload-dev/secrets.tf`). |
| VPC Flow Logs | Deferred. See the comment in `infra/02-workload-dev/network.tf`. |
| VPC endpoints instead of NAT | One NAT gateway. Endpoints are described as an alternative in `infra/02-workload-dev/README.md`. |
| Tag Policy enforcement | The policy is created through the CLI (`infra/06-cost-controls/tag-policy.tf`) and never attached to a root, unit or account. |
| Required reviewers on apply | `apply.yml` names the `production` GitHub Environment. That environment had no protection rules when checked on 28 December 2026. |
| Recorded build cost | One early Cost Explorer snapshot with no total ([docs/03-cost-analysis.md](docs/03-cost-analysis.md)). |

## Known limits

- **The burn-rate alarms notify nobody.** They have no action set (`infra/02-workload-dev/observability.tf`).
- **The edge can be bypassed.** The load balancer accepts traffic from the whole internet, not only from CloudFront.
- **The runner role is wide.** It has `AdministratorAccess`, and its trust policy accepts every repository of this owner
  named `sre-*`, `aws-*`, `azure-*` or `multicloud-*` (`infra/07-cicd/variables.tf`).
- **Two parts are not used by the application:** the Cognito user pool and the DynamoDB flag table.
- **AWS Config records only the management account.** The aggregator would show other accounts once they record too.
- **GuardDuty coverage is not proven.** Automatic enrolment was on, but the capture lists the member accounts as "Not a member".

## Problems solved

| Problem | Cause | What changed |
| --- | --- | --- |
| A failed drill ended with a green "Drill complete" and exit 0 | The script had no failure path | It reports the failure, still puts both regions back and exits 1 ([record](docs/04-failover-drill.md)) |
| Terraform could not create the Tag Policy | AWS rejected the document sent by `aws_organizations_policy` | Phase 06 creates it through the AWS CLI ([write-up](docs/05-migration-blog-post.md)) |
| Pull requests would fail for reasons unrelated to the change | A live plan needs credentials, state and every variable | The pull request check is static and needs none of them ([ci-safety](docs/ci-safety.md)) |
| Four VPC endpoints in two zones cost more than a NAT gateway | About 58 USD against 32 USD a month, estimated | One NAT gateway, destroyed between sessions ([write-up](docs/05-migration-blog-post.md)) |

What I would do differently: build the cost controls right after the organization, and deploy the real application earlier.
A placeholder page gives flat charts that show nothing.

## Run it yourself

The static check needs Terraform and Bash. It may download providers, but it reads no state and never calls AWS:

```bash
bash scripts/validate-terraform.sh
```

Applying the phases creates paid resources and, in phase 00, new AWS accounts that are hard to remove. Read
[docs/ci-safety.md](docs/ci-safety.md) first, then follow [docs/running-the-lab.md](docs/running-the-lab.md) phase by phase.

**At the end of every session**, run `make down` in `infra/02-workload-dev/` and `terraform destroy` in
`infra/03-dr-pilot-light/` and `infra/04-edge-and-data/`. The NAT gateway alone costs about 32 USD a month if it is left on.

## Documentation

| Document | What it covers |
| --- | --- |
| [Architecture before](docs/00-architecture-before.md) and [after](docs/01-architecture-after.md) | The single-account start and the multi-account result |
| [Migration analysis](docs/02-six-rs-analysis.md) | Each component by the 6 R's: kept, moved or changed |
| [Cost analysis](docs/03-cost-analysis.md) | Estimates, cost traps and the one snapshot |
| [Failover drill](docs/04-failover-drill.md) | The run, the likely cause and what a second run needs |
| [Write-up](docs/05-migration-blog-post.md) | The decisions and the lessons as a blog post |
| [Compliance mapping](docs/06-compliance-mapping.md) | SOC 2, ISO 27001 and Well-Architected, with the gaps. Not reviewed by an auditor |
| [Certification mapping](docs/certification-mapping.md) and [Azure equivalents](docs/azure-equivalents.md) | Which phase covers which exam topic |
| [Screenshot checklist](docs/screenshots-checklist.md) | The capture plan. 12 of 13 were taken |

The pictures in `docs/diagrams/` are SVG files that can be edited. Each PNG is made from its SVG at twice the size.

Background reading: [AWS multi-account strategy](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html)
and the [SAA-C03 exam guide](https://d1.awsstatic.com/training-and-certification/docs-sa-assoc/AWS-Certified-Solutions-Architect-Associate_Exam-Guide_C03.pdf).

## Security and license

See [SECURITY.md](SECURITY.md) for private vulnerability reporting. Licensed under the [MIT License](LICENSE).

Built by [Jaden Razo](https://jadenrazo.dev) in May 2026 while studying for AWS SAA-C03.
