---
id: getting-started-clinician-first-hour
title: Clinician first hour
module: getting-started
audience: [clinician]
roles: [clinician, medical_director]
type: quickstart
estimated_minutes: 60
last_reviewed: 2026-12-14
app_route: /facility/{facility_uuid}/pm-clinician-dashboard
tags: [onboarding, clinician, visit-wizard]
---

# Clinician first hour

By the end of this hour you will have logged in, reviewed your day, opened a patient, completed a full Initial Evaluation visit through all 17 wizard steps with wound assessment and photos, and signed it off. You can do this on your laptop or your issued tablet.

---

## Before you start

- Your practice admin has assigned you to at least one facility and one role.
- You have at least one scheduled visit for today (if not, your admin can assign one from Fleet Calendar).

---

## Step 1 — See your day

- After logging in, click Patient Management in the sidebar.
- My Clinical Day shows the visits for the selected day. Visits at the same facility are grouped together. Each card shows the visit time and type, the patient's name and address, and the distance and drive time from you.
- On a visit card, click View Patient Details to open the patient's chart, then open the Wound Cockpit tile to review the patient before you drive.

Open Fleet Calendar (week view) once per Monday to preview the whole week — it makes routing faster on Tuesday.

---

## Step 2 — Start a new visit from the Wound Cockpit

- In the Wound Cockpit, open the Pick a visit or start a new one… selector and choose today's scheduled visit. If the visit isn't on the calendar yet, choose + Start visit — pick a calendar slot… to book it first. Then click Open.
- The Visit Wizard opens as a multi-step form. Use the section navigator to jump between sections; completed sections show in green with a checkmark.
- Your work autosaves continuously as you go — a dropped connection or a device switch won't lose it.

---

## Step 3 — Move through the 17 wizard steps

The wizard captures every field Medicare LCD policy needs to make the visit billable. Don't skip anything the wizard flags with a red dot. Finish each section with Mark as Complete.

### Patient context (Steps 1–6)

| # | Step | What you capture |
| --- | --- | --- |
| 1 | Consent & Attestation | Digital or manual consent capture for today's visit. |
| 2 | Patient Context & Demographics | Date of Service (DOS), Place of Service (POS), assigned provider, home health involvement, other facility involvement, and reason for visit. |
| 2B | Clinical History Review | Review of the patient's clinical history. |
| 3 | Review of Systems | Review of Systems and subjective assessment. Voice-intake is available — speak the note and Medipyxis structures it for you. |
| 4 | Objective Assessment | Vital signs, height, weight, BMI, physical exam findings, labs, and diagnostic test results. |
| 5 | Functional Status & ADLs | Functional status and activities of daily living. |
| 6 | Comorbidities & Risk Factors | Comorbidities that affect healing (diabetes, PAD, immunosuppression, etc.). These feed downstream billing logic. |

### Wound documentation (Steps 7–10)

| # | Step | What you capture |
| --- | --- | --- |
| 7 | Wound Assessment | Comprehensive wound assessment: type, precise anatomical location, stage, measurements (L × W × D in cm), tissue types (granulation, slough, necrotic, epithelial, eschar), and exudate. Tap the camera icon to attach the wound photo. |
| 8 | Previous Treatments | Prior treatments and historical measurements — establishes chronicity for billing. |
| 9 | Interventions & Treatments | Interventions performed today. This step captures the trigger points for the CPT and HCPCS codes that the Billing section generates. |
| 10 | Care Planning | Healing prognosis, healing timeline, visit frequency, medical necessity factors, and treatment plan notes. |

### Orders, education, procedures, meds (Steps 11–14)

| # | Step | What you capture |
| --- | --- | --- |
| 11 | Orders & DME | DME orders, lab orders, imaging orders, home health orders, and outbound referrals, sent to the recipient by fax or email. |
| 12 | Patient Education | Education provided and the patient's response/understanding. |
| 13 | Procedures & Supplies | Procedures performed and supplies/grafts used (scan the UIN for each unit). |
| 14 | Current Medication | Medication updates and new prescriptions. Launch DoseSpot here for electronic prescribing. |

### Billing, audit, and sign-off (Steps 15–17)

| # | Step | What you capture |
| --- | --- | --- |
| 15 | Billing & Documentation | Auto-generated CPT/HCPCS billing codes for biller review before you sign. |
| 16 | LCD Audit & Review | Medicare LCD compliance check for the visit. Unresolved items raise a warning to resolve before you sign. |
| 17 | Provider Attestation | Final review of the generated narrative and your electronic signature. |

Detailed wizard walkthrough: Visit Wizard — complete walkthrough. Wound assessment specifics: Wound assessment.

The LCD Navigator check runs in real time across every wound-care visit. If a required CMS criterion for the selected treatment isn't met, the LCD badge in the wizard header turns amber; click it to see the compliance details and which field to fix. Unresolved items raise a warning to resolve before you Sign & Lock — the difference between a billable note and a denied claim.

---

## Step 4 — Sign and finalize

When you reach Provider Attestation:

- Save as draft — if you're not ready to sign, leave the visit as a draft. The wizard autosaves continuously, so it remembers exactly where you stopped.
- Sign & Lock — when the note is complete, click Continue Review to preview the note as a PDF, then sign and click Sign & Lock. If the service date doesn't match the appointment date, a prompt asks for a reason. Medipyxis generates the final Progress Note, writes the billing record, and deducts inventory for any tissue applied.
- Billing handoff — the visit's billing information goes to Billing Operations as a pre-filled CMS-1500 claim for your biller.

---

## Step 5 — Housekeeping

- Before signing out, check the Action needed — visits to confirm card on My Clinical Day. For any past visit still waiting on you, click Document it to finish the note.

---

## Result

- One real Initial Evaluation signed, billing-ready, with photos, wound measurements, narrative, and an automatic LCD compliance audit.
- You know where to start every day (Patient Management → My Clinical Day), where your calendar lives (Fleet Calendar), and where to chat your team (Team Chat).

---

## Next up

- Visit Wizard — complete walkthrough
- LCD Navigator — compliance guide
- Add a photo later (addendum)
