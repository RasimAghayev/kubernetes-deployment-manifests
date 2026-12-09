## Description

Please include a summary of the changes and the related issue. Please also include relevant motivation and context.

Fixes # (issue)

## Type of Change

- [ ] New manifest/chart
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] Improvement to existing manifest/chart
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update
- [ ] Security improvement
- [ ] Kustomize/Helm structure change

## Testing

Please describe the tests you ran to verify your changes:

- [ ] Manifests validate: `kubeconform -strict manifests/` or `kubectl apply --dry-run=client -f manifests/`
- [ ] Kustomize builds: `kustomize build overlays/<env>`
- [ ] Helm charts lint: `helm lint helm/<chart>`
- [ ] Security scan passes: `kubesec scan manifests/*.yaml` or `kube-score score manifests/*.yaml`
- [ ] Tested in cluster (kind/minikube/cloud)

## Checklist

- [ ] My manifests follow Kubernetes best practices
- [ ] I have performed a self-review of my changes
- [ ] I have commented complex manifest sections
- [ ] I have made corresponding changes to the documentation
- [ ] My changes generate no new security warnings
- [ ] I have added tests that prove my fix is effective or that my feature works
- [ ] New and existing validations pass locally with my changes
- [ ] Any dependent changes have been merged and published
- [ ] Resource requests/limits are set
- [ ] Health probes are defined
- [ ] Security contexts are configured
- [ ] Labels follow app.kubernetes.io conventions

## Screenshots (if applicable)

## Additional Notes