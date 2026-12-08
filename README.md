# Corporate Security & GRC Starter Pack

This repository contains practical corporate security documentation, risk management templates, and a vulnerability triage report built for a simulated 120-person SaaS/fintech company (**FinFlow Systems**).

I put this together to practice day-to-day corporate security tasks: writing clear internal policies, mapping risks to ISO 27001:2022 controls, and prioritizing real scan results instead of relying on raw CVSS scores.

## Repository Structure

* `policies/access-control-policy.md` - Internal policy covering RBAC, Least Privilege, MFA/SSO, Joiner-Mover-Leaver (JML) workflows, and quarterly access reviews.
* `risk-management/asset-inventory.md` - Register of core corporate assets (SaaS apps, endpoints, infrastructure) with owners and data classification.
* `risk-management/risk-register.md` - Information security risk register with Likelihood/Impact scoring, ISO 27001:2022 Annex A mappings, and mitigation plans.
* `vulnerability-management/vulnerability-triage-report.md` - Triage report based on real `nmap` and vulnerability scans run against my local home lab, separating false positives from actionable fixes.

## Related Technical Lab

The operational procedures referenced in the access policy (macOS ABM/MDM onboarding, Google Workspace offboarding, and phishing containment) are documented in my technical lab repo: [it-helpdesk-lab](https://github.com/Korbren/it-helpdesk-lab).
