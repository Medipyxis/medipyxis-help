---
id: more-fax-file-to-chart
title: File a received fax to a patient chart
module: more-fax
audience: [intake, clinician]
roles: [referral_coordinator, clinician, admin]
type: how-to
estimated_minutes: 3
last_reviewed: 2026-12-14
app_route: /facility/{facility_uuid}/received-fax
tags: [fax, patient chart, triage, HIPAA]
---

# File a received fax to a patient chart

Every fax that lands in Medipyxis stays in Received Fax Logs until you triage it. This how-to covers filing a fax to a specific patient's chart so it is marked as filed in Received Fax Logs and starts appearing on the chart's Documents.

---

## Before you start

- You know which patient the fax belongs to (patient name and DOB are enough).
- The patient already exists in Medipyxis. If not, create the patient in Patient Management or Referral Intake first — the fax cannot be filed to a chart that doesn't exist.

---

## Steps

- Open Received Fax Logs. Click Fax Center in the sidebar, then open Received Fax Logs.
- Click the fax row (or its Triage & Assign icon). The Triage Fax panel opens on the right with the sender, fax number, received timestamp, and page count. Click View PDF to see the fax.
- Search the patient. Under 1. Select Patient, type the patient's name, DOB, or MRN in the search field and select the matching row. The panel confirms the selected patient with name, DOB, and MRN.
- Rename the file (optional). By default the fax is filed with its original file name. Enter a custom name in File Name (Optional) if you want a friendlier label on the chart (for example, Wound culture result 2026-08-15).
- Add triage notes (optional). Notes in Notes (Optional) are saved with the fax and shown on its row in Received Fax Logs.
- Click File to Chart. The document lands on the patient's Documents as a Received Fax and the panel confirms the filing. Click Done to close the panel.

If the fax already has an assigned patient, you can also click File to chart directly on its row and confirm.

---

## Result

- The fax appears on the patient's Documents, with the file name you chose and the type Received Fax.
- In Received Fax Logs the fax status changes to Completed, and the row shows the patient's name and Routed to: Chart. Filter by Completed to find it again.
- The audit log records who filed the fax and when.

You can only file a fax to patients in the facility you are working in, so you won't accidentally attach a fax to a chart in another practice.

---

## Re-file the same fax

Filing the exact same fax to the same patient a second time is safe:

- The chart is not duplicated. The system recognizes that the fax is already filed to that patient.
- The queue re-attempts the routing step if it failed the first time. Use this to recover a fax that filed to the chart but stayed pending in the queue (see troubleshooting).

A fax already filed to one patient's chart cannot be filed to a different patient.

---

## Also attach to an order

If the fax is a result, you can attach it to one of the patient's orders (lab, DME, imaging, home health, or specialist referral) in addition to filing it to the chart:

- After you select the patient, the triage panel loads the patient's open orders under Attach to an Order.
- Pick the matching order.
- Click Attach to Order. The fax appears on that order in Orders & DME.

Both actions can be done from the same triage session — file to chart first, then attach to the order, without reopening the fax.

---

## Troubleshooting

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| "Document filed to the patient chart, but this fax could not be marked as routed" | The fax was filed to the chart, but the queue did not update | Close the panel, open the fax again, and click File to Chart again — filing again retries the queue update |
| "You do not have access to this fax's facility." | Fax belongs to another facility in your organization | Switch to that facility with Switch Facility, then reopen the fax |
| Patient search returns no results | Patient not created yet, or you are looking in the wrong facility | Create the patient in Patient Management or Referral Intake first |
| No PDF preview shown | The fax file did not finish uploading from the fax vendor | Wait 30 seconds and reload. If it persists, contact support with the fax ID |
| Filed fax not visible on chart | The chart has not refreshed | Reload the patient's Documents page in your browser |

---

## Related

- More (Fax) overview — the Fax Center sections, including Received Fax Logs and its archive actions.
- Referral intake — inbound faxes that create a new referral instead of filing to an existing chart.
