# Roles & Permissions Baseline

Summary of the proposed role matrix from [`../PRD.md`](../PRD.md#15-roles--permissions) (Section 15).

> **Note:** Fine-grained permissions—especially Sales visibility into financial
> details and Instructor visibility into feedback—are pending final confirmation.

## Role Matrix

| Capability | Manager | Sales | Instructor | Student |
| :--- | :--- | :--- | :--- | :--- |
| View courses | All | All (operational view) | Assigned only | Enrolled only |
| Create/edit courses | Yes | No (default) | No | No |
| Assign instructor (1 per course) | Yes | No | No | No |
| View student directory | Yes | Operational access | Assigned courses only | Own profile only |
| Create / enroll student | Yes | Yes | No | No |
| View student payment details | Yes | Yes (for recording) | No | Own enrollment only |
| Record student payment | Yes | Yes | No | No |
| Set instructor fee / record payment | Yes | No | No | No |
| View instructor financial details | Yes | No (default) | Own summary (if approved) | No |
| Add course materials / tasks | Yes (override) | No | Assigned courses only | No |
| View course materials | Yes | No (default) | Assigned courses | Enrolled courses |
| Submit tasks / feedback | No | No | No | Yes (own) |
| View submissions | Yes | No | Assigned courses | Own submissions |
| View feedback reports | Yes | No (default) | Pending decision | No |
| Record expenses / export financial reports | Yes | No | No | No |
| Manage users and roles | Yes | No | No | No |

## Open Permission Questions

- Confirm whether Sales can apply discounts or edit enrollment prices, or only enter Manager-approved values.
- Confirm whether Sales views student balances only or course-level revenue summaries.
- Confirm whether Instructors can view student feedback summaries.
