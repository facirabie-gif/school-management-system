# Database Design — Initial Conceptual Model

**Status:** Conceptual only. This is not a final SQL schema.

## 1. Design goals

- Preserve accurate school-year history.
- Avoid duplicate student identities.
- Keep financial records auditable.
- Support French and Arabic text through Unicode.
- Apply relational integrity to important links.
- Avoid storing unnecessary sensitive information.

## 2. Proposed entities

| Entity | Purpose | Important relationships |
|---|---|---|
| SchoolYear | Defines an academic year | Has levels/classes, enrollments |
| GradeLevel | Defines a level | Has classes |
| Class | A class/group in a school year | Has enrollments, timetable entries |
| Student | Core student profile | Linked to guardians and enrollments |
| Guardian | Parent or legal guardian contact | Linked to one or more students |
| StudentGuardian | Relationship and contact permissions | Joins students and guardians |
| Enrollment | Student's placement for a school year | Links student, school year, class |
| StaffMember | Teacher or administrative employee | May have user account |
| Subject | Teachable subject | Used by timetable and assessments |
| TeachingAssignment | Teacher/class/subject assignment | Links staff, class, subject |
| AttendanceSession | A class attendance event | Belongs to a class and date |
| AttendanceRecord | Student status for a session | Links session and enrollment/student |
| FeeType | Type of fee | Used by invoices |
| Invoice | Amount owed by a student | Has invoice lines and payments |
| InvoiceLine | Individual charge | Belongs to an invoice |
| Payment | Money received | Applied to one or more invoices as designed |
| Receipt | Evidence of a recorded payment | References payment |
| AssessmentPeriod | Term or evaluation period | Used by assessments |
| Assessment | Student result for a subject/period | Links enrollment, subject, period |
| User | Login identity | Has role assignments |
| Role / Permission | Access control | Assigned to users |
| AuditEvent | Record of sensitive actions | References actor and affected record |

## 3. Important relationship rules

- A student may have multiple enrollments over different school years.
- An enrollment belongs to one school year and one class at a time.
- A student may have multiple guardians; a guardian may be linked to multiple students.
- Attendance should be linked to the relevant class/session and enrollment so historical reports remain meaningful.
- A payment must have a traceable amount, date, method, reference, and recording user.
- A receipt must reference a real payment and must not be silently reused for another payment.
- Academic results must be tied to the relevant school year, enrollment, subject, and assessment period.
- User access must be separate from student/staff profile data.

## 4. Data integrity rules to define

- Unique internal student number.
- Unique login identifier for each user.
- No duplicate attendance record for the same student and session.
- Amounts use a precise decimal representation, not floating-point arithmetic.
- Payment reversals and invoice corrections are traceable.
- Foreign keys protect important relationships.
- Required fields and allowed status values are validated.
- Time zone and date conventions are documented.

## 5. Privacy and data minimization

Only collect information the school genuinely needs. Do not place real names, dates of birth, addresses, phone numbers, grades, payment records, identity documents, database dumps, or production backups in this public repository.

Use synthetic records for development and screenshots. Access to real records must be limited by role and school policy.

## 6. Questions before writing migrations

- What student identifier is already used by the school?
- Can a student change class during a school year?
- Can one invoice cover several fee types?
- Can one payment be allocated across several invoices?
- What is the school's approved policy for refunds and cancelled receipts?
- Which grading rules apply to each level?
- Which guardian is authorized to receive communications?
- What records must be retained and for how long?

The conceptual model must be reviewed with school staff before implementation.
