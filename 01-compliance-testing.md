# 06 — Compliance & Regulatory QA

## Why compliance matters

Trade transactions can involve multiple countries, customers, banks and currencies. The system may therefore perform controls such as:
- KYC/customer eligibility;
- AML screening;
- sanctions screening;
- transaction monitoring;
- country/product restrictions;
- regulatory reporting;
- approval controls.

The exact controls vary by bank and jurisdiction.

## RBI/FEMA-oriented testing

For an India-focused trade platform, QA should verify that configured regulatory checks and reporting rules are applied as required by the bank's current policy and applicable RBI/FEMA requirements.

Do not hard-code assumptions into tests when the regulatory rule can change. Use configuration-driven expected results where appropriate.

## Test cases

### COMP-TC-001 — Sanctions screening hit
1. Use a controlled test party configured to trigger screening.
2. Submit trade transaction.

Expected:
- Transaction is held/blocked according to policy.
- Screening result is stored.
- User cannot bypass control without authorized override.
- Audit trail is complete.

### COMP-TC-002 — AML rule trigger
1. Use approved test data designed to trigger a monitoring rule.
2. Submit transaction.

Expected:
- Alert/case is generated according to configuration.
- Transaction status reflects the required control.
- Relevant evidence is stored.

### COMP-TC-003 — Regulatory reporting
1. Complete an eligible trade transaction.
2. Run applicable report.

Expected:
- Required transaction appears.
- Amount, currency, parties and dates match source.
- No duplicate record.
- Report status is auditable.

### COMP-TC-004 — Restricted country
1. Use a controlled restricted-country test fixture.
2. Submit transaction.

Expected:
- Transaction is rejected or held according to configured policy.
- Reason is displayed.
