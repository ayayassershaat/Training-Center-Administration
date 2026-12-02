# Open Questions Tracker (Phase 0)

Extracted from [`../PRD.md`](../PRD.md) (Section 26) to track product decisions
needed before locking architecture, finance logic, and permissions.

## 1. Business & Configuration
- [ ] **Q1:** Currency used by the center?
- [ ] **Q2:** Platform timezone for course dates, payment timestamps, and reports?
- [ ] **Q3:** Mandatory course fields (description, start/end dates, session count, price, status, image)?
- [ ] **Q4:** Required course statuses and who can change them?
- [ ] **Q5:** Can a student re-enroll in the same course at different times, or always block duplicates?

## 2. Sales & Student Accounts
- [ ] **Q6:** Can Sales set discounts/prices, or is Manager approval required?
- [ ] **Q7:** Can Sales edit a saved payment, or only issue a reversal/new transaction?
- [ ] **Q8:** Auto-create student login accounts upon Sales registration?
- [ ] **Q9:** Student login identifier: phone number, email, or other?

## 3. Student Installments & Instructor Finance
- [ ] **Q10:** Formal installment schedule with due dates vs. balance-only tracking?
- [ ] **Q11:** Support overpayments, refunds, or payment reversals?
- [ ] **Q12:** Bank transfer and e-wallet only for student payments?
- [ ] **Q13:** Supported payment methods for instructor payments?
- [ ] **Q14:** Can fixed instructor fees be edited after payments exist (and audit rules)?
- [ ] **Q15:** When is instructor compensation recognized as an expense (agreed, due, or paid)?

## 4. Materials, Tasks & Feedback
- [ ] **Q16:** Supported upload formats and max file size?
- [ ] **Q17:** Allow task resubmission and "reviewed" status without grades?
- [ ] **Q18:** Mandatory due dates on tasks?
- [ ] **Q19:** Retain student access to materials after course completion?
- [ ] **Q20–Q23:** Feedback cadence (per lecture/periodic/configurable), anonymity policy, rating scale/questions, and Instructor visibility?

## 5. Expenses, Profit, Reporting & Governance
- [ ] **Q24–Q26:** Confirm expense tracking in MVP, categories, and incurred vs. paid dates?
- [ ] **Q27–Q28:** Profit accounting basis (cash vs. accrual) and whether course profit allocates center overhead?
- [ ] **Q29–Q32:** Report filters, notification channels (in-platform only vs. email/WhatsApp/SMS), Sales financial visibility, and data retention/privacy policy?
