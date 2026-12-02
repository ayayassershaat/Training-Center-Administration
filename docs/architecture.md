# Architecture & Delivery Overview

This document summarizes the non-functional constraints and phased roadmap from
[`../PRD.md`](../PRD.md) (Sections 12 and 27).

## Confirmed & Proposed Constraints (PRD Section 12)

- **Localization & Layout (`NFR-001`, `NFR-002`, Confirmed):** Arabic-first UI with full RTL support across navigation, forms, tables, and validation messages.
- **Responsive Web (`NFR-003`, Proposed):** Support desktop, tablet, and mobile browsers.
- **Server-Side Authorization (`NFR-004`, Proposed):** Enforce role and record-level permissions on the server, not only in the UI.
- **Authentication & Security (`NFR-005`, `NFR-010`, `NFR-011`, `NFR-013`, Proposed):**
  - Modern one-way password hashing.
  - Authorized-only access to uploaded materials/submissions, with file type and size validation.
  - Prevent unauthorized users from exporting financial reports.
- **Financial Integrity (`NFR-006`, `NFR-007`, `NFR-008`, Proposed):**
  - Retain an audit history of creation and correction for financial records.
  - Consistent configured timezone and currency with fixed precision (values pending confirmation).

## Recommended Development Phases (PRD Section 27)

1. **Phase 0 — Product decisions and validation:** Resolve blocking `[OPEN]` questions (currency, timezone, permissions, accounting basis, feedback policy, upload limits).
2. **Phase 1 — Platform foundation:** Auth, role management, Arabic/RTL foundation, profiles, courses, and single-instructor assignment.
3. **Phase 2 — Enrollment and finance:** Student enrollment, per-enrollment pricing/balances, installments, fixed instructor fees/payments, and financial audit trail.
4. **Phase 3 — Course operations:** Materials publishing, task creation, submissions without grading, and feedback once decided.
5. **Phase 4 — Management reporting:** Manager dashboards, financial reconciliation reports, and Excel/PDF export.
6. **Phase 5 — Pilot, hardening, and launch:** Controlled center pilot, authorization verification, backup/recovery testing, and RTL QA.
