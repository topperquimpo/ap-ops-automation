# Field System of Record: Accounts Payable (AP) and Monthly Close Data Ownership

When six tools work together on company spending (Slack, n8n with Python, Airtable, Ramp, QuickBooks Online (QBO), and Google Sheets), even one unclear field rule can cause duplicate bills, silent dollar edits, or month-end math mismatches. I built this Field System of Record to map out which app owns every key piece of data, what one row means in all four Airtable tables, and where every built-in failsafe sits.

For step-by-step daily checklists for Employees, Department Heads, Finance, the Chief Financial Officer (CFO), and Operations, see `TEAM_PURCHASING_AND_BILLS_SOP.md`.

## The 5-Step Journey of One Purchase and Bill

Following one purchase from start to finish makes every table and ownership rule below easy to see:

1. **Step 1 (Employee Submits Request in Slack):** An employee clicks the pinned form in `#fin-ap-requests` and enters seven required details. Before anything saves, the automation checks for blank fields, invalid dollar amounts, or duplicate clicks.
2. **Step 2 (Policy Routing and Human Approval):** Clean requests follow strict priority rules: new vendors pause for Form W-9 tax paperwork, existing-vendor purchases under $1,000.00 auto-clear, $1,000.00 to $9,999.99 routes to a Department Head (24-hour timer), and $10,000.00+ routes to Finance and the Chief Financial Officer (CFO) (48-hour timer).
3. **Step 3 (Tamper Check and Purchase Order (PO) Handoff):** Right after someone clicks **Approve**, the workflow re-reads Airtable to confirm none of the nine locked fields were edited while waiting. If clean, it assigns `PO-REQ-XXXX`, marks `PENDING_RAMP_CREATION`, and writes a permanent receipt to `Immutable_Audit_Log`.
4. **Step 4 (Daily Python Bill Check Against Ramp):** Every morning at **9:00 AM Pacific** (or on demand), Workflow 2 reads Ramp Draft Bills, Vendors, Purchase Orders (POs), Item Receipts, and Vendor Credits. Pure Python rules check duplicate fingerprints, vendor approval, Form W-9 status, credits, and price variance before sending clean bills one by one to `#fin-ap-approvals` (24-hour timer).
5. **Step 5 (Official Books and $0.00 Variance Close):** Finance records Slack-approved bills and credits into **QuickBooks Online (QBO)** expense accounts (`6100` to `6400`), then ties Ramp, Airtable, and QuickBooks Online (QBO) together in the three-tab Google Sheets close workbook (`Inputs`, `Workings`, `Outputs`) to confirm $0.00 variance.

## What One Row Represents in Every Table (All 4 Airtable Tables Plus Connected Tools)

A common question is why this setup uses **four Airtable tables** instead of one giant spreadsheet. Separating live work, duplicate memory, Finance's follow-up list, and permanent audit history keeps everyday views simple while protecting the books from accidental edits.

| Tool and Table | What 1 Row Represents | How Duplicates Are Caught | Who Uses It |
| :--- | :--- | :--- | :--- |
| **Airtable `Purchase_Request_Intake`** (14 fields) | 1 employee purchase request and its live approval status | Unique digital fingerprint (`Submission Idempotency Key`) built from cleaned request fields | Automation writes; Finance and Operations view |
| **Airtable `Idempotency_Hash_Registry`** (6 fields) | 1 unique vendor bill fingerprint already seen by the daily checker | Matches fingerprint (`vendor_id` + cleaned `invoice_number` + exact cents) plus `ramp_bill_id` | Automation reads and writes automatically |
| **Airtable `Immutable_Audit_Log`** (5 fields) | 1 permanent, never-edited timestamped event (approval, block, hold, or decline) | Append-only history book (rows are never edited or deleted) | Finance and auditors review anytime |
| **Airtable `Exception_Queue`** (7 fields) | 1 risky or paused item that needs human Finance follow-up | Tracks each open hold by vendor, invoice or request reference, and `hold_reason` | Finance's active action list |
| **Ramp** (5 read-only data feeds) | Approved vendors, draft vendor bills, Purchase Orders (POs), item receipts, and vendor credits | Matched by Ramp bill number, Purchase Order (PO) reference, and vendor code | Read-only source for Workflow 2 |
| **QuickBooks Online (QBO)** | Official accounting bills and vendor credits coded to expense accounts (`6100` to `6400`) | Verified against Slack-approved rows before manual entry | Finance (official books of record) |
| **Google Sheets** (`Inputs`, `Workings`, `Outputs`) | Monthly close tie-out comparing Ramp, Airtable, and QuickBooks Online (QBO) | Formula-driven variance check proving net approved payable equals open QuickBooks Online (QBO) balance | Finance at month-end |

