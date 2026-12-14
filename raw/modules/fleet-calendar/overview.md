---
id: fleet-calendar-overview
title: Fleet Calendar overview
module: fleet-calendar
audience: [clinician, admin]
roles: [admin, clinical_manager, clinician]
type: concept
estimated_minutes: 4
last_reviewed: 2026-12-14
app_route: /facility/{facility_uuid}/ops/fleet-calendar
tags: [scheduling, routing, fleet, calendar]
---

# Fleet Calendar overview

The Fleet Calendar is the multi-provider scheduling and routing surface that shows every appointment across your facility in one view, organized by provider and day.

![Fleet Calendar — Day view. Each column represents one provider; appointment cards are color-coded by status.](/assets/fleet-calendar/10-fleet-calendar-day.jpg)

*Fleet Calendar — Day view. Each column represents one provider; appointment cards are color-coded by status.*

---

## Views

| View | What it shows |
| --- | --- |
| Day | A column per provider for a single date. Best for daily dispatch. |
| Week | Seven-day grid for all providers. Best for planning coverage gaps. |
| Month | High-level count tiles per day. Best for spotting density patterns. |

Switch views using the Day / Week / Month toggle in the top-right of the calendar.

---

## Appointment status colors

Each appointment card carries a color-coded status that updates as the visit progresses. Colors and labels are configured for your organization, so the exact list can vary. The common statuses are:

| Status | Meaning |
| --- | --- |
| Scheduled | Booked, not yet started. |
| Draft Saved | Visit note saved as a draft but not signed. |
| Progress Note In Progress | Clinician has started the Visit Wizard. |
| Seen | Patient was seen, but documentation has not started yet. |
| Visit Completed | Visit Wizard signed and locked. |
| Under Review | Awaiting documentation / review after the visit. |
| Rescheduled | Original slot replaced; a new appointment exists. |
| Canceled | Appointment voided — no replacement created. |
| No Show | Patient did not answer or was unavailable at the door. |
| Not Seen | The visit did not take place; a reason is recorded. |
| Patient Requested | The patient asked for this visit through the patient portal. It is waiting for your clinic to review and schedule it. |
| Archived | Removed from the schedule with Archive on the patient chart's Appointment Management card. Hidden from every status filter unless you choose to show archived appointments. |
| Superseded | Not used in day-to-day scheduling. You can ignore it if it appears in a list of statuses. |

---

## Relationship to Referral Intake

The Create New Appointment dialog lists the active patients at your facility, including patients who came in through Referral Intake. Selecting the patient fills only the Patient field — you choose the Visit Type, provider, date, and time yourself.

---

## Start Visit

Clicking Start Visit on an appointment opens the Visit Wizard with the patient and appointment already selected. If a draft already exists, the button reads Resume Visit or Continue Visit and reopens it. The wizard's back button takes you to the patient's Wound Cockpit.

Provider filters live in the Fleet Calendar toolbar, and a View Map action opens the Route Map, where you pick the day to review.

---

## Month view

![Month view — click any date tile to drill into Day view.](/assets/fleet-calendar/10-fleet-calendar-month.jpg)

*Month view — click any date tile to drill into Day view.*
