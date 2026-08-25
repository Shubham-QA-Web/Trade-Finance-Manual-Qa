# 03 — Bank Guarantee (BG)

## What is a Bank Guarantee?

A Bank Guarantee is a bank's undertaking in favor of a beneficiary, subject to the guarantee terms.

### Analogy

A BG is like a bank saying:

> "If the specified guarantee condition occurs and a valid claim is made according to the guarantee, the bank will pay as stated in the instrument."

The exact legal wording and claim conditions matter.

## Typical BG types

- Performance Guarantee
- Financial Guarantee
- Advance Payment Guarantee
- Bid/Tender Guarantee
- Customs-related guarantees
- Other bank-configured guarantee products

## Lifecycle

`Application → Limit/Collateral Check → Approval → Issue → Delivery/Advising → Amendment → Claim (if any) → Settlement/Invocation → Closure/Expiry`

## Important fields

- Guarantee number
- Applicant
- Beneficiary
- Guarantee type
- Amount/currency
- Issue date
- Effective date
- Expiry date
- Claim expiry/claim period where applicable
- Purpose
- Governing terms
- Collateral/margin
- Charges
- Claim details
- Approval data

## Test cases

### BG-TC-001 — Successful BG issuance
1. Enter valid applicant and beneficiary.
2. Select supported BG type.
3. Enter amount within limit.
4. Enter valid validity dates.
5. Complete approval.

Expected:
- BG number generated.
- Correct status.
- Charges/margin calculated.
- Audit trail created.
- Applicable message/output generated.

### BG-TC-002 — Amount above sanctioned limit
1. Select customer with insufficient limit.
2. Enter BG amount above available limit.
3. Submit.

Expected:
- Issuance is blocked or routed to configured exception approval.
- No BG becomes active without required approval.

### BG-TC-003 — Expired BG claim
1. Select an expired guarantee.
2. Attempt a claim where the configured claim period has elapsed.

Expected:
- Claim is rejected according to configured terms.
- Reason is recorded.
- No payment is initiated.

### BG-TC-004 — Amendment
1. Open active BG.
2. Amend amount or expiry where product rules permit.
3. Submit for approval.

Expected:
- Original version preserved.
- Amendment version linked.
- Approval and message generation occur correctly.

## QA focus

BG testing is highly date-, amount-, approval- and claim-rule driven. Always test:
- expiry;
- claim period;
- amendment;
- cancellation;
- partial claim if supported;
- full claim;
- charges;
- limit impact;
- accounting entries;
- maker-checker.
