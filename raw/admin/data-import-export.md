---
id: admin-data-import-export
title: Import and export data
module: admin
audience: [admin]
type: how-to
estimated_minutes: 10
last_reviewed: 2026-12-15
---

# Import and export data

Bring patient records in through the Practice Onboarding pipeline, review ZusHealth patient data in the chart, and export referral-source and billing records. Staff accounts are added one at a time from HR & Compliance.

---

## Before you start

- You need the admin role.
- For a full practice migration (patients, insurance, medications, wounds, documents, visit history), use the **Practice Onboarding** pipeline described below.

---

## Add staff accounts

Staff accounts are created one at a time. Go to **HR & Compliance → New Employee Onboarding** and complete the **Create New User** form. See Invite users and manage facility access for the full steps.

---

## Practice Onboarding (patient & chart import)

To migrate an entire practice's patients and clinical history, use the **Practice Onboarding** pipeline.

1. In the sidebar, click **Administrator**, then click the **Practice Onboarding** card.
2. Work through the guided, step-dependent import pipeline: **Patients** first, then **Insurance, Medications, Allergies, Comorbidities, Emergency Contacts, Wounds, and Documents & Historical Wound Photos**, and finally **Visit History**.
3. Each step has its own import module; later steps unlock once their prerequisite (usually Patients) has imported successfully. See Onboard a practice with the Practice Onboarding importer for the walkthrough, and Practice Data Import CSV templates and column reference for the complete column-by-column schema and patient consent attestation rules.

Practice Onboarding is the supported path for bulk patient/chart migration (including from other EMRs). Imported patients are flagged so their first visit shows a migration-context banner in the Visit Wizard.

---

## ZusHealth patient data

Medipyxis integrates with ZusHealth to bring longitudinal patient records (medications, allergies, labs, prior surgeries, vaccinations, conditions) into the patient chart, and to contribute finalized visits back to the patient's external record (TEFCA).

- **Pulling data in:** ZusHealth data is retrieved from the patient chart, not from an admin settings page. On the patient's overview, use the refresh (**Pull from Zus Health**) button on the Zus Health section; in pre-charting, click **Pull from Zus Health**. If a patient has never been synced, or the last sync is more than 30 days old, the chart also pulls once in the background when you open it. Imported items show a **last-sync pill** and per-row **provenance badges** indicating their source and date, and appear read-only in the chart.
- **Contributing data out:** when contribution is turned on for your organization, Medipyxis automatically contributes signed visits back to the patient's external health record via ZusHealth/TEFCA — no extra step for the clinician. To have it turned on, ask Medipyxis support.

ZusHealth sync is subject to the data-sharing agreement between your organization and ZusHealth. Medipyxis does not modify or delete records sourced from ZusHealth.

---

## Export a referral-source report

1. In the sidebar, click **CRM**.
2. In the toolbar next to the search box, click **Export report**.
3. A CSV downloads with every referral source, its all-time patient total, and the patients it sent (entry date, status, assigned provider, last visit date, and days since referral).

---

## Export claims and payments

1. In the sidebar, click **Billing Operations**.
2. **Work queue:** open **Work Queue**, apply your filters, and click **Export CSV** to download the filtered rows.
3. **Denials:** on the **Denials** tab, apply your filters and click **Export CSV**.
4. **Reports:** open **Reports Center** to preview and export billing reports as CSV.
5. **Remittance:** on the **Payments** tab, download an ERA as a PDF from its row.

---

## Result

Your patients are imported, ZusHealth data flows into the chart, and your billing and referral teams can self-serve CSV exports.
