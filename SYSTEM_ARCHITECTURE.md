# System Architecture (Proposed)

**Status:** Initial architecture proposal — technology choices are not yet finalized.

## 1. Deployment model

The first version is intended for one school and an on-premises Windows server, accessed by 4–5 Windows workstations over a wired or wireless LAN.

```text
Office workstations (web browsers)
       |       |       |
       +------- LAN ---+
                       |
              School application
                 server
                       |
                Application DB
                       |
          Local backup + separate
          protected backup destination
```

The diagram is conceptual. The final deployment topology depends on the selected framework, database, server capacity, and security review.

## 2. Architectural principles

- **Single-school first:** Do not add multi-tenant complexity to the initial release.
- **Modular design:** Separate student administration, attendance, finance, academics, staff, reporting, and identity/access.
- **Server-side authorization:** Hiding a button in the interface is not security; permissions must be checked by the server for every protected action.
- **LAN-first:** Core workflows should work without an internet connection.
- **Data integrity:** Use database transactions for operations that must succeed or fail as a unit.
- **Bilingual by design:** Keep translations separate from business logic and support both LTR and RTL layouts.
- **Recoverability:** Document backup, restore, and update procedures before production use.
- **No premature technology lock-in:** Select the stack after comparing maintainability, Windows deployment, local support, testing, and long-term operation.

## 3. Logical modules

1. Identity and access management
2. School configuration (school year, levels, classes, subjects)
3. Students and guardians
4. Enrollment and class assignment
5. Attendance
6. Staff and teachers
7. Timetable
8. Fees, invoices, payments, and receipts
9. Academic assessments and results
10. Reports and exports
11. Audit logging
12. Backup and system administration

## 4. Suggested application layers

- **Presentation layer:** Responsive browser interface, French/Arabic translations, RTL/LTR handling.
- **Application layer:** Use cases and business rules; validates requests and coordinates modules.
- **Domain layer:** Core entities and rules, independent from UI details.
- **Persistence layer:** Database access, migrations, transactions, and backups.
- **Infrastructure layer:** Authentication support, logging, file storage, printing, and scheduled maintenance.

Avoid allowing interface code to directly modify database tables.

## 5. Network and access

- Prefer wired Ethernet for the server and fixed office workstations where practical.
- Restrict application access to the school's trusted LAN unless remote access is deliberately designed and secured.
- Do not expose the database port directly to the internet.
- Remote access, if later required, should use a properly configured VPN or another reviewed secure access solution.
- Use static/reserved server addressing and document the LAN configuration.

## 6. Database design principles

- Use stable internal identifiers rather than student names as keys.
- Preserve historical enrollment, attendance, and financial records.
- Use explicit school-year relationships.
- Record who created or changed sensitive records and when.
- Use migrations to version database structure changes.
- Define retention and deletion rules before storing real student information.
- Avoid hard deletion of financial transactions; use controlled reversal/correction records.

See [DATABASE_DESIGN.md](DATABASE_DESIGN.md) for the initial conceptual model.

## 7. Resilience and power

Because electricity may be unreliable:

- Size a UPS for the server and essential network equipment.
- Configure safe shutdown where supported.
- Use automatic database backups on a documented schedule.
- Keep at least one backup copy separate from the server.
- Consider an offline or removable backup stored securely.
- Perform restore tests and record the result.
- Define recovery-point and recovery-time objectives with the school before production.

A UPS does not replace backups, and a backup is not proven until a restore has been tested.

## 8. Environments and release process

Plan separate environments:

- **Development:** Synthetic test data only.
- **Testing/staging:** Controlled test environment, no real student data unless formally approved and protected.
- **Production:** School records, restricted administrator access, monitored backups.

Every release should include a version number, change notes, migration instructions, backup reminder, and rollback/recovery guidance.

## 9. Architecture decisions still open

The following should be decided only after requirements and constraints are validated:

- Backend language and framework
- Frontend framework
- Database engine
- Authentication/session approach
- Packaging and Windows service/deployment method
- Printing and PDF generation
- Backup automation method
- Whether a browser-based LAN application is the best fit

Record final choices in architecture decision records rather than silently treating proposals as facts.
