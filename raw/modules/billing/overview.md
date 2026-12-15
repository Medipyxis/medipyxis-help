---
id: modules-billing-overview
title: Billing Operations overview
module: billing
audience: [billing]
type: concept
estimated_minutes: 5
last_reviewed: 2026-12-15
---

# Billing Operations overview

The **Billing Operations** module is the central surface for managing the full revenue cycle — from claim creation through payment reconciliation — within Medipyxis.

---

## Module layout

Open **Billing Operations** from the left menu. The page is titled **Billing Review & Management**. The buttons at the top right are **Refresh**, **Charge Master**, and the green **New Claim** button.

Four summary cards sit above the tabs: **Total Claims**, **Pending Submission**, **Total Revenue** (paid on claims, from ERAs), and **Outstanding AR**.

Below the cards, the module has four tabs:

| Tab | What it shows |
| --- | --- |
| **Overview** | **Signed visits with no claim** (when there are any), **Recent Claims**, **Quick Actions** (New Claim, Work Queue, Reports Center, A/R Aging, ERA / EOB, Stedi Actions, Payer Enrollment), **Performance Metrics** (Payment Rate, Denial Rate, Days in AR), an A/R aging breakdown, **Unbilled Aging**, a **Status Summary** of claims by Claim Status, and **Unsigned Records**. |
| **Claims** | All claims in the facility. Search by patient, claim number, or payer, and filter by payer, provider, status, and date range. |
| **Denials** | Denied claims, with their denial reason, category, appeal status, and deadline. |
| **Payments** | Electronic Remittance Advice (ERA) records received from the clearinghouse, matched against claims. |

![The Billing Operations landing page. The Overview tab is active by default.](/assets/billing/47-img1.png)

*The Billing Operations landing page. The Overview tab is active by default.*

---

## Clearinghouse integration

Medipyxis connects to **Stedi** as the clearinghouse for electronic claim submission (837P), eligibility checks (270/271), claim status (276/277), and remittance advice (835). A claim is sent to Stedi when you click **Submit Claim** on the claim form. Claim acknowledgments and ERAs come back from Stedi automatically: claim statuses update on the **Claims** tab, and ERAs appear on the **Payments** tab.

Your providers must be enrolled with each payer through Stedi before claims can flow. See Set up billing and the Stedi clearinghouse. Contact your practice administrator if submitted claims are not being accepted.

---

## Claim status lifecycle

Every claim moves through a defined sequence of statuses. Understanding this lifecycle helps you prioritize work and identify bottlenecks.

| Status | Meaning |
| --- | --- |
| **Draft** | Claim started but not yet complete. |
| **Pending** | Created from a signed visit, awaiting biller review. |
| **Needs Info** | A required field is missing or a validation error must be resolved before the claim can advance. |
| **Needs Coding** | The claim is waiting on CPT and ICD-10 codes. Open Coding Review to enter them. |
| **Coding Review** | Codes are entered and awaiting a second review. |
| **Pending Review** | The claim is awaiting biller review. |
| **Needs Provider** | The claim is waiting on an enrolled rendering provider before it can be submitted. |
| **Approved** | A biller reviewed the claim and marked it ready for export. |
| **Exported** | The claim has been exported as PDF or JSON and is ready to submit. |
| **Submitted** | The claim was sent to the clearinghouse. |
| **Accepted (Legacy)** | Accepted by the insurer. You don't set this status yourself. |
| **Rejected** | The claim was rejected and needs correction. |
| **Paid** | The payer adjudicated the claim and payment has been received and posted. |
| **Denied** | The payer denied the claim. It needs an appeal or an adjustment. |
| **Appealed** | An appeal has been filed on a denied claim. |
| **Cancelled** | The claim is cancelled and will not be submitted. |

Separately from this system lifecycle, billers set a **Claim Status** on each claim in the Work Queue (Ready, Hold, Billed, Paid, Denied, Appealed, Write-Off, and more). That manual status is the biller's working state and is what most of the queue's filters and bulk actions operate on. A claim with the Claim Status **Hold** or **Void** is not sent to Stedi.

CMS requires that claims for Medicare beneficiaries be submitted within one year of the date of service. Use **Unbilled Aging** on the **Overview** tab to see open claims by date-of-service age before they reach your organization's filing deadline.

A claim can enter the **Denials** workflow at any point after submission if the payer returns a denial. The claim moves to **Denied** (and to **Appealed** if you file an appeal), while the denial's own appeal status tracks separately — see Denial Management.
