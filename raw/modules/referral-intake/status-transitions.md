---
id: modules-referral-intake-status-transitions
title: Referral status transitions (reference)
module: referral-intake
audience: [intake, admin]
type: reference
estimated_minutes: 2
last_reviewed: 2026-12-15
---

# Referral status transitions (reference)

Use this as a map of the six referral columns on the Patient Intake board. Creating a patient (from Add New Referral or from the Fax Review Queue) always places the referral in New Referrals. You move cards between columns by dragging them on the board. The board does not block any move; the diagram shows the usual path.

---

## The six columns

- New Referrals ↓ Info Needed ←→ Financial
- ↓ ↓ Ready for Assignment ↓ Assigned (card stays on the board; schedule from the card or from Fleet Calendar)
- ↓ Any column can be dragged to Non-Admit

---

## What each move means

| From → To | How | What it means |
| --- | --- | --- |
| — → New Referrals | Click **Create Patient** on the Add New Patient form, or **Approve & Create Patient** on a fax | The patient record is created (Active) and the referral starts on the board. |
| New Referrals → Info Needed or Financial | Drag the card | The team is still collecting information, or is working insurance. Moving a card to Info Needed notifies BD reps that the referral needs verification. |
| Financial or Info Needed → Ready for Assignment | Drag the card | The referral is ready for a clinician to be assigned. BD reps are notified. |
| Ready for Assignment → Assigned | Click **Assign** on the card, or drag the card into Assigned | The **Assign Provider** window opens. Pick a provider and click **Assign Provider**; the provider is notified. If you close the window without choosing a provider, the card goes back to its previous column. This does not create the patient and does not remove the card from Referral Intake. |
| Assigned → Ready for Assignment | Drag the card | The clinician is unassigned. |
| Assigned → scheduled | Click **Schedule** on the card | Books the first appointment. The card stays in Assigned and the button shows **Scheduled**. |
| Any column → Non-Admit | Drag the card | The referral will not be admitted. No reason is asked for. |

The Fax Review Queue is a separate page, not a column or a status on this board. There is no separate intake coordinator role — the intake-oriented role in Medipyxis is Referral Coordinator.
