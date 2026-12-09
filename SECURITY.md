# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.x.x   | :white_check_mark: |
| < 1.0   | :x:                |

## Reporting a Vulnerability

We take security vulnerabilities seriously. If you discover a security vulnerability in any of our Kubernetes manifests, please report it responsibly.

### How to Report

**Please do NOT report security vulnerabilities through public GitHub issues.**

Instead, please email us at **security@rasimaghayev.com** with:

1. Description of the vulnerability
2. Affected manifest(s) or chart(s)
3. Steps to reproduce
4. Potential impact
5. Any suggested fixes

We will acknowledge receipt within 48 hours and provide a more detailed response within 7 days.

### Disclosure Process

1. Vulnerability reported privately
2. We validate and assess the impact
3. We develop and test a fix
4. We release updated manifests/charts
5. We publicly disclose after users have time to upgrade

## Security Best Practices for Manifests

- Run containers as non-root
- Use read-only root filesystem
- Drop ALL capabilities
- Set securityContext on pods and containers
- Define NetworkPolicies
- Use Pod Security Standards (restricted)
- Encrypt secrets at rest
- Use RBAC least privilege
- Scan images for vulnerabilities
- Regular security audits with kube-score/kubesec

## Scope

This security policy applies to all manifests, Helm charts, and Kustomize overlays in this repository.