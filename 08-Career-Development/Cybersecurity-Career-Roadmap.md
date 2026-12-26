# Cybersecurity Career Development Roadmap

**Document ID:** `SCT-CAR-001`  
**Scope:** Six Core Industry Roles Mapped to This Capstone + Personal Learning Priorities Roadmap

---

## 1. Role-by-Role Career Matrix

### 1.1 Cloud Security Engineer
- **Core Focus:** Designing and enforcing cloud IAM, network segmentation, encryption, CSPM guardrails, and automated compliance across AWS/Azure/GCP.
- **Required Technical Skills:** Cloud IAM & SCPs, VPC networking, KMS/encryption, Terraform/IaC security, container/Kubernetes hardening, CSPM automation.
- **Tools & Technologies:** AWS IAM/Config/GuardDuty/KMS, Azure Defender for Cloud, Terraform, Checkov, Trivy, Wiz/Prisma Cloud.
- **Certifications:**
  - *Beginner:* CompTIA Security+, AWS Certified Cloud Practitioner.
  - *Intermediate:* **AWS Certified Security – Specialty**, **Microsoft Certified: Azure Security Engineer Associate (AZ-500)**.
  - *Advanced:* CCSP (ISC2 Certified Cloud Security Professional), CISSP.
- **Practical Learning Activities:** Build multi-account AWS landing zones with Terraform SCPs; harden S3/IAM in lab sandboxes (flaws.cloud); remediate misconfigurations via AWS Config.
- **Entry-Level Preparation:** Master Linux, TCP/IP, DNS, and core cloud services (IAM, VPC, S3) before specializing in cloud security controls.

### 1.2 SOC Analyst (Tier 1 / Tier 2)
- **Core Focus:** Real-time alert triage, SIEM log correlation, threat hunting, phishing analysis, and initial incident escalation.
- **Required Technical Skills:** Log analysis (CloudTrail, IdP, Sysmon, Windows Event Logs, Zeek/PCAP), SIEM query languages, MITRE ATT&CK mapping, phishing header forensics.
- **Tools & Technologies:** Splunk, Microsoft Sentinel, Elastic Security, CrowdStrike/SentinelOne EDR, Wireshark, VirusTotal, SOAR platforms.
- **Certifications:**
  - *Beginner:* **CompTIA Security+**, Blue Team Level 1 (BTL1).
  - *Intermediate:* **CompTIA CySA+**, Splunk Core Certified User/Power User.
  - *Advanced:* GIAC Certified Incident Handler (**GCIH**), GCIA.
- **Practical Learning Activities:** Complete CyberDefenders / LetsDefend / TryHackMe SOC Level 1 & 2 labs; write Sigma/KQL detection rules for impossible travel and S3 bulk reads.
- **Entry-Level Preparation:** Practice reading HTTP, DNS, Auth, and CloudTrail JSON logs; learn common attack patterns (phishing, brute force, lateral movement).

### 1.3 Incident Response Analyst
- **Core Focus:** Leading end-to-end containment, eradication, recovery, threat actor scoping, and post-incident root cause reviews under P1 pressure.
- **Required Technical Skills:** Cloud & endpoint containment, adversary TTP reconstruction, volatile triage, root cause analysis, executive crisis communication.
- **Tools & Technologies:** Cloud CLI/IR playbooks, Velociraptor, EDR live response, SIEM/CloudTrail Lake, SOAR automation, Jira/TheHive.
- **Certifications:**
  - *Beginner:* **CompTIA Security+**.
  - *Intermediate:* **CompTIA CySA+**, **Certified Incident Handler (GCIH)**, **CEH** (understanding attacker TTPs).
  - *Advanced:* GIAC Cloud Forensics & Incident Response (GCFA/GCSA), **CISSP**.
- **Practical Learning Activities:** Run cloud IR tabletop exercises; simulate IAM credential leaks in personal test accounts and practice automated revocation scripts.
- **Entry-Level Preparation:** Gain 1–2 years in SOC or systems/cloud administration so you understand normal vs. abnormal system behavior before leading containment.

### 1.4 Digital Forensics Investigator (DFIR)
- **Core Focus:** Forensically sound acquisition, SHA-256 integrity preservation, memory/disk/cloud-log timeline reconstruction, and chain-of-custody documentation.
- **Required Technical Skills:** Order of volatility, filesystem internals (NTFS/ext4/APFS), memory forensics, artifact parsing (browser, registry, event logs), legal evidence standards.
- **Tools & Technologies:** Volatility 3, Plaso/`log2timeline`, Autopsy, FTK Imager, KAPE, Velociraptor, WinPmem, Athena for CloudTrail forensics.
- **Certifications:**
  - *Beginner:* **CompTIA Security+**.
  - *Intermediate:* **CompTIA CySA+**, CHFI (EC-Council), Magnet Certified Forensic Examiner.
  - *Advanced:* GCFE, GCFA, EnCE.
