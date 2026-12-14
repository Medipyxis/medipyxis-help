---
id: fleet-calendar-create-appointment
title: Create an appointment in the Fleet Calendar
module: fleet-calendar
audience: [clinician, admin, intake]
roles: [admin, clinical_manager, referral_coordinator, clinician]
type: how-to
estimated_minutes: 4
last_reviewed: 2026-12-14
app_route: /facility/{facility_uuid}/ops/fleet-calendar
tags: [scheduling, appointment, fleet]
---

# Create an appointment in the Fleet Calendar

Book a patient visit and assign it to a provider from the Fleet Calendar.

---

## Before you start

- The patient must already exist in the system — either from a referral in Referral Intake or as a returning patient.
- You must have a provider and a time slot in mind.

---

## Steps

- Open the Fleet Calendar. Click Fleet Calendar in the sidebar — the calendar opens in Day view by default.
- Click Create Appointment (top of the calendar), or in Day view hover over an empty hour in a provider's column and click + Create Appointment — that pre-fills the provider, the date you are viewing, and the hour. The Create New Appointment dialog opens.
- Select the Patient (required). Type the patient's name or MRN in the Patient field and choose the matching record from the dropdown.

![Top half of the Create New Appointment dialog.](/assets/fleet-calendar/09-create-appt-top.png)

*Top half of the Create New Appointment dialog.*

- Choose a Visit Type. Select from the Visit Type dropdown (options come from your organization's configured visit types).
- Set Place of Service and Discipline. Pick the Place of Service (POS code) and the Discipline from their dropdowns.
- Assign a Provider / Clinician (required). Choose from the Provider / Clinician list. The badge next to the field shows your facility's time zone — appointment times are in that time zone.
- Set Date, Time Slot, and Duration (all required). Pick the Date, choose a Time Slot (15-minute steps from 06:00 to 19:45), and select a Duration from the dropdown (15, 30, 45, 60, 90, or 120 minutes).

![Bottom half of the Create New Appointment dialog.](/assets/fleet-calendar/09-create-appt-bottom.png)

*Bottom half of the Create New Appointment dialog.*

- Add Notes / Purpose (optional). Use the Notes / Purpose field for clinical context or the reason for the visit, visible to the assigned clinician.
- Configure Recurrence (optional). Set Recurrence to Daily, Weekly, Every 2 weeks, or Monthly to repeat the appointment. When recurrence is on, a Recurrence End Date is required. A series can include at most 52 visits. Custom needs specific dates that this dialog does not collect, so it cannot be booked from here.
- Add Route Notes after saving. Route Notes typed in this dialog are not kept with the appointment. To give the visiting clinician access instructions, parking details, or other logistics, open the saved appointment, click Edit Appointment, enter them in Route Notes, and click Save Changes.
- Create the appointment. Click Create Appointment. If the patient already has an appointment that day with another provider, or the provider already has an overlapping appointment, you are asked to confirm before it is booked. The calendar moves to the appointment's date and the appointment appears with Scheduled status.

---

## Result

The new appointment card displays in the assigned provider's column (Day view) and is counted on the correct date tile (Month view), color-coded as Scheduled. If you set a recurrence, the series is created through the recurrence end date.

Click the appointment card after saving to open Appointment Details, where you can review the visit, click Edit Appointment to change it, or record an outcome.

---

## Troubleshooting

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| Patient field returns no results | Patient not yet in the system | Create a referral in Referral Intake first, or add the patient manually |
| Cannot submit the form | A required field is empty | Check Patient, Provider / Clinician, Date, Time Slot, and Duration — all are required (plus Recurrence End Date if recurrence is on) |
| "You already have an appointment today with this patient" | The same provider already has an appointment with this patient on that date | Open the existing appointment and edit it instead of creating a second one |
| Provider not in list | Provider not active at this facility | Contact your admin to assign the provider to this facility in HR & Compliance |

---

## Change or cancel an appointment

After you create an appointment, you can change or cancel it from the appointment details.

- Change details. Open the appointment and click Edit Appointment to change the date, time, duration, provider, purpose, notes, or route notes, then click Save Changes.
- Cancel. Open the appointment. The details dialog has a Cancel Appt action. Confirm "Cancel this appointment?"
- Mark as Rescheduled. The same dialog has a Rescheduled action. To use it, first book the new appointment with Create Appointment. Then open the original appointment, click Rescheduled, and select the new appointment from the list. The list shows the patient's other open appointments, including past ones, so pick the one you just booked.
- Move on the Fleet Calendar. In Day view, drag a visit to a new time or to another provider's column. In Week view with a single provider selected, drag a visit to another day; the app confirms with a "Rescheduled to …" message.
