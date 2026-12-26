# Cloud Security Risk Assessment — SecureCloud Technologies Pvt. Ltd.

**Document ID:** `SCT-RA-001`  
**Methodology:** Qualitative–Quantitative Hybrid Risk Scoring (NIST SP 800-30 Rev. 1 aligned)  
**Formula:** `Inherent Risk Score = Likelihood (1–5) × Impact (1–5)`  
**Rating Scale:** `20–25: Critical` | `12–19: High` | `6–11: Medium` | `1–5: Low`

> **Simulation Notice:** Likelihood and impact ratings represent a hypothetical pre-remediation baseline assessment for the fictional organization SecureCloud Technologies Pvt. Ltd.

---

## 1. Risk Scoring Criteria

| Score | Likelihood Definition | Impact Definition |
| :---: | :--- | :--- |
| **5 (Almost Certain / Catastrophic)** | Expected to occur within 3 months; active threat vector observed. | Severe breach (>10k records), regulatory penalties, >24h outage, major reputational harm. |
| **4 (Likely / Major)** | Likely within 6–12 months; weak controls or known misconfigurations exist. | Significant data exposure, multi-hour service disruption, high remediation cost. |
| **3 (Possible / Moderate)** | Could occur within 1–2 years under specific conditions. | Limited sensitive data exposure or localized service degradation. |
| **2 (Unlikely / Minor)** | Unlikely due to partial compensating controls. | Minimal operational impact; contained internal data exposure. |
| **1 (Rare / Negligible)** | Exceptional circumstances required. | Negligible financial or operational consequence. |

---

## 2. Cloud Security Risk Assessment Matrix

| Risk ID | Threat / Vulnerability | Affected Assets | Inherent Likelihood (1–5) | Inherent Impact (1–5) | Inherent Risk Score & Level | Existing Control Gaps | Recommended Mitigation | Residual Risk (Post-Control) | Risk Owner |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- | :--- | :---: | :--- |
| **RSK-01** | **Credential Compromise via Phishing / AiTM** | Employee SSO, Migration Engineer Accounts | 5 | 5 | **25 (Critical)** | TOTP/push MFA vulnerable to AiTM relay; no device-trust check; 12-hour session TTL. | Deploy FIDO2/WebAuthn MFA, MDM conditional access, 1-hour session TTL, impossible-travel SOAR auto-revoke. | **6 (Medium)** (`L=2, I=3`) | CISO / IT Admin |
| **RSK-02** | **Misconfigured Cloud Object Storage** | Staging & Backup Buckets (`sct-migration-*`) | 4 | 5 | **20 (Critical)** | Account-level Block Public Access disabled in migration sandbox; missing VPC Endpoint policy. | Enforce org-wide SCP + Block Public Access, SSE-KMS CMK, VPC Endpoint restriction, automated CSPM alerts. | **4 (Low)** (`L=1, I=4`) | Cloud Security Engineer |
| **RSK-03** | **Excessive IAM Permissions & Static Keys** | Migration Roles, Service Accounts | 4 | 5 | **20 (Critical)** | Broad wildcard policies (`s3:*`, `iam:*`) assigned for migration; static access key creation permitted. | Least-privilege IAM refactoring, Permission Boundaries, SCP blocking static keys, JIT PAM elevation. | **5 (Low)** (`L=1, I=5`) | Cloud Security Engineer |
| **RSK-04** | **Data Leakage (Secrets & Staging Snapshots)** | Git Repos, `.env` Files, Staging Buckets | 4 | 4 | **16 (High)** | Plaintext `.env` uploaded to staging storage; no pre-commit secret scanning on legacy repos. | Enable Gitleaks + GitHub Push Protection, Secrets Manager 30-day rotation, DLP/Macie scanning on storage. | **4 (Low)** (`L=1, I=4`) | DevSecOps Engineer |
| **RSK-05** | **Insecure REST & AI APIs** | API Gateway, REST Microservices, SecureAssist AI | 4 | 4 | **16 (High)** | Inconsistent object-level auth checks; no automated DAST in CI/CD; permissive rate limits. | Enforce JWT + RBAC/BOLA tests, OpenAPI schema validation, WAF + API Gateway throttling, OWASP ZAP in CI. | **6 (Medium)** (`L=2, I=3`) | Development Team |
| **RSK-06** | **Inadequate Data-Plane Logging & Visibility** | Object Storage, IdP, Endpoint Telemetry | 4 | 4 | **16 (High)** | S3 Data Events disabled on staging buckets; logs stored in same account as workloads. | Enable CloudTrail + S3 Data Events globally; centralize into WORM Security Account; deploy SIEM correlation rules. | **4 (Low)** (`L=1, I=4`) | SOC Analyst |
| **RSK-07** | **Publicly Exposed Migration Services** | Staging VMs, Admin Ports, Internal APIs | 3 | 4 | **12 (High)** | Temporary `0.0.0.0/0` SG rules used during migration; legacy bastion accessible via public IP. | Move all workloads to private subnets; replace SSH bastion with SSM Session Manager; automated SG remediation. | **3 (Low)** (`L=1, I=3`) | Cloud Security Engineer |
| **RSK-08** | **Insufficient Backup Protection (No WORM)** | Cloud DB Snapshots, Object Storage Backups | 3 | 5 | **15 (High)** | Snapshots stored in primary account without Object Lock or cross-account isolation. | Deploy cross-region, cross-account immutable Backup Vault (WORM) + quarterly restore verification tests. | **4 (Low)** (`L=1, I=4`) | IT Administrator |
| **RSK-09** | **Weak Encryption / Unseparated KMS Policies** | Legacy Data Transfers, Storage Keys | 3 | 4 | **12 (High)** | Legacy internal services allow TLS 1.1; default encryption keys shared across roles. | Enforce TLS 1.2/1.3 everywhere; migrate to customer-managed KMS keys with split key-admin/key-user IAM policies. | **3 (Low)** (`L=1, I=3`) | Cloud Security Engineer |
| **RSK-10** | **Uncontrolled AI / IoT Lateral Movement** | SecureAssist AI, Office IoT Sensors | 3 | 4 | **12 (High)** | IoT sensors share corporate Wi-Fi/VLAN; AI prompt inputs lack PII redaction and output filtering. | Isolate IoT on dedicated VLAN + mTLS certs; deploy AI prompt guardrails, PII redaction, and output sanitization. | **6 (Medium)** (`L=2, I=3`) | DevSecOps & IT Admin |

---

## 3. Risk Prioritization Summary

- **Critical Risks (Score 20–25):** `RSK-01` (Credential Compromise), `RSK-02` (Misconfigured Storage), and `RSK-03` (Excessive IAM Permissions). These three risks directly chained together in the simulated incident (`IR-2026-0412`) and are prioritized for **Phase 1 (Days 1–30)** of the remediation roadmap.
- **High Risks (Score 12–19):** `RSK-04` through `RSK-10`. Addressed across **Phase 1 (quick wins such as logging and SG lockdown)** and **Phase 2 (Days 31–60)** engineering hardening.
- **Risk Acceptance Criteria:** Any residual risk exceeding **Score 8 (Medium)** requires formal written sign-off from the CISO and Executive Leadership with a documented compensating control review every 90 days.
