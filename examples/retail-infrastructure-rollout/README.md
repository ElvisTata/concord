# Retail infrastructure rollout with Concord and Terraform

This independent portfolio case study builds on Walmart Labs’ public Concord workflow engine. It models a staged rollout of AWS infrastructure for a fictional retailer. All milestones, thresholds, and roles below are illustrative.

## Scope and delivery gates

| Gate | Owner | Evidence required | Decision |
| --- | --- | --- | --- |
| G1 Design | Platform lead | Resource inventory, service owners, reviewed network and IAM boundaries, estimated monthly spend | Approve sandbox scope |
| G2 Validation | DevOps lead | Terraform formatting and validation output, peer-reviewed plan from a sandbox account, immutable commit SHA | Approve pilot |
| G3 Pilot | SRE lead | Smoke tests, dashboard baseline, paging route, rollback rehearsal | Approve staged expansion |
| G4 Handoff | Operations lead | Runbook, ownership, budget alerts, incident drill, access review | Accept operational ownership |

## Workflow and evidence

1. Run the example's validation flow from the fork in an isolated workspace. Record the commit SHA, Terraform version, and command outcomes in the change ticket.
2. Generate a plan separately with the sandbox AWS identity and explicitly reviewed state configuration. Have a reviewer examine resource additions, replacements, removals, and estimated recurring cost. Store the evidence in the access-controlled change system.
3. Release to the pilot after approval. Compare error rate, latency, and health-check success against the agreed baseline before expanding. Stop expansion if error rate rises more than 1 percentage point for 10 minutes or a critical health check fails twice in succession. These are exercise thresholds.
4. For an application regression, route traffic back to the previously healthy deployment. For infrastructure regression, build and review a corrective Terraform plan against the current state and last known-good configuration. Have the platform lead check irreversible changes and data recovery dependencies before applying a corrective change.

## Risk and cost register

| Risk | Owner | Control | Trigger |
| --- | --- | --- | --- |
| Wrong account or state | Platform lead | Review account identity and state configuration before plan | Unexpected account, workspace, or backend |
| Disruptive resource replacement | SRE lead | Review destroy and replacement actions explicitly | Any replacement of a shared dependency |
| Spending growth | FinOps reviewer | Require resource tags, estimated recurring cost, and budget ownership | Estimate exceeds approved baseline by 10% |
| Rollback delays | Operations lead | Rehearse traffic recovery and document dependencies | Pilot misses the agreed recovery objective |

## Acceptance criteria

- A failed Terraform check stops the validation flow and blocks pilot review.
- A reviewer can trace each rollout decision to the commit and its evidence.
- The pilot rollback is rehearsed and measured before expanding deployment.
- The operations owner accepts the service and its cost monitoring.

Upstream: [Walmart Labs Concord](https://github.com/walmartlabs/concord). The scenario and rollout controls are portfolio additions.
