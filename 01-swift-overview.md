# 05 — SWIFT Messaging

## What is SWIFT?

SWIFT is a secure financial messaging network and standards ecosystem used by financial institutions. A SWIFT message communicates structured transaction information; it is not itself the movement of money.

### QA mental model

Treat a SWIFT message like a structured API payload:

`Trade Transaction → Mapping Engine → SWIFT Message → Validation → Transmission → Receiving Bank`

QA checks:
1. message type;
2. mandatory fields;
3. tag format;
4. data mapping;
5. code values;
6. field relationships;
7. sequencing;
8. duplicate handling;
9. acknowledgement/error;
10. audit trail.

## Important messages for this portfolio

### MT700 — Issue of a Documentary Credit
Used for communicating the issuance/details of a documentary credit.

### MT707 — Amendment to a Documentary Credit
Used for communicating amendment information for a documentary credit.

### MT760 — Issue of a Guarantee or Standby Letter of Credit
Used for guarantee/standby-related messaging.

> Message rules and exact mandatory/conditional requirements must be validated against the applicable current SWIFT standard and the bank's implementation guide. This repository intentionally does not pretend that a simplified tag list is a substitute for the official standard.

## Message testing levels

### Level 1 — Structural
- Message type is correct.
- Block structure is valid.
- Tags have valid syntax.
- No unexpected characters.

### Level 2 — Field
- Mandatory tag present.
- Field length/type valid.
- Currency/amount format valid.
- BIC/code format valid.

### Level 3 — Business mapping
- LC amount maps correctly.
- Applicant maps correctly.
- Beneficiary maps correctly.
- Dates map correctly.
- Amendment values match the transaction.

### Level 4 — Integration
- Message generated after correct event.
- Message routed to intended bank.
- Response/acknowledgement captured.
- Failure does not create duplicate message.
