# Lab 05 — RBAC

## Objectives

- Understand the four RBAC resources: Role, ClusterRole, RoleBinding, ClusterRoleBinding
- Write a Role that grants minimal pod read access
- Bind the Role to a ServiceAccount
- Verify permissions with `kubectl auth can-i`
- Test permissions from inside a pod using the mounted token
- Understand the principle of least privilege in practice

## Concepts

### What RBAC controls

RBAC (Role-Based Access Control) determines what actions are allowed on which Kubernetes
resources. Every request to the API server — whether from kubectl, a pod, or a controller —
is evaluated against RBAC rules.

An RBAC rule answers: **can subject X perform verb Y on resource Z?**

- **Subject**: a User, Group, or ServiceAccount
- **Verb**: get, list, watch, create, update, patch, delete
- **Resource**: pods, deployments, secrets, configmaps, etc.

### The four RBAC resources

| Resource | Scope | Purpose |
|----------|-------|---------|
| `Role` | Namespace | Grants permissions within one namespace |
| `ClusterRole` | Cluster-wide | Grants permissions across all namespaces, or for non-namespaced resources |
| `RoleBinding` | Namespace | Binds a Role or ClusterRole to subjects within one namespace |
| `ClusterRoleBinding` | Cluster-wide | Binds a ClusterRole to subjects across all namespaces |

A RoleBinding can reference a ClusterRole — this is how you define reusable permission
templates (ClusterRole) and apply them per-namespace (RoleBinding).

### Reading a Role

```yaml
rules:
- apiGroups: [""]        # "" means core API group (pods, services, etc.)
  resources: ["pods"]    # which resource type
  verbs: ["get", "list"] # which actions are allowed
```

`apiGroups: [""]` covers core resources (pods, services, configmaps, secrets).
`apiGroups: ["apps"]` covers Deployments, ReplicaSets, DaemonSets.
`apiGroups: ["batch"]` covers Jobs and CronJobs.

### Principle of least privilege

Grant only the minimum permissions required. A pod that only reads ConfigMaps should not
be able to delete Deployments. If a compromised pod has broad permissions, an attacker can
escalate their access to the entire cluster.

## Setup

```bash
kind create cluster --name lab05-rbac
```

## Exercises

### Exercise 1 — Create a Role with read-only pod access

```bash
kubectl apply -f manifests/role-pod-reader.yaml

kubectl describe role pod-reader
```

### Exercise 2 — Create a ServiceAccount and bind the Role

```bash
kubectl apply -f manifests/setup.yaml

kubectl describe rolebinding pod-reader-binding
# Shows: Role=pod-reader, Subject=ServiceAccount/lab-sa
```

### Exercise 3 — Verify with kubectl auth can-i

```bash
# Can lab-sa list pods?
kubectl auth can-i list pods --as=system:serviceaccount:default:lab-sa
# yes

# Can lab-sa delete pods?
kubectl auth can-i delete pods --as=system:serviceaccount:default:lab-sa
# no

# Can lab-sa list secrets?
kubectl auth can-i list secrets --as=system:serviceaccount:default:lab-sa
# no

# Can lab-sa list pods in a different namespace?
kubectl auth can-i list pods --as=system:serviceaccount:default:lab-sa -n kube-system
# no — Role is namespace-scoped
```

### Exercise 4 — Test from inside a pod

```bash
kubectl apply -f manifests/pod-rbac-test.yaml

kubectl exec -it rbac-test-pod -- sh

# Inside the pod:
TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
CACERT=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt
NS=$(cat /var/run/secrets/kubernetes.io/serviceaccount/namespace)

# This should succeed — list pods is allowed
curl -s --cacert $CACERT \
  -H "Authorization: Bearer $TOKEN" \
  https://kubernetes.default.svc/api/v1/namespaces/$NS/pods | jq '.items[].metadata.name'

# This should fail — delete is not allowed
curl -s --cacert $CACERT \
  -H "Authorization: Bearer $TOKEN" \
  -X DELETE \
  https://kubernetes.default.svc/api/v1/namespaces/$NS/pods/rbac-test-pod | jq .message

exit
```

### Exercise 5 — Create a ClusterRole for cross-namespace use

```bash
kubectl apply -f manifests/clusterrole.yaml
kubectl apply -f manifests/rolebinding-clusterrole.yaml

# Now lab-sa can list pods in kube-system (via RoleBinding → ClusterRole)
kubectl auth can-i list pods \
  --as=system:serviceaccount:default:lab-sa \
  -n kube-system
# yes — the ClusterRole grants the verb, the RoleBinding scopes it to kube-system
```

### Exercise 6 — Audit who can do what

```bash
# Who can delete pods cluster-wide?
kubectl auth can-i delete pods --all-namespaces --as=system:serviceaccount:default:lab-sa

# Check your own permissions
kubectl auth can-i --list | head -20
```

## Key Takeaways

- `Role` + `RoleBinding` = namespace-scoped; `ClusterRole` + `ClusterRoleBinding` = cluster-wide
- A `RoleBinding` can reference a `ClusterRole` — applies that ClusterRole within one namespace only
- `kubectl auth can-i` is your fastest debugging tool for permission issues
- Always bind to ServiceAccounts (not users) for pod workloads
- `apiGroups: [""]` = core API (pods, services); `["apps"]` = Deployments; `["batch"]` = Jobs
- Grant `list` separately from `get` — they are distinct verbs in RBAC

## CKAD Tips

- `kubectl create role`, `kubectl create clusterrole`, `kubectl create rolebinding` all have `--verb` and `--resource` flags — faster than YAML
- Common exam pattern: create SA → create Role → create RoleBinding in three commands
- `kubectl auth can-i` with `--as` lets you test without switching contexts

## Cleanup

```bash
kind delete cluster --name lab05-rbac
```
