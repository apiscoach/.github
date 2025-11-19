## Centralized CI/CD Orchestration for WSO2 Products

Repositories in this organization provide a complete **GitOps-style CI/CD platform** for deploying and managing APIs, policies, and related artifacts across WSO2 API Manager environments. The framework enables **secure**, **automated**, and **auditable** deployments across multiple environments (Dev, QA, UAT, Prod) using GitHub Actions.

---

## Overview

The framework consists of three main components working together to provide end-to-end API lifecycle management:

### 1. **wso2-pipeline** (Central Control Plane)
The centralized CD configuration repository that orchestrates deployments across all environments. It maintains:
- Release configurations for all APIs and policies
- Environment-specific deployment manifests
- Promotion workflows between environments

[View wso2-pipeline Documentation](../wso2-pipeline/README.md)

### 2. **wso2-workflows** (Reusable Workflows Library)
A collection of reusable GitHub Actions workflows providing:
- **API Workflows**: Release management, validation, and deployment
- **Policy Workflows**: Mediation and rate-limiting policy deployments
- **Validation Workflows**: Spectral-based and apictl-based compliance checking

[View wso2-workflows Documentation](../wso2-workflows/README.md)

### 3. **Individual API/Policy Repositories**
Separate repositories for each API or policy, containing:
- Versioned artifacts (API definitions, policy configurations)
- Environment-specific parameters
- Independent release cycles

---

## Key Capabilities

- **Automated Validation**: Multi-layered validation using Spectral rulesets and WSO2 apictl dry-run
- **Release Management**: Incremental versioning with GitHub Releases and complete audit trails
- **Multi-Environment Promotion**: Automated PR creation for progressive environment promotion
- **Policy Management**: Centralized deployment of mediation and rate-limiting policies
- **GitOps Principles**: All deployments tracked in Git with full traceability
- **Parallel Processing**: Efficient deployment with matrix strategies and concurrent validations

---

## How It Works

1. **Development**: Developers commit API/policy changes to individual repositories
2. **Validation**: On PR merge, automated validation workflows verify compliance and security
3. **Release**: Validated artifacts are packaged and released with incremental versioning (r1, r2, r3...)
4. **CD Configuration**: Central control plane (wso2-pipeline) is updated with new release references
5. **Deployment**: Changes to environment branches trigger deployment workflows
6. **Promotion**: Successful deployments automatically create PRs to promote to next environment

---

## Quick Start

### Prerequisites

To use this framework, you need:

- **Self-hosted GitHub Runner** with network access to WSO2 environments
- **Required Tools**: apictl, jq, gh CLI, Node.js, Python, Git
- **WSO2 APIM** instances configured for each environment
- **GitHub Secrets** configured for authentication and automation

For detailed setup instructions, see [wso2-pipeline Prerequisites](../wso2-pipeline/README.md#prerequisites).

---

## Repository Structure

```
GitOps/
├── wso2-pipeline/          # Central CD control plane
│   └── apim/
│       ├── apis/           # API release configurations
│       └── policies/       # Policy release configurations
│
├── wso2-workflows/         # Reusable GitHub Actions workflows
│   └── .github/workflows/
│       ├── release-apim-api.yml
│       ├── cd-apim-apis.yml
│       └── [other workflows]
│
└── [api-repos]/            # Individual API repositories
    └── apim/
        └── [version]/
            ├── Artifact/   # API artifacts
            └── Conf/       # Environment configs
```

---

## Workflow Categories

### API Lifecycle Management
- Release validation and versioning
- Multi-environment deployment
- Automated promotion between environments

### Policy Management
- Mediation policy deployment
- Rate-limiting policy deployment
- Centralized policy governance

### Compliance & Validation
- API specification validation (Spectral)
- Security configuration validation
- WSO2 APIM compliance checking (apictl)

---

## Documentation

- [wso2-pipeline README](../wso2-pipeline/README.md) - Central control plane setup and configuration
- [wso2-workflows README](../wso2-workflows/README.md) - Detailed workflow documentation

---

## Learn More

For a comprehensive guide on implementing this framework, see:
[CI/CD for WSO2 Products - Part 1](https://medium.com/@rajkumar.rajaratnam/ci-cd-for-wso2-products-part-1-deploying-apis-to-wso2-api-manager-using-api-controller-b64fa90b4472)