# Lab 02 — Secrets

## Objectives

- Understand how Secrets differ from ConfigMaps
- Create Secrets of different types (generic, TLS, docker-registry)
- Consume Secrets as environment variables and volume mounts
- Understand base64 encoding and why it is not encryption
- Know when to use a Secret vs a ConfigMap

## Concepts

### Secrets vs ConfigMaps

ConfigMaps are for non-sensitive configuration. Secrets are for sensitive data: passwords,
API keys, TLS certificates, container registry credentials. The Kubernetes API gives Secrets
different treatment:

- Secrets are only sent to nodes that have pods requesting them
- Secrets are stored in `tmpfs` on the node (not written to disk)
- etcd can be configured to encrypt Secrets at rest (not on by default)
- RBAC can restrict access to Secrets independently of ConfigMaps

**Important**: Secrets are base64-encoded, NOT encrypted. Anyone who can read the Secret
object can decode the values instantly. Real Secret security comes from RBAC (who can read
the Secret object) and etcd encryption (how they're stored). Base64 is just a transport encoding.

```bash
echo "mypassword" | base64         # bXlwYXNzd29yZAo=
echo "bXlwYXNzd29yZAo=" | base64 -d  # mypassword
```

### Secret types

| Type | Use case | Created with |
|------|---------|-------------|
| `Opaque` | Generic key-value data | `kubectl create secret generic` |
| `kubernetes.io/tls` | TLS certificate and key | `kubectl create secret tls` |
| `kubernetes.io/dockerconfigjson` | Registry pull credentials | `kubectl create secret docker-registry` |
| `kubernetes.io/service-account-token` | SA tokens (auto-created) | Automatic |

### Consumption patterns

Identical to ConfigMaps: `envFrom`, `env.valueFrom.secretKeyRef`, or volume mount.
Volume-mounted Secrets also update automatically when the Secret changes.

A critical difference: **never log Secret env vars**. When consumed as a volume, the file
permissions are 0644 by default — consider using `defaultMode: 0400` to restrict reads to
the container's user.

## Setup

```bash
kind create cluster --name lab02-secrets
```

## Exercises

### Exercise 1 — Create a generic Secret

```bash
kubectl create secret generic db-credentials \
  --from-literal=username=admin \
  --from-literal=password=s3cr3tP@ssw0rd

kubectl get secret db-credentials
kubectl describe secret db-credentials
# Notice: values are not shown — just their byte lengths
```

Decode a value manually:

```bash
kubectl get secret db-credentials -o jsonpath='{.data.password}' | base64 -d
```

### Exercise 2 — Create a Secret from a file

```bash
# Create a private key file (simulated)
echo "-----BEGIN PRIVATE KEY-----
MIIEvQIBADANBgkqhkiG9w0BAQEFAASC...
-----END PRIVATE KEY-----" > private.key

kubectl create secret generic api-key --from-file=private.key

kubectl get secret api-key -o yaml
# Value is base64-encoded contents of the file

rm private.key
```

### Exercise 3 — Create a TLS Secret

```bash
# Generate a self-signed cert for demo
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=myapp.example.com"

kubectl create secret tls myapp-tls --cert=tls.crt --key=tls.key

kubectl describe secret myapp-tls
# Type: kubernetes.io/tls

rm tls.key tls.crt
```

### Exercise 4 — Consume a Secret as environment variables

```bash
kubectl apply -f manifests/pod-secret-env.yaml

kubectl exec secret-env-pod -- env | grep DB_
# DB_USER and DB_PASS appear as env vars — values are decoded automatically by Kubernetes
```

### Exercise 5 — Consume a Secret as a volume mount

```bash
kubectl apply -f manifests/pod-secret-volume.yaml

kubectl exec secret-vol-pod -- ls /etc/secrets/
kubectl exec secret-vol-pod -- cat /etc/secrets/username
kubectl exec secret-vol-pod -- cat /etc/secrets/password

# Check file permissions
kubectl exec secret-vol-pod -- ls -la /etc/secrets/
```

### Exercise 6 — Restrict Secret file permissions

```bash
kubectl apply -f manifests/pod-secret-readonly.yaml

kubectl exec secret-readonly-pod -- ls -la /etc/secrets/
# Permissions are 0400 (read-only by owner) — better practice than default 0644
```

### Exercise 7 — Create a docker-registry Secret

```bash
kubectl create secret docker-registry registry-creds \
  --docker-server=registry.example.com \
  --docker-username=myuser \
  --docker-password=mytoken \
  --docker-email=me@example.com

kubectl get secret registry-creds -o jsonpath='{.data.\.dockerconfigjson}' | base64 -d | jq .
```

Reference it in a pod to pull from a private registry:

```bash
kubectl apply -f manifests/pod-imagepullsecret.yaml
# The pod uses imagePullSecrets to authenticate with the registry
```

### Exercise 8 — Understand immutable Secrets

```bash
kubectl apply -f manifests/secret-immutable.yaml

# Try to update it — should be rejected
kubectl patch secret immutable-secret \
  -p '{"data":{"key":"bmV3dmFsdWU="}}'
# Error: secret is immutable
```

Immutable Secrets improve performance (no need to watch for changes) and prevent
accidental modification. Use for static credentials that don't rotate.

## Key Takeaways

- Secrets are base64-encoded, not encrypted — security comes from RBAC and etcd encryption
- Types: `Opaque` (generic), `kubernetes.io/tls`, `kubernetes.io/dockerconfigjson`
- Consumed identically to ConfigMaps: envFrom, valueFrom, or volume mount
- Volume-mounted Secrets update automatically; env var Secrets require a pod restart
- Use `defaultMode: 0400` on volume mounts to restrict file permissions
- `imagePullSecrets` on a pod spec (or ServiceAccount) provides registry credentials
- Immutable Secrets (`immutable: true`) prevent accidental changes and improve performance

## CKAD Tips

- `kubectl create secret generic` is fastest for exam; know `--from-literal` and `--from-file`
- `secretKeyRef` vs `configMapKeyRef` — same structure, just different type
- You'll often be asked to create a Secret AND reference it in a pod in the same question

## Cleanup

```bash
kind delete cluster --name lab02-secrets
```
