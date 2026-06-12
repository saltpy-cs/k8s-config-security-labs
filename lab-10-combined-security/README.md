# Lab 10 — Combined Security Controls

## Objectives

- Apply all security controls from labs 01-09 together to a realistic application
- Deploy an app with: dedicated ServiceAccount, RBAC, SecurityContext, capabilities dropped,
  ConfigMap for config, Secret for credentials, ResourceQuota and LimitRange on its namespace
- Verify each control is in place
- Understand how these controls work together and why each matters

## Concepts

This lab does not introduce new concepts. It shows what a production-ready pod spec looks
like when all controls are applied together. Each control addresses a different threat:

| Control | Threat mitigated |
|---------|-----------------|
| Dedicated ServiceAccount | Compromised pod can only do what its SA is granted |
| RBAC (read-only) | SA can't create/delete resources to escalate |
| `runAsNonRoot` | Container process has no root privileges on the node |
| `readOnlyRootFilesystem` | Malware can't write to the container filesystem |
| `drop: [ALL]` capabilities | No kernel capabilities for privilege escalation |
| `allowPrivilegeEscalation: false` | setuid binaries can't grant root |
| Secret for credentials | DB password not visible in pod spec or env via ConfigMap |
| ResourceQuota | App can't consume unlimited cluster resources |
| LimitRange | App can't run without resource requests (BestEffort QoS) |

## Setup

```bash
kind create cluster --name lab10-combined
```

## Exercises

### Exercise 1 — Create the namespace with quota and limits

```bash
kubectl create namespace secure-app
kubectl apply -f manifests/namespace-controls.yaml

kubectl describe limitrange -n secure-app
kubectl describe resourcequota -n secure-app
```

### Exercise 2 — Create the ServiceAccount and RBAC

```bash
kubectl apply -f manifests/rbac.yaml -n secure-app

kubectl get serviceaccount -n secure-app
kubectl get role,rolebinding -n secure-app

# Verify: can the SA list configmaps (its only permission)?
kubectl auth can-i list configmaps \
  --as=system:serviceaccount:secure-app:app-sa \
  -n secure-app
# yes

kubectl auth can-i list secrets \
  --as=system:serviceaccount:secure-app:app-sa \
  -n secure-app
# no
```

### Exercise 3 — Create ConfigMap and Secret

```bash
kubectl apply -f manifests/config.yaml -n secure-app

kubectl get configmap app-config -n secure-app
kubectl get secret db-secret -n secure-app

# Secrets are base64-encoded — not plaintext in the YAML
kubectl get secret db-secret -n secure-app -o jsonpath='{.data.password}' | base64 -d
```

### Exercise 4 — Deploy the hardened application

```bash
kubectl apply -f manifests/deployment.yaml -n secure-app

kubectl get pods -n secure-app
kubectl describe pod -n secure-app -l app=secure-app
```

Look at the pod description and verify each security control:
- `Service Account: app-sa` (not default)
- `securityContext.runAsUser: 1000`
- `securityContext.readOnlyRootFilesystem: true`
- `securityContext.allowPrivilegeEscalation: false`
- `securityContext.capabilities.drop: [ALL]`

### Exercise 5 — Verify controls are enforced

```bash
POD=$(kubectl get pod -n secure-app -l app=secure-app -o jsonpath='{.items[0].metadata.name}')

# Check: running as non-root
kubectl exec -n secure-app $POD -- id
# uid=1000 gid=1000

# Check: no capabilities
kubectl exec -n secure-app $POD -- cat /proc/1/status | grep CapEff
# 0000000000000000

# Check: filesystem is read-only
kubectl exec -n secure-app $POD -- sh -c "echo hack > /hack.txt" 2>&1
# Read-only file system

# Check: config is accessible
kubectl exec -n secure-app $POD -- env | grep LOG_LEVEL
# LOG_LEVEL=info

# Check: secret is accessible
kubectl exec -n secure-app $POD -- cat /etc/secrets/password
# (the password value — secret is read as a file, not an env var)

# Check: SA token is mounted (app can list configmaps)
TOKEN=$(kubectl exec -n secure-app $POD -- cat /var/run/secrets/kubernetes.io/serviceaccount/token)
CACERT=/tmp/ca.crt
kubectl exec -n secure-app $POD -- cat /var/run/secrets/kubernetes.io/serviceaccount/ca.crt > $CACERT
curl -s --cacert $CACERT \
  -H "Authorization: Bearer $TOKEN" \
  https://kubernetes.default.svc/api/v1/namespaces/secure-app/configmaps | jq '.items[].metadata.name'
# app-config
```

### Exercise 6 — Confirm quota is being consumed

```bash
kubectl describe resourcequota app-quota -n secure-app
# Shows: requests.cpu used=200m/500m, requests.memory used=128Mi/256Mi etc.

# Try to deploy more pods than the quota allows
kubectl scale deployment secure-app --replicas=10 -n secure-app

kubectl get pods -n secure-app
# Only quota-allowed number of pods will be Running
kubectl describe replicaset -n secure-app | grep -A3 "Warning"
# exceeded quota
```

## Full Pod Spec Reference

See `manifests/deployment.yaml` for the full annotated pod spec with all security controls
applied. This is a useful template for production deployments.

## Key Takeaways

- Security controls layer — none is sufficient alone; all together they dramatically reduce attack surface
- The ConfigMap+Secret+SA+RBAC pattern is the standard way to give applications access to config and credentials
- `readOnlyRootFilesystem` requires emptyDir mounts for any path the app needs to write (e.g. /tmp)
- ResourceQuota + LimitRange together prevent both namespace-level abuse and individual pod abuse
- This combined pod spec is production-ready — use it as a template

## Cleanup

```bash
kind delete cluster --name lab10-combined
```
