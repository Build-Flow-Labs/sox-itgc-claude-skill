# SOX ITGC Policy Templates

Templates for the foundational policies that underpin ITGC. Use when drafting first-time policies or refreshing existing ones for SOX audit-readiness.

## Table of contents

1. [Document control block](#document-control-block)
2. [Logical Access Control Policy](#logical-access-control-policy)
3. [Change Management Policy](#change-management-policy)
4. [Systems Development Life Cycle Policy](#systems-development-life-cycle-policy)
5. [Computer Operations Policy](#computer-operations-policy)
6. [Segregation of Duties Policy](#segregation-of-duties-policy)
7. [End-User Computing Policy](#end-user-computing-policy)

---

## Document control block

Every policy supporting SOX ITGC must have a document control block. Standard fields:

```
Document title:
Document ID:
Version:
Effective date:
Next review date: (typically annually)
Owner: (role)
Approved by: (role and date)
Classification: Internal
Related controls: (list of ITGC IDs the policy supports)
Related policies: (cross-references)
Revision history: (version, date, change summary, approver)
```

---

## Logical Access Control Policy

### 1. Purpose
Establish requirements for granting, modifying, reviewing, and revoking logical access to information systems supporting financial reporting, ensuring access is appropriate and timely.

### 2. Scope
All information systems classified as in-scope for SOX Section 404 ICFR. Applies to all employees, contractors, and service accounts.

### 3. Roles and responsibilities
- **Application Owner**: approves access requests; performs periodic access reviews.
- **System Administrator**: provisions and deprovisions access.
- **Manager**: approves access requests for direct reports.
- **SOX PMO**: monitors policy compliance; coordinates with external auditor.
- **HR**: triggers termination workflows.

### 4. Policy statements

4.1 **Access principle**: Access is granted on the principle of least privilege and need-to-know.

4.2 **Authorization**: Access requires documented approval by the requester's manager and the application owner before provisioning.

4.3 **Role-based access**: Where defined, access is granted via role assignment rather than discrete permissions. Roles are reviewed and approved by the application owner.

4.4 **Provisioning SLA**: Access is provisioned within 2 business days of approval.

4.5 **Termination**: Access to all in-scope systems is disabled on the effective termination date — same-day for involuntary terminations, end-of-day for voluntary.

4.6 **Periodic access review**: Application owners review user access at least quarterly for Tier 1 systems and at least semi-annually for Tier 2 systems. Reviews must use a complete user listing with C&A-validated source.

4.7 **Privileged access**: Privileged access is restricted to authorized administrators, granted via documented approval, logged, and reviewed monthly.

4.8 **Authentication**: All in-scope systems enforce strong authentication, including multi-factor authentication for all users with access to production environments.

4.9 **Shared accounts**: Shared accounts are restricted, inventoried, and prohibited for use in transactional activities affecting financial reporting.

4.10 **Segregation of duties**: A documented SoD matrix is maintained for each in-scope application. Violations are detected and either eliminated or compensated through documented detective controls.

### 5. Exceptions
Exceptions require approval by the SOX PMO and Application Owner with a documented compensating control. Exceptions are reviewed at least annually.

### 6. Enforcement
Policy violations may result in disciplinary action up to termination.

### 7. Related controls
ITGC-APD-001 through ITGC-APD-007.

---

## Change Management Policy

### 1. Purpose
Establish requirements for managing changes to information systems supporting financial reporting, ensuring changes are authorized, tested, and traceable.

### 2. Scope
All production-affecting changes to in-scope systems, including application code, configuration, infrastructure as code (IaC), database schema, and integrations.

### 3. Policy statements

3.1 **Change record**: Every production-affecting change has a documented change record with description, justification, risk assessment, test plan, and rollback plan.

3.2 **Approval**: Changes require approval by the change owner and an independent approver (CAB or designated authority) before deployment.

3.3 **Code review**: Code changes require peer review by a developer other than the author. Reviewer attestation is captured in the version control system.

3.4 **Testing**: Changes must pass defined automated tests (unit, integration, security) before deployment to production.

3.5 **Environment segregation**: Developers do not have direct write access to production. Deployments are performed via authorized roles or pipelines with appropriate, scoped credentials.

3.6 **Emergency changes**: Emergency changes follow a documented exception procedure with post-implementation review (PIR) completed within 5 business days.

3.7 **Version control**: All production-affecting code and configuration is stored in version control with branch protection on the production branch.

3.8 **Database changes**: Database schema changes follow the same change management process as application code.

3.9 **Audit trail**: Change records, approvals, code review records, test results, and deployment confirmations are retained for 7 years.

### 4. Roles and responsibilities
- **Change Owner**: submits and justifies the change.
- **Reviewer**: performs code review; reviewer ≠ author.
- **CAB / Designated Approver**: approves deployment.
- **Release Engineer / Pipeline**: performs deployment.
- **Platform Engineering**: maintains change management tooling.

### 5. Related controls
ITGC-CM-001 through ITGC-CM-005.

---

## Systems Development Life Cycle Policy

### 1. Purpose
Establish a controlled process for the design, development, testing, deployment, and decommissioning of new systems and major system enhancements supporting financial reporting.

### 2. Scope
New in-scope applications and major enhancements to existing in-scope applications.

### 3. Policy statements

3.1 **Selection**: New systems supporting financial reporting are selected through a documented process including requirements (functional, security, ICFR), vendor due diligence, and approval by IT and business leadership.

3.2 **Design**: System design includes ICFR considerations: audit logging, access controls, separation of duties, completeness/accuracy of data flows, and IPE capabilities.

3.3 **Testing**: Functional testing, user acceptance testing (UAT), and security testing are completed before go-live. UAT includes financial reporting scenarios with business sign-off.

3.4 **Data migration**: Data migrated from legacy to new systems is reconciled (record count, control totals, sampling) with results signed off before go-live.

3.5 **Go-live approval**: Go-live requires approval against a documented checklist: training, UAT sign-off, migration reconciliation, support model, rollback plan.

3.6 **Post-implementation**: A post-implementation review is conducted within 90 days of go-live. ITGC are tested for operating effectiveness once 3 months of operational data is available.

### 4. Related controls
ITGC-SDLC-001 through ITGC-SDLC-004.

---

## Computer Operations Policy

### 1. Purpose
Establish requirements for ongoing operations of information systems supporting financial reporting, ensuring availability, integrity, and timely processing of financial data.

### 2. Policy statements

2.1 **Job scheduling**: Batch jobs supporting financial reporting are scheduled via an enterprise scheduler with documented schedules.

2.2 **Monitoring**: Job failures generate alerts to operations staff. Failures are logged and resolved with documented root cause.

2.3 **Backup**: Financially-relevant systems are backed up per schedule. Backup success is monitored. Restoration is tested at least annually.

2.4 **Incident management**: Incidents affecting financial systems are logged, classified by severity, escalated per defined thresholds, and resolved with documented root cause.

2.5 **Interface monitoring**: Data interfaces between financial systems have built-in reconciliation. Mismatches generate alerts. Reconciliations are documented.

2.6 **Capacity management**: System capacity is monitored to prevent processing failures that could affect financial reporting timeliness.

### 3. Related controls
ITGC-CO-001 through ITGC-CO-004.

---

## Segregation of Duties Policy

### 1. Purpose
Prevent any individual from being able to both perpetrate and conceal errors or fraud in a financially-relevant process.

### 2. Policy statements

2.1 **SoD matrix**: A documented SoD matrix identifies incompatible duties within each in-scope application and across applications.

2.2 **Preventive enforcement**: Access design enforces separation where possible (e.g., users cannot hold conflicting roles).

2.3 **Detective controls**: Where preventive enforcement is not feasible, detective controls (violation reports, monitoring) identify violations.

2.4 **Compensating controls**: Approved SoD violations require documented compensating controls operating at sufficient frequency and precision.

2.5 **Review**: The SoD matrix is reviewed annually and updated when business processes change.

### 3. Related controls
ITGC-APD-006.

---

## End-User Computing Policy

### 1. Purpose
Manage risk arising from end-user computing (EUC) applications — including spreadsheets, Access databases, scripts, and BI dashboards — used in or supporting financially-relevant processes.

### 2. Scope
EUC used in any ICFR control or in producing financial reporting outputs.

### 3. Policy statements

3.1 **Inventory**: All EUC supporting ICFR is inventoried with owner, purpose, risk rating, and location.

3.2 **Risk rating**: EUC is risk-rated (High/Medium/Low) based on impact and complexity. High-risk EUC requires the full control suite.

3.3 **Access**: Access to High and Medium EUC is restricted to authorized users.

3.4 **Change control**: Changes to High EUC are version-controlled with a change log.

3.5 **Input/output validation**: High EUC has documented input validation and output reconciliation.

3.6 **Independent review**: High EUC outputs are reviewed by someone independent of the preparer.

3.7 **Recertification**: EUC inventory is recertified annually.

3.8 **EUC reduction**: Where feasible, EUC is replaced with controlled production processes.

### 4. Related controls
EUC supports many ITGC and process-level controls. Map each EUC to the controls it supports.