## Where Every Built-In Failsafe Sits

I mapped out the biggest ways company money or accounting records break under stress and built a concrete check for each one:

| Stress Scenario | Built-In Failsafe | Result for the Team |
| :--- | :--- | :--- |
| **Accidental double-click or extra-space repeat** | Cleans text, creates a unique digital fingerprint, and checks Airtable before saving | Blocks duplicate purchase requests and logs `DUPLICATE_SUBMISSION_BLOCKED` to `#alert-ops-errors` |
| **$0.00, negative amount, bad date, or blank field** | Front-door validation rejects bad inputs before routing to any human | Auto-marks `DECLINED`, logs to `Immutable_Audit_Log`, and alerts `#alert-ops-errors` |
| **Brand-new vendor missing tax paperwork** | Checks `New Vendor = Yes` before dollar-tier routing | Halts spend as `HOLD_NEW_VENDOR` and queues `NEW_VENDOR_MISSING_W9` in `Exception_Queue` |
| **Someone edits a waiting request in Airtable** | Re-reads Airtable after approval click and compares all **9 locked fields** | Freezes approval (`SYSTEM_TAMPER_HALT`), logs `MID_WAIT_TAMPER_DETECTED`, and fires `#alert-ops-errors` |
| **Same vendor bill submitted twice in Ramp** | Compares bill fingerprint against `Idempotency_Hash_Registry` | Skips harmless repeat scans of the same bill; blocks duplicate invoices across different bills (`DUPLICATE_INVOICE`) |
| **Vendor overcharges on recurring or Purchase Order (PO) bill** | Pure Python checks +/- 5.0 percent on recurring monthly bills and $0.01 exact match on three-way Purchase Order (PO) bills | Halts overbilled invoices (`PRICE_VARIANCE_EXCEEDED`) before Finance ever sees an approval button |
| **Unapplied vendor credit missed on payment** | Workflow 2 pulls Ramp Vendor Credits and subtracts unapplied credits automatically | Calculates exact net payable so the team never overpays when a credit memo exists |
| **Approver forgets to click a Slack card** | 24-hour timeout (Department Head requests and daily bills) and 48-hour timeout ($10,000.00+ requests), plus daily 9:00 AM Pacific reminder | Stale approvals auto-decline or freeze cleanly instead of lingering open indefinitely |
| **Unexpected app outage or workflow crash** | Separate Global Workflow Error Alert retries up to 3 times and posts failing step details | Operations sees the exact broken step in `#alert-ops-errors` with zero secrets exposed |
| **Vendor email requesting a bank-account change** | Documented mandatory human phone verification rule in `TEAM_PURCHASING_AND_BILLS_SOP.md` | Stops Business Email Compromise (BEC) fraud by verifying through a known phone number on file |

## Field Ownership Matrix (Which App Controls Every Key Field)

Every critical field has **one primary owner** so two tools never overwrite each other silently:

### Part 1: Purchase Request Intake (`Purchase_Request_Intake`)

| Field Name | Format | What It Stores | Primary Owner | Update Rule |
| :--- | :--- | :--- | :--- | :--- |
| `Request Number` | Auto-number | Sequential intake counter used to build `PO-REQ-XXXX` | Airtable | Generated automatically on row creation; never edited |
| `Submitted At` | Timestamp | Exact submission time used for the 24-hour stalled check | Airtable | Written automatically on creation |
| `Requestor Name` | Text | Full name of employee requesting spend | Intake Form | Locked once submitted (protected by 9-field tamper check) |
| `Vendor Name` | Text | Vendor company name | Intake Form | Locked once submitted (protected by 9-field tamper check) |
| `New Vendor` | Dropdown (`Yes` / `No`) | Flags whether tax onboarding is required first | Intake Form | Locked once submitted; `Yes` triggers `HOLD_NEW_VENDOR` |
| `Department` | Dropdown | `Operations`, `Marketing`, `Engineering`, or `Finance` | Intake Form | Locked once submitted |
| `Item or Service Description` | Long text | Business purpose of the purchase (zero tax or bank info) | Intake Form | Locked once submitted |
| `Amount in Dollars` | Currency | Requested purchase total (must be > $0.00) | Intake Form | Verified in exact integer cents against mid-wait tampering |
| `Needed By Date` | Date (`YYYY-MM-DD`) | Target date the team needs the purchase | Intake Form | Locked once submitted |
| `Submission Idempotency Key` | Fingerprint text | Unique digital fingerprint preventing duplicate intake rows | Workflow 1 | Calculated before saving; never edited by hand |
| `Status` | Strict dropdown | Live request stage (see exact values below) | Workflow 1 | Updated only by verified workflow transitions |
| `Approved By` | Text | Approver or exact system code (such as `SYSTEM_TAMPER_HALT`) | Workflow 1 | Captured from Slack approval click or system rule |
| `Purchase Order Number` | Text (`PO-REQ-XXXX`) | Approved spend reference code for requests of $1,000.00+ | Workflow 1 | Assigned strictly after clean human approval passes tamper check |
| `Ramp Purchase Order Sync Status` | Dropdown | `NOT_APPLICABLE` or `PENDING_RAMP_CREATION` | Workflow 1 | Marks approved requests ready for Ramp handoff |

