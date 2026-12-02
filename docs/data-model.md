# Conceptual Data Model

High-level inventory of the core entities defined in [`../PRD.md`](../PRD.md)
(Section 16). This is a conceptual model, not a final database schema.

## Core Entities

1. **User (`16.1`)** — User ID, full name, login identifier (email or phone — open), password hash, role, account status, timestamps.
2. **Student Profile (`16.2`)** — Student ID, full name, phone, email (if collected), notes (if approved), status.
3. **Instructor Profile (`16.3`)** — Instructor ID, full name, phone/contact details, email (if collected), status.
4. **Course (`16.4`)** — Course ID, name, description, assigned instructor ID (exactly one), proposed start/end dates, course price, status, timestamps.
5. **Enrollment (`16.5`)** — Enrollment ID, student ID, course ID, agreed price, discount (if supported), final price, enrollment date, status, created by. *(One student can enroll in multiple courses; duplicate active enrollment in the same course should be prevented unless explicitly permitted.)*
6. **Student Payment (`16.6`)** — Payment ID, enrollment ID, amount, received date, method (bank transfer or e-wallet), optional reference/note, recorded by, timestamp, reversal/correction reference.
7. **Instructor-Course Fee (`16.7`)** — Fee record ID, instructor ID, course ID, agreed fixed fee, currency, agreement date, status.
8. **Instructor Payment (`16.8`)** — Instructor payment ID, instructor-course fee ID, amount, payment date, method (to confirm), reference/note, recorded by.
9. **Material (`16.9`)** — Material ID, course ID, title, description, file or URL, uploaded by, timestamp.
10. **Task (`16.10`)** — Task ID, course ID, title, description, proposed due date, optional attachment, created by, status.
11. **Submission (`16.11`)** — Submission ID, task ID, student ID, file or link, submitted timestamp, status, revision history (if resubmission allowed).
12. **Feedback (`16.12`)** — Feedback ID, course ID, session/period reference, student reference or anonymous token, form responses, timestamp.
13. **Expense (`16.13`)** — Expense ID, amount, date, category, description, recorded by, optional attachment, status/correction reference.
14. **Audit Event (`16.14`)** — Audit ID, actor user ID, action, entity type and ID, timestamp, before/after values (with data minimization), correction reason/note.
