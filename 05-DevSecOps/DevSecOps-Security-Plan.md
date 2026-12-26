# DevSecOps Security Plan — SecureCloud Technologies Pvt. Ltd.

**Document ID:** `SCT-DEVSEC-001`  
**Owner:** DevSecOps Engineer & Engineering Leadership  
**Alignment:** NIST SSDF (SP 800-218), OWASP SAMM, CIS Controls v8.1 (Control 16)

> **Simulation Notice:** Tooling integrations, repository policies, and pipeline workflows are designed for SecureCloud Technologies Pvt. Ltd.'s fictional SaaS development lifecycle (*SecureDesk Cloud*).

---

## 1. DevSecOps Strategy & Shift-Left Philosophy

Following simulated incident `IR-2026-0412`—where a `.env.migration` file and unreviewed migration bucket policy exposed staging data—SecureCloud embeds automated security controls across every phase of the Software Development Lifecycle (**Plan → Code → Build → Test → Release → Deploy → Operate → Monitor**). Security becomes an automated, non-bypassable engineering guardrail rather than a manual late-stage bottleneck.

![DevSecOps Pipeline](../11-Diagrams/DevSecOps-Pipeline.png)

*Figure 1: SecureCloud DevSecOps Pipeline & Security Gates ([DevSecOps-Pipeline.png](../11-Diagrams/DevSecOps-Pipeline.png)).*

```mermaid
flowchart LR
    Code["1. Code & Git<br/>(Pre-commit Gitleaks + Branch Protection)"] --> SAST["2. Static & Dep Scans<br/>(Semgrep SAST + Dependabot SCA)"]
    SAST --> IaC["3. IaC & Container Build<br/>(Trivy IaC + Image Scan + SBOM)"]
    IaC --> Gate1{"Security Gate 1<br/>(Zero Critical/High?)"}
    Gate1 -->|Pass| Stage["4. Staging Deploy<br/>(OIDC Keyless Auth)"]
    Gate1 -->|Fail| Block["Block PR Merge"]
    Stage --> DAST["5. DAST Scan<br/>(OWASP ZAP Baseline)"]
    DAST --> Prod["6. Prod Deploy & Runtime<br/>(Signed Images + WAF + SIEM)"]
```

---

## 2. Thirteen Core DevSecOps Security Domains

1. **Source Code Security:** Mandatory OWASP ASVS coding standards, parameterized DB queries, strict input validation, and peer security review labels for auth/IAM/crypto changes.
2. **Git & GitHub Security:** Organization-wide SSO + FIDO2 MFA for GitHub Enterprise/Teams, signed commits (GPG/SSH), and least-privilege repository RBAC.
3. **Branch Protection:** `main` and `release/*` branches enforce: minimum 2 PR approvals (1 from CODEOWNERS/Security on sensitive paths), dismissal of stale approvals, linear history, and zero force-pushes.
4. **Secure Coding Practices:** Quarterly developer training on OWASP Top 10 & OWASP API Top 10 (specifically BOLA/IDOR, SSRF, injection), backed by standardized internal auth middleware.
5. **Secrets Detection:** Local pre-commit hooks (`gitleaks protect`), GitHub Secret Scanning with **Push Protection**, and CI Gitleaks scanning—preventing `.env` or API keys from ever entering commit history.
6. **Dependency Scanning (SCA):** **Dependabot** continuously monitors `package.json`, `requirements.txt`, and Go/Java manifests for CVEs, opening automated security PRs; license compliance checked for copyleft risks.
7. **Static Application Security Testing (SAST):** **Semgrep** and **GitHub Advanced Security (CodeQL)** run on every PR to catch injection flaws, hardcoded secrets, insecure deserialization, and broken access patterns.
8. **Dynamic Application Security Testing (DAST):** **OWASP ZAP** executes automated baseline and API OpenAPI scans against ephemeral staging environments before production promotion.
9. **Container Image Scanning:** **Trivy** scans Docker base images and application layers for OS/library CVEs and misconfigurations (e.g., running as `root`), generating CycloneDX SBOMs signed via Cosign.
10. **Infrastructure as Code (IaC) Scanning:** **Trivy Config / Checkov** validates Terraform and Kubernetes YAML against CIS Benchmarks (blocking public S3 buckets, `0.0.0.0/0` SSH, and unencrypted RDS).
11. **CI/CD Pipeline Protection:** Ephemeral GitHub-hosted/isolated runners; third-party Actions pinned to full commit SHAs; **OIDC federation** replaces static cloud keys in GitHub Secrets; `GITHUB_TOKEN` scoped to read-only by default.
12. **Deployment Security:** Immutable blue/green or canary deployments, runtime admission control verifying container image signatures, and Secrets Manager runtime injection.
13. **Continuous Monitoring:** Runtime container threat detection, WAF/API Gateway anomaly telemetry, and automated alerts when deployed image digests drift from signed CI artifacts.

---

## 3. Security Tools Comparison

| Security Layer | Primary Tool Selected | Alternative Evaluated | Key Strength for SecureCloud | Integration Point |
| :--- | :--- | :--- | :--- | :--- |
| **Secrets Detection** | **Gitleaks** + GitHub Push Protection | TruffleHog | Low false positives, fast pre-commit & CI SARIF output, blocks secrets *before* push. | Developer laptop + PR workflow |
| **SAST** | **Semgrep** (+ GitHub Advanced Security / CodeQL) | SonarQube | Fast custom rule authoring for SecureCloud's internal JWT/RBAC middleware. | Every Pull Request |
| **SCA / Dependencies** | **Dependabot** + Trivy FS | Snyk | Native GitHub PR automation at zero extra licensing overhead for ~42 devs. | Daily + PR trigger |
| **Container & IaC** | **Trivy** | Checkov + Clair | Single unified binary scanning Dockerfiles, OS packages, and Terraform HCL. | Build & Terraform Plan |
| **DAST** | **OWASP ZAP** | Burp Suite Enterprise | Scriptable OpenAPI/REST baseline scanning inside GitHub Actions for staging. | Post-staging deploy |

---

## 4. Security Gates & Vulnerability Management Process

### Mandatory Release Gates
- **PR Merge Gate (Hard Fail):** Any leaked secret (`Gitleaks`), Critical/High SAST finding (`Semgrep`), or Critical IaC violation (`S3 public`, `0.0.0.0/0 SSH`) **blocks merge**.
- **Container Promotion Gate (Hard Fail):** Any **Critical** CVE with an available upstream fix blocks promotion from staging to production.
- **Exception Workflow:** Temporary waivers require documented compensating controls, a 14-day expiration date, and CISO + VP Engineering sign-off.

### Vulnerability Remediation SLAs
| Severity | Code / Container / IaC SLA | Ownership |
| :--- | :---: | :--- |
| **Critical (CVSS 9.0–10.0 / Exploitable)** | **24–48 hours** (Hotfix release) | Development Team + DevSecOps |
| **High (CVSS 7.0–8.9)** | **14 days** | Development Team |
| **Medium (CVSS 4.0–6.9)** | **30 days** | Development Team |
| **Low (CVSS 0.1–3.9)** | **90 days / Backlog** | Development Team |

---

## 5. Developer Security Responsibilities
1. Run `pre-commit` with Gitleaks locally; never store `.env` files in cloud storage or unencrypted drives.
2. Fix or triage PR security findings before requesting peer review.
3. Never request `AdministratorAccess` or static IAM keys; test least-privilege Terraform IAM policies in sandbox.
4. Report suspected leaked credentials or suspicious dependency alerts to SecOps within 15 minutes.
