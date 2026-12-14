---
id: more-fax-overview
title: More (Fax) overview
module: more-fax
audience: [intake, admin]
roles: [referral_coordinator, clinician, admin]
type: how-to
estimated_minutes: 4
last_reviewed: 2026-12-14
app_route: /facility/{facility_uuid}/fax-logs
tags: [fax, outbound, inbound, review-queue]
---

# More (Fax) overview

The Fax Center is the dedicated interface for managing outbound and inbound fax activity — a complement to the automated fax ingestion that flows through Referral Intake. Open it from Fax Center in the sidebar. Sending and filing faxes is available to admins, clinicians, clinical managers, medical directors, billers, and referral coordinators.

![Fax Review Queue — incoming faxes awaiting review or routing.](/assets/more-fax/15-fax-review-queue.jpg)

*Fax Review Queue — incoming faxes awaiting review or routing.*

---

## Four sections

| Section | Purpose |
| --- | --- |
| Outgoing Fax Logs | Send faxes (New Fax) and see the history of outbound faxes sent by your facility — status, patient, receiving fax number, file name, document type, sent and created dates, and who sent it. |
| Received Fax Logs | The inbox for all inbound faxes — received date, sender, file name, page count, status, and the assigned patient. From here you triage a fax, file it to a patient chart, attach it to an order, archive it, or delete it. |
| Fax Review Queue | Incoming faxes processed with OCR. Each item shows the extracted patient information, document type, priority, confidence, and SLA, for a staff member to review and approve or reject. |
| Fax Settings | Customize your fax cover page, upload a logo, and configure sender information. |

---

## Using the Fax Review Queue

For each queued fax:

- Click the row to open the fax.
- Review the content. The page shows the original fax document alongside the patient information extracted from it. Correct any fields that need it and click Save Changes.
- Take action: - Approve & Create Patient — creates the patient from the reviewed information. - Reject — marks the fax as rejected.

To file a fax to an existing patient's chart instead, use Received Fax Logs. See File a received fax to a patient chart.

The Fax Review Queue is also linked from Referral Intake. See Fax Queue Review for the full workflow.

---

## Searching logs

Outgoing Fax Logs supports searching by patient name or file name, filtering by status and by date (today, this week, this month), and exporting to CSV. Received Fax Logs supports searching by sender, patient name, or MRN, and filtering by status. Outbound fax statuses include draft, pending, sending, sent, delivered, failed, and cancelled. Failed faxes can be retried (up to 3 attempts), pending faxes can be cancelled, and each fax has an audit log.
