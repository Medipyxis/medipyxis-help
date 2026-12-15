---
id: admin-security-and-compliance
title: Security settings and HIPAA compliance
module: admin
audience: [admin]
roles: [admin, superadmin]
type: concept
estimated_minutes: 6
last_reviewed: 2026-12-14
app_route: /facility/{facility_uuid}/hr
tags: [HIPAA, security, audit-log, session, BAA, compliance]
---

# Security settings and HIPAA compliance

Medipyxis is built to the HIPAA Security Rule. This page explains how session controls, audit logging, access control, and Business Associate Agreements (BAAs) work.

---

## Automatic logoff (session timeout)

HIPAA requires covered entities to implement automatic logoff for electronic PHI systems. Medipyxis enforces automatic logoff at the platform level: after 30 minutes of inactivity for clinical roles (including clinicians, nurses, front desk, and billers), the session ends and the user must sign in again. A warning appears one minute before the sign-out; any activity in Medipyxis resets the timer. This behavior is enforced by the platform and is not a per-user setting.

The HIPAA Security Rule (45 CFR §164.312(a)(2)(iii)) requires automatic logoff procedures. Medipyxis's platform-enforced idle logoff satisfies this requirement. If your organization needs a specific timeout value or additional session controls, raise it with your Medipyxis implementation contact.

---

## Authentication

User authentication is managed centrally by Medipyxis. If your organization requires multi-factor authentication (MFA) or single sign-on (SSO), coordinate the setup with your Medipyxis implementation contact — these are configured at the account level rather than through a self-service toggle in the app.

---

## Audit logs

User activity in Medipyxis is recorded to an activity log for accountability and HIPAA audit purposes.

To access activity logs:

1. Navigate to HR & Compliance and open Activity Logs.
2. Filter the log by user, time period (Today, This Week, Last 7 Days, Last 30 Days, or All Time), and action type (for example Login, Role Change, User Edit, or Policy Acknowledgment). You can also search the log.
3. Each entry records when it happened, who did it, the action, and a description. Many entries record that a person opened a page (for example, Accessed Patients), not the specific change they made there.

HIPAA requires an audit trail for access to PHI (45 CFR §164.312(b)). The Activity Logs page shows HR and account activity such as sign-ins, role changes, and user edits, plus the pages each person opened. It does not list field-by-field changes to patient records. For questions about a specific change, contact Medipyxis support. Log data is covered as protected health information under your BAA with Medipyxis, and is retained per HIPAA record-retention requirements.

---

## Business Associate Agreements (BAAs)

Medipyxis operates as a Business Associate (BA) under HIPAA. A BAA between your organization and Medipyxis is required before processing any real patient data.

- Your BAA is executed during the contracting phase with Medipyxis.
- If you onboard a new facility under an existing organization, confirm with your Medipyxis account manager whether the existing BAA covers the new facility or whether an addendum is needed.

---

## PHI in support contexts

If you open a support ticket or share a screen with Medipyxis support, avoid exposing PHI. Use placeholder patient names (Jane Doe, John Smith) in screenshots and support communications, and share record identifiers rather than patient details where possible.

---

## Access control

Role-based access is configured per organization in Administrator → Organization Role Config (see Configure organization roles and permissions). Assign each user the least-privileged role that lets them do their job.

---

## Security summary

| Control | How it works |
| --- | --- |
| Automatic logoff | Platform-enforced idle timeout (30 min for clinical roles, with a one-minute warning) |
| Authentication (MFA/SSO) | Configured at the account level with your Medipyxis contact |
| Activity logs | HR & Compliance → Activity Logs; retained per HIPAA |
| BAA | Executed at contracting with Medipyxis |
| Role-based access | Administrator → Organization Role Config |
