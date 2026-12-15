---
id: modules-crm-practice-vendor-order-forms
title: Add a practice to the CRM as a practice and a vendor, and link it to custom order forms
module: crm
audience: [bd, admin]
type: how-to
estimated_minutes: 5
last_reviewed: 2026-12-15
---

# Add a practice to the CRM as a practice and a vendor, and link it to custom order forms

In the CRM, practices and vendors are separate records, so one record can't be both. Add the organization under **Practices** for referral and relationship work. Add it under **Vendors** if it receives orders on its own paperwork. Then build that paperwork once in **Orders & DME → Manage Vendors → Form Builder** and link it to the vendor. When someone creates an order and picks that vendor, they're offered its forms. If it has none, they get the Medipyxis Standard Order Form.

---

## Before you start

- You need access to **CRM**. To build order forms, you also need access to **Orders & DME**.
- **Adding a vendor** is limited to an admin, a BD rep, a BD manager or a vendor coordinator. Anyone else gets an "Insufficient permissions" message when they click **Create Vendor**.
- **Adding a practice** is open to staff at the clinic unless your organization restricts it. If it does, the CRM shows a short note instead of the add option. Ask your admin.
- Decide which kind of record the organization needs:

| The organization… | Add it as | Order forms it can receive |
| --- | --- | --- |
| Refers patients to you, or you track the relationship | A practice | None. Practices don't receive orders, except home health agencies |
| Is a home health agency that receives your orders | A practice, with **Home Health** ticked | Your clinic's shared forms for the order type, or the Medipyxis Standard Order Form |
| Supplies products or services (DME, labs, imaging, specialists, pharmacy…) or needs its own order form | A vendor | Its own linked forms, plus your clinic's shared forms and the Medipyxis standard forms |

**Custom forms link only to vendors.** A practice record, including a home health agency, can't hold a form of its own. If an organization needs its own form, it must also exist as a vendor.

---

## Steps

### 1. Add the organization as a practice

1. Click **CRM** in the menu. Make sure **Practices** is selected at the top.
2. Click the blue + button next to Export Report. Its tooltip reads Add New Practice; on wider screens it also shows the word Add.
3. Fill in **Practice Name**, **Practice Address**, **City**, **State**, **ZIP Code** and **Phone Number**. These are required. Add **Specialty**, **Practice Type**, **Fax Number**, **Email Address** and **Stage** if you have them.
4. Tick any that apply: **Home Health**, **Primary Care (PCP)**, **Facility**.
5. Optionally add contacts.
6. Click **Add Practice**.

![Add New Practice dialog in the CRM.](/assets/crm/52-img1.png)

### 2. Add the organization as a vendor

1. In **CRM**, click **Vendors** at the top.
2. Click **+ Add Vendor**.
3. **Step 1 of 3: Identity.** Enter the **Vendor Name** (required). You can also add the legal name, DBA, NPI, EIN, vendor type, primary contact, contact email, phone and fax, address, and notes. Use the same name as the practice so staff recognize it. Click **Next**.
4. **Step 2 of 3: Vertical Participation.** Tick every vertical the vendor takes part in: **Amniotic**, **Biologic**, **PRP**, **DME**, **Supplies**, **Lab**, **Imaging**, **Specialist**, **Home Health**, **Pharmacy**, **IVR Tracking**, **Prior Auth Assist** or **Billing Service**. Pick at least one. You can fill in each vertical's details now or later. Click **Next**.
5. **Step 3 of 3: Review & Submit.** Under **Enable this vendor at**, tick each clinic where staff should be able to send it orders. Your current clinic is ticked already.
6. Click **Create Vendor**.

The vendor's page opens. Its **Clinics** tab lists the clinics where it is enabled. To enable it at another clinic later, switch to that clinic, open the vendor, and click **Add Spoke** on the **Spokes** tab.

![Add Vendor dialog.](/assets/crm/52-img2.png)

### 3. Build the custom order form and link it to the vendor

1. Click **Orders & DME** in the menu, then click **Manage Vendors**.
2. On **Vendor Management**, click **Form Builder**. To see the forms you already have, click **Request Forms**, then **Create New Form**.
3. Under **Form Settings**:
  - **Start from Template** (optional): load a pre-built form to customize.
  - **Form Name**: the name staff see when they pick a form.
  - **Form Type**: the kind of order, such as **DME - DME Supplier**, **Labs - Laboratory**, **Imaging - Imaging Center**, **Referrals - Specialist Practice** or **Home Health - Home Health Agency**.
  - **Linked Vendor**: pick the vendor you added in step 2. To offer the form to every vendor on that order type, pick **Shared — offered to every vendor on this form type** instead.
4. On the **Build Form** tab, add sections and drag fields onto the form. Mark the important fields as required. Use the **Preview** tab to check the result.
5. Click **Save Template**.

You can link several forms to the same vendor. In **Request Forms**, filter by vendor to see them, or use **Duplicate** and **Delete** to manage them.

Forms are built field by field. You don't upload the vendor's PDF. If the vendor needs documents attached, add a file upload field to the form.

![Create Vendor Request Form page with the form settings and form builder.](/assets/crm/52-img3.png)

### 4. See it when creating an order

1. Open the patient, click **Orders**, and pick the tab for the order type, such as **DME**.
2. Click **New DME Order** (the button follows the tab).
3. In **Select recipient for … Order**, search for the organization. Vendors are listed first, then **Home Health Agencies**. A vendor with linked forms shows how many, for example "(2 forms)".
4. Pick the vendor and click **Continue**.
5. In **Choose custom form**, pick the form to use. The vendor's default form, if it has one, is marked **Default**.

The list shows the vendor's own forms first, along with your clinic's shared forms and the Medipyxis standard forms for that order type. If none of those exist, the **Medipyxis Standard Order Form** is offered.

---

## Result

The organization appears in the CRM under both **Practices** and **Vendors**. When staff create an order and pick the vendor, its custom forms are offered.

---

## Troubleshooting

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| "Insufficient permissions" when you click **Create Vendor** | Your role can't add vendors | Ask an admin, BD rep, BD manager or vendor coordinator to add it |
| The vendor isn't in the order recipient list | It isn't enabled at this clinic | Open the vendor in CRM → Vendors and check the **Clinics** tab. Switch to this clinic and add a spoke to enable it here |
| The vendor isn't in **Linked Vendor** in the Form Builder | It isn't enabled at the clinic you're working in, or no **Form Type** is chosen yet | Pick the form type first, then check the vendor's clinics |
| Only the Medipyxis Standard Order Form is offered | No form is linked to this vendor, and no shared form exists for this order type | Build a form linked to the vendor (step 3) |
| A home health agency only gets shared forms | Agencies are practices, and forms can't be linked to practices | Add the agency under Vendors as well, link the form to the vendor, and pick the vendor entry when ordering |
| The organization appears twice in the recipient list | It's both a vendor and a home health agency | Pick the entry under **Vendors** to get its own forms |
| The CRM doesn't offer to add a practice | Your organization limits who can add practices | Ask your admin |
