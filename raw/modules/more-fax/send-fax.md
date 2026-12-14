---
id: more-fax-send-fax
title: Compose and send an outbound fax
module: more-fax
audience: [intake, admin]
roles: [referral_coordinator, clinician, admin]
type: how-to
estimated_minutes: 4
last_reviewed: 2026-12-14
app_route: /facility/{facility_uuid}/fax-logs
tags: [fax, outbound, send, delivery]
---

# Compose and send an outbound fax

Send a fax directly from Medipyxis and track its delivery status from the Outgoing Fax Logs.

---

## Before you start

- You have the recipient's fax number.
- The document you want to fax is either stored in Medipyxis (on a patient's chart) or available as a file on your device (PDF, JPG, PNG, DOC, or DOCX).

---

## Steps

- Open the Fax Center. Click Fax Center in the sidebar, then open Outgoing Fax Logs.
- Click New Fax (top-right).
- Enter the recipient fax number in the To field. Type or paste the 10-digit US number, or pick a suggestion from the list (practices, vendors, and numbers your facility has faxed before). To send the same fax to more than one number, click Add another recipient (up to 10). Each recipient gets their own fax and cover page.
- Add the document. - From your device: Under Attach Files, click to upload or drag and drop files. Accepted types are PDF, JPG, PNG, DOC, and DOCX, up to 25 MB each and 50 MB per fax. - From Medipyxis: In Patient, search by name or MRN and select the patient. Under Include other documents from the patient's chart, tick each document you want to send. Progress notes appear as Progress note; other chart files appear as Document. - A fax can include up to 10 documents. When there is more than one, they are sent in one fax in this order: uploaded files, then chart documents as listed.
- Add notes (optional). Text in Notes (up to 500 characters) prints on the fax cover page. The cover page is added automatically and uses your facility's Fax Settings. The From number is your clinic's fax number and is filled in for you.
- Click Send Now. Medipyxis submits the fax and confirms with "Fax submitted. Delivery shows in Fax Logs." If a number could not be sent, it stays listed in the form with the reason.

---

## Result

The fax appears in Outgoing Fax Logs with sending status. The fax service updates the status as it progresses:

| Status | Meaning |
| --- | --- |
| pending / sending | Queued or in transmission. |
| sent / delivered | Transmitted and confirmed by the fax service. |
| failed | Delivery failed after retry attempts; the log shows the failure reason. |
| cancelled | You cancelled the fax before it sent. |

---

## Track delivery

- Open Outgoing Fax Logs and locate your fax row. You can search by patient name or file name and filter by status and date.
- Click the row to see its Audit History: each action on the fax, with its timestamp and who performed it. For a failed fax, hover over the status to see the error.
- If status is Failed: Click Retry to resend (up to 3 retries). To send to a corrected number, start a New Fax. While a fax is still pending, you can Cancel it.

Verify the recipient fax number before sending. Misdirected faxes containing patient information are a HIPAA breach. Double-check the number against the practice record in the CRM or the referral's Practice & PCP section.

---

## Troubleshooting

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| Fax status stuck on Pending for > 30 minutes | Carrier delay or recipient machine busy | Wait 10 more minutes. Retry is available only after a fax fails; while it is pending you can Cancel it and send it again with New Fax |
| File is not added | File is over 25 MB, would take the fax over 50 MB, the fax already has 10 documents, or the file type is not PDF, JPG, PNG, DOC, or DOCX | Compress, split, or convert the file before attaching it |
| "Attach a file or pick a document from the chart before sending." | No document selected | Attach a file or tick a chart document, then click Send Now |

---

## Fax a signed progress note

You can fax a signed progress note in two ways.

From the patient chart. Open the patient's Progress Notes and use Send to Fax. Enter the fax number, optionally tick other documents from the chart and add notes, then click Send Fax. Medipyxis sends the Clinical Progress Note (without the billing sections), plus any addenda, not the stored billing copy. If the clinical copy can't be built for a note, Medipyxis tells you and asks before sending the stored signed note instead, which may include billing codes.

From Fax Center. Open Outgoing Fax Logs, click New Fax, pick the Patient, then choose chart documents. Progress notes appear as Progress note.
