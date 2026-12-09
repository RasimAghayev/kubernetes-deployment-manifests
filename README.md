# kubernetes-deployment-manifests

A comprehensive collection of Kubernetes deployment manifests and Helm charts for common application patterns.

## Features

- Production-ready Deployment, Service, Ingress, ConfigMap, Secret manifests
- Helm charts for popular applications
- Kustomize overlays for environment management
- Security best practices (PodSecurity, NetworkPolicies, RBAC)
- GitOps ready (ArgoCD, Flux)
- Monitoring and observability integration

## Structure

```
.
├── base/                    # Base Kustomize manifests
├── overlays/               # Environment overlays (dev, staging, prod)
├── helm/                   # Helm charts
│   ├── app-template/       # Generic application chart
│   ├── microservice/       # Microservice chart
│   └── stateful/           # Stateful workload chart
├── manifests/              # Raw YAML manifests
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── configmap.yaml
│   ├── secret.yaml
│   ├── hpa.yaml
│   ├── pdb.yaml
│   └── networkpolicy.yaml
└── examples/               # Complete examples
```

## Quick Start

### Using Kustomize

```bash
# Deploy to development
kubectl apply -k overlays/dev

# Deploy to production
kubectl apply -k overlays/prod
```

### Using Helm

```bash
# Install generic app chart
helm install my-app helm/app-template \
  --set image.repository=myapp \
  --set image.tag=latest

# Install microservice chart
helm install my-service helm/microservice \
  --set replicaCount=3
```

### Using Raw Manifests

```bash
# Apply all manifests
kubectl apply -f manifests/
```

## Security Features

- Non-root containers
- Read-only root filesystem
- Dropped capabilities
- Pod Security Standards (restricted)
- Network Policies
- RBAC least privilege
- Secret encryption

## Best Practices Implemented

- ✅ Resource limits and requests
- ✅ Health checks (liveness, readiness, startup)
- ✅ Horizontal Pod Autoscaler
- ✅ Pod Disruption Budgets
- ✅ Rolling updates
- ✅ Labels and annotations
- ✅ Security contexts
- ✅ Affinity and anti-affinity

## Development

### Prerequisites

- kubectl 1.28+
- kustomize 5.0+
- helm 3.12+
- kind/minikube for local testing

### Validation

```bash
# Validate manifests
kustomize build overlays/dev | kubectl apply --dry-run=client -f -

# Lint Helm charts
helm lint helm/app-template

# Security scan
kubesec scan manifests/deployment.yaml
```

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

See [SUPPORT.md](SUPPORT.md) for support information.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a history of changes.