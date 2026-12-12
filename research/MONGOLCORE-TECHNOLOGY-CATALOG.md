# MONGOLCORE — Technology Research Catalog

15 service categories · public upstream references · December 2026

This is a curated research shortlist, not a list of completed MONGOLCORE products. No upstream software is represented as our own. All candidates require version-specific license, security, compatibility and functional testing before commercial use.

| # | Service category | Upstream candidates | Demonstration / acceptance criterion |
|---|---|---|---|
| 01 | Web & E-commerce | [Next.js](https://github.com/vercel/next.js), [Medusa](https://github.com/medusajs/medusa) | Responsive storefront, catalog, cart, admin and sandbox checkout |
| 02 | Mobile Apps | [Flutter](https://github.com/flutter/flutter) | Android/iOS demo with API, login and network-error handling; test on real devices |
| 03 | Business Systems & Automation | [ERPNext](https://github.com/frappe/erpnext), [Activepieces](https://github.com/activepieces/activepieces) | CRM workflow, roles, approvals and automated task with audit trail |
| 04 | AI Solutions | [LiteLLM](https://github.com/BerriAI/litellm) | Multi-provider chat, usage limits, error fallback and data isolation |
| 05 | Premium Interactive & 3D | [React Three Fiber](https://github.com/pmndrs/react-three-fiber) | Responsive interactive 3D scene with accessible static fallback |
| 06 | Domains, Hosting & Cloud | [Coolify](https://github.com/coollabsio/coolify) | Isolated staging deployment, HTTPS, backup and rollback; domain registrar integration separate |
| 07 | MONGOLCORE PAY | [Kill Bill](https://github.com/killbill/killbill) | Sandbox invoice, payment status, signed webhook and reconciliation; licensed provider integration required |
| 08 | Messaging & Notifications | [Novu](https://github.com/novuhq/novu) | Email/SMS notification workflow, delivery status and retries; provider accounts required |
| 09 | Digital Marketing & Media | [Mautic](https://github.com/mautic/mautic), [Matomo](https://github.com/matomo-org/matomo) | Consent-aware campaign and analytics dashboard using synthetic data |
| 10 | Security & Reliability | [Gitleaks](https://github.com/gitleaks/gitleaks), [Uptime Kuma](https://github.com/louislam/uptime-kuma) | Secret scanning, monitoring, alerting, documented restore and incident exercise |
| 11 | Technology Consulting | [Backstage](https://github.com/backstage/backstage), [ADR examples](https://github.com/backstage/backstage/tree/master/docs/architecture-decisions) | Sample architecture assessment, decision record, scope and handover checklist; consulting is a human service |
| 12 | Customer Portal & Support | [Chatwoot](https://github.com/chatwoot/chatwoot), [Appsmith](https://github.com/appsmithorg/appsmith) | Authenticated client dashboard, support request, status and access isolation |
| 13 | International Marketing Campaigns | [Mautic](https://github.com/mautic/mautic), [Matomo](https://github.com/matomo-org/matomo) | Multilingual campaign, attribution and reporting; ad accounts, approval and budget separate |
| 14 | Professional Creative Studio | [Penpot](https://github.com/penpot/penpot), [FFmpeg](https://github.com/FFmpeg/FFmpeg) | Design prototype, export workflow, sample video and verified asset rights |
| 15 | MONGOLCORE AUTH | [Keycloak](https://github.com/keycloak/keycloak) | Login, OIDC, MFA, roles, session revocation and tenant isolation; SMS OTP provider separate |

## Readiness gates

Every category starts at **R0 — shortlisted**. No local installation or validation is asserted by this catalog.

- R0 — upstream reference identified.
- R1 — review exact release, license and third-party obligations, support, vulnerabilities and system requirements.
- R2 — install isolated local or staging environment with synthetic data; record reproducible setup.
- R3 — demonstrate core flows and negative cases; record screenshots and test evidence.
- R4 — audit authentication, authorization, dependency security, backups, rollback, privacy and operational costs.
- R5 — package reusable deployment, configuration, documentation, scope and commercial terms. Ready for a scoped customer pilot only after approval.

## Reusable delivery checklist

For each category, retain a version-pinned setup guide, environment template without secrets, sample dataset, demo script, acceptance tests, license notices, configuration guide, maintenance plan and handover checklist. Keep proprietary code and client data in authorized private repositories. Do not install on production infrastructure before staging validation.

Payment, identity and communications need additional provider agreements and applicable compliance review. Never treat billing software as a licensed payment processor or a successful sandbox as production payment approval.

[Return to profile](../README.md)
