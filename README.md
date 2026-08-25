# Trade Finance QA Portfolio — Manual Testing Project

**Author:** Shubham Suryawanshi  
**Role:** Software Test Engineer  
**Domain:** Banking → Trade Finance  
**Testing Focus:** Manual, Functional, System, Integration, Regression, Sanity, UAT, SWIFT message validation, compliance and regulatory checks.

> This repository is a portfolio/lab project designed to demonstrate how a Manual QA Engineer can understand and test an end-to-end Trade Finance platform. It is intentionally written in an easy-to-understand style while retaining interview-level banking terminology.

## Why this project?

Trade Finance is the banking layer that helps buyers and sellers conduct domestic and international business safely.

Think of a transaction like a relay race:

`Applicant/Buyer → Issuing Bank → Advising/Correspondent Bank → Beneficiary/Seller → Documents → Settlement`

A QA engineer must verify that:
- the transaction moves through the correct lifecycle;
- maker/checker approvals are respected;
- mandatory fields and business rules work;
- charges, dates and limits are calculated correctly;
- documents are accepted/rejected correctly;
- SWIFT messages contain the right values;
- compliance checks stop suspicious/restricted transactions;
- amendments do not corrupt the original transaction;
- accounting/settlement and audit trails remain consistent.

## Project scope

This repository covers:

1. Trade Finance fundamentals
2. Letter of Credit (LC)
3. Bank Guarantee (BG)
4. Documentary Collections
5. Issuing Bank, Advising Bank and Correspondent Bank
6. SWIFT messaging
7. MT700, MT707 and MT760
8. SWIFT tag-level validation
9. Compliance: AML, sanctions screening, RBI/FEMA-oriented checks
10. Test scenarios and detailed manual test cases
11. Positive, negative and boundary testing
12. Integration and end-to-end testing
13. Regression and sanity packs
14. Defect management with Jira-style examples
15. RTM, test execution and release reporting
16. Interview-ready Trade Finance QA questions

## CV alignment

The structure intentionally reflects the experience described in Shubham's CV: 3 years of Manual and Functional Testing in Banking, Trade Finance specialization, LC/BG/Documentary Collections, SWIFT MT700/MT707/MT760, test scenarios/cases, Jira, RTM, System/Integration/Regression/Sanity/UAT, test data, defect management and Agile ceremonies. See the CV-derived profile in `10-interview-prep/cv-alignment.md`.

## Important terminology

### Parties in an LC

- **Applicant:** Buyer/importer requesting the LC.
- **Beneficiary:** Seller/exporter receiving payment subject to LC terms.
- **Issuing Bank:** Applicant's bank that issues the LC.
- **Advising Bank:** Bank that authenticates and advises the LC to the beneficiary.
- **Confirming Bank:** Bank that adds its own payment undertaking, when confirmation is requested/allowed.
- **Nominated Bank:** Bank with which the LC is available for presentation/negotiation as specified by the credit.
- **Correspondent Bank:** A bank providing banking services or messaging/payment relationships for another bank.

### Simple analogy

An LC is similar to a bank-backed rule book:

> "If the seller presents the documents exactly as the credit requires, the bank will honor the credit subject to its terms."

The QA engineer tests whether the system enforces that rule book consistently.

## Recommended learning order

Start with `01-domain-fundamentals`, then:
`02-lc → 05-swift-messages → 06-compliance-and-regulatory → 07-test-artifacts`.

After that, study BG and Collections.

## Test design philosophy

Every important business rule should have:
- one happy-path test;
- one negative test;
- one boundary/edge test.

For integration:
- verify request;
- verify downstream response;
- verify persisted data;
- verify generated SWIFT;
- verify status/audit trail;
- verify failure/retry handling.

## Disclaimer

This is a QA learning/portfolio simulation, not a bank production specification. SWIFT message validation should always be checked against the applicable current SWIFT standards and the bank's own product configuration. Regulatory rules may change; production implementations must use the applicable current RBI/FEMA, sanctions, AML and bank-policy requirements.
