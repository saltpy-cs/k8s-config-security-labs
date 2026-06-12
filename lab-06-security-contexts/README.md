# Lab 06 — SecurityContexts

## Objectives

- Understand what a SecurityContext controls
- Run containers as a specific non-root user and group
- Enable `runAsNonRoot` to block accidental root containers
- Mount the container filesystem as read-only
- Understand pod-level vs container-level SecurityContext
- Verify security settings from inside the container

## Concepts

### Why containers run as root by default

Most container images default to running as root (UID 0). This is convenient during
development but dangerous in production: if an attacker exploits a vulnerability in
your app and escapes the container, they may have root on the node.

The `securityContext` field lets you change this — specifying which user/group the
container process runs as, whether it can escalate privileges, and whether the filesystem
is writable.

### Pod-level vs container-level

SecurityContext can be set at two levels:

- **Pod-level** (`spec.securityContext`): applies to all containers in the pod
- **Container-level** (`spec.containers[].securityContext`): overrides pod-level for that container

Container-level settings take precedence. Set pod-level for defaults, container-level for exceptions.

### Key fields

| Field | Effect |
|-------|--------|
| `runAsUser: 1000` | Run container process as UID 1000 |
| `runAsGroup: 3000` | Run container process as GID 3000 |
| `fsGroup: 2000` | All files in mounted volumes are owned by this GID |
| `runAsNonRoot: true` | Reject the pod if the image runs as root (UID 0) |
| `readOnlyRootFilesystem: true` | Container cannot write to its own filesystem |
| `allowPrivilegeEscalation: false` | Process cannot gain more privileges than its parent |

## Setup

```bash
kind create cluster --name lab06-secctx
```

## Exercises

### Exercise 1 — Run as a specific user

```bash
kubectl apply -f manifests/pod-run-as-user.yaml

kubectl exec run-as-user-pod -- id
# uid=1000 gid=3000 groups=3000,2000
# uid=runAsUser, gid=runAsGroup, 2000 from fsGroup

kubectl exec run-as-user-pod -- whoami
# Might show "1000" if the user isn't in /etc/passwd
```

### Exercise 2 — runAsNonRoot

```bash
kubectl apply -f manifests/pod-non-root.yaml

# This will SUCCEED because the image uses a non-root user
kubectl get pod non-root-pod -w
# Should reach Running state

# Apply a pod that tries to run as root with runAsNonRoot: true
kubectl apply -f manifests/pod-root-rejected.yaml

kubectl describe pod root-rejected-pod | grep -A5 "Warning"
# Error: container has runAsNonRoot and image will run as root
```

### Exercise 3 — Read-only root filesystem

```bash
kubectl apply -f manifests/pod-readonly-fs.yaml

# Try to write to the root filesystem — should fail
kubectl exec readonly-pod -- sh -c "echo test > /tmp/test.txt"
# Read-only file system

# But writing to an emptyDir volume (explicitly mounted) still works
kubectl exec readonly-pod -- sh -c "echo test > /writable/test.txt"
kubectl exec readonly-pod -- cat /writable/test.txt
# test — volumes are writable even with readOnlyRootFilesystem
```

### Exercise 4 — allowPrivilegeEscalation

```bash
kubectl apply -f manifests/pod-no-privesc.yaml

kubectl exec no-privesc-pod -- cat /proc/1/status | grep NoNewPrivs
# NoNewPrivs: 1 — the process cannot gain more privileges
```

### Exercise 5 — Container-level overrides pod-level

```bash
kubectl apply -f manifests/pod-mixed-context.yaml

# Main container runs as user 1000 (pod-level)
kubectl exec mixed-pod -c main -- id
# uid=1000

# Sidecar overrides to user 2000 (container-level)
kubectl exec mixed-pod -c sidecar -- id
# uid=2000
```

## Key Takeaways

- Set `runAsNonRoot: true` as a baseline for all production pods
- Set `readOnlyRootFilesystem: true` to limit what a compromised container can modify
- Set `allowPrivilegeEscalation: false` to prevent privilege escalation via setuid binaries
- `fsGroup` affects volume ownership — useful for shared volumes between containers
- Pod-level securityContext sets defaults; container-level overrides for specific containers
- Even with `readOnlyRootFilesystem: true`, explicitly mounted volumes are writable

## CKAD Tips

- Know the exact field names — `runAsUser` not `user`, `readOnlyRootFilesystem` not `readOnly`
- `securityContext` at pod level vs container level is a common exam distinction
- If a pod won't start and you see an error about root, check `runAsNonRoot`

## Cleanup

```bash
kind delete cluster --name lab06-secctx
```
