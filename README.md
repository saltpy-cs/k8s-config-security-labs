# Kubernetes Configuration & Security Labs

A progressive series of 10 hands-on labs covering the CKAD "Application Environment,
Configuration and Security" domain (25% of the exam — the largest domain).

## Prerequisites

```bash
brew install kind kubectl
```

Docker Desktop must be running.

## Lab Overview

| Lab | Topic | Key Resources |
|-----|-------|--------------|
| [01 - ConfigMaps](lab-01-configmaps/README.md) | Creating and consuming ConfigMaps | ConfigMap |
| [02 - Secrets](lab-02-secrets/README.md) | Creating and consuming Secrets | Secret |
| [03 - Resource Management](lab-03-resource-management/README.md) | Requests, limits, OOMKilled, QoS | Pod resources |
| [04 - ServiceAccounts](lab-04-serviceaccounts/README.md) | Pod identity and API access | ServiceAccount |
| [05 - RBAC](lab-05-rbac/README.md) | Roles, bindings, least privilege | Role, RoleBinding |
| [06 - SecurityContexts](lab-06-security-contexts/README.md) | runAsUser, readOnlyRootFilesystem | securityContext |
| [07 - Capabilities](lab-07-capabilities/README.md) | Linux capabilities, drop ALL | capabilities |
| [08 - Resource Quotas](lab-08-resource-quotas/README.md) | LimitRange, ResourceQuota | LimitRange, ResourceQuota |
| [09 - CRDs](lab-09-crds/README.md) | Custom Resource Definitions | CRD, CR |
| [10 - Combined Security](lab-10-combined-security/README.md) | All controls together | Everything |

## CKAD Exam Relevance

This domain is the most heavily weighted on the exam. High-frequency topics:
- ConfigMaps and Secrets as env vars and volume mounts (appears in almost every question)
- SecurityContext fields — the exact field names (`runAsUser`, `allowPrivilegeEscalation`)
- `kubectl auth can-i` for verifying RBAC
- Resource requests and limits on pods and containers
