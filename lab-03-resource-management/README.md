# Lab 03 — Resource Management

## Objectives

- Understand the difference between resource requests and limits
- Observe what happens when a container exceeds its memory limit (OOMKilled)
- Understand CPU throttling vs memory termination
- Set namespace-level defaults with LimitRange
- Enforce namespace-wide caps with ResourceQuota
- Know the three QoS classes and how they affect scheduling and eviction

## Concepts

### Requests vs Limits

Every container can declare two resource settings:

- **Request**: the amount of CPU/memory the scheduler *guarantees* will be available.
  The scheduler uses requests to decide which node to place the pod on. If a node doesn't
  have enough free capacity to satisfy all requests, the pod stays Pending.

- **Limit**: the maximum the container is *allowed* to use. Exceeding the limit has
  different consequences for CPU and memory.

```yaml
resources:
  requests:
    cpu: "250m"       # 250 millicores = 0.25 CPU cores
    memory: "128Mi"   # 128 mebibytes
  limits:
    cpu: "500m"
    memory: "256Mi"
```

### CPU throttling vs OOMKill

- **CPU**: limits are enforced by the Linux kernel's CFS scheduler. If a container tries
  to use more CPU than its limit, it is *throttled* — slowed down, but not killed. CPU is
  a compressible resource.

- **Memory**: limits are enforced by the kernel's OOM (Out Of Memory) killer. If a container
  exceeds its memory limit, the kernel kills the process immediately — the container exits
  with reason `OOMKilled`. Memory is not compressible; you can't take it back gradually.

### QoS Classes

Kubernetes assigns every pod a QoS (Quality of Service) class based on its resource settings:

| Class | Condition | Eviction priority |
|-------|-----------|------------------|
| `Guaranteed` | requests == limits for all containers | Last to be evicted |
| `Burstable` | requests < limits (or only one set) | Middle |
| `BestEffort` | no requests or limits set | First to be evicted |

When a node runs out of resources, Kubernetes evicts BestEffort pods first, then Burstable,
then Guaranteed. Set requests and limits on production pods to get Guaranteed or Burstable class.

### LimitRange

A `LimitRange` sets defaults and bounds for pods/containers in a namespace. If a container
has no resource settings, LimitRange applies defaults automatically. If a container exceeds
the max, the API server rejects it.

### ResourceQuota

A `ResourceQuota` caps the total resources consumed by all objects in a namespace. Useful
for multi-team clusters where you want to prevent one team from starving others.

## Setup

```bash
kind create cluster --name lab03-resources
```

## Exercises

### Exercise 1 — Set resource requests and limits

```bash
kubectl apply -f manifests/pod-resources.yaml

kubectl describe pod resource-pod
# Look at the "Requests" and "Limits" section
# Also check the QoS class in the pod status
kubectl get pod resource-pod -o jsonpath='{.status.qosClass}'
```

### Exercise 2 — Observe OOMKilled

Deploy a pod that allocates more memory than its limit:

```bash
kubectl apply -f manifests/pod-oom.yaml

# Watch the pod — it will be OOMKilled and restart
kubectl get pod oom-pod -w

# After it's restarted, check the reason
kubectl describe pod oom-pod | grep -A5 "Last State"
# Should show: Reason: OOMKilled
```

### Exercise 3 — Observe CPU throttling

Deploy a CPU-hungry pod with a low CPU limit and watch it get throttled (slowed, not killed):

```bash
kubectl apply -f manifests/pod-cpu-stress.yaml

# Check CPU usage (requires metrics-server — skip if not installed)
kubectl top pod cpu-stress-pod

# The pod stays Running but its work is slowed by the kernel scheduler
kubectl describe pod cpu-stress-pod | grep cpu
```

### Exercise 4 — QoS classes

Deploy three pods with different resource configurations and observe their QoS classes:

```bash
kubectl apply -f manifests/qos-pods.yaml

kubectl get pod -l lab=03 -o custom-columns='NAME:.metadata.name,QOS:.status.qosClass'
# guaranteed-pod → Guaranteed
# burstable-pod  → Burstable
# besteffort-pod → BestEffort
```

### Exercise 5 — Apply a LimitRange

```bash
kubectl create namespace limited
kubectl apply -f manifests/limitrange.yaml -n limited

# Try to create a pod with no resources — LimitRange injects defaults
kubectl run defaulted --image=nginx:alpine -n limited
kubectl describe pod defaulted -n limited | grep -A8 "Limits"
# Should show the LimitRange defaults

# Try to create a pod exceeding the max — should be rejected
kubectl apply -f manifests/pod-exceeds-limit.yaml -n limited
# Error: exceeds the maximum allowed value
```

### Exercise 6 — Apply a ResourceQuota

```bash
kubectl create namespace quota-ns
kubectl apply -f manifests/resourcequota.yaml -n quota-ns

kubectl describe resourcequota -n quota-ns
# Shows current usage vs limits

# Create pods until the quota is hit
kubectl apply -f manifests/quota-test-pods.yaml -n quota-ns
# The last pod should fail: exceeded quota
```

## Key Takeaways

- **Requests** affect scheduling (which node); **limits** affect runtime (throttle or kill)
- CPU over-limit → throttled (slow); Memory over-limit → OOMKilled (container exits)
- Always set requests on production pods — without them, pods get `BestEffort` QoS and are evicted first
- `Guaranteed` QoS (requests == limits) is safest for latency-sensitive workloads
- `LimitRange`: per-object defaults and bounds; `ResourceQuota`: namespace-wide total caps
- A pod with no limits but requests set is `Burstable` — good for most workloads

## CKAD Tips

- CPU is specified in millicores: `500m` = 0.5 CPU. Memory uses Mi/Gi (not MB/GB)
- `kubectl describe pod` shows both Requests/Limits and the QoS class
- Exam may ask you to set limits on an existing deployment: `kubectl set resources`

## Cleanup

```bash
kind delete cluster --name lab03-resources
```
