---
id: orders-dme-create-dme-order
title: Create a DME order
module: orders-dme
audience: [clinician, admin]
roles: [clinician, medical_director, admin]
type: how-to
estimated_minutes: 4
last_reviewed: 2026-12-14
app_route: /facility/{facility_uuid}/patients/{patient_uuid}/orders-dme
tags: [orders, DME, durable-medical-equipment, prescription]
---

# Create a DME order

Generate a durable medical equipment prescription from the Orders & DME module or directly within the Visit Wizard.

---

## Before you start

- The patient must exist in your system.
- You must have prescribing authority or be creating the order on behalf of a supervising provider.
- Know the required equipment category and any payer-specific HCPCS codes.

---

## Steps

- Open Orders & DME. From the patient's chart open Orders & DME. You can also place the order without leaving a visit, in the Orders & DME section (section 11) of the Visit Wizard.
- Select the DME tab.
- Click New DME Order. If the patient has no DME orders yet, the button reads Create DME Order.

![DME order creation form — fill fields from top to bottom.](/assets/orders-dme/21-dme-order-form.png)

*DME order creation form — fill fields from top to bottom.*

- Select the recipient. In Select recipient for DME Order, search for and choose a vendor or a home health agency, then click Continue. The list shows the vendors enabled for your clinic and your home health agencies.
- Choose the form. In Choose custom form, pick the order form to use. You see the vendor's own forms for DME. If the vendor has none, you get a Medipyxis standard order form.
- Check the details that fill in automatically. Fields that match the chart fill in for you, such as the patient's name, date of birth, address, MRN and insurance, the recipient's fax and phone, and the ordering provider's NPI. Confirm them.
- Complete the order. Enter the equipment or supplies, quantity, length of need, the diagnosis or ICD-10 code(s) that support medical necessity, and any HCPCS code(s) you know. Add any special fitting instructions or delivery requirements. The exact fields depend on the form you chose.
- Save or send. Click Save as Draft to finish it later. To send it, confirm the fax number or email address under Send Options and click Send Fax or Send Email. The recipient gets the order as a PDF. Sending by fax moves the order to Submitted. Submit records the order as Submitted but does not send it. After you send or submit, you are asked whether you want to add another order.

---

## Result

The DME order appears in the DME tab with its status: Draft until it is faxed or submitted, then Submitted → Received → Provisioned as the vendor works it. The order is linked to the patient record for tracking.

DME orders for Medicare beneficiaries must include an ICD-10 code, duration of need, and ordering provider NPI. Missing any of these fields may result in a denied claim.

---

## Troubleshooting

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| Patient not found | Patient not yet created | Add the patient via Referral Intake or the Patients module |
| No vendors or agencies in the recipient list | No vendors are enabled for your clinic and no home health agencies have been added | Ask your admin to set up vendors with Manage Vendors on the Orders & DME page, or click Add home health agency in the recipient list |
| "No order form is available" message | The standard order form could not be loaded | Report it to support. Don't send the order by hand |
| No Send via Fax option | Fax is not enabled for your organization | Use Send via Email |
