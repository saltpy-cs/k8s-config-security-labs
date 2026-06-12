# CKAD Practice Test — Application Environment, Configuration & Security
# 10 Questions | 60 Points | 75 Minutes

Start the timer only after setup is complete.

---

## Q1 — Create a ConfigMap and consume it as environment variables (6 pts)

**Namespace:** `ckad-cfg`

Create a ConfigMap named `app-config` with the following key-value pairs:
- `APP_ENV=production`
- `LOG_LEVEL=info`
- `PORT=8080`

Create a Pod named `config-reader` using image `busybox` that:
- Loads **all** keys from `app-config` using `envFrom`
- Runs `env` and then sleeps (so you can inspect the env)

**Verify:**
```bash
kubectl exec -n ckad-cfg config-reader -- env | grep -E "APP_ENV|LOG_LEVEL|PORT"
# Must show:
# APP_ENV=production
# LOG_LEVEL=info
# PORT=8080
```

---

## Q2 — Create a Secret and mount it as a volume (4 pts)

**Namespace:** `ckad-cfg`

Create an Opaque Secret named `db-creds` with keys:
- `username=dbadmin`
- `password=sup3rs3cr3t`

Create a Pod named `secret-reader` using image `busybox` that:
- Mounts the `db-creds` secret as a volume at `/etc/db-creds`
- Runs `sleep infinity`

**Verify:**
```bash
kubectl exec -n ckad-cfg secret-reader -- cat /etc/db-creds/username
# Must print: dbadmin

kubectl exec -n ckad-cfg secret-reader -- cat /etc/db-creds/password
# Must print: sup3rs3cr3t
```

---

## Q3 — Fix a pod stuck in OOMKilled (6 pts)

**Namespace:** `ckad-sec`

A Pod named `memory-hog` is in a restart loop. Investigate why and fix its resource configuration
so it runs stably. The application genuinely needs at least 128Mi of memory — do not change the
image or command.

> Hint: you cannot edit a running Pod's resources — you will need to delete and recreate it.

**Verify:**
```bash
kubectl get pod memory-hog -n ckad-sec
# STATUS must be Running, RESTARTS should stop climbing

kubectl describe pod memory-hog -n ckad-sec | grep -A2 "Limits"
# Memory limit must be >= 128Mi
```

---

## Q4 — Create a ServiceAccount with RBAC (6 pts)

**Namespace:** `ckad-rbac`

1. Create a ServiceAccount named `pod-inspector`
2. Create a Role named `pod-reader` that allows `get`, `list`, and `watch` on `pods`
3. Create a RoleBinding named `pod-inspector-binding` that grants `pod-inspector` the `pod-reader` role

**Verify:**
```bash
kubectl auth can-i list pods \
  --as=system:serviceaccount:ckad-rbac:pod-inspector \
  -n ckad-rbac
# Must return: yes

kubectl auth can-i delete pods \
  --as=system:serviceaccount:ckad-rbac:pod-inspector \
  -n ckad-rbac
# Must return: no
```

---

## Q5 — Fix a SecurityContext failure (6 pts)

**Namespace:** `ckad-sec`

A Pod named `secure-fail` is not starting — it is stuck in an error state. Investigate and
fix it. You must not change the image. Fix only the SecurityContext.

> Hint: `kubectl describe pod secure-fail -n ckad-sec` — look at the Events and State sections.

**Verify:**
```bash
kubectl get pod secure-fail -n ckad-sec
# STATUS must be Running

kubectl get pod secure-fail -n ckad-sec \
  -o jsonpath='{.spec.securityContext.runAsUser}'
# Must return a non-zero UID
```

---

## Q6 — Create a hardened Pod (8 pts)

**Namespace:** `ckad-cfg`

Create a Pod named `hardened` using image `nginx:alpine` with the following security settings:

**Pod-level SecurityContext:**
- Run as user ID `1000`
- Run as group ID `3000`
- `fsGroup: 2000`

