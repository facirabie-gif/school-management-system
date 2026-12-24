# Security, Privacy, Backup, and Recovery

**Status:** Minimum planning baseline. Complete a security review before production use.

## 1. Student and family privacy

Student, guardian, staff, academic, and financial records are sensitive operational information.

- Collect only information required for school operations.
- Restrict access by role and job responsibility.
- Use synthetic data in development, demos, screenshots, and automated tests.
- Never commit real student records, production database files, exports, credentials, API keys, or backup archives to Git.
- Define who may export records and how exported files are protected.
- Establish retention, correction, and deletion procedures with the school.

## 2. Authentication and application security

- Use individual accounts and strong password-hashing.
- Never store or log plain-text passwords.
- Apply server-side authorization to every protected endpoint and operation.
- Validate and normalize all user input.
- Use parameterized database queries or a safe data-access layer.
- Protect sessions and sensitive actions against cross-site request forgery where applicable.
- Use secure transport for any connection that crosses an untrusted network.
- Keep operating system, dependencies, and application components updated.
- Restrict administrator access and document account recovery.
- Record security-relevant events without logging secrets or unnecessary personal data.

## 3. LAN and server security

- Keep the database accessible only to the application server and authorized administration tools.
- Do not expose database ports or the application directly to the public internet.
- Use a firewall and restrict management access.
- Secure the server physically and limit local administrator accounts.
- Use wired networking for the server where practical.
- Document server name/address, ports, update procedure, and responsible administrator in a private operations document—not in public issues if it creates a security risk.

## 4. Backup policy to agree with the school

A proposed starting policy, subject to approval:

- Automated daily database backup.
- More frequent backups if the volume of daily transactions requires them.
- At least one backup copy stored separately from the production server.
- Periodic offline/removable backup stored securely.
- Restricted access to backup files; encrypt them where supported.
- Retention period approved by the school.
- Record backup success/failure and alert the responsible administrator.
- Test restoration regularly and after major upgrades.

A backup job reporting success is not enough: perform actual restore tests.

## 5. Recovery planning

Agree on:

- **Recovery Point Objective (RPO):** maximum acceptable amount of recent data loss.
- **Recovery Time Objective (RTO):** maximum acceptable time to restore service.
- Who is authorized to initiate recovery.
- Where backup copies are stored.
- How to restore the database and application version together.
- How to verify restored student, attendance, and financial records.

## 6. Electricity resilience

Because power may be unreliable:

- Select a UPS sized for the server and essential network equipment.
- Configure safe shutdown when battery capacity is low, if supported.
- Do not rely on a UPS as the only protection against data loss.
- Test shutdown and recovery procedures.
- Keep backups on a separate device or location.

## 7. Incident response

Document a simple procedure for suspected account compromise, malware, lost equipment, accidental disclosure, or data corruption:

1. Restrict affected accounts or systems.
2. Preserve relevant logs and evidence.
3. Notify the designated school decision-maker.
4. Assess what data and systems may be affected.
5. Restore from a known-good backup if necessary.
6. Reset credentials and patch the cause.
7. Record the incident and preventive actions.

## 8. Production readiness checklist

- [ ] Role and permission matrix approved.
- [ ] Authentication and authorization tested.
- [ ] No production data or secrets in Git.
- [ ] Firewall and LAN access reviewed.
- [ ] Backup schedule configured.
- [ ] Separate backup copy available.
- [ ] Restore test completed and recorded.
- [ ] UPS and safe shutdown tested.
- [ ] Responsible administrator identified.
- [ ] Staff know how to report incidents.
