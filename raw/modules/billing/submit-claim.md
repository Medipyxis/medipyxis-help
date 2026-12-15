---
id: modules-billing-submit-claim
title: Submit a claim
module: billing
audience: [billing]
type: how-to
estimated_minutes: 10
last_reviewed: 2026-12-15
---

# Submit a claim

Walk through the **CMS-1500 Health Insurance Claim Form** to create and submit a claim to the payer via the Stedi clearinghouse (837P).

---

## Before you start

- The patient visit has been completed and signed by the rendering provider.
- You have the patient's insurance information (payer, member ID, group number).
- Diagnosis (ICD-10) and procedure (CPT/HCPCS) codes are confirmed.
- You have the biller role at this clinic, or admin.

---

## How the claim form is organized

The form is one long page. Its numbered parts are:

| Part | What you do there |
| --- | --- |
| **1 Patient & visit selection** | Select the patient, then optionally a visit, verified insurance, an approved authorization, and a lab requisition. |
| **2 Billing Codes & Procedures** | Add ICD-10, CPT, and HCPCS codes (required). These codes fill Box 21 and the Box 24 service lines. |
| **4 CMS-1500 Claim Form Details** | Pick the payer, then complete the CMS-1500 boxes (table below). |
| **5 Clinical Interventions & Products** | Optional. Add procedures and products for tracking. |
| **6 Supporting Documents** | Optional. Upload PDF, JPG, PNG, DOC, or DOCX files (max 10 MB each). |
| **7 Visit Details** | Read-only visit context. |
| **8 Lab Requisition Details** | Shown only when you attached a lab requisition. |

---

## CMS-1500 boxes in the form

| CMS-1500 Section | Fields in Medipyxis |
| --- | --- |
| **Section 1: Carrier information** | 1 Payer Name · 1a Payer ID · 1b Insured's ID Number |
| **Section 2: Patient demographics** | 2 Patient's Name (Last, First, Middle), date of birth, sex |
| **Section 4 & 7: Insured information** | Insured's name and address (if different from the patient) |
| **Section 5: Patient address** | Patient address, city, state, ZIP |
| **Section 6 & 8: Relationship & status** | 6 Patient Relationship to Insured (Self · Spouse · Child · Other) · 8a Employment Status · 8b Marital Status |
| **Section 10: Condition related to** | Checkboxes: a. Employment (Current or Previous) · b. Auto Accident · c. Other Accident · 10b Auto Accident State |
| **Boxes 14–20 & 22–23: Claim Dates & Details** | 14 Date of Current Illness · 15 Other Date · 16 Dates Unable to Work · 17 Referring Provider (name, NPI, other ID) — auto-filled from the patient's referring physician on record · 18 Hospitalization Dates · 19 Additional Claim Information · 20 Outside Lab · 22 Resubmission Code and Original Ref. Number · 23 Prior Authorization Number |
| **Section 21: Diagnosis codes (ICD-10-CM)** | Codes A (Primary, required) through L |
| **Section 24: Service lines & charges** | 24A Date of Service · 24B Place of Service · 24C EMG · 24D Procedure Code and Modifier · 24E Diagnosis Pointer · 24F $ Charges · 24G Units |
| **Section 25-30: Billing information** | 25 Tax ID Number (EIN or SSN) · 26 Patient Account # (auto-filled from the patient MRN) · 27 Accept Assignment (YES / NO) · 28 Total Charge (calculated) · 30 Balance Due |
| **Section 31-33: Provider & facility information** | 31 Rendering Provider (name, taxonomy, NPI) · 32 Facility · 33 Billing Provider |

---

## Steps

1. **Open the claim form.** In **Billing Operations**, click the green **New Claim** button. The **CMS-1500 Health Insurance Claim Form** opens as a full page. To work on an existing claim, click **Edit** on the claim in the Work Queue or on the **Claims** tab, or **Edit in Full Form** in the Coding Review drawer. The page title then reads **Edit Billing Claim**.

![Top of the CMS-1500 Health Insurance Claim Form with Patient & visit selection and Billing Codes & Procedures.](/assets/billing/48-img1.png)

2. **Select the patient.** In **Patient & visit selection**, click **Select a patient...** and search by patient name or MRN. Selecting a patient fills the patient demographics, address, 17 Referring Provider, and 26 Patient Account # from the patient record.
3. **Select the visit, insurance, and authorization.** Optionally select a visit to fill diagnosis codes, service details, and the place of service from the visit. Choose verified insurance and an approved authorization if they apply.
4. **Review the codes in Billing Codes & Procedures.** Add or correct ICD-10, CPT, and HCPCS codes with **Add code** (up to 20). Drag a row by its handle to reorder. The first 12 ICD-10 codes fill Box 21 A–L in this order, and the CPT/HCPCS codes fill the Box 24 lines; Box 24 line order follows after a move.
5. **Pick the payer.** Under **Payer (Stedi)**, select the payer. This fills 1 Payer Name and 1a Payer ID. Confirm 1b Insured's ID Number against the insurance card.
6. **Verify the patient and insured sections.** Confirm the insured name and address match the insurance card. Correct any discrepancies before proceeding — payer rejections for demographic mismatches are common.

