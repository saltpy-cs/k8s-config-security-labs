# Solutions — Configuration & Security

---

## Q1 — Create a ConfigMap and consume it as environment variables

```bash
kubectl create configmap app-config \
  --from-literal=APP_ENV=production \
  --from-literal=LOG_LEVEL=info \
  --from-literal=PORT=8080 \
  -n ckad-cfg
```

Pod using `envFrom`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: config-reader
  namespace: ckad-cfg
spec:
  containers:
  - name: app
    image: busybox
    command: ["sh", "-c", "env && sleep infinity"]
    envFrom:
    - configMapRef:
        name: app-config
```

**Common mistakes:**
- Using `env[].valueFrom.configMapKeyRef` (loads one key at a time) instead of `envFrom` (loads all keys)
- Forgetting that `envFrom` uses the ConfigMap key names directly as env var names — so the keys must be valid env var names

---

## Q2 — Create a Secret and mount it as a volume

```bash
kubectl create secret generic db-creds \
  --from-literal=username=dbadmin \
  --from-literal=password=sup3rs3cr3t \
  -n ckad-cfg
```

Pod mounting the secret as a volume:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-reader
  namespace: ckad-cfg
spec:
  containers:
  - name: app
    image: busybox
    command: ["sleep", "infinity"]
    volumeMounts:
    - name: creds
      mountPath: /etc/db-creds
      readOnly: true
  volumes:
  - name: creds
    secret:
      secretName: db-creds
```

**Key points:**
- Each key in the Secret becomes a file at `mountPath/<key>` — so `username` becomes `/etc/db-creds/username`
- Always add `readOnly: true` to secret volume mounts (good security practice)
- Secret values are base64-encoded at rest but decoded when mounted — `cat /etc/db-creds/username` shows the plain text

---

## Q3 — Fix a pod stuck in OOMKilled

**Diagnose:**

```bash
kubectl describe pod memory-hog -n ckad-sec
# Look for: Last State, Reason: OOMKilled
# Also check: Limits section shows Memory: 16Mi
```

**Fix:** Export, edit, delete, and recreate:

```bash
kubectl get pod memory-hog -n ckad-sec -o yaml > /tmp/memory-hog.yaml
# Edit /tmp/memory-hog.yaml:
#   limits.memory: 16Mi  →  limits.memory: 200Mi
#   requests.memory: 50Mi → requests.memory: 150Mi
# Also remove: status, resourceVersion, uid, creationTimestamp fields

kubectl delete pod memory-hog -n ckad-sec
kubectl apply -f /tmp/memory-hog.yaml
```

**Common mistakes:**
- Forgetting to delete the old pod before reapplying (pod names must be unique)
- Not cleaning up the `status` and metadata fields from the exported YAML before reapplying
- Setting limit lower than request (Kubernetes rejects this)

---

## Q4 — Create a ServiceAccount with RBAC

```bash
kubectl create serviceaccount pod-inspector -n ckad-rbac

kubectl create role pod-reader \
  --verb=get,list,watch \
  --resource=pods \
  -n ckad-rbac

kubectl create rolebinding pod-inspector-binding \
  --role=pod-reader \
  --serviceaccount=ckad-rbac:pod-inspector \
  -n ckad-rbac
```

Or as YAML:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: pod-inspector
  namespace: ckad-rbac
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: ckad-rbac
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: pod-inspector-binding
  namespace: ckad-rbac
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-reader
subjects:
- kind: ServiceAccount
  name: pod-inspector
  namespace: ckad-rbac
```

**Common mistakes:**
- `--serviceaccount` in `kubectl create rolebinding` needs the format `namespace:name`
- `apiGroups: [""]` (empty string) refers to the core API group — required for pods, services, configmaps, secrets
- RoleBinding only grants access within its own namespace — use ClusterRoleBinding for cluster-wide access

---

## Q5 — Fix a SecurityContext failure

**Diagnose:**

```bash
kubectl describe pod secure-fail -n ckad-sec
# State: Waiting
# Reason: CreateContainerConfigError
# Message: container has runAsNonRoot and image will run as root
```

The pod has `runAsNonRoot: true` but `busybox` runs as UID 0 (root) by default.

**Fix:** Add `runAsUser` to the securityContext:

```bash
kubectl get pod secure-fail -n ckad-sec -o yaml > /tmp/secure-fail.yaml
# Edit: add runAsUser: 1000 to spec.securityContext
kubectl delete pod secure-fail -n ckad-sec
kubectl apply -f /tmp/secure-fail.yaml
```

The corrected securityContext:

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000   # Added: explicit UID satisfies runAsNonRoot requirement
```

**Why this works:** `runAsNonRoot: true` checks that the actual UID the container runs with is non-zero. If you specify `runAsUser: 1000`, the container overrides the image's default UID to 1000 (non-root), satisfying the constraint.

---

## Q6 — Create a hardened Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hardened
  namespace: ckad-cfg
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000
  containers:
  - name: nginx
    image: nginx:alpine
    ports:
    - containerPort: 80
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]
        add: ["NET_BIND_SERVICE"]
    volumeMounts:
    - name: var-run
      mountPath: /var/run
    - name: var-cache
      mountPath: /var/cache/nginx
    - name: tmp
      mountPath: /tmp
  volumes:
  - name: var-run
    emptyDir: {}
  - name: var-cache
    emptyDir: {}
  - name: tmp
    emptyDir: {}
