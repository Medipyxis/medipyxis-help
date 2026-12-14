---
id: qr-biller
title: Biller cheat sheet
module: getting-started
audience: [billing]
roles: [biller]
type: reference
estimated_minutes: 2
last_reviewed: 2026-12-14
app_route: /facility/{facility_uuid}/billing/work-queue
tags: [quick-reference, billing, claims, era]
---

# Biller cheat sheet

Your daily loop: work the Work Queue → submit → post ERAs → work denials. Medipyxis does the coding prep; you're the safety net.

---

## Claim Status glossary

Open Billing → Work Queue. Each row has a Claim Status column; click it to open the dropdown, which the biller sets. It uses these values:

| Status | Meaning |
| --- | --- |
| Needs Coding / Eligibility Needed | Not ready to submit yet |
| Ready | Reviewed and ready to submit |
| In Progress / Hold / Flag Clinical | Working it / paused / sent back to the clinician |
| Billed | Submitted to the payer |
| Paid / Partial Pay | Payment posted (fully / partially) |
| Denied | Payer denied; work it in Denial Management |
| Appealed / Corrected | Appeal filed / claim corrected and resubmitted |
| Patient Responsibility / Write-Off / Void | Closed outcomes |

---

## Auto-coding sources of truth

| Code type | Comes from |
| --- | --- |
| ICD-10 | Wound Assessment + Comorbidities & Risk Factors, reviewed in Billing & Documentation |
| CPT/HCPCS | Procedures & Supplies + graft UIN applied |
| Modifiers | Suggested, not added automatically: the visit offers a one-click Apply for 25 (E/M with a debridement the same day) and XS (compression wrap with a debridement at a distinct site). A missing KX from the 5th skin-substitute application is flagged |
| Place of service | Facility default, overridden by visit location |
| Units | Graft product line: the Total Units Used the clinician records in Procedures & Supplies |

---

## Daily targets

- Work Queue "Ready" preset cleared within 72 hours of visit signature.
- Zero clearinghouse rejections > 7 days old.
- Every unmatched ERA reconciled within 24 hours (matched ERAs auto-post).
- Every denial triaged within 48 hours.

---

## Speed tips

| Task | Shortcut |
| --- | --- |
| Jump to a page | ⌘K / Ctrl+K |
| Save coding changes | Coding Review drawer → ⌘S / Ctrl+S |
| Save and open the next claim | Coding Review drawer → ⌘↵ / Ctrl+Enter |

---

## Denial reason playbook

| CARC / RARC | Likely root cause | Fix |
| --- | --- | --- |
| CO-50 (not medically necessary) | Missing LCD element | Add an addendum to the visit note that resolves the LCD item |
| CO-197 (precert missing) | No auth on file | Obtain retro-auth; if denied, appeal with clinical docs |
| CO-16 (missing information) | Modifier or ID missing | Correct on the claim form and resubmit |
| CO-29 (past timely filing) | Late submission | Check root cause; appeal only if system error |
| PR-45 (charge exceeds allowed) | Charge out of date | Update the facility Charge Master |

---

## Denial evidence

Each claim and denial keeps a full activity trail. When appealing, reference the claim number, DOS, and denial CARC — see Denial Management.
