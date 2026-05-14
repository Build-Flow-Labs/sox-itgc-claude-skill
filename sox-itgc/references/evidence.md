# SOX ITGC Evidence Catalog

Reference for evidence required to support each ITGC, IPE/EUC validation, and evidence retention.

## Table of contents

1. [Evidence quality hierarchy](#evidence-quality-hierarchy)
2. [Evidence catalog by domain](#evidence-catalog-by-domain)
3. [IPE completeness and accuracy validation](#ipe-completeness-and-accuracy-validation)
4. [Evidence retention](#evidence-retention)
5. [Evidence vault structure](#evidence-vault-structure)

---

## Evidence quality hierarchy

PCAOB and Big Four firms rank evidence by reliability:

| Tier | Type | Example |
|---|---|---|
| 1 (Highest) | Auditor-obtained externally | Vendor SOC 1 report, registry data |
| 2 | System-generated, validated by auditor | ERP system log re-performed by auditor query |
| 3 | System-generated, provided by management | Ticketing system export, screenshot |
| 4 | Management-prepared from system data | Spreadsheet summary of system data |
| 5 (Lowest) | Inquiry alone | Verbal description without artifact |

**Always aim for Tier 2–3 evidence for ITGCs.** Tier 4 (spreadsheets) introduces EUC concerns. Tier 5 alone is never sufficient.

---

## Evidence catalog by domain

### APD evidence

| Control | Required evidence |
|---|---|
| APD-001 Provisioning | Ticket records with approval workflow, provisioning confirmation timestamp, reconciliation to access listing |
| APD-002 Termination | Complete HR termination list (IPE), access disable confirmations per app, SLA compliance evidence |
| APD-003 UAR | User listing extract (IPE) with C&A validation, reviewer attestations with timestamps, removal tickets, completion sign-off |
| APD-004 Privileged | Privileged account inventory, PAM session logs, monthly review evidence, JIT elevation logs |
| APD-005 Authentication | Configuration screenshots/exports for each app, IdP config for SSO-federated apps, MFA enrollment reports |
| APD-006 SoD | SoD rule matrix (approved version), violation report (IPE), compensating control evidence per violation |
| APD-007 Shared accounts | Inventory, vault access logs, monitoring alert evidence |

### CM evidence

| Control | Required evidence |
|---|---|
| CM-001 Change approval | Complete deployment log (IPE — from deployment system, not ticketing), reconciled to change tickets with approvals |
| CM-002 Code review | Pull request records with reviewer identity, comments, test status, merge timestamp |
| CM-003 Environment segregation | Access matrices for prod, deployment role permissions, network segmentation diagrams |
| CM-004 Emergency changes | Emergency change records with justification, PIR records, retroactive approval |
| CM-005 Version control | Repo branch protection config, signed tags, release history |

### CO evidence

| Control | Required evidence |
|---|---|
| CO-001 Batch monitoring | Scheduler config, complete failure log (IPE), incident tickets per failure with resolution |
| CO-002 Backup | Backup execution logs, restore test reports, RTO/RPO metrics |
| CO-003 Incident management | Incident records, escalation evidence, RCA documents |
| CO-004 Interface monitoring | Interface logs, reconciliation reports, exception handling records |

### SDLC evidence

| Control | Required evidence |
|---|---|
| SDLC-001 Selection | Requirements doc, vendor due diligence, security review, approval records |
| SDLC-002 UAT | Test cases, execution results, defect logs, sign-off |
| SDLC-003 Migration | Migration plan, reconciliation results (IPE C&A), sign-off |
| SDLC-004 Go-live | Checklist, approvals, post-go-live review |

---

## IPE completeness and accuracy validation

Every report or system extract used as evidence is IPE and must have documented C&A validation. The validation method must be defensible.

### Validation method selection

| Report type | Preferred method | Fallback |
|---|---|---|
| SQL query / direct DB query | Auditor re-performance with same query | Parameter inspection + spot reconciliation |
| Application standard report | Reconciliation to source (count, total) | Parameter inspection |
| Custom report from data warehouse | Re-performance + source reconciliation | Parameter inspection + data lineage |
| Identity provider extract | Re-performance via IdP API | UI snapshot + sample reconciliation |
| Spreadsheet (EUC) | Recalculate formulas + inspect inputs | Avoid; replace EUC if possible |

### C&A documentation template

```
IPE C&A Validation — {Report Name} — {Period}

1. Report description
   - Source system
   - Query/report ID
   - Parameters (filter dates, scope, roles)
   - Output format

2. Population validation
   - Expected count from source
   - Actual count in extract
   - Reconciliation method
   - Variance explanation (if any)

3. Accuracy validation
   - Sample of N records traced from extract to source
   - Sample of M records traced from source to extract
   - Field-level verification

4. Re-performance
   - Date of re-performance
   - Performer (independent of report owner)
   - Result: identical | variance documented

5. Conclusion: C&A validated | Issues identified

6. Evidence attached
   - Original extract
   - Re-performance extract
   - Reconciliation work paper

7. Sign-off
```

---

## Evidence retention

SOX requires evidence retention sufficient to support external audit and PCAOB inspection. Typical retention:

| Evidence type | Minimum retention |
|---|---|
| Control evidence (tickets, approvals, logs) | 7 years (matches PCAOB document retention rule) |
| Working papers (testing records) | 7 years |
| Scoping memos | 7 years |
| Deficiency analyses | 7 years |
| External auditor communications | 7 years |
| Underlying system logs (raw) | Per IT policy, typically 1–2 years minimum, 7 years preferred for in-scope systems |
| Spreadsheet evidence (EUC) | 7 years with version history |

**PCAOB Rule 4006** requires registered public accounting firms to retain audit working papers for 7 years; companies typically align their evidence retention to this period.

---

## Evidence vault structure

A well-organized evidence vault accelerates audit walkthroughs and reduces auditor friction. Recommended structure:

```
SOX-FY{YYYY}/
├── 01-scoping/
│   ├── scoping-memo.pdf
│   ├── in-scope-applications.xlsx
│   ├── key-report-inventory.xlsx
│   └── ipe-register.xlsx
├── 02-controls/
│   └── control-matrix.xlsx
├── 03-evidence/
│   ├── {APP-NAME}/
│   │   ├── APD-001/
│   │   │   ├── Q1/
│   │   │   ├── Q2/
│   │   │   ├── Q3/
│   │   │   └── Q4/
│   │   ├── APD-002/
│   │   └── ...
│   └── ...
├── 04-testing/
│   ├── working-papers/
│   ├── samples/
│   └── conclusions/
├── 05-deficiencies/
│   ├── deficiency-log.xlsx
│   ├── severity-memos/
│   └── remediation-evidence/
├── 06-auditor-communication/
│   ├── pbc-lists/
│   ├── meeting-notes/
│   └── findings/
└── 07-management-assertions/
    ├── 302-certification-evidence/
    └── 404-management-assertion/
```

Use immutable storage (versioned object storage, append-only logs) where possible. Auditors look favorably on tamper-evident evidence retention.