```

**Why the emptyDir volumes are needed:** `readOnlyRootFilesystem: true` makes the container's root filesystem read-only. nginx needs to write to `/var/run` (PID file), `/var/cache/nginx` (cache), and sometimes `/tmp`. Without these emptyDir mounts, nginx cannot start.

**Common mistakes:**
- Forgetting `readOnlyRootFilesystem` needs writable mounts for temp dirs
- Confusing pod-level and container-level securityContext — `runAsUser`/`runAsGroup`/`fsGroup` are pod-level; `capabilities`/`readOnlyRootFilesystem`/`allowPrivilegeEscalation` are container-level

---

## Q7 — Apply a LimitRange

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: defaults
  namespace: ckad-limits
spec:
  limits:
  - type: Container
    default:
      cpu: "200m"
      memory: "128Mi"
    defaultRequest:
      cpu: "100m"
      memory: "64Mi"
```

Then create a pod with no resource spec:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: no-limits-pod
  namespace: ckad-limits
spec:
  containers:
  - name: app
    image: nginx:alpine
```

**Verify the injection:**

```bash
kubectl get pod no-limits-pod -n ckad-limits \
  -o jsonpath='{.spec.containers[0].resources}'
# {"limits":{"cpu":"200m","memory":"128Mi"},"requests":{"cpu":"100m","memory":"64Mi"}}
```

**Key points:**
- LimitRange `default` sets the **limit** (ceiling); `defaultRequest` sets the **request** (baseline)
- Injection happens at pod creation time — the pod's spec is mutated by the admission controller
- LimitRange also enforces min/max bounds if you add `min` and `max` sections

---

## Q8 — Fix a broken RoleBinding

**Diagnose:**

```bash
kubectl describe rolebinding broken-binding -n ckad-rbac
# Subjects section: shows name: api-service-account
# But the actual ServiceAccount is named: api-sa
```

**Fix:**

```bash
kubectl patch rolebinding broken-binding -n ckad-rbac \
  --type='json' \
  -p='[{"op":"replace","path":"/subjects/0/name","value":"api-sa"}]'
```

Or edit directly:

```bash
kubectl edit rolebinding broken-binding -n ckad-rbac
# Change: name: api-service-account → name: api-sa
```

**Why this matters:** RoleBinding subjects are not validated against existing ServiceAccounts at creation time — you can create a binding that references a non-existent SA and it silently does nothing. Always verify with `kubectl auth can-i` after creating or modifying bindings.

---

## Q9 — Work within a ResourceQuota

**Inspect the quota:**

```bash
kubectl describe resourcequota -n ckad-quota
# Hard: requests.cpu=500m, requests.memory=256Mi
```

**Create a deployment that fits (2 replicas × 200m = 400m < 500m):**

```bash
kubectl create deployment web \
  --image=nginx:alpine \
  --replicas=2 \
  -n ckad-quota

kubectl set resources deployment web \
  --requests=cpu=200m,memory=96Mi \
  --limits=cpu=400m,memory=192Mi \
  -n ckad-quota
```

**Scale to 3 and observe (3 × 200m = 600m > 500m):**

```bash
kubectl scale deployment web --replicas=3 -n ckad-quota
kubectl get pods -n ckad-quota
# 2 Running, 1 Pending

kubectl describe replicaset -n ckad-quota | grep -A3 Warning
# Error: pods "web-xxx" is forbidden: exceeded quota: compute-quota, requested: requests.cpu=200m
```

**Write the explanation:**

```bash
echo "Scaling to 3 replicas requires 600m CPU total, but the namespace quota allows only 500m requests.cpu — the third pod stays Pending until quota is increased or a running pod is deleted." > /tmp/quota-explanation.txt
```

---

## Q10 — Debug a multi-symptom deployment

**Approach:** Use the debugging ladder — find and fix one problem at a time.

**Step 1 — Check pod status:**

```bash
kubectl get pods -n ckad-debug -l app=broken-app
# OOMKilled or CrashLoopBackOff
```

**Bug 1: Memory limit too low (OOMKilled)**

```bash
kubectl describe pod -n ckad-debug -l app=broken-app | grep -A3 "Last State"
# Reason: OOMKilled — nginx needs more than 8Mi

kubectl edit deployment broken-app -n ckad-debug
# Change: limits.memory: 8Mi → limits.memory: 64Mi
#         requests.memory: 8Mi → requests.memory: 32Mi
```

Wait for rollout, then check again:

```bash
kubectl get pods -n ckad-debug -l app=broken-app
# Now Running but READY: 0/1
```

**Bug 2: Readiness probe wrong path**

```bash
kubectl describe pod -n ckad-debug -l app=broken-app | grep -A5 "Readiness"
# Readiness probe failed: HTTP probe failed with statuscode: 404
# path: /health — nginx only serves /

kubectl edit deployment broken-app -n ckad-debug
# Change: readinessProbe.httpGet.path: /health → /
```

Wait for rollout — pod reaches 1/1 Ready. Now check the env var:

```bash
kubectl exec -n ckad-debug \
  $(kubectl get pod -n ckad-debug -l app=broken-app -o name | head -1) \
  -- printenv DB_HOST
# Empty output — env var not set
```

**Bug 3: Wrong ConfigMap key**

```bash
kubectl describe deployment broken-app -n ckad-debug | grep -A3 "configMapKeyRef"
# key: database_host — but the ConfigMap has key: db_host

kubectl edit deployment broken-app -n ckad-debug
# Change: key: database_host → key: db_host
```

After all three fixes, pods reach 1/1 Running with DB_HOST populated.

**Why silent failure for the env var:** When a `configMapKeyRef` references a missing key (not a missing ConfigMap), the pod is created but the env var is simply not set — no error, no CrashLoopBackOff. Always verify env vars with `kubectl exec -- printenv`.
