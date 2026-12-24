# Roles and Permissions — Initial Proposal

**Status:** Proposed baseline. Confirm with the school director before implementation.

## 1. Principles

- Each staff member uses an individual account.
- Grant the minimum permissions needed for the person's duties.
- Separate financial permissions from academic and student-record permissions.
- Deny access by default.
- Check permissions on the server for every protected operation.
- Log sensitive changes, including the actor, timestamp, action, and affected record.

## 2. Proposed roles

| Capability | Director | Secretariat | Teacher | Accountant |
|---|---:|---:|---:|---:|
| Manage user accounts and roles | Yes | No | No | No |
| View all student profiles | Yes | Yes | Assigned classes only | Minimum needed |
| Create/edit student profiles | Yes | Yes | No | No |
| Manage enrollment and class assignment | Yes | Yes | No | No |
| View attendance | Yes | Yes | Assigned classes | No |
| Record attendance | Yes | If authorized | Assigned classes | No |
| Manage staff profiles | Yes | Limited | No | No |
| Manage timetable | Yes | If authorized | View assigned timetable | No |
| Configure fees | Yes | No | No | If authorized |
| Record payments and issue receipts | Yes | No | No | Yes |
| View financial reports | Yes | No | No | Yes |
| Enter academic results | Yes | No | Assigned classes/subjects | No |
| View academic reports | Yes | Yes, if authorized | Assigned classes | No |
| Export sensitive data | Restricted | Restricted | No by default | Finance only |
| View audit log | Yes | No | No | Finance-related entries only, if approved |

## 3. Important cautions

- The table is a starting point, not a final authorization policy.
- Teachers should not automatically see financial information.
- Accountants should not automatically see detailed academic records.
- Secretariat access to sensitive data should be limited to the tasks they perform.
- Emergency access, account recovery, and staff departure procedures must be defined.
- Any exception should be documented and approved by the director.

## 4. Permission granularity

Prefer permissions such as:

- `students.view`, `students.create`, `students.update`
- `enrollments.manage`
- `attendance.view`, `attendance.record`, `attendance.correct`
- `finance.invoices.view`, `finance.payments.record`, `finance.refunds.approve`
- `academics.results.enter`, `academics.results.publish`
- `reports.export`
- `users.manage`, `audit.view`, `system.backup.manage`

Avoid relying only on broad role names when a specific action needs tighter control.
