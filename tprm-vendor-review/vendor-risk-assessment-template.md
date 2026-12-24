# Vendor Security & Privacy Assessment: NoteFlow AI

**Reviewer:** Stanislav Kochmarskyi  
**Review Date:** 2026-12-24  
**Business Owner:** Operations / Product Team  
**Scope:** Integration with Google Workspace (Calendar/Meet OAuth) for meeting recording and AI summarization.

---

## 1. Security Questionnaire & Evidence Review

| # | Domain | Assessment Question | Vendor Response / Evidence | Risk Rating | Notes |
|---|---|---|---|---|---|
| 1 | **Compliance** | Does the vendor hold a valid SOC 2 Type II or ISO 27001 certification? | SOC 2 Type II report provided (period ends Sept 2026). No ISO 27001 yet. | Low | Clean audit opinion; 0 exceptions noted in access control. |
| 2 | **IAM & Access** | Does the platform support SSO (SAML 2.0 / OIDC) and enforce MFA? | SSO available on Enterprise tier only; MFA (TOTP) supported on all tiers. | Medium | Must enforce MFA for all users; evaluate Enterprise upgrade if headcount > 25. |
| 3 | **Encryption** | How is customer data encrypted in transit and at rest? | TLS 1.3 in transit; AES-256 at rest (AWS RDS & S3). | Low | Standard cloud encryption controls verified in SOC 2 report. |
| 4 | **OAuth & Least Privilege** | What Google Workspace scopes does the app request? | Requests `calendar.readonly` and `userinfo.email` only. | Low | No Gmail or Drive write scopes required. |
| 5 | **AI & Data Usage** | Are customer transcripts or audio used to train vendor or third-party LLM models? | Contractually opt-out by default; uses zero-data-retention API endpoint. | Medium | Must verify this clause explicitly in the signed DPA/MSA. |
| 6 | **Sub-processors** | Does the vendor maintain an updated list of sub-processors? | Yes (AWS, OpenAI API, Stripe). 30-day advance notice for changes. | Low | Matches standard SaaS transparency practices. |
| 7 | **GDPR & Privacy** | Is a Data Processing Agreement (DPA) with SCCs available? | Standard DPA available upon request; EU data residency optional. | Medium | Select EU region (Frankfurt) during tenant provisioning. |
| 8 | **Data Retention** | Can admins configure automatic deletion of recordings/transcripts? | Default retention is 180 days; configurable down to 30 days. | Low | Set policy to 30-day retention for standard meetings. |
| 9 | **Incident Response** | What is the SLA for notifying customers of a security breach? | "Without undue delay" and within 48 hours of confirmation. | Low | Meets GDPR 72-hour reporting buffer requirements. |
| 10 | **Vulnerability Mgmt** | Does the vendor perform annual third-party penetration testing? | Annual pentest executive summary provided (no open Critical/High issues). | Low | Next scheduled test: Q2 2027. |

---

## 2. Residual Risk & Final Decision

**Decision:** **Approve with Conditions**

### Mandatory Conditions Before Production Rollout:
1. **Contractual AI Opt-Out:** Confirm the MSA/DPA explicitly prohibits using company audio/transcripts for AI model training.
2. **EU Data Residency:** Provision the workspace tenant in the EU region (Frankfurt) to simplify GDPR compliance.
3. **MFA Enforcement & Least Privilege:** Mandate TOTP MFA for all pilot users and restrict OAuth scopes to read-only Calendar access.
4. **Data Retention Rule:** Configure automatic deletion of raw audio/transcripts after **30 days**.
5. **Re-assessment Trigger:** Re-review access controls and SSO requirement if usage expands beyond 25 seats or annually (Dec 2027).
