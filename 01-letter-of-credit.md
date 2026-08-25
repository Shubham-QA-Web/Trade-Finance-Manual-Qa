# 02 — Letter of Credit (LC)

## What is an LC?

A Letter of Credit is a documentary trade instrument where the issuing bank undertakes to honor a complying presentation according to the terms of the credit.

### Analogy

Imagine a buyer tells the seller:

> "I will ask my bank to pay you if you provide the exact documents required."

The bank system therefore becomes a rule engine. QA tests whether every rule is applied correctly.

## LC lifecycle

`Application → Validation → Approval → Issue → Advise → Amendment (optional) → Shipment → Document Presentation → Document Scrutiny → Payment/Acceptance → Settlement → Closure`

## Common LC types

- Import LC
- Export LC
- Sight LC
- Usance/Deferred Payment LC
- Confirmed LC
- Unconfirmed LC
- Revolving LC
- Transferable LC
- Standby LC (classification/product treatment varies)

## Important business fields

- LC number/reference
- Applicant
- Beneficiary
- Issuing bank
- Advising bank
- Amount
- Currency
- Issue date
- Expiry date
- Latest shipment date
- Available with/by
- Incoterms
- Goods description
- Partial shipment
- Transshipment
- Documents required
- Payment terms
- Charges
- Margin/security
- Country
- Port/place information

## High-value business rules

1. Mandatory parties cannot be blank.
2. Amount must be positive and within product/customer limits.
3. Expiry date must satisfy configured product rules.
4. Shipment date should not violate expiry/product rules.
5. Currency must be supported.
6. Required documents must be captured.
7. Maker cannot approve own transaction where maker-checker is enabled.
8. Amendment must retain an audit trail.
9. Generated message values must match transaction data.
10. Settlement must not happen when mandatory documentary conditions fail.

## LC test cases

### LC-TC-001 — Successful LC creation
**Precondition:** Valid customer, approved limit and authorized maker.

**Steps**
1. Open Import LC.
2. Select applicant.
3. Enter beneficiary.
4. Enter supported currency and amount.
5. Enter valid issue/expiry dates.
6. Enter shipment terms.
7. Add required documents.
8. Save and submit.

**Expected**
- All validations pass.
- Unique LC reference is generated.
- Status moves to Submitted/Pending Approval according to workflow.
- Audit trail records the maker and timestamp.

### LC-TC-002 — Amount exceeds customer limit
**Steps**
1. Select a customer with an available limit lower than requested LC amount.
2. Enter LC amount above available limit.
3. Submit.

**Expected**
- System rejects or routes for configured exception approval.
- No unauthorized issuance occurs.
- Clear error/exception reason is recorded.
- Audit trail is maintained.

### LC-TC-003 — Expiry/shipment date conflict
**Steps**
1. Enter an expiry date earlier than the configured latest shipment date.
2. Submit.

**Expected**
- System prevents submission or requires configured correction.
- Validation explains the date conflict.
- No invalid LC is issued.

### LC-TC-004 — Amendment
**Steps**
1. Open an issued LC.
2. Create amendment.
3. Change amount or expiry according to allowed rules.
4. Submit for approval.

**Expected**
- Original values remain traceable.
- Amendment gets its own version/reference.
- Approval is enforced.
- Corresponding amendment message is generated when applicable.

### LC-TC-005 — Duplicate submission
**Steps**
1. Submit an LC.
2. Refresh/retry the submission request.

**Expected**
- System does not create duplicate issuance.
- Existing transaction is returned/flagged.
- Idempotency or duplicate-control behavior is logged.

## LC document scrutiny

QA should test:
- missing document;
- incorrect document type;
- mismatch in amount;
- date mismatch;
- beneficiary mismatch;
- inconsistent goods description;
- unauthorized alteration;
- duplicate presentation;
- late presentation;
- configured discrepancy workflow.

A production bank's exact discrepancy rules must come from the applicable credit terms, documentary rules and internal policy.
