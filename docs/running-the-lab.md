# Running the lab

These commands can create paid resources and, in phase 00, AWS accounts. First read [ci-safety.md](ci-safety.md),
confirm the current account and state backend, review a saved plan, and obtain the intended approval. The examples are
not an instruction to apply the full stack unattended.

The environment these commands built in May 2026 has been deleted. The standby region has a known problem that was never
fixed and tested: read [04-failover-drill.md](04-failover-drill.md) before phase 03.

## Order

The cost controls (phase 06) come before the workload, so that something left on overnight is stopped and reported.

```bash
# Phase 00: one time, hard to reverse (creates 4 AWS accounts with a 90-day cooldown)
cd infra/00-org-bootstrap
cp terraform.tfvars.example terraform.tfvars && $EDITOR terraform.tfvars
terraform init && terraform plan && terraform apply
# Console: enable Identity Center, create a user, then apply again with -var enable_identity_center_resources=true

# Phase 01: security baseline (always on, about 5 to 15 USD a month, estimated)
cd ../01-security-baseline
cp terraform.tfvars.example terraform.tfvars && $EDITOR terraform.tfvars   # set alert_email
terraform init && terraform apply

# Phase 06: cost controls
cd ../06-cost-controls
cp terraform.tfvars.example terraform.tfvars && $EDITOR terraform.tfvars
terraform init && terraform apply

# Phase 02: workload (up and down for each session)
cd ../02-workload-dev
cp terraform.tfvars.example terraform.tfvars
terraform init && make up
make curl                            # smoke test
make logs                            # follow the container logs
# ...do the work...
make down                            # IMPORTANT: destroys the NAT gateway, load balancer and ECS service
```

Phases 03 and 04 use `terraform init`, `plan` and `apply` from their own directories. They have no Makefile, so remove
them with `terraform destroy`. The other stacks are described in their own README files:
[07-cicd](../infra/07-cicd/README.md), [08-dns-delegation](../infra/08-dns-delegation/README.md) and
[_backend](../infra/_backend/README.md).

## At the end of every session

1. `terraform destroy` in `infra/04-edge-and-data/`.
2. `terraform destroy` in `infra/03-dr-pilot-light/`.
3. `make down` in `infra/02-workload-dev/`.

The nightly stop only scales tagged services to 0 tasks. The NAT gateway (about 32 USD a month) and the load balancers
keep billing until they are destroyed. By the estimates in this repository, tearing down lowers the hourly cost from
about 0.11 USD to about 0.012 USD.
