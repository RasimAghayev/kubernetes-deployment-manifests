# Contributing to kubernetes-deployment-manifests

Thank you for your interest in contributing to kubernetes-deployment-manifests! We welcome contributions from everyone.

## Getting Started

1. Fork the repository
2. Clone your fork: `git clone https://github.com/YOUR_USERNAME/kubernetes-deployment-manifests.git`
3. Create a branch: `git checkout -b feature/your-feature-name`
4. Make your changes
5. Test your changes
6. Commit your changes: `git commit -m "feat: add your feature"`
7. Push to your fork: `git push origin feature/your-feature-name`
8. Open a Pull Request

## Development Setup

```bash
# Clone the repository
git clone https://github.com/RasimAghayev/kubernetes-deployment-manifests.git
cd kubernetes-deployment-manifests

# Install tools
# kubectl, kustomize, helm, kubeconform, kubesec
```

## Code Standards

### Manifest Style Guide

- Follow Kubernetes API conventions
- Use consistent naming (kebab-case for resources)
- Include labels: app.kubernetes.io/*
- Set resource requests/limits
- Define health probes
- Use security contexts
- Pin image tags (no `latest`)

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` - New manifest or chart
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `style:` - Formatting changes
- `refactor:` - Code refactoring
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks

Example: `feat: add PostgreSQL StatefulSet manifest`

### Testing

- Validate with `kubeconform` or `kubectl --dry-run`
- Lint Helm charts with `helm lint`
- Security scan with `kubesec` or `kube-score`
- Test in kind/minikube cluster

### Documentation

- Update README.md for new manifests
- Add chart-specific README in helm/
- Include values.yaml documentation

## Pull Request Process

1. Ensure your PR passes all CI checks
2. Update documentation as needed
3. Validate manifests
4. Request review from maintainers
5. Address review comments
6. Maintainers will merge after approval

## Reporting Issues

- Use the issue templates provided
- Provide clear reproduction steps
- Include Kubernetes version and cluster details
- Check for existing issues before creating new ones

## Code of Conduct

Please read and follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Questions?

Feel free to open a discussion or reach out to the maintainers.