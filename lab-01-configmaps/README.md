# Lab 01 — ConfigMaps

## Objectives

- Understand what ConfigMaps are and why they exist
- Create ConfigMaps from literal values, files, and env files
- Consume ConfigMap data as environment variables (individual keys and all-at-once)
- Consume ConfigMap data as a mounted volume (files inside the container)
- Observe what happens when a ConfigMap is updated

## Concepts

### The problem: configuration in container images

If you bake configuration (database hostnames, feature flags, log levels) directly into
your container image, every environment change requires a new image build. This is slow
and creates different images for dev and prod — defeating the purpose of containers.

The **12-factor app** methodology says configuration should come from the environment, not
the image. Kubernetes implements this with ConfigMaps: a key-value store that lives in the
cluster and gets injected into pods at runtime. The same image runs in dev, staging, and
prod — only the ConfigMap changes.

### What a ConfigMap is

A ConfigMap is a Kubernetes object that stores non-sensitive configuration data as key-value
pairs. Values can be:
- Simple strings: `LOG_LEVEL=debug`
- Multi-line strings: entire config files (nginx.conf, application.properties)
- Binary data (in `binaryData` field, base64-encoded)

ConfigMaps are **not encrypted**. Anyone with read access to the namespace can see them.
For passwords, tokens, and certificates, use Secrets (lab 02).

### Three ways to consume a ConfigMap

1. **`envFrom`** — inject all keys as environment variables at once
2. **`env.valueFrom`** — inject specific keys as specific env var names
3. **Volume mount** — mount keys as files inside the container

Volume mounts are the most flexible: the file content is the value, the filename is the key.
They also update automatically when the ConfigMap changes (with a short delay, ~1 minute).
Environment variables from ConfigMaps do NOT update automatically — a pod restart is needed.

## Setup

```bash
kind create cluster --name lab01-config
```

## Exercises

### Exercise 1 — Create a ConfigMap from literal values

```bash
kubectl create configmap app-config \
  --from-literal=LOG_LEVEL=debug \
  --from-literal=APP_ENV=development \
  --from-literal=MAX_CONNECTIONS=100

kubectl get configmap app-config
kubectl describe configmap app-config

# See the raw YAML
kubectl get configmap app-config -o yaml
```

### Exercise 2 — Create a ConfigMap from a file

Create a config file locally, then load it into a ConfigMap:

```bash
cat > app.properties << 'EOF'
database.host=postgres.default.svc.cluster.local
database.port=5432
database.name=myapp
cache.ttl=300
EOF

kubectl create configmap app-properties --from-file=app.properties

kubectl describe configmap app-properties
# The key is the filename, the value is the file contents
```

Create a ConfigMap where you control the key name:

```bash
kubectl create configmap nginx-config --from-file=nginx.conf=manifests/nginx.conf

kubectl get configmap nginx-config -o yaml
```

### Exercise 3 — Create a ConfigMap from an env file

An env file has `KEY=VALUE` format (no `export`, no quotes needed):

```bash
kubectl create configmap env-config --from-env-file=manifests/app.env

kubectl get configmap env-config -o yaml
# Note: --from-env-file creates one key per line; --from-file creates one key for the whole file
```

### Exercise 4 — Consume all keys as environment variables (envFrom)

```bash
kubectl apply -f manifests/pod-envfrom.yaml

kubectl exec envfrom-pod -- env | grep -E "LOG_LEVEL|APP_ENV|MAX_CONNECTIONS"
# All keys from the ConfigMap appear as environment variables
```

### Exercise 5 — Consume specific keys as environment variables (valueFrom)

```bash
kubectl apply -f manifests/pod-valuefrom.yaml

kubectl exec valuefrom-pod -- env | grep -E "MY_LOG_LEVEL|MY_ENV"
# Only the selected keys appear, with the names you specified
```

### Exercise 6 — Consume as a volume mount

```bash
kubectl apply -f manifests/pod-volume.yaml

# Each key becomes a file, the value is the file content
kubectl exec volume-pod -- ls /etc/config/
kubectl exec volume-pod -- cat /etc/config/LOG_LEVEL
kubectl exec volume-pod -- cat /etc/config/APP_ENV
```

Mount a specific key as a specific filename:

```bash
kubectl apply -f manifests/pod-volume-subpath.yaml

kubectl exec subpath-pod -- cat /etc/app/app.properties
# The entire properties file is mounted at that path
```

### Exercise 7 — Observe ConfigMap updates

Environment variables from ConfigMaps are frozen at pod start. Volume mounts update:

```bash
kubectl apply -f manifests/pod-volume.yaml

# Check current value
kubectl exec volume-pod -- cat /etc/config/LOG_LEVEL
# Returns: debug

# Update the ConfigMap
kubectl patch configmap app-config \
  -p '{"data":{"LOG_LEVEL":"info"}}'

# Wait ~60 seconds, then check again — the file updates automatically
sleep 65
kubectl exec volume-pod -- cat /etc/config/LOG_LEVEL
# Returns: info (updated without restarting the pod)
```

## Key Takeaways

- ConfigMaps decouple configuration from container images — the same image runs everywhere
- `--from-literal`: simple key=value; `--from-file`: whole file as one value; `--from-env-file`: each line as a key
- `envFrom` injects all keys; `env.valueFrom.configMapKeyRef` injects a specific key
- Volume mounts create one file per key and update automatically (~1 min) when ConfigMap changes
- Environment variables do NOT auto-update — restart the pod to pick up changes
- ConfigMaps are not secret — use Secrets (lab 02) for sensitive data

## CKAD Tips

- `kubectl create configmap` is faster than YAML in the exam
- The most common mistake: confusing `--from-file` (one key = whole file) with `--from-env-file` (one key per line)
- Remember: `configMapKeyRef` for a single key, `configMapRef` for all keys via envFrom

## Cleanup

```bash
kind delete cluster --name lab01-config
```
