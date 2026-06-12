# CKAD Practice Test — Application Environment, Configuration & Security

This test simulates the Application Environment, Configuration and Security domain of the CKAD exam
(25% of the exam). All questions are hands-on: you make changes to a live cluster and verify with `kubectl`.

## Format

- **10 questions**, 60 points total
- **Suggested time**: 75 minutes
- You may use the official Kubernetes docs: https://kubernetes.io/docs
- You may NOT use pre-written YAML from the labs — write everything from scratch or use
  `kubectl` imperative commands, just like the real exam

## Setup

Run this once before starting the test.

```bash
# From the practice-test/ directory:
kind create cluster --name ckad-config --config setup/kind-config.yaml

# Seed the pre-existing resources
kubectl apply -f setup/seed.yaml

# Wait for all pods to settle
kubectl get pods -A --watch
# Press Ctrl+C when things stabilise — some pods intentionally start broken (that's the point)
```

## Scoring

| Score | Result |
|-------|--------|
| 54–60 | Pass (equivalent to ~90%) |
| 42–53 | Borderline — review weak areas |
| < 42  | More practice needed |

The real CKAD pass mark is 66%. This test is harder than average to give you margin.

## Verifying your answers

Each question tells you exactly how to verify it. Run the verification commands after completing
each task. Answers are in `solutions/solutions.md` — only look after you've tried.

## Cleanup

```bash
kind delete cluster --name ckad-config
```
