# Corporate Security & GRC Starter Pack

This repository contains practical corporate security documentation, risk management templates, and a vulnerability triage report built for a simulated 120-person SaaS/fintech company (**FinFlow Systems**).

I put this together to practice day-to-day corporate security tasks: writing clear internal policies, mapping risks to ISO 27001:2022 controls, and prioritizing real scan results instead of relying on raw CVSS scores.

## Repository Structure

- `policies/access-control-policy.md` - Internal policy covering RBAC, Least Privilege, MFA/SSO, Joiner-Mover-Leaver (JML) workflows, and quarterly access reviews.
- `risk-management/asset-inventory.md` - Register of core corporate assets (SaaS apps, endpoints, infrastructure) with owners and data classification.
- `risk-management/risk-register.md` - Information security risk register with Likelihood/Impact scoring, ISO 27001:2022 Annex A mappings, and mitigation plans.
- `vulnerability-management/vulnerability-triage-report.md` - Triage report based on real `nmap` and vulnerability scans run against my local home lab, separating false positives from actionable fixes.
- `tprm-vendor-review/vendor-risk-assessment-template.md` - Vendor security and privacy assessment for a simulated SaaS **AI Meeting Assistant** (NoteFlow AI), aligned with ISO 27001:2022 (A.5.19–5.22), SOC 2 (CC9.2), GDPR, and EU AI Act / ISO/IEC 42001 basics. Includes a 10-domain security questionnaire, risk ratings, and a conditional approval decision.
- `audit-readiness/soc2-iso27001-evidence-tracker.md` - Simulated SOC 2 / ISO 27001:2022 audit evidence tracker mapping core controls to verifiable artifacts across Google Workspace, macOS (MDM), and Linux/Docker infrastructure.

## Related Technical Lab

The operational procedures referenced in the access policy (macOS ABM/MDM onboarding, Google Workspace offboarding, and phishing containment) are documented in my technical lab repo: [it-helpdesk-lab](https://github.com/Korbren/it-helpdesk-lab).