**Container-level SecurityContext:**
- `allowPrivilegeEscalation: false`
- `readOnlyRootFilesystem: true`
- Drop **all** Linux capabilities
- Add only `NET_BIND_SERVICE`

> Note: nginx writes to `/var/run` and `/var/cache/nginx` — you will need emptyDir volumes
> mounted at those paths for nginx to start with a read-only root filesystem.

**Verify:**
```bash
kubectl get pod hardened -n ckad-cfg
# STATUS: Running

kubectl get pod hardened -n ckad-cfg \
  -o jsonpath='{.spec.securityContext.runAsUser}'
# Returns: 1000

kubectl get pod hardened -n ckad-cfg \
  -o jsonpath='{.spec.containers[0].securityContext.capabilities.drop[0]}'
# Returns: ALL
```

---

## Q7 — Apply a LimitRange (6 pts)

**Namespace:** `ckad-limits`

Create a LimitRange named `defaults` in the `ckad-limits` namespace that sets these defaults for containers:
- Default CPU request: `100m`
- Default CPU limit: `200m`
- Default memory request: `64Mi`
- Default memory limit: `128Mi`

Then create a Pod named `no-limits-pod` using `nginx:alpine` with **no** resource spec at all.

**Verify:**
```bash
kubectl get pod no-limits-pod -n ckad-limits \
  -o jsonpath='{.spec.containers[0].resources}'
# Must show cpu: 200m (limit) and memory: 128Mi (limit) — injected by LimitRange
```

---

## Q8 — Fix a broken RoleBinding (4 pts)

**Namespace:** `ckad-rbac`

A RoleBinding named `broken-binding` exists. A Pod running with ServiceAccount `api-sa`
cannot list ConfigMaps, even though a Role `configmap-reader` exists with the right permissions.

Investigate the RoleBinding and fix it so that `api-sa` can list ConfigMaps.

**Verify:**
```bash
kubectl auth can-i list configmaps \
  --as=system:serviceaccount:ckad-rbac:api-sa \
  -n ckad-rbac
# Must return: yes
```

---

## Q9 — Work within a ResourceQuota (6 pts)

**Namespace:** `ckad-quota`

A ResourceQuota is already applied to `ckad-quota`. First, inspect it:
```bash
kubectl describe resourcequota -n ckad-quota
```

Create a Deployment named `web` with 2 replicas using `nginx:alpine`. Size the resource
requests so that **both** replicas fit within the quota. Then scale to 3 replicas and observe
what happens to the third pod. Write a one-line explanation to `/tmp/quota-explanation.txt`.

**Verify:**
```bash
kubectl get pods -n ckad-quota
# 2 pods Running, 1 pod Pending (quota exceeded)

kubectl describe replicaset -n ckad-quota | grep -A2 "Warning"
# Must show: exceeded quota

cat /tmp/quota-explanation.txt
# Should explain: scaling to 3 replicas exceeds the namespace CPU or memory quota
```

---

## Q10 — Debug a multi-symptom deployment (8 pts)

**Namespace:** `ckad-debug`

A Deployment named `broken-app` exists in `ckad-debug`. Its pods are not running correctly.
There are **three** separate problems. Find and fix all of them so that pods reach `Running`
and `1/1 Ready`.

**Verify:**
```bash
kubectl get pods -n ckad-debug -l app=broken-app
# STATUS: Running, READY: 1/1, low RESTARTS

kubectl exec -n ckad-debug \
  $(kubectl get pod -n ckad-debug -l app=broken-app -o name | head -1) \
  -- printenv DB_HOST
# Must print a non-empty value
```

---

## Finished?

Check your answers in `solutions/solutions.md`.

Record your score:

| Q | Points possible | Points scored |
|---|----------------|---------------|
| 1 | 6 | |
| 2 | 4 | |
| 3 | 6 | |
| 4 | 6 | |
| 5 | 6 | |
| 6 | 8 | |
| 7 | 6 | |
| 8 | 4 | |
| 9 | 6 | |
| 10 | 8 | |
| **Total** | **60** | |
