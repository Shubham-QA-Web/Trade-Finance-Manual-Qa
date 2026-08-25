# SWIFT Tag QA — Practical Guide

## How to think about tags

A tag is a labeled field inside a structured financial message.

Example concept:

`TAG : VALUE`

For QA, verify both **format** and **business meaning**.

## MT700 — common fields to understand

Depending on the message version/implementation, examples include:

| Tag | Business concept | QA check |
|---|---|---|
| 40A | Form of Documentary Credit | Valid configured code |
| 20 | Documentary Credit Number | Correct reference |
| 31C | Date of Issue | Matches transaction |
| 40E | Applicable Rules | Valid configured value |
| 31D | Date/Place of Expiry | Correct mapping |
| 50 | Applicant | Matches applicant |
| 59 | Beneficiary | Matches beneficiary |
| 32B | Currency/Amount | Correct currency + amount |
| 41a | Available With/By | Valid bank/method |
| 44C | Latest Date of Shipment | Correct mapping |
| 45A | Description of Goods/Services | Matches approved data |
| 46A | Documents Required | Correct document list |
| 47A | Additional Conditions | Correct mapping |

These are representative learning fields; always verify exact mandatory/conditional rules against the applicable standard and implementation guide.

## MT707 — amendment-related concepts

Common fields can include:
- 20 — transaction reference;
- 21 — related reference;
- 30 — amendment date;
- 26E — amendment number;
- amendment narrative/changed terms;
- other fields carrying amended LC terms.

## MT760 — guarantee/standby concepts

The message contains structured information about the guarantee/standby undertaking, including references, parties, amount, dates and terms depending on the applicable format/version.

## Tag-level test cases

### SWIFT-TC-001 — Mandatory tag missing
1. Create valid transaction.
2. Force/remove a mandatory field in a test fixture.
3. Generate message.

Expected:
- Message generation fails validation.
- Clear error identifies the missing field.
- No invalid message is transmitted.

### SWIFT-TC-002 — Amount mapping
1. Enter LC amount = EUR 250,000.
2. Generate message.
3. Inspect amount/currency field.

Expected:
- Currency and amount match transaction exactly.
- No rounding/truncation.
- Decimal rules are respected.

### SWIFT-TC-003 — Applicant mapping
1. Enter applicant details.
2. Generate MT700.
3. Compare source transaction with generated field.

Expected:
- Applicant data maps to the correct tag.
- No character loss or unexpected transformation.

### SWIFT-TC-004 — Amendment mapping
1. Amend expiry date.
2. Approve amendment.
3. Generate MT707.
4. Compare old and new values.

Expected:
- Amendment references correct original transaction.
- New value is correct.
- Unchanged fields are not accidentally overwritten.

### SWIFT-TC-005 — Duplicate message
1. Trigger message generation.
2. Retry the same event.

Expected:
- Duplicate control works according to implementation.
- Message is not unintentionally sent twice.
- Audit trail shows retry behavior.
