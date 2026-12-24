# Azure Security Labs — XtremeLabs (Sanitized)

Maintained by **Shubham Shukla** — Senior Cybersecurity, Cloud Security & AI Trainer  
Credentials: **MCT | CEH v13 | AZ-305 | AZ-104 | AZ-900 | AI-900 | AI-103**

Enterprise-grade, sanitized reference documentation built from hands-on Microsoft Azure exercises on **XtremeLabs** (`labs.xtremelabs.io`). Designed for security architects, SOC leads, L&D reviewers, and technical cohorts to inspect methodology—not just raw lab clicks.

---

## Lab Catalog & Architecture Matrix

| Lab ID | Module | Security Focus | Primary Artifacts | Framework Alignment |
| :--- | :--- | :--- | :--- | :--- |
| `lab-01` | Entra ID Hardening | Conditional Access, PIM, RBAC hygiene, token posture | `README.md`, policy checklist, verification notes | Zero Trust, NIST 800-53 (AC/IA) |
| `lab-02` | Sentinel SOC Detection | Log ingestion, analytics rules, alert triage, incident flow | `README.md`, KQL hunting notes, runbook | MITRE ATT&CK, NIST CSF |
| `lab-03` | Defender for Cloud | Secure score remediation, CSPM posture, governance | `README.md`, drift controls, sign-off table | CIS Azure, ISO/IEC 27001 |
| `lab-04` | Network & Perimeter | NSG/Azure Firewall segmentation, private endpoints | `README.md`, topology notes, validation checks | Zero Trust, AZ-305 / AZ-104 |

---

## Repository Structure

```text
azure-security-labs-xtremelabs/
├── README.md
├── docs/
│   ├── sanitization-policy.md
│   └── lab-review-rubric.md
└── labs/
    ├── lab-01-entra-id-hardening/
    ├── lab-02-sentinel-soc-detection/
    ├── lab-03-defender-for-cloud-posture/
    └── lab-04-network-perimeter-hardening/