### Part 2: Daily Bill Verification, Exceptions, and Permanent Audit Trail

| Airtable Table | Field Name | What It Stores | Primary Owner | Update Rule |
| :--- | :--- | :--- | :--- | :--- |
| `Idempotency_Hash_Registry` | `idempotency_hash` | Unique digital fingerprint of vendor + cleaned invoice number + cents | Workflow 2 | Written once per new bill; blocks duplicate invoices |
| `Idempotency_Hash_Registry` | `vendor_id`, `normalized_invoice_num`, `amount_usd`, `ramp_bill_id`, `match_verdict` | Exact bill identity, Ramp bill reference, and Python verdict | Workflow 2 | Distinguishes harmless re-scans from duplicate bills |
| `Exception_Queue` | `vendor_id`, `vendor_name`, `invoice_number`, `amount_usd` | Identifying details of the paused request or bill | Workflow 1 and 2 | Written automatically whenever a failsafe triggers a hold |
| `Exception_Queue` | `hold_reason` | Exact coded cause of the hold (see list below) | Workflow 1 and 2 | Tells Finance immediately why payment stopped |
| `Exception_Queue` | `plain_english_summary` | Clear human-readable note explaining what to check next | Workflow 1 and 2 | Helps Finance resolve the hold without reading code |
| `Exception_Queue` | `resolution_status` | `OPEN_HOLD`, `RESOLVED_RELEASED`, or `REJECTED_CANCELLED` | Finance (Controller) | Updated by Finance once the exception is resolved |
| `Immutable_Audit_Log` | `actor`, `vendor_id`, `invoice_or_po_ref`, `workflow_stage`, `notes` | Who acted, which vendor and document were touched, stage, and details | Workflow 1 and 2 | Strictly append-only; rows are never edited or deleted |

### Part 3: Downstream Accounting and Monthly Close Fields

| Field Name | Where It Lives | Primary Owner | Rule |
| :--- | :--- | :--- | :--- |
| Expense Account (`6100` to `6400`) | QuickBooks Online (QBO) and Google Sheets | Finance (Controller) | Coded manually after `SLACK_APPROVED` confirmation |
| Vendor Credit Amount | Ramp, QuickBooks Online (QBO), and Google Sheets | Ramp (source) -> Finance (applied) | Subtracted from gross bill so net payable matches open balance |
| Form W-9 On File and Form 1099-NEC (Nonemployee Compensation) Status | Secure vendor onboarding (outside Slack) + Google Sheets | Finance (Controller) | Tracks federal $2,000 (2026) / $2,100 (2027) thresholds and 24 percent backup withholding exposure |
| Reconciliation Variance | Google Sheets (`Workings` and `Outputs`) | Finance (Controller) | Formula tie-out proving Ramp approved net payable minus QuickBooks Online (QBO) open balance = $0.00 |

## Exact Status Labels, Hold Reasons, and Routing Rules

### 1. Purchase Request Routing Order (First Match Wins)

| Priority | Condition | Airtable Status | Slack Destination and Timer |
| :--- | :--- | :--- | :--- |
| 1 | Duplicate submission fingerprint | *(Blocked before intake write)* | `#alert-ops-errors` (`DUPLICATE_SUBMISSION_BLOCKED`) |
| 2 | Blank field, bad date, or amount <= $0.00 | `DECLINED` (`SYSTEM_VALIDATION_REJECT`) | `#alert-ops-errors` |
| 3 | `New Vendor = Yes` | `HOLD_NEW_VENDOR` | `#fin-ap-approvals` + `Exception_Queue` (`NEW_VENDOR_MISSING_W9`) |
| 4 | Existing vendor, $0.01 to $999.99 | `PRE_APPROVED_EXPENSE` (`AUTO_PRE_APPROVED_TIER_0`) | `#fin-ap-requests` confirmation (no Purchase Order (PO)) |
| 5 | Existing vendor, $1,000.00 to $9,999.99 | `PENDING_APPROVAL` -> `APPROVED` or `DECLINED` | `#fin-ap-approvals` Department Head card (**24-hour** timeout) |
| 6 | Existing vendor, $10,000.00+ | `PENDING_APPROVAL` -> `APPROVED` or `DECLINED` | `#fin-ap-approvals` Controller + Chief Financial Officer (CFO) card (**48-hour** timeout) |

