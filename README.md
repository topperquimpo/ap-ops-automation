# ap-ops-automation

Easy-to-use end-to-end Accounts Payable automation across Slack, n8n, Airtable, Ramp, QuickBooks Online, and a Google Sheets monthly close ledger ($0.00 variance) using Python verification and AI notification to human administrator for approval or denial.

## Demo

https://github.com/user-attachments/assets/a67f68c2-3e93-444e-b22e-15040febbba2

## How it works

At early-stage companies, purchase requests usually get buried in Slack messages and messy spreadsheets, which leads to missed payments, duplicate bills, and scam risk. I built this to give employees one place to request spend while keeping a human as the final authorization before any money moves.

1. **Request intake (Slack + n8n + Airtable):** Employees click a pinned bookmark in `#fin-ap-requests` to open a custom purchase order form. Under $1,000 is auto-approved, $1,000 to $9,999.99 goes to a department head in `#fin-ap-approvals`, and $10,000+ goes to the CFO. Once approved, Airtable logs a purchase order number and queues it for Ramp (`PENDING_RAMP_CREATION`).
2. **Bill checking (n8n + Python + Airtable):** When a vendor sends an invoice later, Python checks it against the approved purchase order and past paid bills to catch duplicate invoices, price jumps over 2%, missing W-9s, or suspicious bank-change requests before anything gets paid.
3. **Error alerts (n8n + Slack):** A separate global error workflow watches the whole system and posts straight to `#alert-ops-errors` if anything breaks or gets tampered with.
4. **Books and monthly close (QuickBooks Online + Google Sheets):** Approved bills put in QuickBooks Online, and a Google Sheets workbook (`Inputs`, `Workings`, `Outputs`) ties everything out to a `$0.00` variance at month-end.

**Python vs. AI split:** Python handles all the math and yes/no checks so nothing hallucinates on company money. AI only packages the details for a human to approve or deny.

**Airtable tables:**
- `Purchase_Request_Intake`: live status of every request (approved, pre-approved, on hold, or declined).
- `Immutable_Audit_Log`: permanent log of every event (never edited or deleted) so the books stay audit-ready.
- `Exception_Queue`: finance's action list for anything needing human follow-up (new vendors missing tax forms, tampered records, or mismatched bills).

## What I tested

Before publishing live, I ran 10 live error checks against Slack and Airtable:
- Rejected `$0`, negative amounts, and blank vendor names automatically.
- Paused brand-new vendors in `Exception_Queue` until a W-9 is collected.
- Verified `$999.99` auto-approval, `$1,000` to `$9,999.99` manager routing, and `$10,000+` CFO routing.
- Blocked duplicate submissions (even with extra spaces or different capitalization) before they hit Airtable.
- Caught mid-approval database tampering (`$1,500` edited to `$15,000`), halted the approval, and alerted `#alert-ops-errors`.
- Verified stalled-request reminders, 24-hour timeout auto-declines, and approver-only button locks.
- Caught verified vendor invoice email with unverified banking account information, halted approval, and alerted #alert-ops-errors (Business Email Compromise) 

## Notes

- **Why a pinned form instead of native Slack forms:** Native Slack Workflow Builder forms require a paid Slack plan. Pinning a custom n8n form in `#fin-ap-requests` gives the same one-click flow for free.
- **Why it stops at `PENDING_RAMP_CREATION`:** Since this is a portfolio setup without a live company Ramp account connected (only a demo), it stops at the handoff queue.

Contact: https://www.linkedin.com/in/topper-quimpo | topperquimpo@gmail.com
