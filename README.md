# Training Center Management Platform

An Arabic-first, right-to-left (RTL) administrative and operational web platform
for a training center. It centralizes course setup, instructor assignment,
student enrollment, installment payments, instructor compensation, lightweight
course materials and task submissions, student feedback, expenses, and financial
reporting.

> **Source of truth:** [`PRD.md`](./PRD.md) (Draft `v1.0`). Requirements are
> tagged `[CONFIRMED]`, `[ASSUMPTION]`, `[PROPOSED]`, or `[OPEN]`. Proposed
> details are not approved scope until confirmed by the product owner.

## Product Scope Summary

- **Type:** Arabic-first web application (RTL layout; no native mobile app in MVP).
- **Focus:** Operations, sales administration, and financial management (not a full LMS; no grading or academic assessment in MVP).
- **User Roles:**
  - **Manager:** Manages courses, assigns instructors (1 per course), sets fixed instructor fees, tracks expenses, and views/exports financial reports.
  - **Sales:** Registers enrolled students and records received installment payments.
  - **Instructor:** Publishes materials and creates tasks for assigned courses (tracks submissions without grading).
  - **Student:** Accesses enrolled courses, views materials, submits tasks, views own payment balances, and submits feedback.

## Documentation Layout

| File | Description |
| :--- | :--- |
| [`PRD.md`](./PRD.md) | Complete Product Requirements Document (preserved intact) |
| [`docs/architecture.md`](./docs/architecture.md) | Core architectural constraints, NFRs, and phased delivery plan |
| [`docs/roles-and-permissions.md`](./docs/roles-and-permissions.md) | Role-based access baseline (PRD Section 15) |
| [`docs/data-model.md`](./docs/data-model.md) | Conceptual data entities (PRD Section 16) |
| [`docs/open-questions.md`](./docs/open-questions.md) | Open product, financial, and workflow decisions (PRD Section 26) |
| [`docs/contributing.md`](./docs/contributing.md) | Git branching, commit, and Pull Request workflow |

## Contributing

1. Review [`PRD.md`](./PRD.md) and [`docs/open-questions.md`](./docs/open-questions.md) before proposing changes.
2. Create a feature or documentation branch from `main` (never commit work-in-progress directly to `main`).
3. Open a Pull Request referencing the relevant PRD section or Acceptance Criterion (`AC-001`..`AC-017`).
