# Project Requirements

**Project:** School Management System  
**Initial market:** Private primary schools in Algeria  
**Initial deployment:** One school, local server, local area network (LAN)  
**Target scale:** Approximately 300 students  
**Languages:** French and Arabic (including right-to-left layout)  
**Status:** Planning — requirements are proposed and must be validated with school staff.

## 1. Purpose

Build a reliable, maintainable school administration application that reduces repetitive paperwork and gives authorized staff a consistent view of student, class, attendance, academic, and financial records.

The first release is for one school. The design should avoid unnecessary multi-tenant complexity while keeping modules sufficiently separated so that a future multi-school edition can be considered without promising it in the first release.

## 2. Users and operating context

Expected user groups:

- School director / administrator
- Secretariat / admissions staff
- Teachers
- Accountant / cashier
- Read-only or reporting users, if required

The application is expected to run on a server located at the school and be accessed by approximately 4–5 Windows computers over the school's LAN. Internet access should not be required for ordinary in-school workflows. Internet-dependent features, if later introduced, must fail gracefully when the connection is unavailable.

The school has indicated that electricity reliability may be poor. Backup power and tested data backups are therefore operational requirements, not optional enhancements.

## 3. Product goals

1. Maintain accurate student and guardian records.
2. Organize school years, levels, classes, and enrollments.
3. Record attendance and absences.
4. Maintain teacher and staff information.
5. Manage timetables and class assignments.
6. Track tuition invoices, payments, balances, and receipts.
7. Record academic assessments and produce basic reports.
8. Provide role-based access and an audit trail for important changes.
9. Support French and Arabic, including RTL presentation.
10. Protect student and family information and support reliable backup and recovery.

## 4. Functional requirements

Priority legend: **P0** = required for the first usable release; **P1** = important follow-up; **P2** = later enhancement.

### 4.1 Authentication and user management — P0

- Users must sign in with individual accounts.
- Administrators can create, disable, and reset user accounts.
- Permissions must be assigned by role and, where necessary, by module/action.
- The system must automatically end or lock inactive sessions after a configurable period.
- Shared staff accounts should not be used.

### 4.2 School year, levels, classes, and enrollment — P0

- Configure school years and their start/end dates.
- Configure grade levels and classes.
- Register a student with a unique internal student number.
- Record essential student details, enrollment status, class, and school year.
- Link one or more parents/guardians to a student and record contact details.
- Support transfers, withdrawals, and re-enrollment without deleting historical records.
- Prevent accidental duplicate student records through clear warnings and review.

### 4.3 Attendance — P0

- Teachers or authorized staff can record daily attendance by class.
- Attendance statuses should be configurable (for example: present, absent, late, excused).
- Authorized staff can correct a record, with the change recorded in the audit log.
- Reports can be filtered by student, class, and date range.
- The system must distinguish an unrecorded attendance session from a student absence.

### 4.4 Staff and teacher management — P0

- Maintain staff profiles and employment/contact information appropriate to the school's needs.
- Assign teachers to classes and subjects.
- Restrict access to staff records to authorized roles.

### 4.5 Timetable — P1

- Define periods, days, subjects, rooms, classes, and teacher assignments.
- Warn about teacher or class scheduling conflicts.
- Allow authorized staff to view and print timetables.

### 4.6 Fees and payments — P0

- Configure fee items and payment schedules.
- Create student invoices or fee statements.
- Record payments with date, amount, method, reference, and receiving user.
- Issue printable receipts with unique references.
- Show paid, partially paid, and outstanding balances.
- Corrections, cancellations, and refunds must be permission-controlled and auditable.
- The software must not silently alter historical financial transactions.

### 4.7 Academic records — P1

- Configure subjects and assessment periods.
- Record marks or evaluation results according to school-approved rules.
- Produce student and class summaries.
- Keep historical results associated with the relevant school year.

### 4.8 Reports and exports — P1

- Provide lists and summaries for students, attendance, fees, and academic records.
- Support date and class filters.
- Provide print-friendly output.
- Any export of personal data must be restricted to authorized users and logged where practical.

### 4.9 Language and accessibility — P0

- Provide French and Arabic interface translations.
- Allow users to switch language.
- Support RTL layout for Arabic and LTR layout for French.
- Ensure mixed Arabic/French names, numbers, and dates remain readable.
- Store text in Unicode.
- Do not rely on color alone to communicate status.

## 5. Non-functional requirements

### Reliability and data integrity

- A failed operation must not leave partially saved financial or enrollment data.
- Important operations should use database transactions.
- The system must provide a documented backup and restore process.
- Backups must be checked periodically through restore tests.

### Security and privacy

- Apply least-privilege access.
- Store passwords using a modern password-hashing algorithm; never store plain-text passwords.
- Use secure session handling.
- Validate inputs on the server.
- Protect against common web application risks, including injection and cross-site scripting.
- Do not expose student or family data in public repositories, demo screenshots, test fixtures, or issue reports.
- Maintain an audit trail for sensitive actions.

### Performance

- The initial target is approximately 300 students and 4–5 simultaneous office computers.
- Common screens and searches should feel responsive on the school's LAN.
- Performance targets must be measured during testing on the actual server and network.

### Maintainability

- Keep modules separated and document important design decisions.
- Use automated tests for critical business rules.
- Provide installation, update, backup, and recovery instructions.
- Track changes in the repository.

## 6. Initial release boundaries

### In scope for the first usable release

- Authentication and roles
- School year, levels, classes, student and guardian records
- Enrollment
- Attendance
- Basic staff/teacher records
- Fee tracking, payments, and receipts
- French and Arabic interface foundations
- Basic reports
- Backup and restore procedures

### Not committed for the first release

- Multi-school hosting
- Parent or student mobile applications
- Online payment gateways
- SMS/WhatsApp integrations
- Payroll
- E-learning / virtual classroom
- Government-system integrations
- Cloud hosting

These may be evaluated later after the core system is stable and the school confirms the need.

## 7. Acceptance criteria for the first usable release

The first release is not considered ready until:

- Authorized users can sign in and are restricted to their permissions.
- An administrator can configure a school year, levels, and classes.
- Staff can register students and guardians and enroll students in classes.
- Authorized staff can record and review attendance.
- Authorized financial staff can create fee records, record payments, and print receipts.
- French and Arabic are usable, including RTL layout.
- A backup can be created and restored successfully using documented steps.
- Critical workflows have repeatable tests.
- No real student or family data is committed to Git.

## 8. Open questions to validate with the school

- Exact school-year structure and enrollment rules
- Levels, class naming, and maximum class sizes
- Attendance statuses and correction approval process
- Fee types, discounts, installment rules, and receipt format
- Grading scale, assessment periods, and report-card format
- Which roles may view financial, academic, and personal data
- Required printed documents and their French/Arabic wording
- Backup retention period and who is responsible for restore testing
- Whether parent communication is needed in a later release

## 9. Requirements status

This document records the current planning baseline. It is not evidence that any listed feature has already been implemented. Requirements should be updated after interviews with the director, secretariat, teachers, and accounting staff.
