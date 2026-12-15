---
id: admin-deactivating-and-archiving
title: Deactivate a facility, archive a patient, and disable a user
module: admin
audience: [admin]
roles: [admin]
type: how-to
estimated_minutes: 8
last_reviewed: 2026-12-14
app_route: /facilities
tags: [deactivate, archive, offboarding, HIPAA]
---

# Deactivate a facility, archive a patient, and disable a user

Medipyxis distinguishes between deactivation (temporarily stopping operations) and archiving (long-term record retention). This page covers all three offboarding workflows and the correct order of operations for each.

---

## Before you start

- You need to be an admin.
- Archiving a patient hides the record from active views without deleting anything. You can restore an archived patient at any time from the Archived filter.
- Never delete a patient record — archive instead.
- Before deactivating a facility or disabling a user, reassign all open work first.

---

## Archive a patient (not delete)

Patient records must be archived — not deleted — to preserve the audit trail and the patient's history.

- Navigate to All Patients and find the patient.
- On the patient's card, click Archive.
- In the Archive Patient confirmation, check the patient's name.
- Click Archive.

Archiving needs an internet connection. The Archive button does not appear for patients marked deceased.

Effect of archiving:

- The patient record moves to the Archived status filter; they no longer appear in active patient lists.
- All historical visits, claims, and documents are retained. To see an archived patient, choose Archived in the status filter on All Patients.
- To restore a patient, choose Archived in the status filter, click Restore on the patient's card, and confirm.

Do not use Archive as a substitute for merging duplicate records. Archiving a duplicate leaves two records. There is no merge action in the app; if you find a duplicate patient record, ask Medipyxis support to consolidate it.

---

## Deactivate a facility

Deactivating a facility removes it from active scheduling, referral routing, and billing workflows. It does not delete any data. Only an admin, clinical manager, or medical director can deactivate or reactivate a facility. If you click Deactivate or Reactivate and the facility stays on the same tab, your role can't make this change; ask one of those roles or Medipyxis support.

Before deactivating:

1. Switch to the facility you are closing, then resolve or reassign its open referrals in Referral Intake.
2. Resolve all open claims for that facility (Billing Operations → Billing Work Queue).
3. Notify all users assigned to this facility that they will lose access to facility-scoped screens.

Deactivation steps:

1. Navigate to Facilities in the sidebar.
2. On the Active Facilities tab, locate the facility row and confirm it shows Active in the STATUS column.
3. In the ACTIONS column, click the Deactivate button (the circled X icon).
4. The facility is deactivated immediately — there is no confirmation step — and a "Facility deactivated successfully" message appears.

![Facility Management page showing the Active Facilities and Deactivated Facilities tabs, with one active facility in the list.](/assets/admin/17-deactivated-facilities-reactivate.png)

After deactivation, the facility moves to the Deactivated Facilities tab and its STATUS badge reads Inactive (red). The facility remains listed there for historical reference.

Reactivating: Open the Deactivated Facilities tab and click the Reactivate button (the check-mark icon) in the facility's row to restore it to active status. Users previously assigned to it regain access.

---

## Disable a user

Disabling a user prevents them from logging in without deleting their account or their activity history.

Before disabling:

1. Reassign any open referrals the user owns: in Referral Intake, choose the departing user in the All Users filter, then open each referral and assign it to someone else.
2. Remove the user from any active Fleet Calendar routes scheduled in the future.

Disable steps:

1. Navigate to HR & Compliance and open Facility Users.
2. Find the user by name or email.
3. Click Edit user (pencil icon) to open Edit User Profile.
4. Set Status to Inactive, then click Save Changes.
5. The user is signed out and can no longer sign in.

Effect:

- The user cannot log in.
- Their historical audit log entries, visit notes, and claim signatures are preserved unchanged.

Disabling is preferable to deleting for departing employees. Deleted accounts remove the link between the user's identity and their historical actions, which breaks audit trail continuity.

---

## Summary of offboarding actions

| Scenario | Correct action | Where |
| --- | --- | --- |
| Patient no longer active | Archive (not delete) | All Patients → patient card → Archive |
| Facility closing permanently | Deactivate | Facilities → ACTIONS → Deactivate |
| Employee leaving organization | Disable (set Inactive) | HR & Compliance → Facility Users → Edit user |
| Duplicate patient record | Ask Medipyxis support to consolidate | Medipyxis support |
