---
id: modules-referral-intake-new-referral
title: Add a new patient from Referral Intake
module: referral-intake
audience: [intake]
type: how-to
estimated_minutes: 4
last_reviewed: 2026-12-15
---

# Add a new patient from Referral Intake

Use this flow when you add a patient by hand — a phone call, an email, or a paper referral. Inbound faxes are handled in the Fax Review Queue instead, where the action is **Approve & Create Patient**.

---

## Before you start

- You know the patient's first name, last name, and date of birth. Those three fields are the only required ones.
- Have the referring practice and insurance information if you have them. You can save the patient without them and add them later.

---

## Steps

1. **Open Referral Intake.** Click **Referral Intake** in the sidebar. The board heading is **Patient Intake**.
2. **Click Add New Referral** in the top-right (alongside **Fax Queue** and **Fleet Calendar**).
3. The form heading is **Add New Patient**. Work through the sections below, then click **Create Patient** at the bottom. If you are offline, the same button reads **Save Offline**.

![Add New Patient form showing the Care Type choices and Patient Demographics.](/assets/referral-intake/39-img1.png)

---

## What the form contains

Sections appear in this order. Only **First Name**, **Last Name**, and **Date of Birth** are required. The form itself restates that at the bottom: "Required fields: First Name, Last Name, Date of Birth."

| Section | What you enter |
| --- | --- |
| **Care Type** | Wound Care or Primary Care. Helper text: "Select the type of care this patient is being referred for." |
| **Patient Demographics** | First Name, Middle Initial, Last Name, Date of Birth, Sex (Male, Female, Other), Marital Status, Employment Status, Primary Phone Number, Secondary Phone Number, Email Address. |
| **Address Information** | Street Address, Lives at (a practice / facility the patient lives at), State, City, ZIP Code. Phone and address are optional — leave them blank if the patient has no personal phone or street address (common for SNF/ALF residents). |
| **Referring Information — Practice & Physician** | Referral Source (search CRM practices), **Add New Practice**, Referring Individual, Date Referral Sent, Referral Entry Date, Referral ID, Referring Phone and Practice Fax, Referring Physician and Referring Physician NPI, Assigned BD Rep. Pick a referral source first — the Referring Physician list shows that practice's physicians. |
| **Patient's Primary Care Physician** | PCP Practice, PCP Physician, PCP Practice Phone, PCP Practice Fax, and PCP Physician NPI. |
| **Insurance Information** | Click **Add Insurance** for each payer. Fields: Insurance Provider, Policy Number / Member Number, Group Number (optional), Subscriber First Name, Subscriber Last Name, Payer ID, Subscriber Relationship (Self, Spouse, Child, Other). When the subscriber is not the patient, Subscriber Date of Birth is required. Use **Verify** (or **Verify again**) to run eligibility. You can add more than one insurance row. |
| **Urgency** | Referral Reason, and Urgency Level: Routine, Urgent, or Emergent. |
| **Condition & Accident Information For Billing** | Optional checkboxes: Related to Employment, Related to Auto Accident, Related to Other Accident, plus Auto Accident State when that box is checked. Under Billing Preferences: Accept Assignment of Benefits. |
| **Insurance Verification Summary** | A recap of the insurance rows you added, if any. |

At the bottom you can check **Send digital consent form via SMS upon approval** to text the patient the consent form when you click **Create Patient**. Clicking **Send Consent SMS** does the same thing — it turns that option on. Both need a primary phone number. **Cancel** leaves the form without saving.

If Referring Physician NPI is empty, the form warns that Medicare claims will be rejected without it. You can still create the patient; add the NPI as soon as you have it.

---

## Result

Clicking **Create Patient** creates the patient record immediately (status Active) and a referral in the **New Referrals** column. A success message reads "Referral created successfully!" and includes the MRN when one is assigned. If you chose to send the consent form, a "Consent SMS sent" message follows. After a short pause you are taken back to the Patient Intake board. The detail panel does not open by itself — click the new card if you want to add documents or notes.

The card does not move to **Financial** automatically when insurance is present, and the patient does not wait for an **Assigned** status before appearing in **All Patients**.

If you saved offline, you see "Referral saved offline" — the referral syncs when your connection returns.

---

## Troubleshooting

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| You cannot create the patient | First Name, Last Name, or Date of Birth is empty | Complete those three fields. The form lists any that are still missing. |
| "Please enter a valid phone number" | A phone was entered in a format the form does not accept | Use (xxx) xxx-xxxx, or leave the field blank if the patient has no personal phone. |
| The button reads **Save Offline** | The browser is offline | You can save the referral offline and finish it when you reconnect. |
| You see "Ask an administrator to add this agency." instead of **Add New Practice** | Your role is not allowed to add practices | Ask an admin to add the practice, then pick it from Referral Source. |
| Referring Physician list is greyed out | No referral source is selected | Pick the practice in **Referral Source** first. |
| Warning that a plan was saved without a payer ID | The insurance row has no payer picked from the list | Pick the payer on the patient's chart before checking eligibility. |
