# Phase 3 — Failover drill

Record of the one captured run of the Pilot Light drill against the May 2026 build. The drill did not recover: the DR region never returned a healthy response, so time-to-recovery was not measured.

[![Timeline of the drill on 6 May 2026. Twenty checks of the standby load balancer return 503 three times and then 502 seventeen times, never 200](diagrams/failover-drill.png)](diagrams/failover-drill.svg)

## Summary

- **What was run:** `infra/03-dr-pilot-light/failover-drill.sh` against the live build. It scaled the primary ECS service (us-west-2) to 0, scaled the DR service (us-east-1) to 2, then polled the DR load balancer 20 times, 15 seconds apart.
- **What the capture shows:** [`screenshots/10-failover-drill.png`](../screenshots/10-failover-drill.png). Primary returned 200 before the drill. Primary was scaled to 0 at 23:24:01 UTC and DR to 2 at 23:24:03 UTC. Attempts 1 to 3 against the DR load balancer returned 503. Attempts 4 to 20 returned 502. The `DR healthy after Ns` line never printed. The capture ends at the start of the reversal step.
- **Result:** no recovery. Time-to-recovery and RTO were **not measured**. Earlier versions of this document and the README stated "~2 minutes". That figure came from the expected-timing estimate below, not from an observed run.
- **Cause:** not confirmed. The leading hypothesis is a container port mismatch between the DR stack and the application image. See [Leading hypothesis](#leading-hypothesis-not-confirmed).
- **Rerun:** none. The AWS organization and accounts this repo deployed into were deleted before a corrected drill was run, so the drill cannot be repeated against this environment.

## Procedure

```bash
cd infra/03-dr-pilot-light
bash failover-drill.sh
```

The script:

1. Confirms primary serves 200 from its load balancer
2. Scales primary `ecs:UpdateService desired-count=0` (simulates regional failure)
3. Scales DR `ecs:UpdateService desired-count=2` in `us-east-1`
4. Polls the DR ALB up to 20 times for a 200 and prints the elapsed time if one arrives
5. Reverses (primary back to 1, DR back to 0)

The script as it existed for the captured run had no failure path. When no 200 arrived it fell through to the reversal, printed a green `Drill complete.` line and exited 0. It now prints a failure message, still runs the reversal, and exits 1. Its header comment also listed a "watch Route 53 health-check status" step that the script never performed. That line has been removed.

## What the status codes indicate

An Application Load Balancer returns 503 when the target group has no registered targets, and 502 when it cannot open a connection to a registered target or gets no valid response from it. The sequence in the capture (503 for three polls, then 502 for the rest) is consistent with the DR tasks being registered with the target group by the fourth poll and then not answering on the port the load balancer was sending to.

That is an inference from the status codes alone. No ECS service events, stopped-task reasons, container logs or target-health output were saved.

## Leading hypothesis (not confirmed)

1. **Container port mismatch.** `infra/03-dr-pilot-light/variables.tf` defaults `container_port` to 80, and `terraform.tfvars.example` in the same directory leaves it at 80. The real application image listens on 8080 (`infra/02-workload-dev/variables.tf`: "Default 80 matches nginx; sre-reference-app uses 8080"). The DR task definition pulls `sre-reference-app:latest` from the replicated ECR repository. If the DR stack was applied with its default, the target group, the task security group rule and the container port mapping all pointed at port 80 while the process listened on 8080. The `terraform.tfvars` used for the DR apply is gitignored and was not kept, so the value that was actually applied is unknown.
2. **Health check path.** The primary target group checks `/health` (`infra/02-workload-dev/alb.tf`). The DR target group checks `/` (`infra/03-dr-pilot-light/dr-alb.tf`), which is the endpoint that returns 500 at the configured error rate.
3. **Missing secret.** The primary task definition injects `ERROR_RATE` from Secrets Manager. The DR task definition has no `secrets` block (see the comment in `infra/03-dr-pilot-light/dr-ecs.tf`). Whether the application starts and serves without it was not verified.

None of these was tested. Item 1 fits the 502 responses best, but other causes were not ruled out.

## What a rerun would need

- **Port and health-check alignment.** Apply the DR stack with the port the image listens on (or share one variable between Phase 2 and Phase 3), and point the DR health check at `/health` like the primary.
- **The missing secret.** Give the DR task an `ERROR_RATE` value (replicate the secret to us-east-1 or set a plain environment variable), or confirm the application's behaviour without it.
- **A script that fails when recovery does not happen.** The exit-status change described above covers the minimum. Saving target health and ECS service events on failure would make the next failure diagnosable.
- **A real DNS or edge switch.** The script curls the DR ALB hostname directly. A drill that measures what a client sees needs Route 53 failover records or an edge origin failover, and the switch time has to be inside the measurement.
- **Saved evidence.** The full terminal output including the reversal, plus timestamps.

None of this was done. The environment was deleted first.

## Expected timing (design estimate, never observed)

| Phase | Estimated duration |
|---|---|
| Scale-down command (primary → 0) | <2 sec API call |
| Existing primary tasks drain | ~30 sec deregistration_delay |
| Scale-up command (DR → 2) | <2 sec API call |
| Fargate task cold start | 30–60 sec |
| ALB target health check passes | 60 sec (2 healthy checks at 30s interval) |
| **Total time-to-recovery** | **not measured** |

## Why Pilot Light vs alternatives

Design-time comparison. The costs are estimates, and the RTO and RPO columns are typical values for each pattern, not measurements from this project.

| Pattern | Standby cost (this project, estimate) | RTO | RPO |
|---|---|---|---|
| Backup/Restore | ~$0/mo | hours | hours |
| **Pilot Light** | **~$17/mo** | **not measured (drill did not recover)** | **not measured** |
| Warm Standby | ~$25/mo (1 task running both regions) | ~30 sec | not measured |
| Multi-Site Active/Active | ~$50/mo (2 tasks both regions, full traffic split) | 0 | 0 |

For a $120 budget over 8–10 weeks, Pilot Light was the pattern chosen on cost. Production-grade systems with strict SLAs would justify Warm Standby or Active/Active.

## Limitations of this drill

- **No data plane traffic during failover.** Real failover would also test database failover, cache warming, queue draining. We only test compute.
- **No DNS swap.** The script hits the DR ALB directly. `infra/03-dr-pilot-light/route53-healthchecks.tf` creates two health checks and one alarm but no failover records. A hosted zone was added later in `infra/08-dns-delegation/`, with no failover records in it. A production drill would include the DNS change in the timing.
- **Single-region human operator.** A real test would also verify that the operator's tools (kubectl, AWS CLI, dashboards) still work when the primary region is "down."
- **No failure evidence beyond the terminal capture.** See [What the status codes indicate](#what-the-status-codes-indicate).

## What the screenshot shows

That the standby service accepted a scale-up call and that the DR load balancer was reachable and answering. It does not show a working failover, and it is not evidence of any recovery time.
