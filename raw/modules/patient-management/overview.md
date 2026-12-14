---
id: patient-management-overview
title: Patient Management — overview
module: patient-management
audience: [clinician, intake, admin]
roles: [clinician, medical_director, referral_coordinator, admin]
type: concept
estimated_minutes: 3
last_reviewed: 2026-12-14
app_route: /facility/{facility_uuid}/all-patients
tags: [patients, records]
---

# Patient Management — overview

Patient Management is your working roster for patients at the current facility. A patient appears here (and on All Patients) as soon as you click Create Patient or Approve & Create Patient in Referral Intake — not only after the referral reaches Assigned.

Walkthrough: creating a patient and documenting a wound encounter end to end.

---

## Two routes

- Patient Management — the working list a clinician uses daily, opened from the Patient Management sidebar item.
- All Patients — the full directory, opened from the All Patients sidebar item.

---

## List columns and status

On All Patients you can filter status to Active, On Hold, Discharged, Deceased, or Archived. New patients from Referral Intake are created as Active.

| Column | Notes |
| --- | --- |
| Name / DOB | Click to open the chart. |
| MRN | Assigned when the patient is created. The success message after Create Patient includes this number when it is available. |
| Status | Active · On Hold · Discharged · Deceased · Archived. |

---

## Patient chart

Clicking a patient opens the chart. Use the chart for clinical work after intake; use Referral Intake to add the patient and to move the referral through the board.

### Documents on the chart

Open Documents from the patient's chart to upload, view, download, or send a document by fax or email.

A chart document cannot be archived. To remove one, click Delete document (trash icon) on the document and confirm. This removes the document and its file from the chart, and it cannot be undone from the app, so check that you have the right file first.

---

## Archive, don't delete

You cannot delete a patient. Use Archive on the patient's row in All Patients to retire a record. Archived patients are preserved for audit and billing reconciliation. You can restore an archived patient back to Active: filter All Patients to Archived and click Restore.
