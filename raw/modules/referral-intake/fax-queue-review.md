---
id: modules-referral-intake-fax-queue-review
title: Review the Fax Review Queue
module: referral-intake
audience: [intake]
type: how-to
estimated_minutes: 5
last_reviewed: 2026-12-15
---

# Review the Fax Review Queue

Inbound faxes are reviewed on the Fax Review Queue page. Open it from **Fax Center → Fax Review Queue**, or click **Fax Queue** on the Patient Intake board header (the **Fax Queue** tile on the board opens it too). It is not a kanban column. Every fax waits here for a person to review it; patients are not created from a fax until you approve it.

![Fax Review Queue page.](/assets/referral-intake/41-img1.png)

---

## When to use this page

- You have inbound faxes to review and turn into patients.
- You clicked **Fax Queue** from Referral Intake, or opened **Fax Review Queue** from Fax Center.

---

## Summary tiles

The top of the page shows Total Queue Items, Requires Manual Review, Approved, Auto-Created, SLA Breached, and Average Confidence.

---

## Columns

| Column | Meaning |
| --- | --- |
| **Received** | When the fax arrived, with the sender's fax number underneath. |
| **Patient Info** | What was extracted about the patient, when available. |
| **File Name** | The fax file. |
| **Document Type** | The fax's subject line, or "Fax Document" when there is none. |
| **Priority** | STAT, Emergent, Urgent, or Routine (a filter on this queue — the Add New Patient form uses Routine, Urgent, or Emergent, and does not include STAT). |
| **Status** | Pending, Processing, Ready for Review, Approved, Auto Created, Rejected, or Failed. |
| **Confidence** | How confident extraction was for this fax, as a percentage. |
| **SLA** | An SLA indicator for the row. A row past its target shows **Breached**. A "SLA Breached" summary also appears at the top of the queue. |
| **Actions** | **View** opens the fax. |

---

## Steps

1. Open the Fax Review Queue.
2. Use the search box, and the status, priority, and review filters, if you need to narrow the list. Search matches the patient name or the sender's fax number; turn on **Search all fax text** to also search the fax text, sender, and subject. Status values are Pending, Processing, Ready for Review, Approved, Auto Created, Rejected, and Failed.
3. Click **View** on a row to open the fax. The document is on one side; the extracted fields are on the other. **View** is unavailable while a fax is still Processing.
4. Edit anything that is wrong, then **Save Changes** if you are not ready to create the patient yet.
5. When the extraction is right, click **Approve & Create Patient**. That creates the patient and a referral in New Referrals, the same outcome as Create Patient on the manual form. If required fields are missing or invalid, a message lists them; fix them and click again. Any unsaved edits are saved first.
6. If the fax should not become a patient, click **Reject**. The fax is marked Rejected right away and you return to the queue.

You can also check **Send digital consent form via SMS upon approval** on the fax review screen when a phone number is available.

---

## Result

Approved faxes become patients. You will find the new card in the New Referrals column on the Patient Intake board. If an active patient with the same first name, last name, and date of birth already exists at your facility, the fax is attached to that patient instead of creating a duplicate. There is no Convert to Referral, Mark Duplicate, or Open Referral button on this page, and there is no separate "Create patient" chip after insurance is verified.

---

## Troubleshooting

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| **View** is greyed out | The fax is still Processing | Wait for it to reach Ready for Review, then click **Refresh**. |
| "Please fix the following fields" when you approve or save | A required field is missing or in the wrong format | Correct the listed fields, then try again. |
| Approve, Reject, and Save are missing and a notice says the fax was deleted | The fax was deleted on the Received Fax screen | The fax is read-only. If it was deleted by mistake, contact Medipyxis support. |
| "Showing the newest 100 matches; refine your search" | Your search matched many faxes | Add more of the name or number to narrow it. |
