# Lab 09 — Custom Resource Definitions (CRDs)

## Objectives

- Understand what CRDs are and why they exist
- Install a CRD and explore it with `kubectl api-resources` and `kubectl explain`
- Create instances of a custom resource (CR)
- Understand the relationship between CRDs, CRs, and Operators
- Know how to discover CRDs in a cluster you haven't seen before

## Concepts

### Extending the Kubernetes API

Kubernetes ships with built-in resource types: Pod, Deployment, Service, etc. But Kubernetes
also lets you define your own resource types — Custom Resource Definitions (CRDs). Once a
CRD is installed, you can create, list, update, and delete instances of that resource type
using `kubectl`, just like built-in resources.

This is how Cert-manager adds `Certificate` and `Issuer` resources, how Prometheus Operator
adds `ServiceMonitor`, and how Cilium adds `CiliumNetworkPolicy`. The Kubernetes API server
stores and serves these custom objects — the logic of what to *do* with them is handled by
a controller (often called an Operator).

### CRD vs CR

- **CRD** (CustomResourceDefinition): defines the schema — the "type" of a new resource
- **CR** (Custom Resource): an instance of that type — an object created by a user

Installing cert-manager creates CRDs like `Certificate`, `Issuer`, `ClusterIssuer`.
A user then creates a CR: `kubectl apply -f my-certificate.yaml` — which is an instance
of the `Certificate` CRD.

### The Operator pattern

A CRD alone is just data storage. An **Operator** is a controller that watches for CRs
and reconciles the cluster state to match what the CR declares. For example, when you
create a `Certificate` CR, the cert-manager Operator notices it and fetches/renews the
actual TLS certificate.

For CKAD, you need to know how to *use* CRDs (discover, create instances) — not how to
write the controller code.

## Setup

```bash
kind create cluster --name lab09-crds

# Install a simple CRD — we'll use a toy CRD from this lab
kubectl apply -f manifests/crd-widget.yaml

# Wait for the CRD to be established
kubectl wait --for=condition=Established crd/widgets.lab.example.com --timeout=30s
```

## Exercises

### Exercise 1 — Discover the new resource type

```bash
# The CRD adds a new resource type visible in api-resources
kubectl api-resources | grep widget

# See the API group and version
kubectl api-resources --api-group=lab.example.com

# Short name is available (like 'po' for pods)
kubectl get wg    # short name defined in the CRD
```

### Exercise 2 — Explore the schema with kubectl explain

```bash
kubectl explain widget
kubectl explain widget.spec
kubectl explain widget.spec.color
kubectl explain widget.spec.size

# Compare to a built-in resource
kubectl explain pod.spec.containers
```

`kubectl explain` reads the CRD's OpenAPI schema — the same mechanism as for built-in
types. This is your first tool when encountering an unfamiliar CRD in the exam.

### Exercise 3 — Create a custom resource instance

```bash
kubectl apply -f manifests/widget-instance.yaml

kubectl get widgets
kubectl get widget my-widget
kubectl describe widget my-widget

# Get it as YAML to see its full structure
kubectl get widget my-widget -o yaml
```

### Exercise 4 — Update and patch a custom resource

```bash
# Patch a field
kubectl patch widget my-widget -p '{"spec":{"color":"blue"}}' --type=merge

kubectl get widget my-widget -o jsonpath='{.spec.color}'
# blue

# Scale the quantity
kubectl patch widget my-widget -p '{"spec":{"quantity":10}}' --type=merge
```

### Exercise 5 — See CRDs in the cluster

```bash
# List all CRDs installed in the cluster
kubectl get crds

# Describe a CRD to see its full schema
kubectl describe crd widgets.lab.example.com

# See the validation schema
kubectl get crd widgets.lab.example.com -o jsonpath='{.spec.versions[0].schema}' | jq .
```

### Exercise 6 — Install cert-manager and explore its CRDs (optional)

```bash
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.14.4/cert-manager.yaml

kubectl wait --for=condition=Available deployment/cert-manager -n cert-manager --timeout=120s

# See what CRDs cert-manager added
kubectl get crds | grep cert-manager

# Explore one
kubectl explain certificate
kubectl explain certificate.spec.dnsNames
```

## Key Takeaways

- CRDs extend the Kubernetes API with new resource types; instances are called Custom Resources
- `kubectl api-resources` lists all resource types including custom ones
- `kubectl explain <crd-name>.<field>` documents a CRD's schema — read before assuming field names
- CRDs are just data storage — Operators (controllers) implement the actual logic
- For CKAD: know how to discover CRDs in a cluster and create instances, not how to write them
- Popular CRDs you'll encounter: cert-manager's `Certificate`, Prometheus's `ServiceMonitor`, Cilium's `CiliumNetworkPolicy`

## CKAD Tips

- `kubectl api-resources --api-group=<group>` filters by API group — useful when there are many CRDs
- `kubectl explain` works on CRDs exactly like built-in resources — use it freely
- If asked to create a CR in the exam, there's always either a sample YAML or `kubectl explain` to discover the schema

## Cleanup

```bash
kind delete cluster --name lab09-crds
```
