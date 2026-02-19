# Kubernetes Security Policies

![Kubernetes](https://img.shields.io/badge/Kubernetes-%3E%3D1.28-blue?logo=kubernetes)
![Kyverno](https://img.shields.io/badge/Kyverno-Ready-green)
![OPA](https://img.shields.io/badge/OPA%2FGatekeeper-Ready-green)
![License](https://img.shields.io/badge/License-MIT-green)

Comprehensive Kubernetes security policies implementing Pod Security Standards, network segmentation, RBAC, resource management, and admission control. Supports both Kyverno and OPA/Gatekeeper policy engines.

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Quick Start](#quick-start)
- [Pod Security Standards](#pod-security-standards)
- [Network Policies](#network-policies)
- [RBAC](#rbac)
- [Resource Management](#resource-management)
- [Kyverno Policies](#kyverno-policies)
- [OPA/Gatekeeper Policies](#opagatekeeper-policies)
- [Policy Testing](#policy-testing)
- [Audit Mode](#audit-mode)
- [Contributing](#contributing)
- [License](#license)

## Overview

Layered security approach:

- **Pod Security Standards (PSS)** - Restricted, Baseline, and Privileged profiles
- **Network Policies** - Default deny with explicit ingress/egress rules
- **RBAC** - Namespace-scoped roles and bindings per team
- **Resource Quotas** - CPU, memory, and object count limits per namespace
- **Limit Ranges** - Default container resource constraints
- **Admission Policies** - Kyverno and OPA/Gatekeeper policy sets

## Prerequisites

- Kubernetes cluster >= 1.28
- Kyverno >= 1.11 or Gatekeeper >= 3.14
- kubectl with cluster-admin access

## Project Structure

```
k8s-security-policies/
├── pod-security-standards/
│   ├── restricted/
│   ├── baseline/
│   └── privileged/
├── network-policies/
│   ├── default-deny-all.yaml
│   ├── allow-dns.yaml
│   ├── allow-ingress-controller.yaml
│   ├── allow-monitoring.yaml
│   └── allow-within-namespace.yaml
├── rbac/
│   ├── namespace-admin/
│   ├── namespace-viewer/
│   └── deployer/
├── resource-quotas/
│   ├── dev-quota.yaml
│   ├── staging-quota.yaml
│   └── prod-quota.yaml
├── limit-ranges/
│   └── default-limits.yaml
├── kyverno/
│   ├── policies/
│   │   ├── require-labels.yaml
│   │   ├── require-probes.yaml
│   │   ├── disallow-privileged.yaml
│   │   ├── require-non-root.yaml
│   │   ├── restrict-image-registries.yaml
│   │   ├── require-resource-limits.yaml
│   │   └── disallow-latest-tag.yaml
│   └── exceptions/
├── gatekeeper/
│   ├── constraint-templates/
│   └── constraints/
├── tests/
│   ├── kyverno/
│   └── gatekeeper/
└── README.md
```

## Quick Start

```bash
kubectl apply -k kyverno/
kubectl apply -k network-policies/
kubectl apply -k rbac/
kubectl apply -f resource-quotas/prod-quota.yaml -n target-namespace

kyverno test tests/kyverno/
```

## Pod Security Standards

| Profile | Description | Use Case |
|---------|-------------|----------|
| **Restricted** | Heavily restricted, hardening best practices | Production workloads |
| **Baseline** | Minimally restrictive, prevents known escalations | General workloads |
| **Privileged** | Unrestricted, full access | System-level operations |

## Network Policies

| Policy | Description | Direction |
|--------|-------------|-----------|
| **default-deny-all** | Block all traffic by default | Ingress + Egress |
| **allow-dns** | Permit DNS resolution | Egress |
| **allow-ingress-controller** | Allow from ingress controller | Ingress |
| **allow-monitoring** | Permit Prometheus scraping | Ingress |
| **allow-within-namespace** | Pod-to-pod within namespace | Ingress + Egress |

## RBAC

| Role | Description | Permissions |
|------|-------------|-------------|
| **namespace-admin** | Full access within namespace | All resources (non-escalating) |
| **namespace-viewer** | Read-only access | Get, List, Watch |
| **deployer** | CI/CD deployment access | Deployments, Services, ConfigMaps |

## Resource Management

| Resource | Dev | Staging | Prod |
|----------|:---:|:-------:|:----:|
| CPU Requests | 4 cores | 16 cores | 64 cores |
| CPU Limits | 8 cores | 32 cores | 128 cores |
| Memory Requests | 8Gi | 32Gi | 128Gi |
| Memory Limits | 16Gi | 64Gi | 256Gi |
| Pods | 20 | 50 | 200 |

## Kyverno Policies

| Policy | Action | Severity | Description |
|--------|--------|----------|-------------|
| **require-labels** | Enforce | Medium | Require `app`, `team`, `environment` labels |
| **require-probes** | Enforce | High | Require liveness and readiness probes |
| **disallow-privileged** | Enforce | Critical | Block privileged containers |
| **require-non-root** | Enforce | High | Require non-root user execution |
| **restrict-image-registries** | Enforce | High | Allow only approved registries |
| **require-resource-limits** | Enforce | Medium | Require CPU and memory limits |
| **disallow-latest-tag** | Enforce | Medium | Block `latest` image tag |

## OPA/Gatekeeper Policies

Equivalent policies using ConstraintTemplates and Constraints for clusters using Gatekeeper.

## Policy Testing

```bash
kyverno test tests/kyverno/
gator verify tests/gatekeeper/
kyverno apply kyverno/policies/ --resource test-pod.yaml
```

## Audit Mode

Deploy policies in audit mode first:

```yaml
spec:
  validationFailureAction: Audit  # Change to Enforce when ready
```

## Contributing

1. Fork the repository
2. Add new policies with tests
3. Document the policy purpose
4. Submit a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
