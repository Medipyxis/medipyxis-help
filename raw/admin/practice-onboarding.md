---
id: admin-practice-onboarding
title: Onboard a practice with the Practice Onboarding importer
module: admin
audience: [admin]
type: how-to
estimated_minutes: 8
last_reviewed: 2026-12-15
---

# Onboard a practice with the Practice Onboarding importer

Bring an incoming practice's patients and chart data into Medipyxis with the **Practice Onboarding** importer — a guided, 9-step CSV pipeline in the Administrator area. Each step is an **Upload → Map Columns → Confirm → Import → Results** flow, and steps unlock in dependency order.

**Need the exact CSV columns and validation rules?** See Practice Data Import CSV templates and column reference for the complete column-by-column breakdown of all 9 templates, including the prior_ehr_* duplicate-handling fields and the consent_* patient consent attestation columns. This page covers the walkthrough only.

---

## Before you start

- You need the admin role and an active facility selected.
- Export the incoming practice's data as CSV files — one file per domain (patients, insurance, medications, allergies, comorbidities, emergency contacts, wounds, documents, and visit history). Each step provides a downloadable CSV template on its upload screen.
- For Step 8, also have the actual document and photo files (PDF, JPG, PNG, TIFF, HEIC) on your computer. The CSV only lists them; you attach the files themselves during the step.
- Format all dates as YYYY-MM-DD (recommended) so regional spreadsheet settings never mix MM/DD/YYYY and DD/MM/YYYY in the same file. Calendar rollover dates such as 2026-02-31 are rejected before write.

---

## The 9 import steps

Steps unlock as their prerequisites complete. **Patients** is always first because every downstream step links records to the patients you imported via patient_uid.

| Step | Imports | Unlocks after | Produces ID |
| --- | --- | --- | --- |
| 1 | **Patients** (patient_import_template.csv) | — (start here) | patient_uid |
| 2 | **Insurance** (insurance_import_template.csv) | Patients | — |
| 3 | **Medications** (medications_import_template.csv) | Patients | — |
| 4 | **Allergies** (allergies_import_template.csv) | Patients | — |
| 5 | **Comorbidities** (comorbidities_import_template.csv) | Patients | — |
| 6 | **Emergency Contacts** (contacts_import_template.csv) | Patients | — |
| 7 | **Wounds** (wounds_import_template.csv — read-only history) | Patients | wound_uid |
| 8 | **Documents & Historical Wound Photos** (documents_import_template.csv plus the attached files) | Patients (and Step 7 Wounds when linking wound_uid / wound_id) | — |
| 9 | **Visit History** (visit_history_import_template.csv — read-only history) | Wounds | — |

---

## Steps

1. In the sidebar, click **Administrator**, then click the **Practice Onboarding** card.
2. Check the progress bar (**N of 9 steps completed**), then click the **Step 1 — Patients** card to open it. Locked steps show **Locked** and cannot be opened yet.
3. **Upload** — Click **Download Patients Template** if needed, then drag and drop your CSV file or click **Choose File**.
  - The **Providers at this facility** panel lists each provider's Medipyxis email. Put that email in the provider_email column to assign the patient to that provider. A patient with no matching provider still imports and is flagged for follow-up.
  - To carry over prior EHR chart numbers and prevent duplicate charts on re-import, fill in prior_ehr_system and prior_ehr_mrn (and use duplicate_decision with an existing patient_uid or NEW if two patients share the same name and date of birth).
  - Sex is optional. M, F, Male, or Female are accepted. Any other value is left blank and listed under **Needs Follow-Up**; the patient still imports.
  - If a patient has died, enter the date in the date_of_death column (leave it blank for living patients). The patient is imported as deceased. A date of death in the future, or before the date of birth, stops that row with an error.
  - To attest that your practice already holds its **own** signed treatment and billing consent form for a patient, set consent_on_file to yes and optionally fill in consent_signed_on, consent_signer_capacity (patient, poa, or surrogate), consent_signer_name, consent_witnessed, consent_location, consent_photo, and consent_npp_acknowledged. If consent_on_file is blank or no, no consent is recorded and the other 7 consent_* columns are ignored. Never use a nursing facility's admission paperwork for consent_on_file = yes.
4. **Map Columns** — Match each column from your CSV to the corresponding Medipyxis field. Columns that match the template header names are mapped automatically. Click **Confirm Mapping**.
5. **Confirm** — Inspect the parsed rows, check the blue **Check dates before importing** banner, and fix any validation errors inline (or tick **Skip** on a row, or click **Skip all … error rows**). For Patients, the **Provider matching** panel shows which provider emails matched. Click **Import N Patients Records**.
6. **Results & patient_uid download** — Review **Imported**, **Skipped (Reused)**, **Updated**, **Warnings**, and **Errors**, plus the **Error Details** and **Needs Follow-Up** tables. Click **Download Results CSV** to save patients_import_results.csv containing each patient's generated patient_uid.
  - You can also re-download patients_import_results.csv (and Step 7's wounds_import_results.csv) anytime later from the completed **Patients** or **Wounds** step card (**Download results CSV**), even after clicking **Done** or switching devices.
7. Click **Done** to close the step, then repeat the flow for steps 2–9 as each step unlocks. Use **Import Another File** to load a further file into the same step.
  - Re-uploading a file does not create duplicates: existing records are counted as **Skipped (Reused)**. When a re-imported patient matches a patient this importer created, a blank sex or blank address fields on that chart are filled in from the file (shown as **Updated** and listed under **Needs Follow-Up**). Values already on the chart are never overwritten.
8. For **Step 8 — Documents & Historical Wound Photos**, click **Attach Source Files** and select every file named in your CSV before you import. The Confirm screen shows how many rows have a matching file. Rows without an attached file are skipped with a warning and create nothing. Wound photos need a wound_uid (or wound_id) from Step 7. If you import the CSV without attaching any files, no documents are imported.

![Practice Onboarding importer showing the import steps.](/assets/admin/43-img1.png)

*Start with **Patients** and import it cleanly before the dependent steps — every other record type links to patient_uid. Import **Step 7 — Wounds** before **Step 8 — Documents & Historical Wound Photos** and **Step 9 — Visit History** so wound photos, wound-linked documents, and historical visits can attach to wound_uid (or wound_id).

---

## Result

The practice's patients, coverage, clinical history, wounds, and prior visits are in Medipyxis, ready for scheduling and documentation. Prior EHR documents and historical wound photos imported in Step 8 are stored privately and marked as prior-EHR records. Imported wounds (Step 7) and visits (Step 9) are read-only history: they appear on the patient's Wound Cockpit under **Imported Wound History** and **Imported Visit History** for clinical context, but they cannot be edited, signed, or billed. On an imported patient's first Medipyxis visit, the Visit Wizard shows a banner noting that imported wound history is available. Each completed step card shows what was loaded.

- **Column-by-column specification:** Practice Data Import CSV templates and column reference
- **See it on screen:** How do I move my practice's patient data into Medipyxis? (a short silent video with a text description)

---

## Troubleshooting

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| A step card shows **Locked** | Its prerequisite step is not completed | Complete **Patients** first (and **Wounds** before **Visit History**) |
| Step 8 reports that no documents were imported | The CSV was imported without attaching the files | Open Step 8 again, click **Attach Source Files**, select the files, and re-import |
| A row is listed with "No local file attached" | The file_name in the CSV does not match an attached file | Attach the file with that exact name, or correct the file_name, and re-import |
| Patients imported without a provider | provider_email was blank or did not match a provider at this facility | Use an email from **Providers at this facility**, or assign the provider on the chart later |
