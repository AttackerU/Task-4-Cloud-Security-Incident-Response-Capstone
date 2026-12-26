# 90-Day Cybersecurity Improvement Roadmap — SecureCloud Technologies Pvt. Ltd.

**Document ID:** `SCT-MAP-90D`  
**Horizon:** 90 Days (Three 30-Day Execution Phases)  
**Trigger:** Cloud Migration Risk Assessment (`SCT-RA-001`) & Simulated Incident (`IR-2026-0412`)

> **Simulation Notice:** Task owners, effort estimates, and target timelines are structured for the fictional 100-employee organization SecureCloud Technologies Pvt. Ltd.

---

## Roadmap Overview

- **Phase 1 (Days 1–30) — Immediate Security Improvements:** Eliminate the exact root causes of `IR-2026-0412` (phishable MFA, static IAM keys, public/unrestricted storage, missing data-plane logs, exposed admin ports).
- **Phase 2 (Days 31–60) — Security Strengthening:** Harden DevSecOps CI/CD pipelines, deploy JIT Privileged Access Management, centralize WORM logging, and segment AI/IoT workloads.
- **Phase 3 (Days 61–90) — Governance & Maturity:** Formalize ISO/IEC 27001 & NIST CSF 2.0 governance, test immutable DR backups, run executive IR tabletop drills, and establish continuous metrics.

---

## Phase 1: Days 1–30 — Immediate Security Improvements (Containment & Critical Risk Reduction)

| Task ID | Security Improvement | Description | Priority | Responsible Owner | Estimated Effort | Target Timeline | Dependencies | Expected Outcome | Success Metrics |
| :--- | :--- | :--- | :---: | :--- | :---: | :--- | :--- | :--- | :--- |
| **RM-01** | **Enforce Organization SCPs & Block Public Storage** | Apply Org-wide SCP blocking `iam:CreateAccessKey` and enforcing S3 Account Public Access Block across all prod & migration accounts. | **Critical** | Cloud Security Engineer | 16 hrs | Days 1–7 | Org Management Account access | Zero public buckets or new static IAM keys possible. | `100%` accounts covered; `0` public buckets in CSPM. |
| **RM-02** | **Deploy FIDO2 Hardware MFA for Privileged Staff** | Issue FIDO2/WebAuthn security keys to all ~16 Cloud Ops, IT, DevSecOps, and SecOps personnel; enforce phishing-resistant IdP policy. | **Critical** | IT Administrator | 24 hrs | Days 1–14 | Hardware key procurement | Elimination of AiTM TOTP/push phishing risk for admins. | `100%` privileged accounts enrolled on FIDO2. |
| **RM-03** | **Enable S3 Data Events & Lock Down Migration Buckets** | Enable CloudTrail S3 Data Events globally; apply VPC Endpoint + SSE-KMS CMK policies to all staging/prod buckets; purge `.env` files. | **Critical** | Cloud Security Engineer | 20 hrs | Days 1–14 | KMS CMKs provisioned | Full visibility into `GetObject` reads and zero internet storage access. | `100%` buckets logging data events & VPC-restricted. |
| **RM-04** | **Retire Legacy IAM Users & Rotate All Migration Secrets** | Decommission `svc-legacy-migrator` and any static keys; rotate all DB/API/webhook secrets into Secrets Manager. | **Critical** | DevSecOps Engineer | 20 hrs | Days 1–15 | App config secret-ref update | Zero active long-lived IAM user keys or plaintext `.env` secrets. | `0` active static IAM user keys in IAM Credential Report. |
| **RM-05** | **Close Exposed Admin Security Groups & Enforce SSM** | Remove all `0.0.0.0/0` ingress rules on port `22`/`3389`/`5432`; mandate Systems Manager Session Manager. | **High** | Cloud Security Engineer | 12 hrs | Days 7–21 | SSM agent active on VMs | Elimination of internet-exposed SSH/DB attack surface. | `0` open admin/DB ports in Config/CSPM checks. |
| **RM-06** | **Deploy SOAR Auto-Revoke on Impossible Travel** | Configure IdP + SIEM playbook to automatically suspend sessions and alert SOC on `HIGH` risk impossible travel or novel VPS ASN login. | **High** | SOC Analyst | 24 hrs | Days 14–30 | IdP webhook / API integration | Dwell time for session hijack drops from >1 hr to <2 min. | `< 2 min` automated session revocation in test drill. |

---

## Phase 2: Days 31–60 — Security Strengthening (Architecture, DevSecOps & AI/IoT Hardening)

