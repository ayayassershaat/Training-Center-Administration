# Product Requirements Document (PRD)

## Training Center Management Platform

  -----------------------------------------------------------------------
  Document field                      Value
  ----------------------------------- -----------------------------------
  Status                              Draft --- interview-based

  Version                             1.0

  Product type                        Arabic-first web application

  Primary direction                   Right-to-left (RTL)

  Source of truth                     Completed Grill Me interview and
                                      explicitly approved decisions

  Audience                            Product, UX, engineering, QA, and
                                      business stakeholders
  -----------------------------------------------------------------------

> **Decision discipline:** This document distinguishes confirmed
> requirements from assumptions, proposed decisions, and open questions.
> Proposed details must not be treated as approved scope until the
> product owner confirms them.

### Evidence labels used in this PRD

-   **[CONFIRMED](#confirmed)** Explicitly stated or approved by the
    product owner in the interview.
-   **\[ASSUMPTION\]** A working assumption needed to make the
    requirements actionable; requires validation.
-   **\[PROPOSED\]** A recommended product decision, not yet explicitly
    approved.
-   **\[OPEN\]** An unresolved question that may affect scope, data,
    workflow, or implementation.

Priority definitions: - **Must:** Required for the agreed first
release. - **Should:** Valuable and recommended, but the MVP can launch
without it. - **Nice:** Optional enhancement; defer unless cost and
schedule permit.

------------------------------------------------------------------------

# 1. Product Overview

## 1.1 Product summary

The Training Center Management Platform is an Arabic-first
administrative and operational web platform for a training center. It
centralizes course setup, instructor assignment, student enrollment,
learning-material distribution, task submission tracking, student
feedback, student payment records, instructor compensation, expenses,
and management reporting.

The product is primarily an operations, sales-administration, and
financial-management system. It is **not** intended to be a full
Learning Management System (LMS).

## 1.2 Product direction

-   Provide one source of truth for courses, students, instructors,
    enrollments, and financial transactions.
-   Make routine center operations manageable through role-specific
    accounts.
-   Keep learning functionality deliberately lightweight: publish
    materials and tasks, receive submissions, and track submission
    status. Do not introduce grading or academic assessment in the MVP.
-   Support Arabic user experience and RTL layout throughout the
    product.

## 1.3 Confirmed product constraints

-   [CONFIRMED](#confirmed) The platform is primarily administrative and
    sales/operations oriented, rather than education-focused.
-   [CONFIRMED](#confirmed) The user groups are Manager, Sales team,
    Instructor, and Student.
-   [CONFIRMED](#confirmed) The platform is a website/web application; a
    separate native mobile app is not part of the stated requirement.
-   [CONFIRMED](#confirmed) The application language is Arabic.
-   [CONFIRMED](#confirmed) Each course is created independently;
    recurring course cohorts are not required by the interview.
-   [CONFIRMED](#confirmed) Each course has exactly one assigned
    instructor.
-   [CONFIRMED](#confirmed) A student may enroll in multiple courses.

------------------------------------------------------------------------

# 2. Problem Statement

The training center needs a central, reliable way to coordinate its
administrative work across courses, sales staff, instructors, students,
and finance.

Without a unified platform, the center may need to maintain course
information, student registrations, payment records, instructor
compensation, learning files, submissions, and feedback across separate
tools or manual records. This can make it difficult to answer basic
operational questions consistently, such as:

-   Which students are enrolled in a particular course?
-   How much has each student paid, and how much remains outstanding?
-   What amount is owed to each instructor for a course?
-   Which tasks have been submitted or are still outstanding?
-   What money has actually been collected, what expenses have been
    paid, and what is the financial position for a selected period?

The product should reduce fragmented administration and improve
visibility, accountability, and reporting. These are problem hypotheses
inferred from the requested capabilities and should be validated with
center stakeholders.

------------------------------------------------------------------------

# 3. Product Goals

## 3.1 Primary goals

1.  [CONFIRMED](#confirmed) Enable the center to create and manage
    courses and assign one instructor to each course.
2.  [CONFIRMED](#confirmed) Enable Sales staff to register students who
    have actually enrolled.
3.  [CONFIRMED](#confirmed) Support one student enrolling in multiple
    independent courses.
4.  [CONFIRMED](#confirmed) Provide basic course material publishing and
    task/submission tracking without grading.
5.  [CONFIRMED](#confirmed) Collect student feedback about sessions or
    over a period; exact feedback workflow remains open.
6.  [CONFIRMED](#confirmed) Record student installment payments after
    the center receives them.
7.  [CONFIRMED](#confirmed) Record instructor compensation as a fixed
    amount per course.
8.  [CONFIRMED](#confirmed) Provide financial reporting for revenue,
    collections, payments, expenses, and profit.
9.  [CONFIRMED](#confirmed) Provide separate access for Manager, Sales,
    Instructor, and Student.
10. [CONFIRMED](#confirmed) Deliver the user interface in Arabic with
    RTL support.

## 3.2 Desired outcomes

-   Less manual effort to maintain course and enrollment records.
-   Fewer inconsistencies in student balances and instructor payable
    balances.
-   Clear visibility into course operations and financial performance.
-   A simple experience that does not burden users with unnecessary LMS
    features.

------------------------------------------------------------------------

# 4. Non-Goals

The following are outside the agreed MVP unless explicitly approved
later:

-   [CONFIRMED](#confirmed) Attendance and absence tracking.
-   [CONFIRMED](#confirmed) Academic grading, marks, exam scoring, or a
    gradebook.
-   [CONFIRMED](#confirmed) A full LMS with advanced learning paths or
    assessment functionality.
-   [CONFIRMED](#confirmed) Sales lead/CRM tracking for people who have
    not enrolled. Sales records enrolled students only.
-   [CONFIRMED](#confirmed) Multiple instructors assigned to one course.
-   [CONFIRMED](#confirmed) Automatic recurring course/cohort
    generation.
-   \[ASSUMPTION\] Live video classrooms, video conferencing, and
    built-in streaming.
-   \[ASSUMPTION\] A standalone iOS or Android application.
-   \[ASSUMPTION\] Online payment gateway processing. Payments are
    recorded by Sales after receipt; the platform is not confirmed to
    collect money directly.
-   \[ASSUMPTION\] Automated bank or e-wallet reconciliation.
-   \[ASSUMPTION\] Payroll, tax, invoicing, or statutory accounting
    functionality.

------------------------------------------------------------------------

# 5. Target Users

## 5.1 Manager

The center owner or authorized manager who oversees all operations and
financial activity.

## 5.2 Sales team member

A staff member who records enrolled students, assigns them to courses,
and records payments received from students.

## 5.3 Instructor

A trainer assigned to one or more courses who publishes materials and
tasks and monitors student submissions.

## 5.4 Student

A learner enrolled in one or more courses who accesses course materials,
submits tasks, and provides feedback.

------------------------------------------------------------------------

# 6. User Personas

These are role-based working personas, not demographic profiles.

## 6.1 Center Manager --- "The operator"

-   **Primary responsibility:** Overall center operations and financial
    oversight.
-   **Needs:** A reliable dashboard, course and user management,
    financial summaries, instructor balances, expense records, and
    reports.
-   **Pain points to validate:** Dispersed records, delayed financial
    visibility, and difficulty comparing course performance.
-   **Success:** Can understand the current operational and financial
    position without collecting information manually from several
    people.

## 6.2 Sales Staff --- "The registrar"

-   **Primary responsibility:** Record actual enrollments and payments
    received.
-   **Needs:** Fast student lookup/creation, course enrollment,
    installment balance visibility, and a clear payment-entry workflow.
-   **Success:** Can register a student and record a received payment
    accurately with an audit trail.

## 6.3 Instructor --- "The course operator"

-   **Primary responsibility:** Provide materials and tasks and monitor
    submissions for assigned courses.
-   **Needs:** A clear list of assigned courses and students, simple
    file/link publishing, and submission status visibility.
-   **Success:** Can share course resources and know which students have
    submitted tasks without grading work.

## 6.4 Student --- "The participant"

-   **Primary responsibility:** Participate in enrolled courses and
    complete assigned tasks.
-   **Needs:** Easy access to their courses, course resources, task
    instructions, submission upload, and feedback forms.
-   **Success:** Can find what is needed for each course and submit work
    without confusion.

------------------------------------------------------------------------

# 7. User Needs

  -------------------------------------------------------------------------
  User                    Need                    Status
  ----------------------- ----------------------- -------------------------
  Manager                 See all courses,        [CONFIRMED](#confirmed)
                          students, instructors,  
                          and financial activity  

  Manager                 Review collected        [CONFIRMED](#confirmed)
                          payments, outstanding   
                          student balances,       
                          instructor payables,    
                          expenses, and profit    

  Manager                 Manage users and role   [CONFIRMED](#confirmed)
                          access                  

  Sales                   Register only students  [CONFIRMED](#confirmed)
                          who have actually       
                          enrolled                

  Sales                   Enroll a student in a   \[CONFIRMED interview
                          course and record the   scope / details partly
                          agreed price/discount   proposed\]

  Sales                   Record installments     [CONFIRMED](#confirmed)
                          after payment is        
                          received                

  Instructor              View assigned courses   [CONFIRMED](#confirmed)
                          and enrolled students   

  Instructor              Upload learning         [CONFIRMED](#confirmed)
                          materials and create    
                          tasks                   

  Instructor              View student            [CONFIRMED](#confirmed)
                          submissions and         
                          submission status       

  Student                 View their enrolled     [CONFIRMED](#confirmed)
                          courses and materials   

  Student                 Submit task files       [CONFIRMED](#confirmed)

  Student                 Submit feedback         \[CONFIRMED at capability
                                                  level; workflow open\]

  All users               Use an Arabic interface [CONFIRMED](#confirmed)
                          with RTL layout         
  -------------------------------------------------------------------------

------------------------------------------------------------------------

# 8. User Stories

1.  **As a Manager**, I want to create a course and assign one
    instructor so that the course has an accountable owner.
2.  **As a Manager**, I want to view all courses and their enrolled
    students so that I can oversee operations.
3.  **As Sales staff**, I want to create or find a student record and
    enroll the student in a course so that only actual enrollments are
    tracked.
4.  **As Sales staff**, I want to record each installment after
    receiving it so that the student's balance remains accurate.
5.  **As a Student**, I want to see all courses in which I am enrolled
    so that I can access each course separately.
6.  **As an Instructor**, I want to publish materials for my assigned
    course so that students can access them.
7.  **As an Instructor**, I want to create a task with instructions and
    a due date so that students know what to submit.
8.  **As a Student**, I want to upload a task submission so that my
    instructor can review receipt of the work.
9.  **As an Instructor**, I want to see which students submitted a task
    so that I can follow up administratively.
10. **As a Student**, I want to submit feedback about a session or
    period so that the center can understand the learning experience.
11. **As a Manager**, I want to set a fixed instructor fee per course
    and record payments against it so that instructor liabilities are
    visible.
12. **As a Manager**, I want to record center expenses so that financial
    reporting includes operating costs.
13. **As a Manager**, I want to export financial reports so that I can
    review or share them outside the platform.

------------------------------------------------------------------------

# 9. MVP Scope

## 9.1 Must-have MVP

-   Arabic login and role-based access for Manager, Sales, Instructor,
    and Student.
-   Course creation and management.
-   One instructor per course.
-   Student records and multiple-course enrollment.
-   Sales registration of enrolled students only.
-   Student installment and payment records.
-   Fixed instructor fee per course and instructor payment records.
-   Course materials and tasks.
-   Student task submissions and basic status tracking without grades.
-   Student feedback capability; exact workflow to be finalized.
-   Expense recording, subject to confirmation of expense categories and
    accounting treatment.
-   Manager financial dashboard and reports.
-   Excel and PDF export for financial reports.
-   Audit trail for financial operations.

## 9.2 Should-have

-   In-platform notifications for new materials, tasks, due dates,
    submissions, and payment reminders.
-   Search, filtering, and date-range filtering across lists and
    reports.
-   Optional attachment of a payment reference or internal note.
-   Course-level financial summary.

## 9.3 Nice-to-have

-   Advanced report builder.
-   Customizable dashboard widgets.
-   Bulk student import.
-   Additional export formats.
-   Automated reminders through external messaging channels.

## 9.4 Explicitly excluded from MVP

Attendance, grading, exams, lead CRM, multi-instructor courses,
automated recurring cohorts, online payment collection, and native
mobile apps.

------------------------------------------------------------------------

# 10. Core Features

The following feature specifications include purpose, story,
requirements, business rules, edge cases, acceptance criteria, and
priority.

## 10.1 Authentication and role-based access

-   **Purpose:** Give each of the four user types access to the
    appropriate parts of the platform.
-   **Story:** As a user, I want to sign in to my own account so that I
    can access the functions relevant to my role.
-   **Requirements:** FR-001 to FR-004.
-   **Business rules:** BR-001 to BR-003.
-   **Edge cases:** Disabled account, invalid credentials, user with no
    assigned role, and a user attempting to access a restricted URL.
-   **Acceptance criteria:** AC-001 and AC-002.
-   **Priority:** Must.

## 10.2 Course management

-   **Purpose:** Maintain an independent record for each course and its
    assigned instructor.
-   **Story:** As a Manager, I want to create and update courses and
    assign one instructor so that course operations are organized.
-   **Requirements:** FR-005 to FR-008.
-   **Business rules:** BR-004 to BR-006.
-   **Edge cases:** Course has no instructor, instructor is inactive,
    course has enrollments, and a course is cancelled.
-   **Acceptance criteria:** AC-003 and AC-004.
-   **Priority:** Must.

## 10.3 Student management and enrollment

-   **Purpose:** Maintain one student profile and link it to one or more
    course enrollments.
-   **Story:** As Sales staff, I want to enroll an existing or new
    student in a course so that the enrollment and its financial record
    are created.
-   **Requirements:** FR-009 to FR-013.
-   **Business rules:** BR-007 to BR-010.
-   **Edge cases:** Duplicate student, duplicate enrollment in the same
    course, enrollment in multiple courses, and course not open for
    enrollment.
-   **Acceptance criteria:** AC-005 and AC-006.
-   **Priority:** Must.

## 10.4 Student installment and payment management

-   **Purpose:** Track what each student owes and what the center has
    actually received.
-   **Story:** As Sales staff, I want to record an installment after
    receiving it so that the student's outstanding balance is accurate.
-   **Requirements:** FR-014 to FR-018.
-   **Business rules:** BR-011 to BR-015.
-   **Edge cases:** Partial payment, overpayment, duplicate entry,
    payment correction, payment with missing reference, and enrollment
    price change.
-   **Acceptance criteria:** AC-007 and AC-008.
-   **Priority:** Must.

## 10.5 Instructor compensation and payments

-   **Purpose:** Track the fixed fee agreed for each instructor-course
    assignment and payments made against it.
-   **Story:** As a Manager, I want to define a fixed fee per course and
    record payments so that instructor payables are visible.
-   **Requirements:** FR-019 to FR-022.
-   **Business rules:** BR-016 to BR-018.
-   **Edge cases:** Instructor assigned to several courses, fee changed
    after a payment, partial payment, and course cancellation.
-   **Acceptance criteria:** AC-009.
-   **Priority:** Must.

## 10.6 Learning materials

-   **Purpose:** Let instructors share course resources without building
    a full LMS.
-   **Story:** As an Instructor, I want to upload a file or add a link
    to my assigned course so that enrolled students can access it.
-   **Requirements:** FR-023 to FR-025.
-   **Business rules:** BR-019 to BR-020.
-   **Edge cases:** Unsupported file, upload failure, deleted resource,
    and student no longer enrolled.
-   **Acceptance criteria:** AC-010.
-   **Priority:** Must.

## 10.7 Tasks and submissions

-   **Purpose:** Publish tasks and track whether students have submitted
    work, without grades or academic scoring.
-   **Story:** As an Instructor, I want to create tasks and view
    submissions so that I can monitor completion.
-   **Requirements:** FR-026 to FR-030.
-   **Business rules:** BR-021 to BR-024.
-   **Edge cases:** Late submission, resubmission, no submission, task
    edited after submissions, and upload failure.
-   **Acceptance criteria:** AC-011 and AC-012.
-   **Priority:** Must.

## 10.8 Student feedback

-   **Purpose:** Collect student feedback about sessions or a period and
    make it available to management.
-   **Story:** As a Student, I want to submit feedback so that the
    center can understand student experience.
-   **Requirements:** FR-031 to FR-033.
-   **Business rules:** BR-025 to BR-027.
-   **Edge cases:** Duplicate response, feedback window closed, student
    enrolled in multiple courses, and anonymous feedback configuration.
-   **Acceptance criteria:** AC-013.
-   **Priority:** Must at capability level; exact form and anonymity are
    open.
-   **Important:** Anonymity, rating dimensions, timing, and whether
    instructors can see results were suggested but not explicitly
    approved.

## 10.9 Center expenses

-   **Purpose:** Record operating expenses so that management can
    understand net financial performance.
-   **Story:** As a Manager, I want to record an expense with amount and
    date so that financial reports include center costs.
-   **Requirements:** FR-034 to FR-036.
-   **Business rules:** BR-028 to BR-030.
-   **Edge cases:** Expense correction, duplicate entry, missing
    category, and expense refund.
-   **Acceptance criteria:** AC-014.
-   **Priority:** Must for a net-profit report; expense categories and
    accounting treatment require confirmation.
-   **Status:** \[PROPOSED\] Expense tracking was recommended during the
    interview and the user delegated the financial approach as
    appropriate. Confirm whether expense tracking is approved for MVP.

## 10.10 Dashboards and financial reporting

-   **Purpose:** Give the Manager an overview of operations and
    financial performance and allow reports to be exported.
-   **Story:** As a Manager, I want to filter financial reports by
    period and export them to Excel or PDF so that I can review and
    share the results.
-   **Requirements:** FR-037 to FR-043.
-   **Business rules:** BR-031 to BR-036.
-   **Edge cases:** No data in date range, reversed transactions, unpaid
    invoices/installments, unpaid instructor fees, and expenses recorded
    in a different period.
-   **Acceptance criteria:** AC-015 and AC-016.
-   **Priority:** Must.

## 10.11 Notifications

-   **Purpose:** Alert users to relevant operational events.
-   **Story:** As a user, I want to receive relevant notifications so
    that I do not miss a task, submission, or payment event.
-   **Requirements:** FR-044 to FR-046.
-   **Business rules:** BR-037.
-   **Edge cases:** Disabled notifications, repeated events, and user
    without an active account.
-   **Acceptance criteria:** AC-017.
-   **Priority:** Should; notification channels and exact triggers need
    confirmation.

------------------------------------------------------------------------

# 11. Functional Requirements

## 11.1 Authentication and users

-   **FR-001 \[Must, Confirmed\]:** The system shall support accounts
    for Manager, Sales, Instructor, and Student.
-   **FR-002 \[Must, Proposed\]:** The system shall authenticate users
    using a unique email address or phone number and password. The exact
    login identifier is open.
-   **FR-003 \[Must, Confirmed\]:** The system shall enforce role-based
    access to features and records.
-   **FR-004 \[Must, Proposed\]:** The Manager shall be able to create,
    edit, deactivate, and reactivate user accounts.

## 11.2 Courses

-   **FR-005 \[Must, Confirmed\]:** The Manager or an authorized user
    shall be able to create an independent course record.
-   **FR-006 \[Must, Confirmed\]:** Each course shall have exactly one
    assigned instructor.
-   **FR-007 \[Must, Confirmed\]:** The system shall allow an instructor
    to be assigned to more than one course.
-   **FR-008 \[Must, Proposed\]:** A course record should support name,
    description, start/end dates, course price, and status. Final
    required fields and statuses are open.

## 11.3 Students and enrollment

-   **FR-009 \[Must, Confirmed\]:** Sales staff shall be able to create
    a student record for a person who has enrolled.
-   **FR-010 \[Must, Confirmed\]:** Sales staff shall be able to enroll
    a student in a course.
-   **FR-011 \[Must, Confirmed\]:** One student shall be able to have
    enrollments in multiple courses.
-   **FR-012 \[Must, Proposed\]:** The system should reuse an existing
    student profile rather than create a duplicate profile for the same
    person.
-   **FR-013 \[Must, Proposed\]:** Each student-course enrollment shall
    have its own commercial and financial record.

## 11.4 Student payments

-   **FR-014 \[Must, Confirmed\]:** Sales staff shall record a payment
    only after the center has received the money.
-   **FR-015 \[Must, Confirmed\]:** The system shall support
    installment-based payments.
-   **FR-016 \[Must, Confirmed\]:** The system shall record bank
    transfer and e-wallet as payment methods.
-   **FR-017 \[Must, Proposed\]:** Each payment record should include
    amount, received date, payment method, recording user, and optional
    transaction reference/notes.
-   **FR-018 \[Must, Proposed\]:** The system shall calculate
    paid-to-date and outstanding balance for each enrollment.

## 11.5 Instructor compensation

-   **FR-019 \[Must, Confirmed\]:** The Manager shall be able to set a
    fixed instructor fee for each course.
-   **FR-020 \[Must, Confirmed\]:** Instructor compensation shall not be
    calculated as a percentage of course sales or per-session fee in the
    MVP.
-   **FR-021 \[Must, Confirmed\]:** The system shall record one or more
    payments made to an instructor against the course fee.
-   **FR-022 \[Must, Proposed\]:** The system should display total
    agreed fee, total paid, and remaining payable per instructor-course
    assignment.

## 11.6 Materials

-   **FR-023 \[Must, Confirmed\]:** An instructor shall be able to add
    learning materials to an assigned course.
-   **FR-024 \[Must, Confirmed\]:** Materials shall support file uploads
    and/or external links; exact file types and size limits are
    implementation decisions.
-   **FR-025 \[Must, Confirmed\]:** Enrolled students shall be able to
    view and access materials for their courses.

## 11.7 Tasks and submissions

-   **FR-026 \[Must, Confirmed\]:** An instructor shall be able to
    create a task for an assigned course.
-   **FR-027 \[Must, Confirmed\]:** A task shall support a description
    and a student submission.
-   **FR-028 \[Must, Confirmed\]:** Students shall be able to upload
    task submissions.
-   **FR-029 \[Must, Confirmed\]:** Instructors shall be able to view
    submissions for their courses.
-   **FR-030 \[Must, Confirmed\]:** The system shall track submission
    status without grades, marks, or academic scoring.

## 11.8 Feedback

-   **FR-031 \[Must, Confirmed\]:** The system shall provide a way to
    collect feedback from students about a session or a period.
-   **FR-032 \[Must, Proposed\]:** Feedback responses should be
    associated with the relevant course and feedback cycle.
-   **FR-033 \[Must, Open\]:** Feedback form fields, anonymity, response
    visibility, and submission frequency must be decided before
    implementation.

## 11.9 Expenses

-   **FR-034 \[Must, Proposed\]:** The system should allow authorized
    management users to record center expenses.
-   **FR-035 \[Must, Proposed\]:** Expense records should include
    amount, date, category, and description.
-   **FR-036 \[Must, Proposed\]:** Expense records should be included in
    the applicable financial reports.
-   **Status:** Confirm expense tracking and whether expenses are
    recorded when incurred, when paid, or both.

## 11.10 Dashboards and reports

-   **FR-037 \[Must, Confirmed\]:** The Manager shall be able to view
    financial and operational summaries.
-   **FR-038 \[Must, Confirmed\]:** The system shall report total
    enrollment sales/value separately from cash actually collected.
-   **FR-039 \[Must, Confirmed\]:** The system shall report outstanding
    student balances.
-   **FR-040 \[Must, Confirmed\]:** The system shall report instructor
    fees, amounts paid, and amounts outstanding.
-   **FR-041 \[Must, Proposed\]:** The system shall report expenses and
    net profit using an agreed accounting basis.
-   **FR-042 \[Must, Confirmed\]:** The system shall support financial
    report export to Excel and PDF.
-   **FR-043 \[Must, Proposed\]:** Reports should support date-range
    filtering and course-level breakdowns.

## 11.11 Notifications

-   **FR-044 \[Should, Proposed\]:** The system should notify students
    when new course materials or tasks are published.
-   **FR-045 \[Should, Proposed\]:** The system should notify
    instructors when a student submits a task.
-   **FR-046 \[Should, Proposed\]:** The system should notify relevant
    users about upcoming installment due dates, if installment due dates
    are configured.

------------------------------------------------------------------------

# 12. Non-Functional Requirements

-   **NFR-001 \[Must, Confirmed\]:** All user-facing application content
    in the MVP shall be in Arabic.
-   **NFR-002 \[Must, Confirmed\]:** The interface shall support
    right-to-left layout, including navigation, forms, tables, and
    validation messages.
-   **NFR-003 \[Must, Proposed\]:** The web application should be
    responsive on common desktop, tablet, and mobile browser sizes.
-   **NFR-004 \[Must, Proposed\]:** Access to private student, course,
    submission, and financial data shall be authorized server-side, not
    only hidden in the interface.
-   **NFR-005 \[Must, Proposed\]:** Passwords shall be stored using a
    modern one-way password hashing algorithm.
-   **NFR-006 \[Must, Proposed\]:** Financial records shall retain an
    audit history of creation and correction.
-   **NFR-007 \[Must, Proposed\]:** The platform shall use a consistent
    timezone for timestamps and display dates clearly; the center's
    timezone must be confirmed.
-   **NFR-008 \[Must, Proposed\]:** Monetary values shall use a
    configured currency and fixed precision; the currency must be
    confirmed.
-   **NFR-009 \[Should, Proposed\]:** Common list and dashboard pages
    should load within an agreed performance target under expected
    center usage. Target response times and load assumptions are open.
-   **NFR-010 \[Must, Proposed\]:** Uploaded files shall be stored
    securely and served only to authorized users.
-   **NFR-011 \[Must, Proposed\]:** The system shall validate file type
    and size and protect against unsafe uploads.
-   **NFR-012 \[Should, Proposed\]:** The system should provide
    automated backups and a documented recovery process.
-   **NFR-013 \[Must, Proposed\]:** The system shall prevent
    unauthorized users from exporting financial reports.
-   **NFR-014 \[Should, Proposed\]:** The application should support
    accessible labels, readable contrast, and keyboard navigation.

------------------------------------------------------------------------

# 13. User Flows

## 13.1 Create a course

1.  Manager signs in.
2.  Manager opens Course Management.
3.  Manager creates a new course.
4.  Manager enters course details.
5.  Manager selects exactly one instructor.
6.  Manager saves the course.
7.  System validates required fields and stores the course.
8.  Course becomes available for enrollment according to its status.

## 13.2 Enroll a student

1.  Sales staff signs in.
2.  Sales staff searches for an existing student or creates a new
    student record.
3.  Sales staff selects the course.
4.  Sales staff enters the agreed enrollment price and any approved
    discount, if supported.
5.  Sales staff confirms enrollment.
6.  System creates an enrollment-specific financial account.
7.  The course appears in the student's account and the student appears
    in the course roster.

## 13.3 Record a student installment

1.  Sales staff receives money from the student outside the platform.
2.  Sales staff opens the student's relevant course enrollment.
3.  Sales staff selects Record Payment.
4.  Sales staff enters amount, date, and payment method (bank transfer
    or e-wallet).
5.  Sales staff saves the payment.
6.  System records the staff member and updates the paid and outstanding
    balances.
7.  The transaction appears in the enrollment's payment history.

## 13.4 Record instructor compensation

1.  Manager opens an instructor-course assignment.
2.  Manager enters the agreed fixed fee for that course.
3.  System displays the fee as an amount payable.
4.  When a payment is made, Manager records the amount and payment date.
5.  System updates total paid and remaining payable.

## 13.5 Publish materials

1.  Instructor signs in.
2.  Instructor opens an assigned course.
3.  Instructor adds a material title and optional description.
4.  Instructor uploads a file or adds a link.
5.  System validates and saves the material.
6.  Enrolled students can access it.

## 13.6 Create a task and receive a submission

1.  Instructor opens an assigned course.
2.  Instructor creates a task and enters its instructions and optional
    due date.
3.  Students see the task in their course.
4.  Student uploads a submission.
5.  System records submission time and file.
6.  Instructor sees the submission and its status.
7.  No grade or score is generated.

## 13.7 Submit feedback

1.  Student opens a feedback request associated with a course/session or
    period.
2.  Student completes the configured form.
3.  Student submits the response.
4.  System stores the response according to the approved
    identity/anonymity policy.
5.  Authorized management users view feedback results.

## 13.8 Review financial performance

1.  Manager opens Financial Reports.
2.  Manager selects a date range and, where supported, a course.
3.  System displays enrollment value, cash collected, outstanding
    student balances, instructor fees paid/outstanding, expenses, and
    profit according to the approved accounting basis.
4.  Manager exports the report to Excel or PDF.

------------------------------------------------------------------------

# 14. Pages / Screens

This is a functional inventory, not a visual design specification.

## Shared

-   Login.
-   Account/profile.
-   Notifications (if included).
-   Access denied / session expired.

## Manager

-   Manager dashboard.
-   Course list.
-   Create/edit course.
-   Course details and roster.
-   Student directory.
-   Student profile and enrollment history.
-   Instructor directory.
-   Instructor profile and course assignments.
-   Instructor-course financial details.
-   Financial overview.
-   Student payment records.
-   Instructor payment records.
-   Expense list and expense entry (pending confirmation).
-   Financial reports and export.
-   User and role management.
-   Feedback overview.

## Sales

-   Sales dashboard.
-   Student search/list.
-   Create/edit student.
-   Enroll student in course.
-   Student enrollment details.
-   Record student payment.
-   Payment history.

## Instructor

-   Instructor dashboard.
-   Assigned courses.
-   Course roster.
-   Materials list and upload.
-   Task list and task creation.
-   Task submissions list and submission details.
-   Feedback summary (visibility pending decision).

## Student

-   Student dashboard.
-   My courses.
-   Course details.
-   Course materials.
-   Tasks.
-   Submit task.
-   Submission status/history.
-   Payment and installment overview.
-   Feedback form.

------------------------------------------------------------------------

# 15. Roles & Permissions

The table below is a proposed baseline. Fine-grained permissions,
especially Sales visibility into financial details, require
confirmation.

  ---------------------------------------------------------------------------
  Capability             Manager          Sales     Instructor        Student
  ------------- ---------------- -------------- -------------- --------------
  View all                   Yes           Yes,   No, assigned   No, enrolled
  courses                           operational           only           only
                                           view                

  Create/edit                Yes  No by default             No             No
  courses                                                      

  Assign                     Yes             No             No             No
  instructor                                                   

  View student               Yes    Operational       Assigned    Own profile
  directory                              access   courses only           only

  Create                     Yes            Yes             No             No
  student                                                      

  Enroll                     Yes            Yes             No             No
  student                                                      

  View student               Yes       Yes, for             No Own enrollment
  payment                           operational                          only
  details                             recording                

  Record                     Yes            Yes             No             No
  student                                                      
  payment                                                      

  Set                        Yes             No             No             No
  instructor                                                   
  fee                                                          

  Record                     Yes             No             No             No
  instructor                                                   
  payment                                                      

  View                       Yes  No by default    Own summary             No
  instructor                                          only, if 
  financial                                           approved 
  details                                                      

  Add course                Yes,             No       Assigned             No
  materials       administrative                  courses only 
                        override                               

  View course                Yes  No by default       Assigned       Enrolled
  materials                                            courses        courses

  Create tasks              Yes,             No       Assigned             No
                  administrative                       courses 
                        override                               

  Submit tasks                No             No             No            Own
                                                                  submissions

  View                       Yes             No       Assigned            Own
  submissions                                          courses    submissions

  Submit                      No             No             No            Yes
  feedback                                                     

  View feedback              Yes  No by default        Pending             No
  reports                                             decision 

  Record                     Yes             No             No             No
  expenses                                                     

  View/export                Yes             No             No             No
  financial                                                    
  reports                                                      

  Manage users               Yes             No             No             No
  and roles                                                    
  ---------------------------------------------------------------------------

**Permission principles** - \[PROPOSED\] Sales may see only the
financial information required to register enrollments and record
student payments. - \[PROPOSED\] Instructors may see their own
course-related compensation summary, but not center-wide profit or other
instructors' financial data. - \[PROPOSED\] Students may only access
their own records and courses in which they are enrolled. - \[OPEN\]
Confirm whether Sales can apply discounts, edit enrollment prices, or
only enter values approved by the Manager.

------------------------------------------------------------------------

# 16. Data Requirements

The following is a conceptual data inventory, not a database schema.

## 16.1 User

-   User ID.
-   Full name.
-   Login identifier (email or phone; decision open).
-   Password hash.
-   Role.
-   Account status.
-   Created/updated timestamps.

## 16.2 Student profile

-   Student ID.
-   Full name.
-   Phone.
-   Email (if collected).
-   Notes (if approved).
-   Account status.

## 16.3 Instructor profile

-   Instructor ID.
-   Full name.
-   Phone/contact details.
-   Email (if collected).
-   Account status.

## 16.4 Course

-   Course ID.
-   Name.
-   Description.
-   Assigned instructor ID (exactly one).
-   Start date and end date (proposed fields).
-   Course price (proposed field; enrollment price may differ).
-   Status (proposed values).
-   Created/updated timestamps.

## 16.5 Enrollment

-   Enrollment ID.
-   Student ID.
-   Course ID.
-   Agreed price.
-   Discount (if supported).
-   Final price.
-   Enrollment date.
-   Enrollment status.
-   Created by.

A student may have multiple enrollment records across different courses.
A duplicate active enrollment for the same student and course should be
prevented unless the business explicitly permits it.

## 16.6 Student payment

-   Payment ID.
-   Enrollment ID.
-   Amount.
-   Received date.
-   Method: bank transfer or e-wallet.
-   Optional transaction reference.
-   Optional note.
-   Recorded by.
-   Created timestamp.
-   Reversal/correction reference, if applicable.

## 16.7 Instructor-course fee

-   Fee record ID.
-   Instructor ID.
-   Course ID.
-   Agreed fixed fee.
-   Currency.
-   Agreement date.
-   Status.

## 16.8 Instructor payment

-   Instructor payment ID.
-   Instructor-course fee ID.
-   Amount.
-   Payment date.
-   Method (exact supported methods to confirm).
-   Reference/note.
-   Recorded by.

## 16.9 Material

-   Material ID.
-   Course ID.
-   Title.
-   Description.
-   File or URL.
-   Uploaded by.
-   Created timestamp.

## 16.10 Task

-   Task ID.
-   Course ID.
-   Title.
-   Description.
-   Due date (proposed).
-   Attachment (optional).
-   Created by.
-   Status.

## 16.11 Submission

-   Submission ID.
-   Task ID.
-   Student ID.
-   File or submission link.
-   Submitted timestamp.
-   Status.
-   Revision history, if resubmission is allowed.

## 16.12 Feedback

-   Feedback ID.
-   Course ID.
-   Session/period reference (exact model open).
-   Student reference or anonymous token, depending on approved
    anonymity.
-   Form responses.
-   Submitted timestamp.

## 16.13 Expense

-   Expense ID.
-   Amount.
-   Date.
-   Category.
-   Description.
-   Recorded by.
-   Attachment (optional).
-   Status/correction reference.

## 16.14 Audit event

-   Audit ID.
-   Actor user ID.
-   Action.
-   Entity type and ID.
-   Timestamp.
-   Before/after values for sensitive changes, subject to data
    minimization.
-   Reason or note for correction, where required.

------------------------------------------------------------------------

# 17. Integrations

## Confirmed

-   No third-party integration was explicitly required in the interview.

## Proposed / not confirmed

-   **File storage:** Secure storage for materials and submissions.
-   **Excel/PDF export:** Report generation capability; may be
    implemented internally rather than through a third-party
    integration.
-   **Email/SMS/WhatsApp:** No external messaging channel is approved.
    Notifications may initially be in-platform only.
-   **Bank/e-wallet APIs:** Not required for MVP because Sales records
    payments after receipt; no automatic payment verification was
    requested.
-   **Accounting software:** No integration requested.

------------------------------------------------------------------------

# 18. Edge Cases

## Courses and enrollment

-   A course is created without an instructor.
-   The selected instructor account is inactive.
-   A student is already enrolled in the same course.
-   A student is enrolled in multiple courses.
-   A course is cancelled after students have paid.
-   A course is marked completed while a student balance remains
    outstanding.

## Student payments

-   A payment is less than the installment amount.
-   A payment is greater than the remaining balance.
-   The same payment is entered twice.
-   A payment is recorded against the wrong enrollment.
-   A payment is entered with the wrong amount or method.
-   A student has a balance but no installment schedule.
-   An enrollment price is changed after a payment has been recorded.

## Instructor fees

-   An instructor teaches multiple courses with different fixed fees.
-   A fee is changed after partial payment.
-   Payments exceed the agreed fee.
-   A course is cancelled after the instructor has received a payment.

## Materials and submissions

-   File upload fails or times out.
-   A file type or size is not allowed.
-   A student loses access after enrollment status changes.
-   A student submits after the due date.
-   A student attempts to submit twice.
-   An instructor edits or deletes a task after submissions exist.

## Feedback

-   A student submits twice for the same feedback request.
-   A feedback request closes before the student responds.
-   The student is enrolled in multiple courses.
-   Anonymous feedback is enabled but the system still needs to enforce
    one response per eligible student.

## Reports

-   The selected date range contains no records.
-   A payment is reversed after a report was generated.
-   A course has sales but no collected payments.
-   Instructor fees are accrued but not yet paid.
-   Expenses are entered in a different period from when they were paid.

------------------------------------------------------------------------

# 19. Error States

The application should present clear Arabic error messages and preserve
user-entered data where safe.

  -----------------------------------------------------------------------
  Error condition                     Expected behavior
  ----------------------------------- -----------------------------------
  Invalid login                       Show a generic invalid-credentials
                                      message without revealing whether
                                      the account exists

  Unauthorized access                 Deny access and show an Arabic
                                      permission message

  Required course field missing       Identify the missing field and
                                      prevent save

  Course has no instructor            Prevent activation/enrollment if an
                                      instructor is mandatory

  Duplicate enrollment                Explain that the student is already
                                      enrolled

  Payment amount is zero or negative  Reject the payment

  Payment exceeds outstanding balance Apply the approved overpayment
                                      rule; do not silently accept

  Invalid payment method              Require bank transfer or e-wallet

  File upload fails                   Explain failure and allow retry

  Unsupported file                    Explain supported file constraints

  Submission save fails               Preserve the selected file where
                                      technically possible and allow
                                      retry

  Export fails                        Show failure and allow another
                                      attempt

  No report data                      Show an empty state, not a
                                      misleading zero-profit conclusion

  Session expires                     Ask the user to sign in again and
                                      avoid losing unsaved work where
                                      possible
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 20. Security & Privacy Requirements

-   **\[PROPOSED\] Least privilege:** Each role receives only the
    permissions needed for its work.
-   **\[PROPOSED\] Server-side authorization:** All record access must
    be checked on the server.
-   **\[PROPOSED\] Student isolation:** Students must not access another
    student's profile, payments, or submissions.
-   **\[PROPOSED\] Instructor isolation:** Instructors must not access
    courses not assigned to them.
-   **\[PROPOSED\] Financial confidentiality:** Center-wide financial
    reports are restricted to the Manager.
-   **\[PROPOSED\] Secure passwords:** Passwords must never be stored in
    plain text.
-   **\[PROPOSED\] Secure uploads:** Uploaded files must be validated,
    scanned where supported, and access-controlled.
-   **\[PROPOSED\] Auditability:** Financial creation, correction,
    reversal, and deletion attempts must be logged.
-   **\[PROPOSED\] Data minimization:** Collect only student and
    instructor data needed for center operations.
-   **\[OPEN\] Retention:** Define how long student profiles, financial
    records, submissions, and feedback are retained.
-   **\[OPEN\] Privacy notice:** Confirm the center's required privacy
    notice and consent wording.
-   **\[OPEN\] Hosting and data residency:** Confirm hosting region and
    any applicable legal or contractual constraints.

------------------------------------------------------------------------

# 21. Analytics & Tracking

Product analytics should focus on operational adoption and workflow
completion. Do not collect unnecessary personal or sensitive information
in analytics events.

Proposed events:

  -------------------------------------------------------------------------------
  Event                           Trigger                 Useful properties
  ------------------------------- ----------------------- -----------------------
  `user_login`                    Successful login        Role

  `course_created`                Course saved            Course ID, status

  `instructor_assigned`           Instructor assigned     Course ID

  `student_created`               Student profile saved   Actor role

  `student_enrolled`              Enrollment confirmed    Course ID

  `student_payment_recorded`      Payment saved           Method, amount band,
                                                          course ID

  `instructor_fee_set`            Fixed fee saved         Course ID

  `instructor_payment_recorded`   Instructor payment      Course ID
                                  saved                   

  `material_published`            Material saved          Course ID, material
                                                          type

  `task_created`                  Task saved              Course ID

  `task_submitted`                Student submission      Course ID, task ID
                                  saved                   

  `feedback_submitted`            Feedback saved          Course ID, feedback
                                                          cycle

  `expense_recorded`              Expense saved           Category

  `financial_report_exported`     Export completed        Format, report type
  -------------------------------------------------------------------------------

\[OPEN\] Confirm whether a third-party analytics platform is permitted.
If not, operational analytics can be derived from application records
and audit events.

------------------------------------------------------------------------

# 22. Success Metrics / KPIs

## Operational KPIs

-   Number of active courses.
-   Number of enrolled students.
-   Average time required to register a student.
-   Percentage of courses with an assigned instructor.
-   Percentage of tasks with submission status recorded.

## Financial KPIs

-   Total enrollment value.
-   Total cash collected.
-   Outstanding student balances.
-   Total fixed instructor fees.
-   Instructor fees paid.
-   Outstanding instructor payables.
-   Recorded expenses.
-   Net profit for the selected period, using the approved accounting
    basis.
-   Collection rate = collected student payments / total enrollment
    value, for a clearly defined enrollment cohort and period.

## Product adoption KPIs

-   Weekly active users by role.
-   Percentage of enrollments created through the platform.
-   Percentage of received student payments recorded in the platform.
-   Percentage of instructor payments recorded in the platform.
-   Financial report export usage.

Targets and baselines are not yet available. The Manager should
establish baseline values during a pilot before setting numerical
targets.

------------------------------------------------------------------------

# 23. Acceptance Criteria

The following Given/When/Then scenarios are testable release criteria.
Additional scenarios should be added during detailed QA planning.

## AC-001 --- Role-based login

**Given** a valid active user account with a role\
**When** the user signs in successfully\
**Then** the system grants access only to the functions and records
permitted for that role.

## AC-002 --- Restricted access

**Given** a Student is signed in\
**When** the Student attempts to open another student's private record\
**Then** the system denies access and does not expose the record data.

## AC-003 --- Create course with one instructor

**Given** the Manager is creating a course\
**When** the Manager selects one active instructor and saves valid
course details\
**Then** the course is created with exactly that one instructor
assigned.

## AC-004 --- Enforce one instructor

**Given** a course already has an assigned instructor\
**When** a user attempts to assign a second concurrent instructor\
**Then** the system rejects the operation.

## AC-005 --- Enroll student

**Given** a student profile and an eligible course exist\
**When** Sales confirms the student's enrollment\
**Then** the system creates an enrollment linking that student to that
course.

## AC-006 --- Multiple courses per student

**Given** a student is enrolled in Course A\
**When** Sales enrolls the same student in Course B\
**Then** the system creates a second enrollment without creating a
duplicate student profile.

## AC-007 --- Record installment after receipt

**Given** Sales has received an installment from a student\
**When** Sales records a valid amount, date, and supported payment
method\
**Then** the system stores the payment, records the acting user, and
updates the enrollment balance.

## AC-008 --- Payment balance calculation

**Given** an enrollment has a final price and one or more recorded
payments\
**When** the enrollment financial summary is displayed\
**Then** paid-to-date equals the sum of valid recorded payments and
outstanding balance equals final price minus paid-to-date, subject to
the approved overpayment rule.

## AC-009 --- Fixed instructor fee

**Given** an instructor is assigned to a course\
**When** the Manager records the agreed fixed fee and later records a
partial payment\
**Then** the system displays the agreed fee, total paid, and remaining
payable for that instructor-course assignment.

## AC-010 --- Publish course material

**Given** an Instructor is assigned to a course\
**When** the Instructor adds a valid file or link as course material\
**Then** enrolled students can access that material and users outside
the permitted audience cannot.

## AC-011 --- Submit task

**Given** a Student is enrolled in a course with an active task\
**When** the Student uploads a valid submission\
**Then** the system stores the submission and its timestamp and displays
its submission status.

## AC-012 --- No grading

**Given** a task has student submissions\
**When** the Instructor views the submissions\
**Then** the system provides submission tracking and does not require or
calculate grades or marks.

## AC-013 --- Feedback submission

**Given** a Student is eligible for an open feedback request\
**When** the Student submits a valid response\
**Then** the system stores the response according to the approved
identity and visibility rules and prevents duplicate responses where
configured.

## AC-014 --- Record expense

**Given** an authorized Manager is entering an expense\
**When** the Manager submits valid expense details\
**Then** the expense is stored and included in reports according to the
approved accounting basis.

## AC-015 --- Financial reporting separation

**Given** a selected reporting period contains enrollments and partial
payments\
**When** the Manager opens the financial report\
**Then** the report displays enrollment value separately from cash
actually collected and outstanding student balances.

## AC-016 --- Export reports

**Given** the Manager has selected a report and date range\
**When** the Manager exports to Excel or PDF\
**Then** the system produces a file containing the same filtered figures
shown in the report.

## AC-017 --- Notification delivery

**Given** notifications are enabled and a configured event occurs\
**When** the event is saved successfully\
**Then** the relevant user receives the corresponding in-platform
notification.

------------------------------------------------------------------------

# 24. Future Features

Potential future enhancements, not part of the MVP:

-   Lead and sales CRM for prospects who have not yet enrolled.
-   Attendance and absence management.
-   Grading, exams, and academic assessment, if the business later needs
    them.
-   Automated payment links and payment gateway integrations.
-   Bank/e-wallet statement reconciliation.
-   WhatsApp, SMS, or email notifications.
-   Recurring course templates or cohort management.
-   Native mobile applications.
-   Advanced instructor performance reporting.
-   Student certificates.
-   Bulk student import and bulk enrollment.
-   Multi-branch or multi-center management.
-   Accounting system integration.
-   More advanced expense approvals and budgets.

------------------------------------------------------------------------

# 25. Risks & Dependencies

  -----------------------------------------------------------------------
  Risk / dependency       Impact                  Mitigation / action
  ----------------------- ----------------------- -----------------------
  Financial rules are not Incorrect profit and    Confirm accounting
  fully defined           balance reporting       definitions before
                                                  implementation

  Currency is unspecified Incorrect display and   Confirm the center's
                          calculations            operating currency

  Overpayment and refunds Student balances may    Approve overpayment,
  are undefined           become inconsistent     refund, and reversal
                                                  rules

  Sales permissions are   Unauthorized discounts  Approve role/permission
  not finalized           or financial edits      matrix

  Feedback design is      Rework in data model    Decide timing,
  unresolved              and screens             anonymity, fields, and
                                                  visibility

  Expense accounting is   Profit figures may be   Confirm expense scope
  unresolved              misleading              and recognition basis

  File storage limits are Upload failures or      Set file types, size
  unknown                 storage cost growth     limits, retention, and
                                                  storage policy

  Poor data quality       Duplicate students and  Define import and
  during migration        incorrect balances      data-cleaning process
                                                  if existing records are
                                                  migrated

  Weak audit controls     Financial disputes and  Require immutable
                          loss of trust           transaction history and
                                                  correction/reversal
                                                  workflow

  User adoption           Staff may continue      Pilot with Sales and
                          using spreadsheets or   Manager; provide
                          informal records        concise onboarding
  -----------------------------------------------------------------------

Dependencies: - Hosting and database environment. - Secure file
storage. - Email/phone identity strategy. - Currency and timezone
configuration. - Report generation/export capability. - Agreed financial
definitions and access policies.

------------------------------------------------------------------------

# 26. Open Questions

These questions must be resolved before the affected functionality is
finalized. They are intentionally not silently decided in this PRD.

## Business and configuration

1.  What currency does the center use?
2.  What timezone should the platform use for course dates, payment
    timestamps, and reports?
3.  Which course fields are mandatory: description, start/end dates,
    number of sessions, price, status, and course image?
4.  What course statuses are needed, and who can change them?
5.  Can a student enroll more than once in the same course at different
    times, or should duplicate enrollment always be blocked?

## Sales and student accounts

6.  Should Sales be able to set discounts and change the agreed
    enrollment price, or should these actions require Manager approval?
7.  Can Sales edit a payment after saving it, or must corrections be
    made through a reversal/new transaction?
8.  Should students have login accounts created automatically when Sales
    registers them?
9.  Should student login use phone number, email, or another identifier?

## Student installments

10. Does the center need a formal installment schedule with due dates,
    or is it sufficient to record payments and show the remaining
    balance?
11. Should the system support overpayments, refunds, or payment
    reversals?
12. Should bank transfer and e-wallet be the only supported student
    payment methods?

## Instructor finance

13. Which payment methods should be available when recording instructor
    payments?
14. Can the fixed instructor fee be edited after payments have been
    recorded? If yes, who can do so and how should history be preserved?
15. Is instructor compensation considered an expense when the fee is
    agreed, when it becomes due, or only when it is paid?

## Materials and tasks

16. Which file formats and maximum upload size should be supported?
17. Can students resubmit a task, and can instructors mark a submission
    as reviewed without assigning a grade?
18. Should a task have a mandatory due date?
19. Should students retain access to course materials after a course is
    completed?

## Feedback

20. Is feedback required after every lecture, periodically, or should
    the Manager choose either option?
21. Should feedback be anonymous to the instructor, anonymous to the
    Manager, or identifiable to both?
22. Which feedback questions and rating scale are required?
23. Can instructors view feedback results, or only the Manager?

## Expenses and profit

24. Confirm whether expense tracking is approved for MVP.
25. Which expense categories are needed?
26. Should expenses be recorded when incurred, when paid, or should both
    dates be tracked?
27. Should profit be reported on a cash basis (cash collected minus cash
    paid) or an accrual basis (earned revenue minus recognized costs)?
28. Should course-level profit include only instructor fees, or also
    allocated center overhead such as advertising and rent?

## Reporting, notifications, and governance

29. Which report filters are required: date, course, student,
    instructor, payment method, and transaction type?
30. Should notifications be in-platform only for MVP, or should
    email/WhatsApp/SMS be included?
31. Should Sales see student balances only, or also course-level revenue
    summaries?
32. What financial record retention period and privacy policy apply?

------------------------------------------------------------------------

# 27. Recommended Development Phases

## Phase 0 --- Product decisions and validation

**Goal:** Resolve questions that affect architecture, finance, and
permissions.

Deliverables: - Confirm currency and timezone. - Approve the
role/permission matrix. - Confirm student enrollment pricing and
discount authority. - Confirm installment and correction rules. -
Confirm instructor fee and payment rules. - Decide feedback workflow and
anonymity. - Confirm expense tracking and profit accounting basis. -
Confirm file upload constraints and retention.

**Exit criteria:** All Must requirements have an agreed business rule or
are explicitly deferred.

## Phase 1 --- Platform foundation

**Goal:** Establish secure access and core records.

Scope: - Authentication. - User and role management. - Arabic and RTL
foundation. - Student and instructor profiles. - Course creation and
instructor assignment.

**Exit criteria:** Manager can create courses and users; role
restrictions pass QA.

## Phase 2 --- Enrollment and finance

**Goal:** Make student registration and financial tracking reliable.

Scope: - Student enrollment. - Enrollment-specific price and balance. -
Student installment recording by Sales. - Fixed instructor fee per
course. - Instructor payment records. - Financial audit trail.

**Exit criteria:** Student balances and instructor payable balances
reconcile against recorded transactions in test scenarios.

## Phase 3 --- Course operations

**Goal:** Support the agreed lightweight learning workflow.

Scope: - Materials publishing. - Task creation. - Student submissions. -
Submission status tracking. - Feedback capability after feedback
decisions are finalized.

**Exit criteria:** Instructor and Student can complete the material/task
workflows without grades or attendance features.

## Phase 4 --- Management reporting

**Goal:** Provide management visibility into operations and finances.

Scope: - Manager dashboard. - Enrollment value and cash collection
reports. - Outstanding student balances. - Instructor fee and payment
reports. - Expense reporting if approved. - Profit calculation using the
approved accounting basis. - Excel and PDF export.

**Exit criteria:** Exported reports match the figures shown in the
application for the same filters and period.

## Phase 5 --- Pilot, hardening, and launch

**Goal:** Validate the system with real center workflows.

Scope: - Pilot with Manager and Sales users. - Pilot with a small number
of instructors and students. - Verify data access restrictions. - Test
backup and recovery. - Test financial corrections and audit history. -
Fix usability and RTL issues. - Prepare user guidance and operational
handover.

**Exit criteria:** Critical workflows pass acceptance tests; financial
balances reconcile; no critical authorization or data-loss defects
remain.

------------------------------------------------------------------------

## Appendix A --- Business Rules Register

-   **BR-001 [Confirmed](#confirmed):** The platform has four user
    roles: Manager, Sales, Instructor, and Student.
-   **BR-002 \[Proposed\]:** Users may access only the functions
    permitted for their role.
-   **BR-003 \[Proposed\]:** A deactivated account cannot sign in.
-   **BR-004 [Confirmed](#confirmed):** Every course is an independent
    course record.
-   **BR-005 [Confirmed](#confirmed):** Each course has exactly one
    instructor.
-   **BR-006 [Confirmed](#confirmed):** An instructor may be assigned to
    multiple courses.
-   **BR-007 [Confirmed](#confirmed):** A student may enroll in multiple
    courses.
-   **BR-008 [Confirmed](#confirmed):** Sales records students who have
    actually enrolled; prospect/lead CRM is excluded.
-   **BR-009 \[Proposed\]:** Each enrollment has a separate financial
    account.
-   **BR-010 \[Proposed\]:** A duplicate enrollment in the same course
    is blocked unless the business approves repeat enrollment.
-   **BR-011 [Confirmed](#confirmed):** Student payments are recorded by
    Sales after the center receives the money.
-   **BR-012 [Confirmed](#confirmed):** Student payments may be made in
    installments.
-   **BR-013 [Confirmed](#confirmed):** Supported student payment
    methods are bank transfer and e-wallet.
-   **BR-014 \[Proposed\]:** Outstanding balance is final enrollment
    price minus valid recorded payments.
-   **BR-015 \[Open\]:** Overpayment, refund, and reversal handling must
    be defined.
-   **BR-016 [Confirmed](#confirmed):** Instructor compensation is a
    fixed amount per course.
-   **BR-017 [Confirmed](#confirmed):** Per-session and
    percentage-of-sales compensation are not in the MVP.
-   **BR-018 \[Proposed\]:** Instructor payments reduce the payable
    balance for the relevant instructor-course fee.
-   **BR-019 [Confirmed](#confirmed):** Instructors can publish learning
    materials for their assigned courses.
-   **BR-020 [Confirmed](#confirmed):** Enrolled students can access
    materials for their courses.
-   **BR-021 [Confirmed](#confirmed):** Instructors can create tasks for
    their assigned courses.
-   **BR-022 [Confirmed](#confirmed):** Students can submit task work.
-   **BR-023 [Confirmed](#confirmed):** The system tracks submission
    status without grades or marks.
-   **BR-024 \[Open\]:** Late submission, resubmission, and reviewed
    status behavior must be finalized.
-   **BR-025 [Confirmed](#confirmed):** Student feedback is required at
    session level or periodically.
-   **BR-026 \[Proposed\]:** Feedback is associated with a course and
    feedback cycle.
-   **BR-027 \[Open\]:** Feedback anonymity, questions, frequency, and
    visibility must be finalized.
-   **BR-028 \[Proposed\]:** Center expenses are recorded as financial
    entries.
-   **BR-029 \[Proposed\]:** Expenses are included in profit reports.
-   **BR-030 \[Open\]:** Expense recognition basis and categories must
    be finalized.
-   **BR-031 [Confirmed](#confirmed):** Financial reporting
    distinguishes enrollment value from cash collected.
-   **BR-032 [Confirmed](#confirmed):** Reports show outstanding student
    balances.
-   **BR-033 [Confirmed](#confirmed):** Reports show instructor fees and
    amounts paid/outstanding.
-   **BR-034 \[Proposed\]:** Net profit includes expenses according to
    an approved accounting basis.
-   **BR-035 [Confirmed](#confirmed):** Financial reports can be
    exported to Excel and PDF.
-   **BR-036 \[Proposed\]:** Reports support date-range filtering.
-   **BR-037 \[Proposed\]:** Notifications are sent only to users
    relevant to the event.

## Appendix B --- Requirement Traceability

  Requirement area           Requirement IDs   Primary role           Priority
  -------------------------- ----------------- ---------------------- --------------------
  Authentication and roles   FR-001--FR-004    All / Manager          Must
  Courses                    FR-005--FR-008    Manager                Must
  Students and enrollment    FR-009--FR-013    Sales / Manager        Must
  Student payments           FR-014--FR-018    Sales / Manager        Must
  Instructor finance         FR-019--FR-022    Manager / Instructor   Must
  Materials                  FR-023--FR-025    Instructor / Student   Must
  Tasks and submissions      FR-026--FR-030    Instructor / Student   Must
  Feedback                   FR-031--FR-033    Student / Manager      Must, details open
  Expenses                   FR-034--FR-036    Manager                Proposed Must
  Reports                    FR-037--FR-043    Manager                Must
  Notifications              FR-044--FR-046    All                    Should

**Document control note:** This PRD records the interview state at the
time of writing. Any change to a confirmed requirement should be
explicitly approved and reflected in a new version. Assumptions and
proposed decisions must remain visibly labeled until approved.
