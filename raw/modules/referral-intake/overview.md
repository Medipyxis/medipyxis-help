---
id: modules-referral-intake-overview
title: Referral Intake — overview
module: referral-intake
audience: [intake, admin]
type: concept
estimated_minutes: 4
last_reviewed: 2026-12-15
---

# Referral Intake — overview

Referral Intake is where every patient starts. Open it from the **Referral Intake** item in the sidebar. The page heading is **Patient Intake**, with the line "Manage incoming patient referrals through the intake workflow."

From the header you can open the **Fax Queue** (it goes to the Fax Review Queue — it is a button, not a kanban column), **Fleet Calendar**, or **Add New Referral**.

Below the header you can search patients, practices, and physicians, and filter the board by user.

![Patient Intake board with the kanban columns and referral cards.](/assets/referral-intake/37-img1.png)

---

## The kanban columns

Move a card between columns by dragging it.

| Column | What belongs here |
| --- | --- |
| **New Referrals** | A newly created patient/referral. Creating a patient with **Create Patient** or **Approve & Create Patient** always starts the referral here. |
| **Info Needed** | Waiting on information the team still has to collect. |
| **Financial** | Insurance or financial follow-up. Cards are moved here by the team; they are not auto-routed just because insurance was entered on the form. |
| **Ready for Assignment** | Ready for a clinician to be assigned. When a card arrives here, BD reps are notified. Cards in this column show an **Assign** button. |
| **Assigned** | A clinician is assigned. Click **Assign** on a Ready for Assignment card, or drag the card into this column — either way the **Assign Provider** dialog opens so you pick the provider, then click **Assign Provider**. The patient record already exists from create — Assigned does not create it. Assigned cards show a **Schedule** button so you can book the first visit from the board; you can also book it from Fleet Calendar. Once a visit is booked the button reads **Scheduled** (or **Reschedule** if the visit was cancelled). About a week after the booked visit date, the card drops off the board; keep working with the patient from **All Patients**. Dragging a card back to Ready for Assignment removes the assigned clinician. |
| **Non-Admit** | The referral will not be admitted. Drag the card into this column. |

---

## Key surfaces

- **Add New Patient form** — opened by **Add New Referral**. See Add a new patient from Referral Intake and the section-by-section walkthrough.
- **Fax Review Queue** — open it with the **Fax Queue** button on this board, or press ⌘K (Windows: Ctrl+K) and pick **Fax review queue**. See Review the Fax Review Queue.
- **Detail panel** — click any card to open the right-hand drawer. Six tabs: Details · Documents · Chat · Precharting · History · Notes. See Use the referral detail panel.
