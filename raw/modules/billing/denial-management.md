---
id: modules-billing-denial-management
title: Manage claim denials and appeals
module: billing
audience: [billing]
type: how-to
estimated_minutes: 8
last_reviewed: 2026-12-15
---

# Manage claim denials and appeals

Triage a denied claim, work and track an appeal, and close the denial record when the payer renders a final decision.

---

## Before you start

- A claim has been submitted and returned with a denial.
- You have the denial reason code and remittance advice from the payer or ERA.
- You have the biller role, or admin.

---

## Denial appeal status reference

Every denial record carries an **appeal status**. These are the values Medipyxis tracks, roughly in order from initial triage through final resolution:

| Appeal Status | Meaning |
| --- | --- |
| **Not Started** | Denial received; no action taken yet. |
| **Needs Review** | A biller needs to review the denial and decide the response. |
| **In Research** | The denial reason is being researched. |
| **Pending Documentation** | Waiting on records/documentation to support the appeal. |
| **Pending Provider Input** | Waiting on the provider for clinical input. |
| **Ready to Appeal** | The appeal is prepared and ready to send. |
| **Appeal Submitted** | The appeal has been sent to the payer. |
| **Under Payer Review** | The payer is reviewing the appeal. |
| **Additional Info Requested** | The payer requested more information. |
| **Appeal Accepted** | The payer accepted the appeal. |
| **Appeal Denied** | The appeal was denied by the payer. |
| **Claim Corrected and Resubmitted** | The claim was corrected and resubmitted rather than formally appealed. |
| **Closed – No Further Action** | Denial closed; nothing further to do. |
| **Closed – Written Off** | Denial closed and the balance written off. |

The list also shows **Not Appealed (legacy)** and **Appeal Approved (legacy)**. Don't choose them for new work; use the statuses above.

---

## Steps — triage a denial

1. **Open the Denials view.** In **Billing Operations**, open the **Denials** tab. The **Denial Management** table lists each denial with **Patient**, **Claim #**, **Denial Reason**, **Category**, **Appeal Status**, and **Deadline**.

![The Denials view. The Appeal Status column shows the current stage for each denial. Items in Not Started or Needs Review need attention first.](/assets/billing/49-img1.png)

*The Denials view. The Appeal Status column shows the current stage for each denial. Items in Not Started or Needs Review need attention first.*

2. **Identify priority denials.** Use the **Appeal status filter** to find items that have not been actioned (for example **Not Started** or **Needs Review**). Click **Export CSV** to work the list in a spreadsheet.
3. **Open the denial record.** Click the eye icon (**View / update denial**) on the row. The **Denial / Appeal Workflow** window opens with the claim number and patient, an **Appeal status** section, and **Notes**. Review:
  - The denial reason and category shown in the table, plus the ERA or payer correspondence.
  - The original claim's date of service, procedure codes, and diagnosis codes (open the claim from the **Claims** tab).
  - Any previous appeal history in the denial notes.
4. **Set status to Needs Review.** In **Appeal status**, select **Needs Review** and click **Save**. This signals to other billers that the denial is being worked.
5. **Determine the root cause.** Common denial categories and typical responses:

| Denial Category | Typical Response |
| --- | --- |
| Missing or invalid documentation | Request records; set **Pending Documentation** |
| Medical necessity | Gather clinical support; set **Pending Provider Input**, then **Ready to Appeal** |
| Duplicate claim | Verify and void the duplicate; **Claim Corrected and Resubmitted** or close |
| Timely filing | Gather proof of timely filing (clearinghouse timestamps); set **Ready to Appeal** |
| Coding error | Correct the codes and resubmit; **Claim Corrected and Resubmitted** |
| Authorization missing | Obtain retroactive auth if available; otherwise **Closed – No Further Action** with a note |

---

## Steps — work and submit an appeal

6. **Gather supporting documentation.** Collect the payer's denial EOB/ERA detail, clinical notes supporting medical necessity, and any payer-specific appeal form. Set the status to **Pending Documentation** while you collect these.
7. **Prepare the appeal.** Write the appeal narrative in a denial note: type it in **Add denial/appeal follow-up note…** and click **Add note**. Reference the claim number, date of service, denial reason code, and the clinical or regulatory basis for the appeal. Each note is saved with your name and the time. When ready, set the status to **Ready to Appeal**.
8. **Submit the appeal to the payer.** Send the appeal package through the payer's channel (portal, fax, or mail) and record the confirmation number in a note.
9. **Set status to Appeal Submitted** and record the submission date in a note. Move it to **Under Payer Review** while you wait, and to **Additional Info Requested** if the payer asks for more. For a denial in **Not Started**, you can also click the send icon (**Mark appeal submitted**) on the row.

Medicare first-level redeterminations must be filed within 120 days of the initial denial; second-level reconsiderations within 180 days. Medipyxis does not calculate appeal deadlines for you — track them in the denial notes.

---

## Steps — track to resolution

10. **Record the payer's decision.**
  - Accepted → set **Appeal Accepted**. The claim should reprocess for payment and post through an ERA.
  - Denied → **Appeal Denied**; decide whether a further level of appeal or a correction is warranted.
  - Corrected instead of appealed → **Claim Corrected and Resubmitted**.
11. **Close the denial.** When no further action is warranted:
  - Resolved, nothing more to do → **Closed – No Further Action**.
  - Balance written off → **Closed – Written Off**.

---

## Result

The denial record reflects the current appeal status and a full notes trail. Closed denials stay in the Denials list; use the **Appeal status filter** to show only the stage you want.

Do not set a denial to **Closed – Written Off** without supervisor approval. Write-offs affect your facility's net collection rate and are reviewed in reporting.

Review the **Claims Reports** in the Reports Center periodically to spot systemic issues — for example, a payer consistently denying a specific modifier — that can be corrected upstream at the coding level.

---

## Troubleshooting

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| A denied claim is not on the Denials tab | No denial record exists for that claim | Find the claim on the **Claims** tab (status **Denied**) and contact Medipyxis support |
| Denial shows **Appeal Accepted** but no ERA payment received | Payer reprocessing is pending | Wait for the next ERA, then check the **Payments** tab |
