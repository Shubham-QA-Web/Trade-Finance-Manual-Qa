# Trade Finance Test Data Strategy

Never use real customer data in a portfolio repository.

## Synthetic customers

| ID | Customer | Limit | Status |
|---|---|---:|---|
| CUST001 | Demo Importer A | USD 500,000 | Active |
| CUST002 | Demo Importer B | USD 50,000 | Active |
| CUST003 | Demo Customer C | USD 0 | Active |
| CUST004 | Demo Restricted Party | N/A | Screening Fixture |

## Synthetic transactions

- LC-TEST-001 — USD 100,000
- LC-TEST-002 — USD 600,000
- BG-TEST-001 — USD 75,000
- COLL-TEST-001 — EUR 25,000

## Boundary data

- amount = 0
- amount = minimum allowed
- amount = maximum allowed
- amount just above limit
- expiry = boundary date
- expiry = one day before boundary
- expiry = one day after boundary
- missing beneficiary
- unsupported currency
- duplicate reference

## Compliance fixtures

Use non-production test identifiers that are deliberately configured to produce:
- clear;
- review;
- sanctions hit;
- AML alert;
- restricted country.

Never put real sanctions-screening/customer data into GitHub.
