# Lab 07 — Linux Capabilities

## Objectives

- Understand what Linux capabilities are and why they replace "run as root"
- Observe which capabilities a default container has
- Drop all capabilities and add back only what's needed
- Understand common capabilities and their use cases
- Apply capability dropping as a hardening practice

## Concepts

### The problem with root

Historically, Linux had a binary permission model: either you're root (can do anything) or
you're not. Running a process that needs one privileged action (like binding to port 80)
meant running it as root — giving it permission to do everything.

**Capabilities** divide root's privileges into distinct units. Instead of giving a process
full root, you grant it only the specific capability it needs:

- `NET_BIND_SERVICE`: bind to ports below 1024
- `CHOWN`: change file ownership
- `SETUID`/`SETGID`: switch user/group identity
- `SYS_PTRACE`: trace other processes (needed by some debuggers)
- `NET_ADMIN`: configure network interfaces

### Default container capabilities

By default, Docker/Kubernetes containers run with a subset of capabilities (not all root
capabilities, but more than a typical non-root user). This set includes `CHOWN`, `SETUID`,
`SETGID`, `NET_BIND_SERVICE`, and others — enough for most apps, but more than most need.

### Best practice: drop ALL, add back selectively

The hardest containers to exploit are those that drop all capabilities and only add back
the minimum needed:

```yaml
securityContext:
  capabilities:
    drop: ["ALL"]
    add: ["NET_BIND_SERVICE"]
```

Combining `drop: [ALL]` with `runAsNonRoot: true` and `readOnlyRootFilesystem: true`
gives you a well-hardened container.

## Setup

```bash
kind create cluster --name lab07-caps
```

## Exercises

### Exercise 1 — Inspect default capabilities

```bash
kubectl run default-caps --image=nicolaka/netshoot --restart=Never -- sleep infinity

kubectl exec default-caps -- cat /proc/1/status | grep CapEff
# CapEff: 00000000a80425fb (hex bitmap of effective capabilities)

# Decode it to human-readable form
kubectl exec default-caps -- capsh --decode=00000000a80425fb
# Shows: cap_chown,cap_dac_override,cap_fowner,cap_fsetid,cap_kill,
#        cap_setgid,cap_setuid,cap_setpcap,cap_net_bind_service,cap_net_raw,
#        cap_sys_chroot,cap_mknod,cap_audit_write,cap_setfcap
```

### Exercise 2 — Drop all capabilities

```bash
kubectl apply -f manifests/pod-drop-all.yaml

kubectl exec drop-all-pod -- cat /proc/1/status | grep CapEff
# CapEff: 0000000000000000 — no capabilities at all

# Try to change file ownership — requires CHOWN capability
kubectl exec drop-all-pod -- chown 1000 /tmp
# Operation not permitted
```

### Exercise 3 — Add NET_BIND_SERVICE only

```bash
kubectl apply -f manifests/pod-bind-service.yaml

kubectl exec bind-service-pod -- cat /proc/1/status | grep CapEff
# Only NET_BIND_SERVICE is present

# With only NET_BIND_SERVICE, the container can't do most privileged operations
kubectl exec bind-service-pod -- chown 1000 /tmp
# Operation not permitted — CHOWN was dropped

# But it could bind to port 80 (if it ran a web server)
```

### Exercise 4 — SYS_PTRACE for debugging

```bash
kubectl apply -f manifests/pod-ptrace.yaml

# Without SYS_PTRACE, strace fails
kubectl run no-ptrace --image=nicolaka/netshoot --restart=Never -- sleep infinity
kubectl exec no-ptrace -- strace -p 1 2>&1 | head -3
# attach: ptrace(PTRACE_SEIZE): Operation not permitted

# With SYS_PTRACE, it works
kubectl exec ptrace-pod -- strace ls 2>&1 | head -5
```

### Exercise 5 — Hardened pod combining all controls

```bash
kubectl apply -f manifests/pod-hardened.yaml

kubectl exec hardened-pod -- id
# uid=1000 — non-root

kubectl exec hardened-pod -- cat /proc/1/status | grep CapEff
# 0000000000000000 — no capabilities

kubectl exec hardened-pod -- sh -c "echo test > /tmp/test"
# Read-only file system

kubectl describe pod hardened-pod | grep -A10 "securityContext"
```

## Key Takeaways

- Capabilities break root into discrete privileges — grant only what's needed
- Default containers have ~14 capabilities; most apps need 0 or 1
- `drop: ["ALL"]` removes all capabilities; then `add: ["NET_BIND_SERVICE"]` adds back one
- `capsh --decode=<hex>` translates the raw capability bitmask to human-readable names
- `SYS_PTRACE` enables process tracing — useful for debuggers, dangerous in production
- The hardened combination: `drop: [ALL]` + `runAsNonRoot: true` + `readOnlyRootFilesystem: true` + `allowPrivilegeEscalation: false`

## CKAD Tips

- Know the `capabilities.add` and `capabilities.drop` fields under `securityContext`
- `drop: ["ALL"]` is written as a list — `["ALL"]` not `"ALL"`
- You won't need to memorise all capability names — `NET_BIND_SERVICE` and the concept of dropping ALL are the most likely exam targets

## Cleanup

```bash
kind delete cluster --name lab07-caps
```