### 2. Allowed Hold Reasons (`Exception_Queue`)

| Exact Hold Code | Triggered By | What It Means |
| :--- | :--- | :--- |
| `NEW_VENDOR_MISSING_W9` | Workflow 1 | Employee submitted a brand-new vendor who needs tax onboarding outside Slack first |
| `MID_WAIT_TAMPER_DETECTED` | Workflow 1 | One of the nine locked intake fields changed in Airtable while waiting for Slack approval |
| `MISSING_W9` | Workflow 2 | Vendor bill arrived in Ramp without a verified Form W-9 on file |
| `UNAPPROVED_VENDOR` | Workflow 2 | Vendor is not on the approved vendor policy list |
| `DUPLICATE_INVOICE` | Workflow 2 | Matching vendor, invoice number, and dollar amount already appeared under a different Ramp bill |
| `NO_PO_OR_RR` | Workflow 2 | Required Purchase Order (PO) or Item Receipt is missing (or empty batch check triggered) |
| `PRICE_VARIANCE_EXCEEDED` | Workflow 2 | Recurring bill exceeded +/- 5.0 percent baseline, three-way Purchase Order (PO) bill differed by > $0.01, or invalid/negative net total |

### 3. Allowed Audit Trail Stages (`Immutable_Audit_Log`)

* **Intake stages (Workflow 1):** `DUPLICATE_SUBMISSION_BLOCKED`, `INTAKE_PRE_APPROVED`, `INTAKE_RECEIVED`, `INTAKE_TAMPER_HALT`
* **Bill-checking stages (Workflow 2):** `PYTHON_QC_HOLD`, `PYTHON_QC_PASS`
* **Human decision stages (Both workflows):** `SLACK_APPROVED`, `SLACK_DECLINED`

## Python vs. Artificial Intelligence (AI) Rules and Sensitive-Data Boundaries

* **Pure Python handles all verification and math:** Dollar thresholds, integer-cent comparisons, duplicate fingerprints, vendor checks, Form W-9 gates, vendor credit subtraction, +/- 5.0 percent recurring tolerances, and $0.01 three-way Purchase Order (PO) matching run in pure Python and strict code rules so Artificial Intelligence (AI) can never guess or hallucinate on company money.
* **Artificial Intelligence (AI) stays presentation-only:** Artificial Intelligence (AI) never approves spend, changes dollar amounts, or initiates payments; it only helps format readable details for human reviewers.
* **Strict Slack privacy wall:** Slack channels (`#fin-ap-requests`, `#fin-ap-approvals`, `#alert-ops-errors`) stay strictly limited to operational summaries, dollar amounts, vendor names, and approval buttons. Form W-9 files, Tax Identification Numbers (TINs), passwords, tokens, and bank routing numbers are prohibited.
* **Finance credential isolation:** The Accounts Payable (AP) Slack bot and Airtable control base stay completely separate from Sales and Marketing tools so a workflow bug in another department can never read or touch Finance records.

## Adding New Fields or Changing Thresholds Safely

Before changing any dollar threshold, adding a department dropdown option, or renaming an Airtable column, Operations completes four quick checks so live workflows do not break silently:

1. **Match exact spelling everywhere:** Any new Department choice or Airtable column name must match character-for-character across the intake form, Airtable table, and n8n workflow steps.
2. **Keep the 9-field tamper check in sync:** If a new locked intake field is added to `Purchase_Request_Intake`, include it in the post-wait integrity check in Workflow 1.
3. **Update both guides on the same day:** Update `TEAM_PURCHASING_AND_BILLS_SOP.md` and `FIELD_SYSTEM_OF_RECORD.md` together so new hires and Finance never read conflicting rules.
4. **Run a quick test row first:** Test one clean request, one duplicate submission, and one held bill in a test run and verify clean rows appear in `Immutable_Audit_Log` before returning to normal daily runs.
