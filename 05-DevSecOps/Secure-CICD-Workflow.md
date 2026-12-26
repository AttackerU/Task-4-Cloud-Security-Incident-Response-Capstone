# Secure CI/CD Workflow Specification — SecureCloud Technologies Pvt. Ltd.

**Document ID:** `SCT-CICD-001`  
**Pipeline Artifact:** [github-actions/security-workflow.yml](github-actions/security-workflow.yml)  
**Target Environment:** GitHub Actions → Staging & Production Cloud Environments

> **Safety Note:** The companion GitHub Actions workflow is designed strictly for authorized organizational repositories and staging test targets (`https://staging-api.securecloud.example`).

---

## 1. Workflow Architecture & Stage Breakdown

The pipeline in [security-workflow.yml](github-actions/security-workflow.yml) implements **defense-in-depth** across five automated jobs:

| Job Name | Trigger | Tools Executed | Gate / Output Behavior |
| :--- | :--- | :--- | :--- |
| **`secret-scan`** | Every `push` & `pull_request` | `Gitleaks` | Fails build immediately if any API key, private key, or token pattern is detected in commit diff. |
| **`sast-and-sca`** | Every `push` & `pull_request` | `Semgrep`, `Trivy FS` (SCA) | Uploads SARIF findings to GitHub Security tab; fails on `ERROR` (High/Critical) rules. |
| **`iac-security`** | Changes to `infra/**` or PR | `Trivy Config` | Validates Terraform/Kubernetes manifests against CIS Benchmarks; blocks public S3 or open SSH rules. |
| **`container-scan`** | After static checks pass | `Docker Build` + `Trivy Image` | Builds immutable container image, scans for `CRITICAL,HIGH` CVEs with `--ignore-unfixed`, outputs SBOM. |
| **`dast-staging`** | `main` branch post-deploy | `OWASP ZAP Baseline` | Executes passive & baseline HTTP/header/API security scan against authorized staging URL. |

---

## 2. CI/CD Hardening Controls Implemented in YAML

1. **Least-Privilege `permissions`:** Top-level `permissions: read-all` or restricted `contents: read` with `security-events: write` scoped strictly to SARIF upload jobs—limiting blast radius if a step is compromised.
2. **No Static Cloud Credentials:** Production/staging deployment steps authenticate using **GitHub OIDC (`id-token: write`)** assuming a short-lived cloud IAM role (`15-minute` TTL) restricted to `repo:securecloud/securedesk-cloud:ref:refs/heads/main`.
3. **Pinned Action Versions & Minimal Environment Exposure:** Uses official versioned actions and avoids passing secrets to untrusted fork PRs (`pull_request` vs. `pull_request_target` safety).
4. **SARIF Centralized Visibility:** Findings feed into GitHub Code Scanning / Security tab and can be ingested into SecureCloud's SIEM vulnerability dashboard.