![CMS-1500 claim form sections for patient and insured information, insured name and address, and condition related to.](/assets/billing/48-img2.png)

7. **Set 6 — Patient Relationship to Insured.** If the patient is the subscriber, select **Self**. For dependents, select **Spouse**, **Child**, or **Other** and enter the insured's name in Section 4 & 7.
8. **Complete Section 10 — Condition related to.** Check the applicable box if the condition is related to employment, an auto accident (enter the state in 10b), or another accident. Leave all boxes unchecked for standard illness/injury.
9. **Confirm 17 — Referring Provider.** The referring provider name and NPI auto-fill from the patient's referring physician on record. Correct them if the referral is different for this claim.
10. **Check Section 21 — Diagnosis codes.** Code **A** (Primary) is required. Codes B–L are optional.
11. **Check the service lines — Section 24.**
  - **24A**: Date of service.
  - **24B**: Place of service. It comes from the visit; change it if needed. One place of service applies to the whole claim.
  - **24D**: CPT/HCPCS code and modifier.
  - **24E**: Diagnosis pointer(s) to the Section 21 codes (for example A,B).
  - **24F** and **24G**: Charges and units. Both are required and must be above zero.
  - To add another line, click **Add Charge**. Click **Show Additional Charge Fields (24H–24J)** to see EPSDT and line-level rendering NPI fields.

![CMS-1500 claim form Section 24 Service Lines & Charges.](/assets/billing/48-img3.png)

12. **Complete Section 25-30 and Section 31-33.** These fields are generally auto-populated from your facility and provider configuration:
  - **25** Tax ID Number — verify the EIN is correct for the billing entity.
  - **27** Accept Assignment — confirm it matches your payer contract.
  - **28** Total Charge adds up every line in Section 24 and is read-only.
  - **31** Rendering Provider — the NPI comes from the clinician on the selected visit.
  - **32** Facility and **33** Billing Provider — confirm addresses and NPIs match your payer enrollment.
13. **Validate the claim.** Click **Validate Claim** in the Quick Actions bar. Errors and warnings open in a panel at the top of the form; click an item to jump to the field.
14. **Save or submit the claim.** Click **Save Changes** to save without submitting, or **Submit Claim** to send it to the payer through Stedi. A confirmation prompt appears before either action completes. **Save Changes** is available once a patient is selected and you have unsaved changes; **Submit Claim** is available once the required fields are complete.

The rendering provider NPI in Box 24J must match the NPI on file with the payer. Submitting with a group NPI in Box 24J instead of the individual NPI is a common rejection cause for Medicare claims.

---

## Result

**Save Changes** saves a new claim as a draft, or keeps an existing claim's status. **Submit Claim** saves the claim and sends it to Stedi. When Stedi accepts the send, the claim moves to **Submitted**; if it is rejected, the claim moves to **Rejected**. The claim appears in the Work Queue tied to its encounter, where you can track and set its Claim Status.

Claims are generated automatically from a signed visit and appear in the Work Queue — you do not need to create them manually. Use the claim form for claims that need to be entered or corrected outside the normal visit workflow (e.g., corrected claims, late charges), reached via **Edit** in the Work Queue or the **New Claim** button. If a signed visit has no claim, it appears under **Signed visits with no claim** on the Billing Operations **Overview** tab; click **Make claim** to build it from the visit.

---

## Troubleshooting

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| **Submit Claim** disabled or errors | One or more required fields missing or invalid | Click **Validate Claim** and fix each error. Required fields are marked with a red ***** and outlined in red when empty |
| "Billing codes are incomplete" | No ICD-10 code or no CPT/HCPCS code in Billing Codes & Procedures | Add at least one ICD-10 and one CPT/HCPCS code |
| "Section 24 is incomplete" | Date of service, procedure code, charges, or units missing on a line | Complete every Section 24 line; charges and units must be above zero |
| "Claim is on hold" or "Claim is voided" | The claim's Claim Status is **Hold** or **Void** | Change the Claim Status (for example to **Ready**), then submit again |
| Payer rejects claim for NPI mismatch | Group NPI used in Box 24J instead of individual NPI | Update the rendering provider's NPI in HR & Compliance, then resubmit |
| 28 Total Charge calculates as zero | No service lines, or charge amounts left blank | Add at least one Section 24 line with a non-zero charge |
| Claim shows **Exported** | The claim was exported as PDF or JSON but not sent | Click **Submit** on the claim row and submit it to Stedi. If submitted claims are not accepted, have your administrator verify the Stedi setup in Billing Setup and confirm payer enrollment is **Active** |
