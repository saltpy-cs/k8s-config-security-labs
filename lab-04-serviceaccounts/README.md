# Lab 04 — ServiceAccounts

## Objectives

- Understand why pods have an identity (ServiceAccount)
- Inspect the default ServiceAccount and its auto-mounted token
- Create a custom ServiceAccount and assign it to a pod
- Use a pod's mounted token to authenticate API server requests
- Disable automatic token mounting for pods that don't need API access

## Concepts

### Why pods need an identity

When a pod calls the Kubernetes API — to list other pods, read a ConfigMap, update a
Deployment — the API server needs to know who is making the request in order to apply
RBAC rules. Pods authenticate using **ServiceAccount** tokens.

Every namespace has a `default` ServiceAccount. Unless you specify otherwise, every pod
runs as this ServiceAccount. The token is automatically mounted into the pod at:

```
/var/run/secrets/kubernetes.io/serviceaccount/token
```

Along with the CA certificate and the namespace name. Your application code can use this
token to make authenticated API requests.

### The token format

Since Kubernetes 1.21, tokens are **bound service account tokens** — short-lived JWTs
that are bound to the specific pod and expire after a set time (default 1 hour). The
kubelet rotates them automatically. This replaced the old long-lived, non-expiring tokens.

### When to use custom ServiceAccounts

The `default` ServiceAccount has no permissions (unless you've granted it some via RBAC).
Create a custom ServiceAccount when your application needs specific API permissions. By
creating a dedicated ServiceAccount per application, you can grant minimal permissions
to exactly the pod that needs them — following the principle of least privilege.

### Disabling automount

Pods that don't call the Kubernetes API don't need the token at all. Disable auto-mounting
to reduce the attack surface: if the pod is compromised, the attacker won't have a token to
make API calls with.

## Setup

```bash
kind create cluster --name lab04-sa
```

## Exercises

### Exercise 1 — Inspect the default ServiceAccount

```bash
kubectl get serviceaccount
kubectl describe serviceaccount default

# See what's mounted in a running pod
kubectl run test --image=nginx:alpine --restart=Never
kubectl exec test -- ls /var/run/secrets/kubernetes.io/serviceaccount/
kubectl exec test -- cat /var/run/secrets/kubernetes.io/serviceaccount/token
# This is a JWT — decode it at jwt.io to see the claims
```

### Exercise 2 — Create a custom ServiceAccount

```bash
kubectl apply -f manifests/serviceaccount.yaml

kubectl get serviceaccount
kubectl describe serviceaccount app-sa
```

### Exercise 3 — Assign a ServiceAccount to a pod

```bash
kubectl apply -f manifests/pod-with-sa.yaml

kubectl exec pod-with-sa -- cat /var/run/secrets/kubernetes.io/serviceaccount/token | cut -d. -f2 | base64 -d 2>/dev/null | jq .
# The "sub" claim shows: system:serviceaccount:default:app-sa
# This is how the API server identifies which ServiceAccount is making requests
```

### Exercise 4 — Call the API server from inside a pod

```bash
kubectl exec -it pod-with-sa -- sh

# Inside the pod:
TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
CACERT=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt
NAMESPACE=$(cat /var/run/secrets/kubernetes.io/serviceaccount/namespace)

# Try to list pods (will be forbidden — no RBAC grant yet)
curl -s --cacert $CACERT \
  -H "Authorization: Bearer $TOKEN" \
  https://kubernetes.default.svc/api/v1/namespaces/$NAMESPACE/pods

# Exit
```

The 403 Forbidden response is expected — you've authenticated successfully (the API server
knows who you are) but you haven't been authorised (no RBAC rules grant this SA permission
to list pods). RBAC is covered in lab 05.

### Exercise 5 — Disable automount

```bash
kubectl apply -f manifests/pod-no-automount.yaml

kubectl exec pod-no-automount -- ls /var/run/secrets/ 2>/dev/null || echo "No secrets mounted"
# Directory should not exist or be empty
```

You can also disable automount at the ServiceAccount level, which applies to all pods
using that SA (unless overridden at the pod level):

```bash
kubectl apply -f manifests/sa-no-automount.yaml

kubectl describe serviceaccount no-mount-sa | grep "Automount"
```

## Key Takeaways

- Every pod runs as a ServiceAccount; if unspecified, it uses the `default` SA in its namespace
- The token is mounted at `/var/run/secrets/kubernetes.io/serviceaccount/token`
- Token, CA cert, and namespace are all available at that path
- The `default` SA has no RBAC permissions by default — safe but useless for API calls
- Create dedicated ServiceAccounts per application; grant only the permissions needed
- Disable automount (`automountServiceAccountToken: false`) for pods that don't call the API
- Since k8s 1.21, tokens are short-lived and bound to the pod — they expire and auto-rotate

## CKAD Tips

- `kubectl create serviceaccount <name>` is the fastest way to create one
- Set `serviceAccountName` in the pod spec (not `serviceAccount` — that's deprecated)
- Exam often pairs SA creation with RBAC (lab 05) — know both together

## Cleanup

```bash
kind delete cluster --name lab04-sa
```
