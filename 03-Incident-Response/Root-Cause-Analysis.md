# Root Cause Analysis (RCA) — Case `IR-2026-0412` (Simulated)

**Document ID:** `SCT-RCA-001`  
**Case Reference:** `IR-2026-0412`  
**Methodology:** Five Whys + Contributing Factors Fishbone Analysis  
**Author:** Incident Commander & Cloud Security Engineering Team

> **Simulation Notice:** This Root Cause Analysis evaluates the fictional security incident `IR-2026-0412` at SecureCloud Technologies Pvt. Ltd.

---

## 1. Executive Problem Statement

On November 18, 2026, an external adversary gained unauthorized access to SecureCloud's cloud migration environment via an employee SSO compromise and exfiltrated **4.8 GB (1,420 objects)** from staging cloud object storage (`sct-migration-staging-prod-backup`), including staging customer ticket exports and a `.env.migration` file.

---

## 2. Five-Whys Analysis

| Level | Question | Finding |
| :---: | :--- | :--- |
| **Why 1** | Why was the attacker able to download 4.8 GB of sensitive staging data? | Because the staging bucket `sct-migration-staging-prod-backup` lacked a VPC Endpoint restriction and Account-Level Block Public Access, and the attacker held valid credentials for `svc-legacy-migrator`. |
| **Why 2** | Why did the attacker obtain valid credentials for `svc-legacy-migrator`? | Because the attacker used the compromised `MigrationEngineerRole` to execute `iam:CreateAccessKey` on an un-retired legacy service user. |
| **Why 3** | Why was `MigrationEngineerRole` permitted to create static IAM keys and read all buckets (`s3:*`)? | Because engineering granted temporary wildcard permissions (`iam:*`, `s3:*`) during the cloud migration sprint without an IAM Permission Boundary or Organization SCP restricting `CreateAccessKey`. |
| **Why 4** | Why was the attacker able to hijack `rohan.mehta@securecloud.example`'s SSO session despite MFA being enabled? | Because the employee used phishable TOTP MFA on an AiTM phishing site, and the IdP lacked FIDO2 hardware key enforcement, device-trust checks, and automated blocking of impossible-travel session replays. |
| **Why 5 (Root Cause)** | **Why did these control gaps exist simultaneously during migration?** | **Because cloud migration velocity outpaced security governance:** temporary migration exceptions (broad IAM roles, disabled storage blocks, legacy service accounts, and unencrypted `.env` uploads) were deployed outside the standard IaC security review and CSPM guardrail enforcement pipeline. |

---

## 3. Contributing Technical & Organizational Factors

| Factor Category | Contributing Gap | Impact on Incident Progression |
| :--- | :--- | :--- |
| **Identity & MFA** | TOTP MFA instead of phishing-resistant FIDO2/WebAuthn for privileged engineers; no separate `-adm` accounts. | Allowed AiTM proxy to capture session cookie and escalate directly to cloud migration admin privileges. |
| **IAM Governance** | Existence of legacy static IAM user (`svc-legacy-migrator`) and missing SCP denying `iam:CreateAccessKey`. | Enabled attacker to establish out-of-band persistence even if SSO session was closed. |
| **Storage & Secrets Hygiene** | Staging bucket lacked VPC Endpoint condition; plaintext `.env.migration` stored in object storage instead of Secrets Manager. | Allowed external VPS (`198.51.100.88`) to download staging data and exposed non-rotated staging secrets. |
| **Detection & Response Automation** | IdP logged `HIGH` risk impossible travel at `09:41 UTC` in audit-only mode rather than auto-revoking session. | Gave attacker a 1-hour-43-minute window before bulk S3 correlation alert triggered at `11:24 UTC`. |
| **Change Management** | Migration sandbox excluded from production SCPs and CSPM auto-remediation rules. | Created an unguarded "shadow bridge" touching staging exports of production customer data. |

---

## 4. Corrective & Preventive Action Plan (CAPA)

| Action ID | Corrective / Preventive Action | Addresses Factor | Target Phase | Owner |
| :--- | :--- | :--- | :--- | :--- |
| **CAPA-01** | Enforce FIDO2/WebAuthn hardware keys + MDM device-trust policy for all Cloud Ops/Engineers. | Identity & MFA | Phase 1 (Days 1–14) | IT Admin / CISO |
| **CAPA-02** | Apply Organization SCP denying `iam:CreateAccessKey` and enforcing S3 Block Public Access across *all* accounts including sandboxes. | IAM & Storage Governance | Phase 1 (Days 1–7) | Cloud Security Engineer |
| **CAPA-03** | Decommission all legacy IAM users; migrate `MigrationEngineerRole` to JIT PAM with 1-hour TTL and least-privilege boundaries. | IAM Governance | Phase 1 (Days 7–21) | Cloud Security Engineer |
| **CAPA-04** | Deploy SOAR auto-revocation playbook when IdP flags `HIGH` risk impossible travel or unmanaged ASN replay. | Detection Automation | Phase 1 (Days 14–30) | SOC Analyst |
| **CAPA-05** | Require Terraform + Checkov/Trivy IaC security gates for all migration buckets and enforce Secrets Manager (zero `.env` files in S3). | Change Mgmt & Secrets | Phase 2 (Days 31–60) | DevSecOps Engineer |
| **CAPA-06** | Deliver targeted AiTM phishing simulation & secure migration training to Engineering team. | Human / Process | Phase 2 (Days 31–45) | CISO / HR |
