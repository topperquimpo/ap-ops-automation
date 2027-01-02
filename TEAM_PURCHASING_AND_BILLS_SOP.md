# Team Purchasing and Bills Standard Operating Procedures (SOP)

I built these everyday Standard Operating Procedures (SOP) so any brand-new teammate, Department Head, Finance teammate, Chief Financial Officer (CFO), or Operations teammate can request purchases, approve spend, and catch risky vendor bills on day one without guessing where to click.

For the full Field System of Record showing which app controls every field and status code, see `FIELD_SYSTEM_OF_RECORD.md`.

## How Our Tools Fit Together (20-Second Overview)

* **Slack:** The everyday front door where employees submit purchase requests (`#fin-ap-requests`), approvers click **Approve** or **Decline** (`#fin-ap-approvals`), and Operations sees instant error alarms (`#alert-ops-errors`).
* **n8n and Python:** The behind-the-scenes automation engine that screens requests, checks vendor bills with strict Python math (never Artificial Intelligence (AI) guessing), and sends approval cards to Slack.

* **Airtable:** Holds four simple tracking tables: live purchase requests (`Purchase_Request_Intake`), a duplicate-bill fingerprint check (`Idempotency_Hash_Registry`), a permanent history log (`Immutable_Audit_Log`), and Finance's follow-up list (`Exception_Queue`).
* **Ramp:** Holds draft vendor bills, approved vendor records, Purchase Orders (POs), delivery receipts, and vendor credits that the daily bill checker reads automatically.

* **QuickBooks Online (QBO):** Holds the official company accounting books where Finance records approved bills and vendor credits by hand after Slack sign-off.
* **Google Sheets:** Holds the three-tab monthly close workbook (`Inputs`, `Workings`, `Outputs`) that confirms every dollar across Ramp, Airtable, and QuickBooks Online (QBO) matches to a $0.00 difference.

## Three Non-Negotiable Safety Rules Before You Start

1. **Never put tax or bank details in Slack or the purchase form.** Never type or upload Form W-9 tax forms, Tax Identification Numbers (TINs), Social Security Numbers, or bank account and routing numbers anywhere in Slack or the intake form. Finance collects those strictly through secure vendor onboarding outside Slack.
2. **Never trust an emailed bank-account change.** If a vendor emails saying they switched bank accounts or wire instructions, stop payment immediately. Never reply to the email thread to double-check. Call the vendor using a previously verified phone number already saved on file to stop Business Email Compromise (BEC) scams.

3. **Never edit a waiting request directly in Airtable.** While an approval card is waiting in Slack, all nine fields on that request are locked. If anyone edits the row mid-wait, the built-in tamper check immediately freezes the request and fires a red alert in `#alert-ops-errors`.

## Jump Straight to Your Task

* **Need to buy software, equipment, or hire a contractor?** -> Use **Checklist 1**.
* **Got an Approve or Decline card in `#fin-ap-approvals`?** -> Use **Checklist 2**.

* **Need to clear a brand-new vendor hold?** -> Use **Checklist 3**.
* **Need to investigate a flagged bill or bank-change email?** -> Use **Checklist 4**.

* **Recording approved bills or closing the monthly books?** -> Use **Checklist 5**.
* **Saw an error alert in `#alert-ops-errors`?** -> Use **Checklist 6**.

## Who Owns What (Roles and Time Limits)

| Task | Who Does It | Where It Happens | Time Limit and Backup |
| :--- | :--- | :--- | :--- |
| Submit a purchase request | Any Employee | Slack `#fin-ap-requests` (pinned bookmark) | Before buying or signing with a vendor |
| Approve spend ($1,000.00 to $9,999.99) | Department Head | Slack `#fin-ap-approvals` | 24 hours (auto-declines if unanswered) |
| Approve spend ($10,000.00+) | Finance (Controller) and Chief Financial Officer (CFO) | Slack `#fin-ap-approvals` | 48 hours (auto-declines if unanswered) |
| Clear new-vendor Form W-9 holds | Finance (Controller) | Secure onboarding portal + Airtable `Exception_Queue` | Within 1 business day |
| Review daily clean vendor bills | Finance (Controller) | Slack `#fin-ap-approvals` | 24 hours (auto-freezes in `Exception_Queue`) |
| Record approved bills and close month | Finance (Controller) | QuickBooks Online (QBO) + Google Sheets | Monthly close schedule |
| Investigate workflow error alarms | Operations | Slack `#alert-ops-errors` + n8n | Same business day |

## Checklist 1: Submit a New Purchase Request

**Who:** Any Employee | **Where:** Slack `#fin-ap-requests` | **Time Needed:** Under 1 minute

