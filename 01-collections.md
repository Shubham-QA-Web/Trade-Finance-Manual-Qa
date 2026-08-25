# 04 — Documentary Collections

## What is Documentary Collection?

A documentary collection is a trade process where banks handle commercial documents and payment/acceptance instructions according to the collection instructions.

Common concepts:
- Export collection
- Import collection
- D/P — Documents against Payment
- D/A — Documents against Acceptance

### Analogy

Think of the bank as a controlled courier:

`Exporter → Exporting Bank → Collecting/Presenting Bank → Importer`

The bank follows the collection instruction instead of giving the same payment undertaking as an LC.

## D/P vs D/A

**D/P:** documents are released against payment.

**D/A:** documents are released against acceptance of a draft/obligation according to the collection terms.

## Test cases

### COL-TC-001 — Create collection
- Enter remitter/exporter.
- Enter drawee/importer.
- Select D/P.
- Add documents.
- Submit.

Expected:
- Collection reference generated.
- Correct routing bank selected.
- Status becomes submitted/received as applicable.

### COL-TC-002 — D/P document release without payment
Attempt to release documents before payment confirmation.

Expected:
- Release blocked.
- No false settlement status.
- Exception logged.

### COL-TC-003 — D/A acceptance
1. Select D/A.
2. Record valid acceptance.
3. Attempt document release.

Expected:
- Release permitted only after required acceptance checks.
- Acceptance date/user stored.

### COL-TC-004 — Missing document
Attempt submission with a mandatory document absent.

Expected:
- Submission blocked or routed to configured exception.
