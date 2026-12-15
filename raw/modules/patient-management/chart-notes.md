---
id: modules-patient-management-chart-notes
title: Find and add notes in the patient chart
module: patient-management
audience: [clinician, admin]
type: how-to
estimated_minutes: 5
last_reviewed: 2026-12-15
---

# Find and add notes in the patient chart

A patient's notes are in three places in the chart. **Progress Notes** holds the signed visit notes. The **Notes** tab on the **Patient Timeline** holds free-text notes that anyone on the care team can add. **Medical History → Referral Notes** holds the clinical notes that came with the referral. To add a quick free-text note, open the patient, click **Patient Timeline**, open the **Notes** tab and click **Add Note**. To correct or add to a signed visit note, add an **addendum** from the wound's page.

---

## Which kind of note do you need?

| Note | What it is | Where you see it | How it is added |
| --- | --- | --- | --- |
| Progress note | The signed note from a visit. It is locked once signed | Patient chart → **Progress Notes**. The latest one also shows on the wound's card in the Wound Cockpit | Created when the clinician finishes the visit and clicks **Sign & Lock**. You don't type it here |
| Addendum | A signed addition to a progress note: a correction, clarification or late entry | Wound page → **Timeline** tab → **Notes** | **Add Addendum to Progress Note** form on the wound page |
| Patient note | A dated free-text note, such as a phone call, an observation or a reminder for the team. It isn't signed and isn't part of the visit note | Patient chart → **Patient Timeline** → **Notes**. The same notes show on the **Notes** tab of the referral drawer | **Add Note** |
| Referral notes | The clinical information sent by the referring provider: chief complaint, history of present illness, treatments tried, objective findings, recent test results, referrer recommendations, and questions for the specialist | Patient chart → **Medical History** → **Referral Notes** | **Add Clinical Notes** (one set per patient; edit it afterwards) |

**Patient notes and progress notes are different.** A patient note is a quick, unsigned note for the team. It doesn't change the visit record. A progress note is the signed clinical record of a visit, and once it is signed you can't edit it. To change what a signed note says, add an addendum. Never put a correction to a signed visit in a patient note.

---

## Before you start

- You need access to **All Patients** to open a patient's chart.
- To add an addendum, the patient must have a signed progress note. You also need a role at the clinic where the visit was signed.

---

## Steps

### See a patient's notes

1. Open the patient from **All Patients**.
2. On the patient's chart, use the tiles at the top:
  - Click **Progress Notes** to see the signed visit notes. You can search them and filter by **Note Type** (**Initial Evaluation** or **Visit Form**). For each note you can view the PDF, download it, download the clinical note without the billing sections, email it, or send it by fax. A **Not signed** badge means the visit was never signed and locked.
  - Click **Patient Timeline**, then the **Notes** tab, to see patient notes, newest first.
  - Click **Medical History**, then the **Referral Notes** tab, to see the referrer's clinical notes.

![Patient chart with the tiles at the top, including Progress Notes and Patient Timeline.](/assets/patient-management/50-img1.png)

### Add a patient note

1. On the patient's chart, click **Patient Timeline**.
2. Click the **Notes** tab.
3. Click **Add Note**. If the patient has no notes yet, click **Add First Note**.
4. Check the **Date**. It is set to today. You can pick an earlier date, but not a future one.
5. Type your note in **Note**.
6. Click **Save Note**.

The note appears at the top of the list, with its date and the time it was added.

You can also add a patient note from the referral drawer. Open the referral, click the **Notes** tab, then click **Add Note**. Notes there can be up to 2,000 characters. Notes added in either place show up in both.

### Add referral notes

1. On the patient's chart, click **Medical History**.
2. Click the **Referral Notes** tab.
3. Click **Add Clinical Notes** and fill in the fields you have from the referrer.
4. Click **Add Clinical Notes** at the bottom of the form. To change them later, click the edit icon on the Referral Notes card, make your changes, and click **Update Clinical Notes**.

### Add an addendum to a signed progress note

1. On the patient's chart, click **Wound Cockpit**.
2. On the wound's card, click **Details**.
3. Click the **Timeline** tab, then the **Notes** sub-tab. You can also click **Addendum** on a visit in the timeline. That opens the form with the visit's signed note already picked.
4. In **Add Addendum to Progress Note**, fill in:
  - **Addendum Note**: what you are adding.
  - **Select Progress Note**: the signed note this addendum belongs to.
  - **Type of Addendum**: **Correction**, **Clarification**, **Late entry**, **Fabrication remediation** or **Other**.
  - **Reason**: why you are adding it (at least 10 characters).
  - **Provider Signature**: draw your signature.
  - **Electronic Signature by** and **Signed Date**.
5. Click **Submit Addendum**.

If the date you enter doesn't match the visit's date, a warning asks you to confirm. Click **Cancel & Check Selected Visit Note** to pick another note. If the note is correct, click **Confirm & Attach to … Visit Anyway**.

Right after you sign a visit, the signed-visit screen also has an **Add an addendum** button. It opens this same form.

![Wound page with the Timeline and Notes tabs and the Addendum Note form.](/assets/patient-management/50-img2.png)

---

## Result

- Patient notes appear under **Patient Timeline → Notes** and on the referral drawer's **Notes** tab.
- Addenda appear under **Progress Note Addendums** on the wound page's **Notes** sub-tab. Each one is a signed document that you can download as a PDF. Opening a progress note also shows its addenda.

---

## Troubleshooting

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| **Save Note** is greyed out | The note is empty | Type the note text first |
| "No progress notes available" in the addendum form | The patient has no signed progress note | Sign the visit first. An addendum can only be added to a signed note |
| **Submit Addendum** stays greyed out | A required field is missing, the reason is under 10 characters, or there's no drawn signature | Fill in every field marked with a red asterisk and draw your signature |
| You can't find where to edit a signed progress note | Signed notes are locked | Add an addendum instead |
| A note you added isn't on the Progress Notes page | Patient notes and progress notes are listed separately | Look under **Patient Timeline → Notes** |
| **Add Clinical Notes** isn't on Referral Notes | The patient already has referral notes | Use the edit icon on the existing Referral Notes card |
