# 01 — Trade Finance Fundamentals

## 1. What is Trade Finance?

Trade Finance is a set of banking products and processes that facilitate trade between buyers and sellers.

A buyer may not want to pay before receiving goods. A seller may not want to ship before receiving payment assurance. Banks reduce this trust gap by providing instruments such as:

- Letter of Credit (LC)
- Bank Guarantee (BG)
- Documentary Collection

## 2. End-to-end mental model

`Customer → Trade Finance Application → Credit/Compliance Checks → Approval → Instrument Creation → SWIFT/Bank Communication → Documents → Settlement → Closure`

A QA engineer should not test only the screen. The test should follow the transaction across its lifecycle.

## 3. Key parties

| Party | Simple meaning | QA concern |
|---|---|---|
| Applicant | Customer requesting the instrument | Customer eligibility, limits, KYC |
| Beneficiary | Party receiving the benefit | Beneficiary data and notifications |
| Issuing Bank | Issues LC/BG | Approval, limits, message generation |
| Advising Bank | Advises LC to beneficiary | Authentication, message receipt |
| Confirming Bank | Adds confirmation when applicable | Confirmation rules and liability |
| Correspondent Bank | Intermediary banking relationship | Routing, BIC, message/payment flow |
| Nominated Bank | Bank available to handle presentation | Availability and presentation rules |

## 4. LC vs BG vs Collection

### Letter of Credit
A conditional bank undertaking connected to a trade transaction and documentary presentation.

### Bank Guarantee
A bank's undertaking to pay the beneficiary if the guarantee conditions are met, subject to its terms.

### Documentary Collection
Banks facilitate document/payment handling without providing the same payment undertaking as an LC.

## 5. QA checkpoints

- Customer/account validation
- Product eligibility
- Currency and amount validation
- Expiry date
- Country and bank restrictions
- Credit limit/margin
- Charges/commission
- Approval workflow
- Maker-checker
- Message generation
- Document validation
- Settlement
- Reversal/cancellation
- Audit trail
- Reporting

## 6. Lifecycle statuses

Example configurable lifecycle:

`DRAFT → SUBMITTED → CHECKED → APPROVED → ISSUED → ADVISED → AMENDED → DOCUMENTS_RECEIVED → SETTLED → CLOSED`

A real implementation may use different statuses.

## 7. Core QA scenarios

### Scenario TF-001 — Create trade transaction
1. Login as authorized maker.
2. Select Trade Finance.
3. Select product.
4. Enter mandatory data.
5. Save draft.
6. Verify transaction ID.
7. Verify status = Draft.
8. Verify audit event.

### Scenario TF-002 — Unauthorized approval
1. Create a transaction as Maker.
2. Login as same Maker.
3. Attempt approval.
4. Verify approval is blocked when maker-checker segregation is configured.
5. Verify audit log.

### Scenario TF-003 — Invalid expiry
1. Enter an expiry date outside configured product rules.
2. Submit.
3. Verify validation message.
4. Verify transaction is not submitted.
