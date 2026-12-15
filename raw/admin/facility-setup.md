---
id: admin-facility-setup
title: Set up a facility in your first week
module: admin
audience: [admin]
type: how-to
estimated_minutes: 10
last_reviewed: 2026-12-15
---

# Set up a facility in your first week

Complete these tasks during the first week after a new facility goes live so that referrals, billing, and scheduling work correctly from day one.

---

## Before you start

- You need the admin role.
- Have the facility's main fax number, timezone, NPI, and Tax ID ready.
- New facilities (locations) are added by Medipyxis. To add a location, contact Medipyxis support.

---

## Steps

### 1. Confirm the facility is active

1. In the sidebar, click **Facilities**. The **Facility Management** page opens.
2. Find your facility on the **Active Facilities** tab and confirm it shows **Active** in the STATUS column.

![The Facility Management list. Confirm your facility shows Active in the STATUS column before proceeding.](/assets/admin/45-img1.png)

*The Facility Management list. Confirm your facility shows Active in the STATUS column before proceeding.*

### 2. Set the fax number

1. Navigate to **Facilities** in the sidebar.
2. In the **Actions** column next to your facility, click the **Edit** (pencil) icon.
3. Under **Contact Information**, enter the 10-digit fax number in the **Fax Number** field (no dashes or spaces required).
4. Click **Save Changes**.

The fax number entered here is the outbound caller ID shown to referring practices. Inbound faxes are routed via the Fax Center; this field does not change inbound routing.

### 3. Enter the facility NPI, Tax ID, and legal name

1. In the facility edit panel, under **Basic Information**, enter the facility **NPI Code** and **Tax Number**. Both are format-validated (NPI: 10 digits; Tax ID: 9 digits).
2. When you enter a valid 10-digit NPI, Medipyxis looks it up in the federal NPPES registry. If it is found, a **Found in federal NPPES registry** card appears. Click **Use this info** to fill in the **Legal / Billing Name**, address, and taxonomy, or click **Dismiss**.
3. If NPPES cannot confirm the NPI, a **Can't verify this NPI** notice appears and saving is blocked until you fix the NPI or click **Save anyway**. Double-check the number before you do.
4. Click **Save Changes**. The **Legal / Billing Name** is the name used for insurance claims and the clearinghouse.

### 4. Set the facility timezone

1. In the facility edit panel, choose the facility's **Timezone**. If the facility serves patients across more than one timezone, turn on **Multi-timezone service area**.
2. Click **Save Changes**.

### 5. Set billing defaults

1. In the sidebar, click **Billing Operations**, then click **Charge Master**.
2. Confirm the facility's charge rates on the **Insurance Charges** and **Self-Pay Charges** tabs and, under the **Templates** tab, the superbill templates for this facility.
3. See Billing Setup for full Charge Master and clearinghouse configuration.

---

## Result

Your facility is Active and has a fax number, a validated NPI/Tax ID and legal name, the correct timezone, and confirmed charge rates. Users can now be invited (see User Management).

---

## Troubleshooting

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| Facility shows **Inactive** in the list | The facility was deactivated | An admin, clinical manager, or medical director can open the **Deactivated Facilities** tab and click **Reactivate** in the facility's row |
| **Add Facility** button is gray | Adding a location is done by Medipyxis | Hover the button to see "Contact Medipyxis support to add a location", then contact Medipyxis support |
| NPPES cannot confirm the NPI | Number mistyped, or NPPES registry lag | Re-check the 10-digit NPI; you can still click **Save anyway** if it is correct |
