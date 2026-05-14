# SOX ITGC Control Catalog

The complete reference catalog of common ITGC controls across the four domains. Load when drafting control narratives, conducting gap assessments, or designing a control matrix.

## Table of contents

1. [Control statement template](#control-statement-template)
2. [Access to Programs and Data (APD)](#access-to-programs-and-data-apd)
3. [Change Management (CM)](#change-management-cm)
4. [Computer Operations (CO)](#computer-operations-co)
5. [Systems Development Life Cycle (SDLC)](#systems-development-life-cycle-sdlc)
6. [Database administration controls (DBA)](#database-administration-controls-dba)
7. [Control numbering conventions](#control-numbering-conventions)

---

## Control statement template

Every ITGC control narrative must capture all of the following fields. Use this template verbatim when drafting:

```
Control ID:        ITGC-{DOMAIN}-{NNN}
Domain:            APD | CM | CO | SDLC | DBA
Control Objective: (the financial reporting risk this control addresses)
Control Activity:  (what is performed, by whom, how often, with what input/output)
Frequency:         Continuous | Daily | Weekly | Monthly | Quarterly | Annually | Event-driven
Type:              Preventive | Detective | Corrective
Method:            Manual | Automated | IT-Dependent Manual (ITDM)
Owner:             (role, not person)
Reviewer:          (role)
Evidence:          (artifact + retention location + retention period)
IPE used:          (list reports/queries with C&A validation requirement)
EUC flag:          Yes/No — if Yes, describe the spreadsheet/script and its controls
Mapped risks:      (financial statement assertion: E/O, C, V/A, R/O, P/D)
Test procedure:    (walkthrough + sample-based test)
```

**Assertions reference**: E/O = Existence/Occurrence, C = Completeness, V/A = Valuation/Allocation, R/O = Rights/Obligations, P/D = Presentation/Disclosure.

---

## Access to Programs and Data (APD)

The most heavily tested ITGC domain. Auditors focus here because access failures are the most common path to fraud and misstatement.

### APD-001: New user access provisioning

**Objective**: Ensure access to financially-relevant applications is granted only to authorized personnel based on documented job responsibilities.

**Activity**: Access requests are submitted via a ticketing system, approved by the requester's manager and the application owner, then provisioned by IT. Role-based access (RBAC) is applied where defined.

**Frequency**: Event-driven (per request). **Type**: Preventive. **Method**: ITDM.

**Evidence**: Ticket records with timestamps, approver identity, role granted, and provisioning confirmation. Sampled tickets reconciled against actual access in the application.

**Test**: Select sample of new hires/transfers during audit period. For each: verify ticket exists, approvers were appropriate, access granted matches request, access was granted within SLA.

**Common gaps**: Approver and requester are the same person. Manager approval present but application owner approval missing. Access granted before approval timestamp.

### APD-002: User access termination

**Objective**: Ensure access is revoked promptly upon termination or role change to prevent unauthorized post-employment access.

**Activity**: HR initiates termination workflow; IT receives notification and disables access to all in-scope applications within defined SLA (typically same-day for involuntary terminations, end-of-day for voluntary).

**Frequency**: Event-driven. **Type**: Preventive. **Method**: ITDM (often automated via SSO/IGA).

**Evidence**: HR termination list reconciled to access-disable confirmations for each in-scope application. SLA breaches documented with remediation.

**Test**: Reconcile complete HR termination population to actual disable timestamps in each in-scope app. Verify access disabled within SLA. **C&A note**: the HR termination report is IPE — auditor will verify completeness against HRIS source.

**Common gaps**: Federated SSO covers some apps but not all (e.g., contractor portals, legacy systems). Contractors not in HRIS. Service accounts shared with departing employees.

### APD-003: Periodic user access review (UAR)

**Objective**: Ensure access remains commensurate with current job responsibilities through periodic recertification by application owners or managers.

**Activity**: Quarterly (or semi-annually for some Tier 2 apps), application owners review the complete user list and confirm each user's access is still appropriate. Inappropriate access is removed; removals are tracked to completion.

**Frequency**: Quarterly is the default; some auditors accept semi-annual for Tier 2. **Type**: Detective. **Method**: ITDM.

**Evidence**: User list extract (with C&A validation), reviewer attestations, removal tickets for revoked access, completion sign-off.

**Test**: For each review cycle in scope: verify list completeness, review was performed by appropriate reviewer, all flagged removals were actioned, follow-up review confirmed removals.

**Common gaps**: Reviewer rubber-stamps without scrutiny (no removals flagged across multiple cycles for a large user base is a red flag). User list source not validated for completeness. Generic/service accounts excluded from review without justification.

### APD-004: Privileged access management

**Objective**: Ensure privileged access (admin, root, sudo, sysadmin, DBA) is restricted to authorized personnel, monitored, and used only for approved activities.

**Activity**: Privileged accounts are inventoried, access is granted via documented approval, all privileged sessions are logged, and a periodic review of privileged users is performed (typically more frequent than standard UAR — monthly or quarterly).

**Frequency**: Continuous monitoring + monthly/quarterly review. **Type**: Preventive + Detective. **Method**: Automated logging + ITDM review.

**Evidence**: Privileged account inventory, approval tickets, session logs, review evidence, alerting configuration.

**Test**: Verify inventory completeness (often validated via direct query of identity provider or PAM tool). Sample privileged sessions and verify a corresponding approved activity (e.g., change ticket). Verify review cadence and remediation.

**Common gaps**: Break-glass accounts not inventoried. Shared admin accounts without individual attribution. Cloud root accounts not monitored. Just-in-time (JIT) elevation lacking audit trail.

### APD-005: Password and authentication controls

**Objective**: Ensure authentication mechanisms enforce strong password and session management standards aligned with policy.

**Activity**: Application or identity provider enforces password complexity, length, history, expiration (where required by policy), MFA, account lockout after failed attempts, and session timeout.

**Frequency**: Continuous (automated). **Type**: Preventive. **Method**: Automated.

**Evidence**: System configuration screenshots/exports showing parameter values; policy mapping; periodic config validation.

**Test**: Inspect configuration of each in-scope application or its identity provider. Verify against policy. For SSO-federated apps, validate the IdP configuration once and rely on it across all federated apps (with auditor agreement).

**Common gaps**: Legacy apps not SSO-federated and configured to lower standards. Local accounts bypassing SSO. MFA enabled for users but not for service accounts or break-glass.

### APD-006: Segregation of duties (SoD)

**Objective**: Ensure no individual can both perpetrate and conceal a fraud or material error in a financially-relevant process.

**Activity**: SoD rule matrix is defined for each in-scope application identifying incompatible functions (e.g., create vendor + approve invoice + release payment). Access design enforces separation; violations are detected and remediated through compensating controls.

**Frequency**: Continuous (rule engine) + periodic review. **Type**: Preventive + Detective. **Method**: Automated + ITDM.

**Evidence**: SoD rule matrix, violation reports, remediation tickets, compensating control evidence.

**Test**: Verify SoD matrix is current and approved. Run/inspect violation report for the period. For each violation: verify compensating control performed and evidenced.

**Common gaps**: SoD matrix not updated when business processes change. "Approved" violations have no compensating control documented. Toxic combinations across systems (e.g., create user in HR + approve payroll in ERP) not analyzed.

### APD-007: Generic and shared account restrictions

**Objective**: Prevent use of generic/shared accounts for activities that affect financial reporting, ensuring individual accountability.

**Activity**: Generic accounts (admin, root, service, application) are inventoried, restricted in use, monitored, and password-vaulted where required for legitimate use. Use of generic accounts for transactional activity is prohibited.

**Frequency**: Continuous monitoring + periodic review. **Type**: Preventive + Detective. **Method**: ITDM.

**Evidence**: Inventory, vault access logs, monitoring alerts, policy.

**Test**: Verify inventory completeness. Sample shared account usage and verify legitimacy. Inspect monitoring alerts for unauthorized use.

---

## Change Management (CM)

The second most-tested domain. Auditors look for unauthorized changes reaching production.

### CM-001: Change request and approval

**Objective**: Ensure all changes to production systems are documented, justified, and approved by appropriate parties before implementation.

**Activity**: Changes are requested via a change management system (ServiceNow, Jira, etc.) with description, business justification, risk assessment, test plan, rollback plan. Approval by change owner and CAB (Change Advisory Board) or designated approver is required before deployment.

**Frequency**: Event-driven (every change). **Type**: Preventive. **Method**: ITDM.

**Evidence**: Change records, approval workflows, deployment confirmation.

**Test**: Reconcile complete population of production changes (extracted from deployment system, not change management system — common C&A failure) to change records. For each: verify approval before deployment timestamp.

**Common gaps**: Population is taken from the change management tool itself, missing changes deployed directly. Approvals are batch-applied retroactively. Emergency changes lack proper post-implementation review.

### CM-002: Code review and testing

**Objective**: Ensure changes are reviewed for quality, security, and functional correctness before production deployment.

**Activity**: Code changes require peer review (pull request approval by ≥1 reviewer other than the author) and successful test execution (unit, integration, regression as applicable) before merge to the production branch.

**Frequency**: Event-driven. **Type**: Preventive. **Method**: Automated (enforced by branch protection rules) + ITDM (reviewer attests).

**Evidence**: Pull request records with reviewer identity, comments, test results, merge timestamp.

**Test**: Sample production deployments. For each: trace to the PR(s) that produced the change; verify reviewer ≠ author, test results passing, merge after approval. **IPE note**: the deployment-to-PR linkage is often IPE — validate the lineage query.

**Common gaps**: Author bypasses review for "emergency" merges. Reviewer is a junior teammate without functional knowledge. Branch protection bypassed by admins. Tests are skipped or set to non-blocking.

### CM-003: Segregation of dev / test / prod environments

**Objective**: Prevent unauthorized or untested changes from reaching production by enforcing environment isolation.

**Activity**: Developers do not have direct write access to production. Deployments to production are performed by a separate role (release engineer, deployment service account) or automated pipeline. Production credentials are not accessible from dev or test environments.

**Frequency**: Continuous. **Type**: Preventive. **Method**: Automated + APD-enforced.

**Evidence**: Access matrices showing developer access scoped to non-prod; deployment role permissions; network segmentation; pipeline service account permissions.

**Test**: Inspect access lists for production. Verify developers have no write access. Verify deployment pipeline has appropriate, scoped credentials. Test SoD by attempting an unauthorized direct deploy.

**Common gaps**: "Read-only" production access for developers that allows config changes. Shared service accounts used across environments. Production database accessible from developer laptops.

### CM-004: Emergency change procedures

**Objective**: Ensure emergency changes (those that cannot wait for normal CAB approval) are still controlled, documented, and reviewed.

**Activity**: Emergency change procedure is defined: who can approve, what justification is required, what notifications happen. Post-implementation review (PIR) is performed within a defined window (typically 1–5 business days).

**Frequency**: Event-driven. **Type**: Detective. **Method**: ITDM.

**Evidence**: Emergency change records, PIR records, retroactive CAB review.

**Test**: Identify all emergency changes in period. Verify each followed the documented procedure and received PIR.

**Common gaps**: "Emergency" is used as a workaround to skip approval. PIRs are not performed or are perfunctory.

### CM-005: Configuration baseline and version control

**Objective**: Ensure source code and configuration are version-controlled, tagged for releases, and recoverable to any production state.

**Activity**: All production-affecting code and configuration is stored in version control (Git). Production releases are tagged. Branch protection prevents force-pushes and history rewriting on protected branches.

**Frequency**: Continuous. **Type**: Preventive. **Method**: Automated.

**Evidence**: Repository configuration showing branch protections, signed tags, release history.

**Test**: Inspect repository configuration. Verify production branches have protection. Sample releases and verify tag and history integrity.

**Common gaps**: Hotfix branches with weaker protection. IaC repos not in scope despite controlling production infrastructure. Database schema changes outside version control.

---

## Computer Operations (CO)

Often the lightest-touched domain but critical for completeness and timeliness of financial data.

### CO-001: Batch job scheduling and monitoring

**Objective**: Ensure scheduled batch jobs supporting financial reporting (close jobs, interface jobs, GL postings) execute successfully and failures are detected and resolved.

**Activity**: Batch jobs are scheduled via an enterprise scheduler. Failures generate alerts to the operations team. Issues are logged in an incident system and resolved with documented root cause and resolution.

**Frequency**: Continuous (per schedule). **Type**: Detective. **Method**: Automated + ITDM.

**Evidence**: Job execution logs, alert configurations, incident records for failures, resolution evidence.

**Test**: Inspect scheduler config for in-scope jobs. Sample failed jobs and verify incident response. Reconcile complete failure population to incident tickets.

**Common gaps**: "Soft fail" jobs that complete with errors but are not flagged. Alerts go to a mailbox no one monitors. Manual reruns are not documented.

### CO-002: Backup and recovery

**Objective**: Ensure financially-relevant systems and data can be recovered in the event of failure within RTO/RPO objectives.

**Activity**: Backups are performed per schedule, success is monitored, periodic restore testing is performed (typically annually).

**Frequency**: Daily backups, annual restore test. **Type**: Preventive (the capability itself), Detective (the testing). **Method**: Automated + ITDM.

**Evidence**: Backup logs, restore test reports, RTO/RPO compliance evidence.

**Test**: Sample backup execution. Inspect restore test results. Verify RTO/RPO met in test.

**Common gaps**: Cloud-native databases assumed to be backed up because they're managed services, without explicit configuration verification. Restore test relies on simulated data, not actual production data sample.

### CO-003: Incident management

**Objective**: Ensure incidents affecting financial systems are identified, escalated, and resolved with documented root cause.

**Activity**: Incidents are logged in a tracking system with severity, impact, root cause, resolution, and lessons learned. Severity-1 incidents trigger executive notification.

**Frequency**: Event-driven. **Type**: Detective + Corrective. **Method**: ITDM.

**Evidence**: Incident records, escalation evidence, root cause analyses.

**Test**: Sample incidents affecting in-scope systems. Verify lifecycle followed.

### CO-004: Data interface monitoring

**Objective**: Ensure data interfaces (file transfers, API integrations, ETL jobs) between systems supporting financial reporting transmit complete and accurate data.

**Activity**: Interfaces have built-in record-count reconciliation, checksums, or hash validation. Failures or mismatches generate alerts. Reconciliations are documented.

**Frequency**: Per interface execution. **Type**: Detective. **Method**: Automated.

**Evidence**: Interface logs, reconciliation reports, exception handling records.

**Test**: For each in-scope interface, inspect monitoring configuration and exception handling. Sample reconciliations.

**Common gaps**: Reconciliation exists but exceptions are auto-acknowledged. Hash/count is logged but not compared. Interface failures fall back to manual file drop without documented controls.

---

## Systems Development Life Cycle (SDLC)

Event-driven domain — only in scope when new systems or major changes are being implemented during the audit period.

### SDLC-001: System selection and design

**Objective**: Ensure new financially-relevant systems are selected through a documented process considering financial reporting requirements.

**Activity**: New system selection includes requirements documentation (including ICFR requirements), vendor due diligence, security review, and approval by business and IT leadership.

**Evidence**: Requirements documents, vendor evaluation, approval records.

### SDLC-002: User Acceptance Testing (UAT)

**Objective**: Ensure system functionality, including financial reporting outputs, is validated by business users before go-live.

**Activity**: UAT test cases cover financial reporting scenarios. Defects are tracked, prioritized, and resolved. Business user sign-off is required before go-live.

**Evidence**: Test cases, execution results, defect logs, sign-off documents.

**Test**: Inspect UAT records for any in-scope go-live during the period.

### SDLC-003: Data migration / conversion

**Objective**: Ensure data migrated from legacy to new system is complete, accurate, and reconciled.

**Activity**: Migration plan defines reconciliation approach (record counts, control totals, sampling). Reconciliation is performed and signed off before go-live.

**Evidence**: Migration plan, reconciliation results, sign-off, post-migration audit trail.

**Test**: Inspect reconciliation for any in-scope migration. **C&A note**: source and target counts are IPE — validate query lineage.

### SDLC-004: Go-live approval

**Objective**: Ensure new systems go live only after all required controls are tested and approvals secured.

**Activity**: Go-live checklist confirms training complete, UAT signed off, data migrated and reconciled, support model defined, rollback plan documented. Executive sponsor signs off.

**Evidence**: Checklist, approvals.

---

## Database administration controls (DBA)

Some firms fold these into APD (for DBA user access) and CM (for schema changes). Others break them out. Common DBA controls:

- **DBA-001**: Direct database write access restricted to DBA role; DBA actions logged and reviewed.
- **DBA-002**: Schema changes follow change management (CM-001).
- **DBA-003**: Production data not used in non-prod environments without masking/anonymization.
- **DBA-004**: Database audit logging enabled for in-scope databases and reviewed.

---

## Control numbering conventions

If the user does not have an existing numbering scheme, propose:

```
ITGC-{DOMAIN}-{NNN}
```

Where domain is one of: `APD`, `CM`, `CO`, `SDLC`, `DBA`. Number sequentially within domain, with gaps allowed for future controls.

For multi-entity organizations, prepend a short entity code:

```
{ENTITY}-ITGC-{DOMAIN}-{NNN}
```

Always confirm with the user before applying a numbering scheme — many organizations have legacy schemes inherited from a prior auditor or GRC tool, and consistency matters more than naming aesthetics.