- [ ] Open Slack channel `#fin-ap-requests` and click the pinned **Submit Purchase Request** bookmark at the top of the channel (no scrolling needed).
- [ ] Fill in all **7 required fields** accurately:

  1. **Requestor Name:** Your full name.
  2. **Vendor Name:** Official name of the company you want to pay.

  3. **New Vendor:** Select `Yes` if the company has never paid this vendor before, or `No` if they are already an approved vendor.
  4. **Department:** Choose `Operations`, `Marketing`, `Engineering`, or `Finance`.

  5. **Item or Service Description:** Short description of what you are buying and why the team needs it (never include tax numbers or bank details).
  6. **Amount in Dollars:** Exact total cost greater than $0.00 (for example, `1500.00`).

  7. **Needed By Date:** Target date in `YYYY-MM-DD` format.
- [ ] Click **Submit Purchase Request** once (clicking twice triggers the duplicate blocker automatically).

- [ ] Watch `#fin-ap-requests` for your automatic receipt showing what happens next:
  * **Brand-new vendor (`New Vendor = Yes`):** Pauses automatically so Finance can collect Form W-9 tax paperwork safely outside Slack before spend approval begins.

  * **Under $1,000.00 (existing vendor):** Clears automatically as a pre-approved expense with no Purchase Order (PO) needed.
  * **$1,000.00 to $9,999.99 (existing vendor):** Routes to your Department Head in `#fin-ap-approvals` (24-hour window).

  * **$10,000.00 or more (existing vendor):** Routes to Finance and the Chief Financial Officer (CFO) in `#fin-ap-approvals` (48-hour window).

**Done When:** You see your confirmation receipt, approval notice (with a `PO-REQ-XXXX` number for requests of $1,000.00 or more), or new-vendor hold update in `#fin-ap-requests`.

## Checklist 2: Approve or Decline a Spend Request or Vendor Bill

**Who:** Department Head, Finance (Controller), or Chief Financial Officer (CFO) | **Where:** Slack `#fin-ap-approvals` | **Time Limit:** 24 hours (Department Head requests and daily bills) or 48 hours ($10,000.00+ requests)

- [ ] Open Slack `#fin-ap-approvals` when a new approval card arrives (or check the combined **9:00 AM Pacific** daily reminder if any request has been waiting more than 24 hours).
- [ ] Confirm the vendor name, dollar amount, department, and business purpose make sense and fit your budget.

- [ ] **Do not edit the Airtable row while deciding.** If an amount or vendor needs to change, click **Decline** and ask the employee to submit a fresh, accurate request.
- [ ] Click **Approve** to authorize the spend (for purchase requests, this creates a `PO-REQ-XXXX` number and queues it for Ramp; for daily vendor bills, this clears the bill for Finance to record in QuickBooks Online (QBO)).

- [ ] Click **Decline** if the spend is out of budget, unclear, or needs correction (declined requests notify `#fin-ap-requests`; declined bills freeze automatically in `Exception_Queue`).

**Done When:** You clicked **Approve** or **Decline** before the 24-hour or 48-hour timer expires, and the Slack card records your decision.

## Checklist 3: Onboard a Brand-New Vendor Safely (Clearing a New-Vendor Hold)

**Who:** Finance (Controller) | **Trigger:** `HOLD_NEW_VENDOR` alert in `#fin-ap-approvals` and new row in Airtable `Exception_Queue` (`NEW_VENDOR_MISSING_W9`) | **Time Limit:** Within 1 business day

- [ ] Open Airtable `Exception_Queue` and find the open row marked `NEW_VENDOR_MISSING_W9`.
- [ ] Send the vendor a secure onboarding link outside Slack (through Ramp or encrypted email portal) to collect their signed Form W-9 tax document and banking details.

- [ ] Verify the vendor's tax classification (for Internal Revenue Service (IRS) Form 1099-NEC (Nonemployee Compensation) tracking) and confirm bank details by phone if anything looks unusual.
- [ ] Add the approved vendor into Ramp with Form W-9 marked on file.

- [ ] Update the row in Airtable `Exception_Queue` from `OPEN_HOLD` to `RESOLVED_RELEASED`, and let the employee know in `#fin-ap-requests` that they can submit their request with `New Vendor = No`.

**Done When:** Form W-9 is stored securely outside Slack, the vendor is active in Ramp, and the `Exception_Queue` row reads `RESOLVED_RELEASED`.

## Checklist 4: Investigate a Flagged Vendor Bill or Bank-Change Email

**Who:** Finance (Controller) | **Trigger:** Red hold alert in `#alert-ops-errors` and open row in Airtable `Exception_Queue` (or suspicious vendor email) | **Time Limit:** Before paying the bill

- [ ] Open Airtable `Exception_Queue` and check the `hold_reason` column plus the short summary explaining why Python paused the bill:
  * **`MISSING_W9`:** Stop payment until a signed Form W-9 is collected outside Slack (paying without Form W-9 risks mandatory 24 percent federal backup withholding).

  * **`UNAPPROVED_VENDOR`:** Confirm whether the vendor is legitimate and complete **Checklist 3** before accepting any bill.
  * **`DUPLICATE_INVOICE`:** Compare the vendor and invoice number against `Idempotency_Hash_Registry` and past bills. If it is a duplicate, mark `Exception_Queue` as `REJECTED_CANCELLED` and notify the vendor.

  * **`NO_PO_OR_RR`:** Confirm whether an approved Purchase Order (PO) and delivery receipt exist in Ramp before releasing the bill.
  * **`PRICE_VARIANCE_EXCEEDED`:** Recurring monthly bills allow up to +/- 5.0 percent variance, and three-way Purchase Order (PO) bills must match within $0.01. Contact the vendor to request a corrected invoice or credit memo.

  * **`MID_WAIT_TAMPER_DETECTED`:** Someone edited an Airtable purchase row while an approval card was waiting in Slack. Verify what changed with the employee and Operations, cancel the altered row, and require a clean new submission.
