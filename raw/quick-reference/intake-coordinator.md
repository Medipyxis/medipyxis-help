---
id: qr-intake-coordinator
title: Intake coordinator cheat sheet
module: getting-started
audience: [intake]
roles: [referral_coordinator]
type: reference
estimated_minutes: 2
last_reviewed: 2026-12-14
app_route: /facility/{facility_uuid}/referrals
tags: [quick-reference, intake, fax, ocr]
---

# Intake coordinator cheat sheet

Your daily loop: add or approve new patients, finish missing information on the Patient Intake board, then assign a clinician and schedule the first visit from Fleet Calendar.

---

## Two ways to add a patient

| If the referral arrived… | Do this |
| --- | --- |
| By phone, email, or paper | Open Referral Intake → Add New Referral → complete the Add New Patient form → Create Patient. Only First Name, Last Name, and Date of Birth are required. |
| By fax | Open Fax Review Queue (Fax Center in the sidebar, or the Fax Queue button on the board) → open the row → Approve & Create Patient. Or Save Changes / Reject as needed. |

Either way, the new card appears in the New Referrals column. The patient record already exists at that point.

---

## Work the board

- Drag cards through Info Needed, Financial, Ready for Assignment, and Assigned as the work proceeds. Use Assign on the card to pick a clinician.
- Schedule the first visit from Fleet Calendar (also a button on the board header).
- If the patient will not be admitted, drag the card to Non-Admit.
- Press ⌘K (Windows: Ctrl+K) and type to jump to Referral Intake or Fax Review Queue.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Create Patient does not complete | First Name, Last Name, or Date of Birth is missing | Fill those three fields. |
| A phone number is rejected | Format is not (xxx) xxx-xxxx | Correct the format, or leave the field blank. |
| You cannot see Referral Intake | The role does not have the Referral Intake feature | Ask an administrator to review Organization Role Config. The intake-oriented role is Referral Coordinator. |
