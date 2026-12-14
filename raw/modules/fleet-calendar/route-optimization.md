---
id: fleet-calendar-route-optimization
title: Review provider routes and export reports
module: fleet-calendar
audience: [admin, clinician]
roles: [admin, clinical_manager, clinician]
type: how-to
estimated_minutes: 5
last_reviewed: 2026-12-14
app_route: /facility/{facility_uuid}/ops/fleet-calendar
tags: [routing, fleet, scheduling, map, reports]
---

# Review provider routes and export reports

See each provider's stops for a day laid out on a map, review drive distance and utilization, and export scheduling reports as CSV. Medipyxis presents route information for review — it does not auto-sequence stops or push routes to devices.

---

## Before you start

- Appointments are scheduled for the target date.
- For map and distance figures, appointments need a geocodable patient address on record, and each clinician needs a base (home) address on their profile.

---

## Review a provider's route

- Open the Fleet Calendar in Day view and navigate to the target date.
- Open the Routes panel. Click the Routes tab on the right edge of the calendar (on a phone, tap Routes at the top). The Route Information panel shows a card for each provider with visits that day:

| Field | What it shows |
| --- | --- |
| Provider | The clinician the route belongs to. |
| Visits | Number of stops scheduled that day. |
| Distance | Total driving distance, in miles, from the clinician's base address through the stops and back. |
| Est. Drive | Estimated driving time for the route. |
| Utilization | Percentage of the working day used, shown as a bar. |

Distance and drive time follow the stops in scheduled-time order. The panel is read-only — clicking a provider's card filters the calendar to that provider. Reorder a day by changing individual appointment times on the calendar.

---

## View the route on a map

- Click View Map. The Route Map opens on today's date — use its date picker to move to the target date. In Daily Routes, click the providers whose routes you want to see. Each selected provider's stops appear as numbered pins in scheduled order with the connecting route drawn between them, and the provider's card lists the stops in order with Visits, Drive Distance, and Est. Time.
- Review the geography. Use the map to sanity-check the day's sequence and spot backtracking. To change the order, adjust the appointment times back on the calendar.

---

## Export a report

- Open the Reports & Export panel below the Fleet Calendar filters and click Show.
- Choose a report preset in Report type — for example, by provider per month or by date of service — then set the Start date and End date, and optionally pick Providers.
- Export to CSV. Click Export CSV to download the report for scheduling review, payroll, or utilization analysis.

---

## Result

You have reviewed each provider's stops, distance, and utilization for the day on the map, and exported the scheduling data you need as CSV.

The Routes panel and Route Map are for review and reporting. Medipyxis does not re-optimize stop order automatically or send a route to a clinician's device — clinicians see their assigned visits on their own calendar. See Manage your day as a clinician.

---

## Troubleshooting

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| Stop missing from the map | The patient's address has no map location | Add or correct the address on the patient's chart. For a nursing-home resident, give the facility a location in the CRM |
| Distance / drive time shows N/A or Unavailable | The clinician has no base address on file | An admin adds the clinician's home address on their profile under HR & Compliance — pick the address from the suggestions so the location is saved |
| Distance looks too short | One or more stops have no map location, so they are left out of the distance (a note on the card says how many) | Add complete addresses to the affected patients |
| Map does not load | Browser pop-up or content blocker | Allow content from your Medipyxis domain |
