---
id: orders-dme-overview
title: Orders & DME overview
module: orders-dme
audience: [clinician, admin]
roles: [clinician, medical_director, admin]
type: concept
estimated_minutes: 3
last_reviewed: 2026-12-14
app_route: /facility/{facility_uuid}/patients/{patient_uuid}/orders-dme
tags: [orders, DME, laboratory, imaging, referrals, home-health]
---

# Orders & DME overview

Orders & DME is the per-patient hub for generating and tracking clinical orders that flow out of a visit — from durable medical equipment to outbound referrals. It opens from the Orders & DME tile on a patient's chart.

![Orders & DME — order types run as tabs across the top.](/assets/orders-dme/19-orders-dme-tabs.jpg)

*Orders & DME — order types run as tabs across the top.*

---

## Order types (tabs)

| Tab | Purpose |
| --- | --- |
| DME | Prescriptions for durable medical equipment: wound-care supplies, compression devices, mobility aids, and similar items. |
| Labs | Lab requisitions and specimen tracking. |
| Imaging | X-ray, MRI, ultrasound, and other imaging studies. |
| Referrals | Outbound referral orders to specialists (vascular, podiatry, wound care, etc.). |
| Home Health | Home health agency referrals and certifications. |

---

## How an order is placed and routed

On the tab for the order type, click New … Order (for example New Labs Order; on an empty tab the button reads Create … Order). Pick a recipient — one of your clinic's enabled vendors or a home health agency; the same list appears on every tab. Then choose the order form: the vendor's own form for that order type, or a Medipyxis standard order form when the vendor has none. Patient details and the recipient's contact details fill in from the chart.

When the form is filled in, you can:

- Save as Draft to finish it later.
- Send Fax or Send Email (under Send Options) to send the order PDF to the recipient.
- Submit to record the order as Submitted without sending it anywhere.

Sending by fax moves the order to Submitted.

Each order carries a status: Draft, Submitted, Received, Provisioned, Rejected, Canceled, or Needs Info.

---

## How orders connect to visits

- During a visit — the Orders & DME section (section 11) of the Visit Wizard has the same five tabs. You pick a recipient, fill in the order form, and send it by fax or email without leaving the visit. Show Previous Orders lists the patient's earlier orders.
- Standalone — open a patient's chart and go to Orders & DME to place or track orders outside a visit. This page shows all orders and results for the patient across all visits.
- Across your facility — Orders & DME in the sidebar opens one card per category (DME Orders, Laboratory, Imaging, Specialists, Home Health). Each card lists that category's orders for every patient in your facility, with status and search; click View to open an order. Manage Vendors on the same page opens your vendor network.