- [ ] **Mandatory Business Email Compromise (BEC) Check:** If any vendor emails asking to change bank routing or account numbers, freeze payment immediately and call a verified phone number you already had on file before approving any change.

- [ ] Once resolved, update `resolution_status` in `Exception_Queue` to `RESOLVED_RELEASED` (fixed and ready) or `REJECTED_CANCELLED` (permanently blocked).

**Done When:** Every `OPEN_HOLD` item in `Exception_Queue` has a documented fix and updated status, with zero unverified payments released.

## Checklist 5: Record Approved Bills and Run the Month-End Close

**Who:** Finance (Controller) | **Where:** QuickBooks Online (QBO) and Google Sheets | **Schedule:** After Slack bill approval and at month-end

- [ ] Confirm the bill shows `SLACK_APPROVED` in Airtable `Immutable_Audit_Log` (no automation ever moves real bank cash).
- [ ] Enter the approved bill in **QuickBooks Online (QBO)** using the correct expense category (such as `6100 Cloud Hosting and Infrastructure`, `6200 Security and Compliance Audits`, `6300 Contract Design and Creative Services`, or `6400 Recruiting and Talent Acquisition`) and apply any vendor credit memos so the open balance matches the net amount owed.

- [ ] At month-end, update the **`Inputs`** tab of the three-tab Google Sheets close workbook with current extracts from Ramp (draft bills and vendor credits), Airtable (approvals and holds), and QuickBooks Online (QBO) (open balances).
- [ ] Check the **`Workings`** and **`Outputs`** tabs to confirm:

  * Approved net bills (Ramp minus credits) equal QuickBooks Online (QBO) open balances with **$0.00 variance**.
  * Any unpaid held bills (such as `MISSING_W9`) are tracked properly as month-end accruals without releasing cash.

  * Eligible contractor totals are tracked against the Internal Revenue Service (IRS) Form 1099-NEC (Nonemployee Compensation) reporting threshold ($2,000 for 2026 payments; $2,100 for 2027 payments).

**Done When:** The `Outputs` tab shows $0.00 variance across all three systems and Finance signs off on the monthly close.

## Checklist 6: Respond to an Error Alarm in `#alert-ops-errors`

**Who:** Operations | **Trigger:** Automated alert posted in Slack `#alert-ops-errors` | **Time Limit:** Same business day

- [ ] Read the alert message in `#alert-ops-errors` to tell which type of event fired:
  * **Policy block (normal failsafe working):** Duplicate submission blocked, invalid input ($0 or blank fields), mid-wait tamper halt, or daily bill check hold. Confirm the matching row appears in `Immutable_Audit_Log` or `Exception_Queue` and alert Finance if human follow-up is needed.

  * **Workflow failure (`Automated Workflow Failure Alert`):** Click the execution link in the Slack message to inspect the exact failing step and error text.
- [ ] Fix any connection issue (such as an expired login token or temporary app outage) and run a quick test to verify clean requests flow normally.

- [ ] Never paste passwords, tokens, tax forms, or bank numbers into `#alert-ops-errors` while troubleshooting.

**Done When:** Any broken connection is restored, normal traffic flows cleanly, and Finance has visibility into any paused items.

## Common Day-1 Questions

* **I accidentally submitted the same purchase form twice. Did I break anything?**
  No. Every submission gets a unique digital fingerprint (even if you added extra spaces or changed capitalization). The second click is blocked automatically, logged in `Immutable_Audit_Log`, and never creates a duplicate Purchase Order (PO).

* **My purchase is under $1,000.00. Do I still get a Purchase Order (PO) number?**
  No. Purchases from $0.01 to $999.99 with an already-approved vendor clear automatically as `PRE_APPROVED_EXPENSE` so small everyday purchases do not wait in an approval queue.

* **My approval request expired after 24 or 48 hours. What do I do?**
  Unanswered requests auto-decline cleanly so forgotten approvals cannot be clicked accidentally weeks later. Submit a fresh request in `#fin-ap-requests` and tag your approver if it is time-sensitive.

* **Why does my approved request say `PENDING_RAMP_CREATION`?**
  In this portfolio setup, the system uses a Ramp demo environment rather than a live company corporate card account, so approved requests stop cleanly at the Ramp handoff queue.

* **A vendor emailed me a copy of their Form W-9 or new bank account. Can I drop it in `#fin-ap-approvals`?**
  Never. Keep all tax documents and banking numbers strictly out of Slack, and forward the request to Finance so they can verify it safely through **Checklist 3** or **Checklist 4**.
