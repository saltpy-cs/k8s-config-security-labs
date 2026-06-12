# Lab 08 — Resource Quotas and LimitRanges

## Objectives

- Understand LimitRange: per-object defaults and bounds in a namespace
- Understand ResourceQuota: total caps across all objects in a namespace
- See the interaction: LimitRange injects defaults so pods satisfy quota requirements
- Observe the API server rejecting resources that exceed limits or quotas
- Know when to use each tool

## Concepts

### Two different problems, two different tools

**LimitRange** answers: *what are the rules for individual objects?*
- "No single container may request more than 2 CPU"
- "Every container must have at least 50m CPU request"
- "If a container doesn't specify limits, default to 200m CPU / 128Mi memory"

**ResourceQuota** answers: *how much can the whole namespace consume in total?*
- "All pods combined may not request more than 10 CPU"
- "There may not be more than 20 pods in this namespace"
- "There may not be more than 5 LoadBalancer services"

### Why you need both

Without a LimitRange, pods with no resource settings consume quota as if they requested 0
— which means they can bypass the quota entirely. LimitRange + ResourceQuota work together:
LimitRange ensures every pod has some resource request, and ResourceQuota ensures the
total stays within bounds.

### LimitRange object types

LimitRange can apply to `Container`, `Pod`, or `PersistentVolumeClaim`. The `Container`
type is most common — it applies per-container within a pod.

## Setup

```bash
kind create cluster --name lab08-quota
```

## Exercises

### Exercise 1 — Apply a LimitRange and observe defaults being injected

```bash
kubectl create namespace demo
kubectl apply -f manifests/limitrange.yaml -n demo

kubectl describe limitrange default-limits -n demo

# Create a pod with NO resource settings
kubectl run no-limits --image=nginx:alpine -n demo --restart=Never

# The pod should have resources injected by LimitRange
kubectl describe pod no-limits -n demo | grep -A8 "Limits:"
```

### Exercise 2 — LimitRange rejects objects exceeding the max

```bash
kubectl apply -f manifests/pod-exceeds-limit.yaml -n demo
# Error: maximum cpu usage per Container is 1, but limit is 4
```

### Exercise 3 — Apply a ResourceQuota

```bash
kubectl create namespace quota-demo
kubectl apply -f manifests/limitrange.yaml -n quota-demo
kubectl apply -f manifests/resourcequota.yaml -n quota-demo

kubectl describe resourcequota team-quota -n quota-demo
# Shows: used (0) vs hard limits
```

### Exercise 4 — Fill the quota

```bash
# Create pods until the quota is hit
kubectl apply -f manifests/deployment-small.yaml -n quota-demo

# Scale until quota is exceeded
kubectl scale deployment small-app --replicas=5 -n quota-demo

kubectl describe resourcequota team-quota -n quota-demo
# Watch used/hard values change

kubectl scale deployment small-app --replicas=8 -n quota-demo
# Some pods will fail to schedule — quota exceeded
kubectl get pods -n quota-demo
kubectl describe replicaset -n quota-demo | grep -A3 "Warning"
# Error creating: pods "..." is forbidden: exceeded quota
```

### Exercise 5 — Object count quota

```bash
kubectl apply -f manifests/count-quota.yaml -n quota-demo

kubectl describe resourcequota object-counts -n quota-demo

# Try to create more secrets than allowed
for i in 1 2 3 4 5 6; do
  kubectl create secret generic secret-$i --from-literal=key=val -n quota-demo 2>&1 | tail -1
done
# The 6th secret should be rejected
```

### Exercise 6 — Quota scope selectors (advanced)

ResourceQuota can be scoped to only apply to certain pods (e.g. only BestEffort pods):

```bash
kubectl apply -f manifests/scoped-quota.yaml -n quota-demo
kubectl describe resourcequota besteffort-quota -n quota-demo
```

## Key Takeaways

- `LimitRange` sets per-object rules: defaults (injected when missing), min, and max
- `ResourceQuota` sets namespace-wide totals: compute resources and object counts
- LimitRange and ResourceQuota are complementary — use both together
- Without LimitRange, pods with no requests can silently bypass ResourceQuota
- Quota enforcement is at admission time — existing objects are not affected when you add a quota
- `kubectl describe resourcequota` shows current usage vs limits — useful for debugging

## CKAD Tips

- Know the difference: LimitRange is per-object, ResourceQuota is per-namespace total
- Quota rejection error appears on the ReplicaSet, not the pod — check `kubectl describe rs`
- `kubectl describe limitrange` and `kubectl describe resourcequota` are your debugging tools

## Cleanup

```bash
kind delete cluster --name lab08-quota
```
