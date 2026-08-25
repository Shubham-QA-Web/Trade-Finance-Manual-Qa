# Jira-style Defect Examples

## BUG-TF-001 — MT700 amount does not match approved LC

**Summary:** MT700 generated with incorrect amount after LC approval

**Environment:** QA

**Severity:** Critical  
**Priority:** High

**Steps**
1. Create LC for USD 100,000.
2. Approve LC.
3. Generate MT700.
4. Compare message with transaction.

**Actual:** Message contains USD 10,000.

**Expected:** Message should contain approved USD 100,000.

**Impact:** Incorrect financial message could be transmitted.

---

## BUG-TF-002 — Maker can approve own LC

**Severity:** High

**Steps**
1. Login as Maker.
2. Create LC.
3. Attempt approval using same user.

**Actual:** Approval succeeds.

**Expected:** Approval should be restricted where maker-checker segregation is configured.

---

## BUG-TF-003 — Document release allowed before D/P payment

**Severity:** Critical

**Actual:** Documents released without payment.

**Expected:** Release should remain blocked until required payment condition is satisfied.

---

## BUG-TF-004 — Amendment loses original expiry

**Severity:** High

**Actual:** Original value is overwritten without version/history.

**Expected:** Amendment should preserve previous value and show a traceable amendment history.
