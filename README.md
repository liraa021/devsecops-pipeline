# DevSecOps Pipeline — GitHub Actions Reusable Workflows

[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI/CD-2088FF?logo=github-actions&logoColor=white)]()
[![Semgrep](https://img.shields.io/badge/Semgrep-SAST-00C853?logo=semgrep&logoColor=white)]()
[![Checkov](https://img.shields.io/badge/Checkov-IaC_Security-FF6B35?logo=checkov&logoColor=white)]()
[![Trivy](https://img.shields.io/badge/Trivy-Container_Security-1904DA?logo=trivy&logoColor=white)]()
[![OWASP ZAP](https://img.shields.io/badge/OWASP_ZAP-DAST-FF6F00?logo=owasp&logoColor=white)]()
[![OPA](https://img.shields.io/badge/OPA_Policy-As_Code-6B46C1?logo=open-policy-agent&logoColor=white)]()
[![Cosign](https://img.shields.io/badge/Cosign-Sign_Verify-000000?logo=cosign&logoColor=white)]()
[![Syft](https://img.shields.io/badge/Syft-SBOM-FF6F00?logo=syft&logoColor=white)]()

> **Pipeline DevSecOps completa e reutilizável** — SAST (Semgrep, CodeQL), SAST IaC (Checkov, tfsec, KICS), SCA (Trivy, Syft/Grype), Container (Trivy, Cosign sign/verify/attest), DAST (OWASP ZAP), SBOM (SPDX/CycloneDX), Policy-as-Code (OPA/Rego, Kyverno), Dependency Review, Artifact Attestations. **Shift-left real**: falha no PR, não no deploy.

---

## 🏗️ Arquitetura da Pipeline

```mermaid
graph LR
    subgraph PR[Pull Request]
        SAST[SAST<br/>Semgrep + CodeQL]
        IAC[SAST IaC<br/>Checkov + tfsec + KICS]
        SCA[SCA<br/>Trivy + Syft/Grype]
        DEP[Dependency<br/>Review]
        POL[Policy-as-Code<br/>OPA/Rego + Kyverno]
    end
    
    subgraph BUILD[Build & Test]
        UNIT[Unit Tests]
        INTEG[Integration Tests]
        CONTAINER[Container Build<br/>Docker/Buildpacks]
        TRIVY_IMG[Trivy Image Scan]
        COSIGN[Cosign Sign<br/>+ SBOM Attest]
    end
    
    subgraph STAGING[Staging Deploy]
        DEPLOY[Deploy to Staging]
        DAST[DAST<br/>OWASP ZAP]
        SMOKE[Smoke Tests]
        CHAOS[Chaos Engineering<br/>Litmus]
    end
    
    subgraph PROD[Production Deploy]
        APPROVE[Manual Approval]
        DEPLOY_PROD[Deploy to Prod]
        VERIFY[Cosign Verify<br/>+ Policy Check]
        MONITOR[Post-Deploy<br/>Monitoring]
    end
    
    PR -->|Pass| BUILD
    BUILD -->|Pass| STAGING
    STAGING -->|Pass| PROD
    
    COSIGN -.->|Attestation| VERIFY
    POL -.->|Gate| STAGING
    POL -.->|Gate| PROD
```

---

## 📦 Workflows Reutilizáveis (`.github/workflows/reusable/`)

| Workflow | Descrição | Inputs Principais |
|----------|-----------|-------------------|
| `sast.yml` | SAST com Semgrep + CodeQL (multi-lang) | `languages`, `config-file`, `severity-threshold` |
| `iac-security.yml` | IaC Security: Checkov, tfsec, KICS, Terrascan | `framework`, `skip-checks`, `fail-threshold` |
| `sca.yml` | SCA: Trivy FS, Syft SBOM, Grype vuln | `scan-type`, `severity`, `format` |
| `container-security.yml` | Container: Trivy image, Cosign sign/verify/attest, SBOM | `image-ref`, `registry`, `attest-sbom` |
| `dast.yml` | DAST: OWASP ZAP Baseline/Full Scan | `target-url`, `scan-type`, `auth-script` |
| `policy-gate.yml` | Policy-as-Code: OPA/Rego + Kyverno | `policy-bundle`, `input-data`, `decision` |
| `dependency-review.yml` | Dependency Review (GitHub native) | `fail-on-severity`, `allow-ghsas` |
| `release.yml` | Release: Version bump, changelog, tag, SBOM attest | `version-type`, `sign-artifacts` |

---

## 🚀 Como Usar

### 1. Referenciar no seu repo (`.github/workflows/ci.yml`)
```yaml
name: CI/CD

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
  release:
    types: [published]

jobs:
  # ===== PR VALIDATION =====
  sast:
    uses: liraa021/devsecops-pipeline/.github/workflows/reusable/sast.yml@main
    with:
      languages: '["javascript", "typescript", "python", "go", "java", "terraform", "yaml"]'
      severity-threshold: 'high'

  iac-security:
    uses: liraa021/devsecops-pipeline/.github/workflows/reusable/iac-security.yml@main
    with:
      framework: 'terraform'
      fail-threshold: 'HIGH'

  sca:
    uses: liraa021/devsecops-pipeline/.github/workflows/reusable/sca.yml@main
    with:
      scan-type: 'fs'
      severity: 'high'

  dependency-review:
    uses: liraa021/devsecops-pipeline/.github/workflows/reusable/dependency-review.yml@main
    with:
      fail-on-severity: 'high'

  policy-gate:
    uses: liraa021/devsecops-pipeline/.github/workflows/reusable/policy-gate.yml@main
    with:
      policy-bundle: 'https://github.com/liraa021/devsecops-pipeline/releases/download/policies/bundle.tar.gz'

  # ===== BUILD (após PR checks pass) =====
  build-and-test:
    needs: [sast, iac-security, sca, dependency-review, policy-gate]
    if: github.event_name == 'push' || github.event.pull_request.merged == true
    uses: liraa021/devsecops-pipeline/.github/workflows/reusable/build.yml@main
    with:
      builder: 'docker'
      dockerfile: 'Dockerfile'
      run-tests: 'true'

  container-security:
    needs: [build-and-test]
    uses: liraa021/devsecops-pipeline/.github/workflows/reusable/container-security.yml@main
    with:
      image-ref: '${{ needs.build-and-test.outputs.image-ref }}'
      registry: 'ghcr.io'
      attest-sbom: 'true'
    secrets:
      COSIGN_PRIVATE_KEY: ${{ secrets.COSIGN_PRIVATE_KEY }}
      COSIGN_PASSWORD: ${{ secrets.COSIGN_PASSWORD }}

  # ===== STAGING DEPLOY =====
  deploy-staging:
    needs: [container-security]
    if: github.ref == 'refs/heads/main'
    uses: liraa021/devsecops-pipeline/.github/workflows/reusable/deploy.yml@main
    with:
      environment: 'staging'
      cluster: 'staging-eks'
      namespace: 'staging'
    secrets:
      KUBECONFIG: ${{ secrets.STAGING_KUBECONFIG }}

  dast:
    needs: [deploy-staging]
    uses: liraa021/devsecops-pipeline/.github/workflows/reusable/dast.yml@main
    with:
      target-url: 'https://staging.example.com'
      scan-type: 'baseline'

  # ===== PRODUCTION DEPLOY =====
  deploy-prod:
    needs: [deploy-staging, dast]
    if: github.event_name == 'release'
    environment: production
    uses: liraa021/devsecops-pipeline/.github/workflows/reusable/deploy.yml@main
    with:
      environment: 'production'
      cluster: 'prod-eks'
      namespace: 'production'
    secrets:
      KUBECONFIG: ${{ secrets.PROD_KUBECONFIG }}
```

### 2. Secrets Necessários (Settings → Secrets → Actions)
| Secret | Descrição | Obrigatório? |
|--------|-----------|--------------|
| `COSIGN_PRIVATE_KEY` | Chave privada Cosign (PEM) para assinar imagens | Sim (se `attest-sbom: true`) |
| `COSIGN_PASSWORD` | Senha da chave privada Cosign | Sim |
| `GHCR_TOKEN` / `GITHUB_TOKEN` | Push para GHCR (auto com `GITHUB_TOKEN`) | Auto |
| `KUBECONFIG_*` | Kubeconfig codificado em base64 para cada cluster | Sim (deploy) |
| `SLACK_WEBHOOK_URL` | Notificações de falha/sucesso | Opcional |
| `JIRA_TOKEN` | Criação de issues para vulnerabilidades críticas | Opcional |

---

## 📋 Detalhes dos Scanners

### SAST — Semgrep + CodeQL
```yaml
# Semgrep: Regras customizadas + community (p/security-audit, p/secrets, p/ci)
# CodeQL: Queries padrão + custom (codeql/config.yml)
# Output: SARIF → GitHub Security tab + PR annotations
```

### SAST IaC — Checkov + tfsec + KICS
```yaml
# Checkov: 2000+ checks (AWS, Azure, GCP, K8s, Terraform, CloudFormation, ARM, Helm)
# tfsec: Focus Terraform, static analysis
# KICS: 5000+ queries, multi-IaC, custom queries
# Output: SARIF + JUnit + JSON
# Fail threshold: HIGH (configurável)
```

### SCA — Trivy + Syft/Grype
```yaml
# Trivy FS: Vuln + Misconfig + Secrets + Licenses (filesystem)
# Syft: SBOM (SPDX 2.3, CycloneDX 1.5) — packages, files, licenses
# Grype: Vuln matching no SBOM (não re-scan)
# Output: SBOM (SPDX/CycloneDX) + SARIF + Table
```

### Container — Trivy Image + Cosign
```yaml
# Trivy Image: OS packages, language packages, IaC files in image, secrets
# Cosign: Sign (keyless OIDC ou key), Verify (policy), Attest (SBOM, provenance)
# Sigstore: Transparency log (Rekor) — audit trail imutável
# SBOM Attestation: In-toto predicate + Cosign signature
```

### DAST — OWASP ZAP
```yaml
# Baseline: Passive scan + active safe (rápido, CI-friendly)
# Full: Active scan completo (lento, agendado)
# Auth: Script de login (form, bearer, oauth)
# Output: HTML report + SARIF + Alert summary
```

### Policy-as-Code — OPA/Rego + Kyverno
```yaml
# OPA: Rego policies compiladas em bundle (.tar.gz)
# Decisão: allow/deny/warn baseada em input (K8s resources, TF plan, etc)
# Kyverno: Native K8s policies (validate, mutate, generate, verifyImages)
# Integração: Admission controller (Kyverno) + CLI gate (OPA)
```

---

## 🛡️ Supply Chain Security (SLSA Level 3 Ready)

| Controle | Implementação |
|----------|---------------|
| **Source Integrity** | Branch protection + signed commits + 2FA |
| **Build Integrity** | GitHub Actions (isolated runners), provenance (SLSA Provenance) |
| **Artifact Integrity** | Cosign sign + SBOM attest + Rekor transparency log |
| **Policy Enforcement** | Kyverno (verifyImages, sigstore) + OPA gate em deploy |
| **Dependency Trust** | Renovate + Dependabot + Dependency Review + allowlists |
| **Vuln Response** | Trivy Operator (cluster scan), auto-issue Jira, SLA por severidade |

---

## 📊 Métricas & Dashboards

- **GitHub Security Tab**: Code scanning alerts, Dependabot alerts, Secret scanning
- **Custom Dashboard** (Grafana): Build success rate, vuln count by severity, MTTR, deployment frequency
- **SLSA Level**: Verificação via `slsa-verifier` no workflow de release

---

## 🧪 Testes da Pipeline

```bash
# Testa workflows localmente com act (needs Docker)
act pull_request -W .github/workflows/ci.yml -s GITHUB_TOKEN=xxx

# Valida sintaxe YAML
yamllint .github/workflows/

# Testa policies OPA
opa test policies/ -v

# Testa rules Kyverno
kyverno test policies/kyverno/
```

---

## 📚 Documentação

- [Architecture Decisions](docs/architecture-decisions/)
- [Policy Library](policies/)
- [Custom Semgrep Rules](rules/semgrep/)
- [ZAP Scripts](scripts/zap/)
- [Runbooks](docs/runbooks/)

---

## 🤝 Contribuindo

```bash
# 1. Adiciona workflow reutilizável em .github/workflows/reusable/
# 2. Inclui testes em test/
# 3. Atualiza documentação
# 4. PR com descrição + exemplo de uso
```

---

## 📄 Licença

MIT — veja [LICENSE](LICENSE).

---

> **Mantido por [Rodrigo Lira](https://github.com/liraa021)** — Cloud DevSecOps Engineer.  
> *Issues e PRs bem-vindos. Para dúvidas de segurança, abra Discussion ou reporte via Security Advisory.*