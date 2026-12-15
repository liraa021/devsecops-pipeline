# DevSecOps Pipeline

[![GitHub Actions](https://github.com/liraa021/devsecops-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/liraa021/devsecops-pipeline/actions)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Renovate](https://img.shields.io/badge/Renovate-enabled-brightgreen)](https://renovatebot.com)

**Reusable GitHub Actions workflows for DevSecOps: SAST, IaC Security, SCA, Container Security, DAST, Policy-as-Code, Dependency Review.**

A comprehensive, modular DevSecOps pipeline template designed for GitHub Actions with reusable workflows that can be composed into any CI/CD pipeline.

## ✨ Features

| Category | Workflow | Description |
|---|---|---|
| **SAST** | `sast.yml` | CodeQL, Semgrep, Bandit, Gosec - multi-language static analysis |
| **IaC Security** | `iac-security.yml` | tfsec, Checkov, TFLint, KICS - Terraform, CloudFormation, ARM, K8s manifests |
| **SCA** | `sca.yml` | Syft + Grype + OPA - SBOM generation, vulnerability scanning, policy gates |
| **Container Security** | `container-security.yml` | Trivy, Hadolint, Cosign - image scanning, signing, attestation |
| **DAST** | `dast.yml` | OWASP ZAP, Nuclei - dynamic application security testing |
| **Policy-as-Code** | `policy-gate.yml` | OPA/Rego policies for admission control, compliance |
| **Dependency Review** | `dependency-review.yml` | GitHub native dependency vulnerability detection |

## 🚀 Quick Start

### 1. Use in Your Repository

Create `.github/workflows/security.yml`:

```yaml
name: Security Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 2 * * 1'  # Weekly Monday 2AM

jobs:
  sast:
    uses: liraa021/devsecops-pipeline/.github/workflows/sast.yml@main
    secrets: inherit

  iac-security:
    uses: liraa021/devsecops-pipeline/.github/workflows/iac-security.yml@main
    secrets: inherit
    with:
      terraform-version: '1.9'

  sca:
    uses: liraa021/devsecops-pipeline/.github/workflows/sca.yml@main
    secrets: inherit
    with:
      severity-threshold: critical
      fail-on-critical: true

  container-security:
    uses: liraa021/devsecops-pipeline/.github/workflows/container-security.yml@main
    secrets: inherit
    with:
      image-name: myapp
      registry: ghcr.io

  dast:
    uses: liraa021/devsecops-pipeline/.github/workflows/dast.yml@main
    secrets: inherit
    with:
      target-url: https://staging.myapp.com

  policy-gate:
    uses: liraa021/devsecops-pipeline/.github/workflows/policy-gate.yml@main
    secrets: inherit
    with:
      policy-bundle: policies/
```

### 2. Configure Policies (Optional)

Customize `policies/` for your requirements:

```rego
# policies/compliance.rego
package devsecops.policy

# Require MFA for all IAM users
deny[msg] {
    input.resource.aws_iam_user
    not input.resource.aws_iam_user.mfa_enabled
    msg := "IAM user without MFA"
}

# Require encryption for all S3 buckets
deny[msg] {
    input.resource.aws_s3_bucket
    not input.resource.aws_s3_bucket.server_side_encryption_configuration
    msg := "S3 bucket without encryption"
}
```

## 📋 Pipeline Architecture

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Source    │───▶│   SAST      │───▶│   IaC       │───▶│   SCA       │
│   Code      │    │   (CodeQL,  │    │   Security  │    │   (Syft+    │
└─────────────┘    │  Semgrep)   │    │  (tfsec,    │    │   Grype)    │
                   └─────────────┘    │  Checkov)   │    └─────────────┘
                        │                    │                 │
                        ▼                    ▼                 ▼
                   ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
                   │  Container  │    │   DAST      │    │   Policy    │
                   │  Security   │    │  (ZAP,      │    │   Gate      │
                   │ (Trivy,     │    │  Nuclei)    │    │  (OPA)      │
                   │  Cosign)    │    └─────────────┘    └─────────────┘
                   └─────────────┘
                        │
                        ▼
               ┌─────────────────┐
               │  Unified Report │
               │  (SARIF + MD)   │
               └─────────────────┘
```

## 📁 Project Structure

```
devsecops-pipeline/
├── .github/
│   └── workflows/
│       ├── ci.yml              # CI for the pipeline itself
│       ├── sast.yml            # SAST reusable workflow
│       ├── iac-security.yml    # IaC security reusable workflow
│       ├── sca.yml             # SCA reusable workflow
│       ├── container-security.yml
│       ├── dast.yml
│       ├── policy-gate.yml
│       └── dependency-review.yml
├── docs/
│   ├── architecture-decisions/
│   └── runbooks/
├── policies/
│   ├── opa/
│   │   ├── compliance.rego
│   │   ├── kubernetes.rego
│   │   └── terraform.rego
│   └── semgrep/
├── rules/
│   └── semgrep/
├── scripts/
│   └── zap/
├── test/
├── renovate.json
└── README.md
```

## 🛡️ Default Policies

| Policy | Tool | Description |
|---|---|---|
| `compliance.rego` | OPA | CIS, PCI-DSS, LGPD compliance rules |
| `kubernetes.rego` | OPA | Pod security, network policies, RBAC |
| `terraform.rego` | OPA | Terraform best practices, security |
| `semgrep/rules` | Semgrep | Custom language-specific rules |

## 🔧 Configuration Inputs (per workflow)

| Input | Description | Default |
|---|---|---|
| `severity-threshold` | Minimum severity to fail | `critical` |
| `fail-on-critical` | Fail on critical findings | `true` |
| `policy-bundle` | Path to OPA policies | `policies/opa/` |
| `sarif-upload` | Upload SARIF to Security tab | `true` |
| `comment-on-pr` | Comment findings on PR | `true` |

## 📊 Output Artifacts

| Artifact | Format | Retention |
|---|---|---|
| SAST Results | SARIF, JSON | 90 days |
| IaC Scan Results | SARIF, JSON | 90 days |
| SBOM | SPDX, CycloneDX | 90 days |
| Vulnerability Reports | SARIF, Table | 90 days |
| Policy Reports | JSON, Markdown | 90 days |
| Container Scan Results | SARIF, JSON | 90 days |

## 🔐 Secrets Required

| Secret | Required For |
|---|---|
| `GITHUB_TOKEN` | Auto-provided (SARIF, PR comments) |
| `CODEQL_TOKEN` | CodeQL analysis (optional) |
| `COSIGN_PRIVATE_KEY` | Container signing (optional) |
| `COSIGN_PASSWORD` | Encrypted key password (optional) |

## 🏷️ GitHub Topics

`devsecops`, `security`, `sast`, `iac`, `sca`, `container-security`, `dast`, `opa`, `github-actions`, `ci-cd`, `compliance`, `supply-chain-security`

## 📄 License

MIT License - see [LICENSE](LICENSE) for details.

## 👤 Author

**Rodrigo Lira** — Cloud Engineer | Platform Engineer | SRE
- LinkedIn: [linkedin.com/in/liraa021](https://linkedin.com/in/liraa021)
- Email: rodrigolira94@gmail.com
- GitHub: [@liraa021](https://github.com/liraa021)

## 🙏 Acknowledgments

- [CodeQL](https://codeql.github.com/) — Semantic code analysis
- [Semgrep](https://semgrep.dev/) — Fast static analysis
- [tfsec](https://github.com/aquasecurity/tfsec) — Terraform security
- [Checkov](https://www.checkov.io/) — IaC scanning
- [Trivy](https://github.com/aquasecurity/trivy) — Vulnerability scanner
- [OPA](https://www.openpolicyagent.org/) — Policy engine
- [Cosign](https://github.com/sigstore/cosign) — Container signing