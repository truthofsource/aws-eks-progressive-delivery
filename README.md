# Blue-Green and Canary Deployments on Amazon EKS with Argo Rollouts

[![Blue-Green and Canary Deployments on Amazon EKS with Argo Rollouts](docs/diagrams/architecture.png)](docs/diagrams/architecture.svg)

[View SVG](docs/diagrams/architecture.svg) · [Download PNG](docs/diagrams/architecture.png) · [Edit in draw.io](docs/diagrams/architecture.drawio)

## The Business Problem

A healthy readiness probe can hide application errors after a release reaches users.

## What Was Built

Argo CD → Argo Rollouts → Kubernetes Services → Prometheus. The diagram follows the implementation and verification sequence.

## Tools Used and What They Do

| Component | Responsibility |
| --- | --- |
| Argo CD | Reconcile the desired release. |
| Argo Rollouts | Control revisions and promotion. |
| Kubernetes Services | Separate active and preview traffic. |
| Prometheus | Evaluate synthetic request results. |

## Step by Step

### Step 1 — Prepare the test

Start with a healthy stable revision and a dedicated namespace. Define active and preview services for blue-green and a separate service for canary traffic.

### Step 2 — Implement the control

Promote the preview after checking its response. For a canary, vary replica counts and measure actual traffic share during the pause.

### Step 3 — Verify the outcome

Introduce a bad response in the test revision while readiness stays healthy. Compare application errors with rollout state and verify the serving revision after recovery.

## Verification Command

Select the exercise cluster and namespace. Read the saved phase for each analysis, then confirm the active service's response separately.

```bash
kubectl get analysisruns -n "$NAMESPACE" -o 'custom-columns=NAME:.metadata.name,PHASE:.status.phase'
```

## Proof It Works

The exercise used separate internal services and a four-replica stable baseline. The canary targeted 25 percent exposure by replica count; individual requests were not guaranteed that split.

Three saved Argo AnalysisRun results distinguish a bad release (Failed), a healthy release (Successful), and no traffic (Inconclusive). A period without samples therefore could not count as a healthy promotion.

## Troubleshooting Lessons

Use successful application responses for the release decision. Readiness alone can stay green during the test fault.

## Scope and Closeout

The no-traffic result came from a standalone query check. An empty result can also mean missing series. Blue-green was tested separately: active served v1 while preview served v2, then active served v2 after promotion.

## Scaling and Tradeoffs

Blue-green keeps a replacement ready for inspection at the cost of duplicate capacity. Replica-based canaries use fewer resources, but their actual request share varies.

Size the rollout for peak traffic and enough candidate requests to evaluate errors. Define what happens when low traffic or missing telemetry leaves analysis inconclusive.

## Before Production

Test the rollout through the intended ingress with representative clients. Verify promotion, abort and rollback using client responses, and check compatibility with any persistent data changes.

## Cost and Cleanup

Remove demo workloads and monitoring with their owner. Retain shared EKS workers only if another exercise still needs them.