- **Practical Learning Activities:** Analyze public DFIR CTF disk/RAM images (Magnet Forensics / DFIR Madness); practice documenting full Chain-of-Custody logs with SHA-256 verification.
- **Entry-Level Preparation:** Build strong OS internals knowledge (Windows Registry, Linux `/proc` & systemd, timestamps MACB) and scripting skills in Python.

### 1.5 DevSecOps Engineer
- **Core Focus:** Embedding automated security gates (secrets, SAST, SCA, IaC, containers, DAST) into CI/CD pipelines and securing cloud-native deployments.
- **Required Technical Skills:** CI/CD pipelines (GitHub Actions/GitLab CI), Docker & Kubernetes security, OIDC federation, SAST/DAST/SCA tuning, Python/Bash/Go scripting.
- **Tools & Technologies:** GitHub Advanced Security, **Gitleaks**, **Semgrep**, **Dependabot**, **Trivy**, **OWASP ZAP**, Checkov, Cosign/Sigstore.
- **Certifications:**
  - *Beginner:* **CompTIA Security+**, AWS Certified Developer / SysOps.
  - *Intermediate:* Certified Kubernetes Security Specialist (CKS), **AWS Certified Security – Specialty**, **CEH** (app/API pentesting foundation).
  - *Advanced:* **CISSP**, GIAC Cloud Security Automation (GCSA).
- **Practical Learning Activities:** Build an open-source demo app with a full GitHub Actions pipeline running Gitleaks, Semgrep, Trivy, and ZAP; fix real OWASP Top 10 flaws in DVWA/Juice Shop.
- **Entry-Level Preparation:** Learn Git workflows, Docker, REST APIs, and basic YAML/Python before layering security automation on top.

### 1.6 Security Architect
- **Core Focus:** Translating business risk and compliance frameworks (NIST CSF 2.0, ISO 27001, CIS Controls) into enterprise-wide Zero Trust technical architectures.
- **Required Technical Skills:** Enterprise threat modeling (STRIDE), Zero Trust design, multi-account cloud governance, cryptography/PKI, AI/IoT risk architecture, executive communication.
- **Tools & Technologies:** Threat modeling tools, Terraform/Cloud Landing Zones, Enterprise IdP/PAM architectures, GRC platforms.
- **Certifications:**
  - *Beginner:* **CompTIA Security+** (baseline prerequisite).
  - *Intermediate:* **AWS Certified Security – Specialty**, **Azure Security Engineer Associate**, SABSA Foundation.
  - *Advanced:* **CISSP** (gold standard), CISM, ISSAP.
- **Practical Learning Activities:** Author end-to-end architecture blueprints, STRIDE threat models, and multi-framework control mappings (like this capstone!).
- **Entry-Level Preparation:** Security Architect is typically a mid-to-senior progression after hands-on experience in cloud engineering, networking, DevSecOps, or IR.

---

## 2. Certification Tier Summary

| Tier | Target Experience | Recommended Certifications |
| :--- | :--- | :--- |
| **Beginner / Foundational** | 0–2 years | **CompTIA Security+**, ISC2 CC, AWS Certified Cloud Practitioner |
| **Intermediate / Specialist** | 2–5 years | **CompTIA CySA+**, **AWS Certified Security – Specialty**, **Microsoft Azure Security Engineer Associate (AZ-500)**, **CEH**, **GCIH** |
| **Advanced / Leadership & Architecture** | 5+ years | **CISSP**, CISM, CCSP, GCFA, CKS |

---

## 3. Personal Next-Learning-Priorities Roadmap (12-Month Plan)

| Quarter | Focus Area | Concrete Learning Objectives & Hands-On Milestones | Target Credential / Output |
| :--- | :--- | :--- | :--- |
| **Q1 (Months 1–3)** | **Foundations, Networking & Cloud Identity** | Master IAM policies, VPC segmentation, TLS/PKI, and CloudTrail/IdP log analysis; complete home-lab SIEM setup (Elastic/Sentinel). | **CompTIA Security+** + GitHub Cloud Security Lab Repo |
| **Q2 (Months 4–6)** | **SOC, Incident Response & Forensics** | Build 10 detection rules (Sigma/KQL) for cloud account compromise & impossible travel; complete 3 DFIR memory/disk forensic challenges with SHA-256 Chain-of-Custody logs. | **CompTIA CySA+** (or **GCIH** prep) + DFIR Write-ups |
| **Q3 (Months 7–9)** | **Cloud Security & DevSecOps Automation** | Build Terraform Zero-Trust AWS/Azure templates with automated GitHub Actions gates (Gitleaks, Semgrep, Trivy, OWASP ZAP, OIDC). | **AWS Certified Security – Specialty** (or **AZ-500**) |
| **Q4 (Months 10–12)** | **AI/IoT Security & Governance Leadership** | Practice OWASP LLM prompt-injection testing, IoT mTLS segmentation, and NIST CSF 2.0 / ISO 27001 gap assessments; mentor peers or publish capstone portfolio. | Portfolio Ready for Cloud Security / SOC / DevSecOps Roles (Long-term track: **CISSP**) |
