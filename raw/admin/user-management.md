---
id: admin-user-management
title: Invite users and manage facility access
module: admin
audience: [admin]
type: how-to
estimated_minutes: 7
last_reviewed: 2026-12-15
---

# Invite users and manage facility access

Add new staff to one or more facilities, assign the correct role, and send them a welcome email to set their password. Users are added one at a time from **HR & Compliance**.

---

## Before you start

- You need the admin role. Clinical managers, medical directors, and BD managers with access to HR & Compliance can also add users.
- Roles come from a fixed list in the form. What each role can see is set in **Administrator → Organization Role Config**. See Role Config.

---

## Add a user

1. Select the correct facility with **Switch Facility** in the header.
2. Navigate to **HR & Compliance** in the sidebar.
3. Open **New Employee Onboarding** to create a new user. The **Create New User** form opens on one page. (Use **Facility Users** to manage existing access.)
4. Complete the fields:

| Field | Notes |
| --- | --- |
| First Name, Last Name, Email, Phone Number | Required |
| Middle Initial, Job Title, Gender, Date of Birth, Preferred Language, Timezone, Address | Optional for most roles |
| Role | Required. Administrator, Clinical Manager, Medical Director, Clinician, Referral Coordinator, Business Development Representative, Business Development Manager, Finance/Accounts Payable, Vendor Coordinator, or Biller |
| Facility Assignment | Required, multi-select — a user can be assigned to more than one facility in a single save |
| Manager, Status | Optional |
| Training Status | Not Started / In Progress / Completed |

5. For clinical roles (for example Clinician, Clinical Manager, Medical Director), additional **provider fields** appear — Profession Title, Print Name, Initials, and the **Provider Professional Information**, DEA, tax, and signature sections. **NPI Number** appears, and is required, when the Profession Title is MD, DO, NP, PA, or DPM. For the Clinician role, Profession Title, Print Name, Initials, and the address are required. These fields are hidden for non-clinical roles (referral coordinator, BD rep, BD manager, biller, finance).
6. Click **Create User.** The user is created across all assigned facilities and receives a welcome email with a link to set their password.

![The HR & Compliance hub. Use Facility Users to manage access for existing staff, and New Employee Onboarding to create a new user.](/assets/admin/46-img1.png)

*The HR & Compliance hub. Use Facility Users to manage access for existing staff, and New Employee Onboarding to create a new user.*

---

## Assign or change a role after invite

1. Navigate to **HR & Compliance → Facility Users** (or **Administrator → User Management**).
2. Find the user by name, email, or job title using the **Search Users** field. You can also filter by **Status** and **Facilities**.
3. Click the **Edit user** (pencil) icon in their row. The **Edit User Profile** form opens.
4. Change the **Role** (or **Facility Assignment**) and click **Save Changes**.

Changing a role takes effect on the user's next page load. If you demote a user from admin, they lose access to HR & Compliance and Administrator screens.

---

## Result

New users appear in **Facility Users**. Once they set their password, their status becomes active. If a user does not receive or use the email, click **Resend welcome email** (send icon) in their row.

---

## Troubleshooting

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| **Create User** stays disabled | First Name, Last Name, or Email is empty | Fill in the required fields; other required fields are flagged when you save |
| Invite email not received | Email landed in spam, or typo in address | Check spam; correct the email via **Edit user** if needed, then click **Resend welcome email** |
| "A user with email … already exists" on create | User already exists | Open the existing user from **Facility Users** and add the facility under **Facility Assignment** instead of creating a new record |
| Provider fields (NPI) not showing | Role is not a clinical role, or Profession Title does not require an NPI | Set a clinical role first; choose a Profession Title such as MD, DO, NP, PA, or DPM to show **NPI Number** |
| "User created, but … welcome email failed to send" | The email could not be sent at save time | Click **Resend welcome email** in the user's row on **Facility Users** |