| Task ID | Security Improvement | Description | Priority | Responsible Owner | Estimated Effort | Target Timeline | Dependencies | Expected Outcome | Success Metrics |
| :--- | :--- | :--- | :---: | :--- | :---: | :--- | :--- | :--- | :--- |
| **RM-07** | **Separate `-adm` Identities & JIT PAM Workflow** | Provision separate admin accounts without email access and require 1-hour ticket-approved JIT elevation for production roles. | **High** | IT Administrator | 32 hrs | Days 31–45 | RM-02 (FIDO2 keys) | Standing admin privileges reduced to zero. | `100%` prod admin actions via JIT `1-hr` sessions. |
| **RM-08** | **Centralize WORM Security Log Archive Account** | Provision dedicated Log Archive account with S3 Object Lock (Compliance Mode) receiving CloudTrail, WAF, IdP, VPC Flow, and EDR logs. | **High** | Cloud Security Engineer | 28 hrs | Days 31–50 | RM-03 | Tamper-proof forensic audit trail isolated from prod admins. | `100%` log sources streaming with `< 60s` latency. |
| **RM-09** | **Roll Out Full DevSecOps CI/CD Pipeline Gates** | Enable GitHub Push Protection, Gitleaks, Semgrep SAST, Dependabot, Trivy (IaC/Container), and OWASP ZAP staging DAST across all repos. | **High** | DevSecOps Engineer | 40 hrs | Days 31–55 | RM-04 (Secrets Manager) | Automated blocking of leaked secrets, Critical CVEs, and unsafe Terraform. | `100%` prod repos protected by mandatory PR gates. |
| **RM-10** | **Segment IoT Fleet (`VLAN 40-IoT`) & Provision mTLS** | Move ~35 office/server-room sensors off corporate Wi-Fi to isolated IoT VLAN with per-device X.509 mTLS certificates. | **High** | IT Administrator | 24 hrs | Days 35–55 | Network switch VLAN config | Zero lateral path from IoT sensors to laptops or cloud VPN. | `100%` sensors on `VLAN 40-IoT` using TLS 1.3 mTLS. |
| **RM-11** | **Harden *SecureAssist AI* Guardrails & PII Redaction** | Deploy prompt-injection classifier, automated PII redaction middleware, and strict `tenant_id` vector-DB filtering; switch WAF to `Block` mode. | **High** | Development Team | 36 hrs | Days 35–60 | RM-09 | Protection against prompt injection and cross-tenant AI data leakage. | `0` PII leaks & `>95%` injection test block rate. |
| **RM-12** | **Enable 30-Day Automated Secret Rotation & KMS CMKs** | Configure automatic 30-day secret rotation in Secrets Manager and migrate remaining staging DB/S3 resources to split-policy KMS CMKs. | **Medium** | DevSecOps Engineer | 20 hrs | Days 40–60 | RM-04 | Reduced blast radius if any runtime credential is exposed. | `100%` prod/staging DB secrets auto-rotating every `30d`. |

---

## Phase 3: Days 61–90 — Governance, Resilience & Operational Maturity

| Task ID | Security Improvement | Description | Priority | Responsible Owner | Estimated Effort | Target Timeline | Dependencies | Expected Outcome | Success Metrics |
| :--- | :--- | :--- | :---: | :--- | :---: | :--- | :--- | :--- | :--- |
| **RM-13** | **Deploy Immutable Cross-Region Backup Vault & DR Drill** | Replicate encrypted snapshots to `ap-southeast-1` WORM Backup Vault; execute sandbox restore drill validating 15-min RPO / 2-hr RTO. | **High** | IT Administrator | 28 hrs | Days 61–75 | RM-08, RM-12 | Ransomware-resistant backups with proven recovery speed. | Sandbox restore completed in `< 2 hours` with `0` data loss. |
| **RM-14** | **Execute Executive & Engineering IR Tabletop Drill** | Simulate a multi-vector cloud + API incident testing `SCT-IRP-001`, escalation SLAs, and Chain-of-Custody (`SCT-COC-001`). | **Medium** | CISO / SOC Analyst | 16 hrs | Days 65–80 | RM-06, RM-08 | Muscle memory across CSIRT, Engineering, Legal, and Executives. | Escalation & containment decisions completed within P1 SLAs. |
| **RM-15** | **Launch Secure Coding & AiTM Phishing Awareness** | Deliver mandatory OWASP Top 10/API training to ~42 developers and run AiTM phishing simulation across all ~100 employees. | **Medium** | CISO | 20 hrs | Days 61–85 | RM-02 | Stronger human defense layer and secure-by-design code culture. | `>= 95%` training completion; `< 3%` simulation click rate. |
| **RM-16** | **Complete ISO 27001 / NIST CSF 2.0 Gap Audit & KPI Dashboard** | Verify all 36 checklist controls (`SCT-CHK-001`), update Risk Register (`SCT-RA-001`), and present 90-day closure report to Executive Board. | **Medium** | CISO | 24 hrs | Days 75–90 | All Phase 1–3 tasks | Board-level governance visibility and audit readiness for ISO 27001. | `>= 90%` checklist controls `Implemented`; Critical risks reduced to `0`. |
