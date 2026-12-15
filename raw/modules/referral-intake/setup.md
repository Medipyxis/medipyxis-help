---
id: modules-referral-intake-setup
title: Configure Referral Intake for your facility
module: referral-intake
audience: [admin]
type: how-to
estimated_minutes: 6
last_reviewed: 2026-12-15
---

# Configure Referral Intake for your facility

Most of Referral Intake does not have a separate setup wizard. What you can configure is which roles can see the feature.

---

## Who can open Referral Intake

Open **Organization Role Config** from the Administrator hub. That page turns features on or off per role for an organization. Only organization admins can use it, and you can save changes for the organization of the facility you are working in. It does not set fax numbers, SLA timers, OCR thresholds, payer catalogs, or auto-assignment rules.

1. Open the **Administrator** hub and click **Organization Role Config**.
2. Find the row for the role and check or clear the **Referral Intake** box.
3. Click **Save Changes**.

The roles in the grid are admin, clinical manager, medical director, clinician, referral coordinator, BD rep, BD manager, finance (AP), vendor coordinator, and biller.

The **Referral Intake** box controls both the Patient Intake board and the Fax Review Queue.

![Organization Role Config matrix with the Referral Intake column.](/assets/referral-intake/38-img1.png)

---

## Opening the queues

**Referral Intake** in the sidebar opens the **Patient Intake** board.

The **Fax Queue** button on the board opens the Fax Review Queue. You can also press ⌘K (Windows: Ctrl+K) and pick **Fax review queue**. Inbound faxes appear there once they have been received.

If a role cannot see Referral Intake, check that role's **Referral Intake** box in Organization Role Config.
