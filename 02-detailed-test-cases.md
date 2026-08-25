# Detailed Manual Test Cases

## Format

Each case contains: ID, objective, preconditions, test data, steps, expected result and priority.

---

## TC-LC-001 — Successful Import LC Issuance

**Priority:** High  
**Type:** Functional/System

**Preconditions**
- Authorized maker exists.
- Customer is active.
- Required KYC/compliance checks are clear.
- Sufficient configured limit/margin exists.

**Test Data**
- Currency: USD
- Amount: 100,000
- Valid applicant and beneficiary
- Valid expiry and shipment dates

**Steps**
1. Login as Maker.
2. Open Trade Finance → Import LC.
3. Select applicant.
4. Enter beneficiary.
5. Enter currency and amount.
6. Enter dates.
7. Add required documents.
8. Submit.
9. Login as Checker.
10. Approve.

**Expected**
- All validations pass.
- LC reference is generated.
- Status changes according to configured workflow.
- Approval is recorded.
- MT700 generation is triggered when configured.
- Audit trail records each significant event.

---

## TC-LC-002 — Negative Amount/Limit Validation

**Priority:** High  
**Type:** Negative

**Steps**
1. Select valid customer.
2. Enter amount above permitted limit.
3. Submit.

**Expected**
- Transaction is blocked or routed for configured exception approval.
- No issuance occurs without required approval.
- User receives meaningful validation/exception message.

---

## TC-LC-003 — Date Boundary

**Priority:** High  
**Type:** Boundary

**Steps**
1. Enter latest shipment date equal to the configured allowed boundary.
2. Submit.
3. Repeat with a date one day beyond the permitted boundary.

**Expected**
- Boundary-valid case follows configured rule.
- Out-of-bound case is rejected or routed as configured.

---

## TC-BG-001 — BG Issuance

**Priority:** High

**Steps**
1. Create BG for valid customer.
2. Enter supported type.
3. Enter amount, beneficiary and validity.
4. Submit and approve.

**Expected**
- BG number generated.
- Limit/margin and charges calculated.
- Correct status and audit events.
- MT760 generated when configured.

---

## TC-BG-002 — Claim After Expiry

**Priority:** High

**Steps**
1. Use a test BG whose claim period has expired.
2. Submit claim.

**Expected**
- Claim is rejected according to guarantee terms/system rules.
- No unauthorized payment.
- Reason and audit trail recorded.

---

## TC-COL-001 — D/P Collection

**Steps**
1. Create D/P collection.
2. Receive documents.
3. Attempt document release without payment.
4. Record payment.
5. Retry release.

**Expected**
- Before payment: release blocked.
- After payment: release follows configured rule.
- Status and audit trail are correct.

---

## TC-SWIFT-001 — MT700 Mapping

**Steps**
1. Create approved LC.
2. Generate MT700.
3. Compare transaction values with message fields.
4. Validate message structure.

**Expected**
- Correct message type.
- Required fields present.
- Amount/currency and party data map correctly.
- Invalid message is never transmitted.

---

## TC-SWIFT-002 — MT707 Amendment

**Steps**
1. Amend an LC expiry date.
2. Approve amendment.
3. Generate MT707.
4. Compare old/new values.

**Expected**
- Original transaction remains traceable.
- Amendment reference/number is correct.
- New value is mapped correctly.
- Message is generated only after required approval.

---

## TC-SWIFT-003 — MT760 Guarantee

**Steps**
1. Create approved BG.
2. Trigger message generation.
3. Validate reference, parties, amount, dates and applicable terms.

**Expected**
- Correct message type.
- Data matches approved BG.
- Validation errors prevent transmission.

---

## TC-COMP-001 — Sanctions Screening

**Steps**
1. Submit a transaction with controlled screening-hit test data.
2. Observe screening response.

**Expected**
- Transaction is held/blocked according to policy.
- Screening result and action are auditable.
- No unauthorized bypass.

---

## TC-SEC-001 — Maker Checker

**Steps**
1. Maker creates transaction.
2. Same user attempts approval.

**Expected**
- Approval is blocked where segregation is configured.
- Authorized checker can approve.
- Audit trail captures both identities.

---

## TC-AUD-001 — Audit Trail

**Steps**
1. Create transaction.
2. Edit.
3. Submit.
4. Approve.
5. Amend.
6. Generate message.

**Expected**
- Each material action records user, timestamp, action and relevant status/version information.
