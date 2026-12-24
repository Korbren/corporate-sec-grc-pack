# SOC 2 & ISO 27001:2022 Audit Evidence Tracker

Simulated audit readiness tracker for **FinFlow Systems**, mapping core security controls to concrete, verifiable evidence artifacts across Google Workspace, macOS (MDM), and Linux/Docker infrastructure.

| Control ID (ISO 27001 / SOC 2) | Control Area | Requirement Summary | Required Evidence Artifact | Collection Source | Frequency | Owner | Status |
|---|---|---|---|---|---|---|---|
| **A.5.15 / CC6.1** | Access Control | Access to systems follows RBAC and Least Privilege. | Export of active users, roles, and group memberships | Google Workspace Admin Console / GitHub | Quarterly | IT Ops / SecOps | Collected |
| **A.5.18 / CC6.2** | Access Reviews | Periodic review and revocation of unnecessary privileges. | Signed quarterly access review spreadsheet + revocation tickets | Jira / Google Sheets | Quarterly | Security & Dept Leads | Collected |
| **A.8.5 / CC6.1** | MFA Enforcement | Multi-factor authentication is enforced for all corporate accounts. | Screenshot of 2-Step Verification enforcement policy (`100%` enrolled) | Google Workspace Security Center | Monthly | IT Ops | Collected |
| **A.5.11 / CC6.3** | Employee Offboarding | Access revoked within SLA (e.g., < 4 hours) upon termination. | Completed offboarding checklists + deprovisioning timestamps | Ticketing System / MDM | Per Event | HR & IT Ops | Pending Sample |
| **A.8.1 / CC6.7** | Endpoint Encryption | Full-disk encryption enabled on all corporate laptops. | MDM compliance report showing FileVault / BitLocker active | macOS ABM/MDM Dashboard | Monthly | IT Ops | Collected |
| **A.8.8 / CC7.1** | Vulnerability Mgmt | Regular vulnerability scanning and prioritized remediation. | Nmap / OpenVAS scan summaries + remediation tracking report | `vulnerability-management/` | Monthly | SecOps | Collected |
| **A.8.15 / CC7.2** | Logging & Monitoring | Security events are logged and reviewed for anomalies. | Wazuh SIEM alert triage logs + SSH brute-force investigation notes | Wazuh SIEM Dashboard (`it-helpdesk-lab`) | Continuous | SecOps / SOC | Collected |
| **A.5.19 / CC9.2** | Vendor Risk (TPRM) | Third-party SaaS/AI vendors assessed prior to onboarding. | Completed vendor security questionnaire + approval decision | `tprm-vendor-review/` | Annual / Pre-onboarding | GRC / Legal | Collected |

---

## Audit Readiness Notes
- **Evidence Naming Convention:** `YYYY-MM_ControlID_ArtifactName` (e.g., `2026-12_CC6.1_GWS-MFA-Policy.png`).
- **Retention:** Audit evidence is stored in a read-only, access-restricted Drive/vault folder for a minimum of **13 months** to cover the full SOC 2 Type II observation window.
