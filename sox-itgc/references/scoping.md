# SOX ITGC Scoping

The reference for determining what is in SOX scope: applications, processes, key reports, IPE, and EUC. Scoping errors are the #1 cause of audit cost overruns and PCAOB inspection findings.

## Table of contents

1. [Top-down risk-based scoping (PCAOB AS 2201)](#top-down-risk-based-scoping)
2. [Application tiering](#application-tiering)
3. [Key report inventory](#key-report-inventory)
4. [IPE inventory and validation](#ipe-inventory-and-validation)
5. [EUC inventory and risk-ranking](#euc-inventory-and-risk-ranking)
6. [Materiality and de minimis thresholds](#materiality-and-de-minimis-thresholds)
7. [Scoping memo template](#scoping-memo-template)

---

## Top-down risk-based scoping

PCAOB AS 2201 mandates a top-down, risk-based approach to ICFR scoping. The auditor (and by extension management's own scoping work) follows this hierarchy:

1. **Financial statement line items** → identify significant accounts and disclosures based on materiality and qualitative risk factors.
2. **Relevant assertions** → for each significant account, identify which assertions (E/O, C, V/A, R/O, P/D) are relevant.
3. **Significant processes** → identify the business processes that affect those assertions (e.g., Order-to-Cash, Procure-to-Pay, Payroll, Inventory, Financial Close).
4. **Process-level controls** → identify the controls (manual, automated, ITDM) within each process that address relevant assertions.
5. **Applications supporting controls** → identify the IT systems on which those controls depend.
6. **ITGCs supporting applications** → scope ITGC testing to applications identified in step 5.

**An application is in scope for ITGC only if it supports a process-level control that addresses a relevant assertion for a significant account.** Importance to the business is not the test. A revenue-critical CRM that does not feed the GL may not be in SOX scope.

---

## Application tiering

Once in-scope applications are identified, classify by tier to right-size the control depth:

| Tier | Definition | ITGC depth |
|---|---|---|
| **Tier 1** | Application directly produces, processes, or stores financial data that flows to the GL (e.g., ERP, billing, payroll, sub-ledgers, consolidation, EPM tools). | Full ITGC suite across all four domains. |
| **Tier 2** | Application supports a key automated control or key report that supports financial reporting, but is not itself a transactional financial system (e.g., reconciliation tool, BI tool producing audit reports, IAM/IGA for in-scope apps). | Targeted ITGC: focus on access and change controls relevant to the supported control. |
| **Tier 3** | Application is upstream of an in-scope application via interface (e.g., a sales system feeding the ERP). | Interface and reconciliation controls; ITGC scope only if the upstream system holds authoritative data not reconciled downstream. |
| **Out of scope** | Business systems with no GL impact, no key reports, no key controls. | None. |

**Common scoping disputes:**
- **Cloud platform services** (AWS, Azure, GCP underlying ERP). The hosted platform's ITGC are typically inherited via SOC 1 / SOC 2 reports. Map CUEC (complementary user entity controls) to your environment.
- **Identity providers** (Okta, Azure AD, Ping). If SSO controls authentication for in-scope apps, the IdP is Tier 2 — at minimum APD controls.
- **CI/CD platforms** (GitHub, GitLab, Jenkins). If they deploy changes to in-scope production systems, they are Tier 2 for CM controls.
- **Infrastructure as Code repos**. If IaC controls in-scope infrastructure, the IaC repo and pipeline are Tier 2 for CM.
- **Observability and security tools**. Generally out of scope unless they produce IPE used in a key control (e.g., a SIEM report used for the access review).

---

## Key report inventory

A **key report** is any system-generated report used as the basis for a financially-relevant control or used directly in financial reporting. Every key report must be:

1. **Inventoried** with name, source system, owner, frequency, purpose, the control(s) that use it.
2. **C&A validated** — the auditor needs evidence the report query is complete and accurate (re-performance, parameter inspection, reconciliation to source).
3. **Change-controlled** — changes to the report definition follow CM controls.

### Common key reports

| Report category | Examples | Used for |
|---|---|---|
| Access reports | User listing with roles, privileged user listing, terminated employee access status | APD-002, APD-003, APD-004, APD-006 |
| Change reports | Production deployment log, change ticket extract, emergency change log | CM-001, CM-004 |
| Job reports | Failed job report, scheduler execution log | CO-001 |
| Reconciliations | GL-to-subledger, AR aging, bank reconciliations | Process-level controls |
| Financial extracts | Trial balance, journal entry listing, AP open items | Financial close controls |

---

## IPE inventory and validation

**Information Produced by the Entity (IPE)** is the audit-evidence form of a key report. Every piece of evidence the auditor relies on that was produced by your systems is IPE. PCAOB requires the auditor to validate C&A.

### IPE C&A validation methods

| Method | Description | When to use |
|---|---|---|
| **Re-performance** | Auditor reruns the query and reconciles to the evidence | Best for SQL queries, parameterized reports |
| **Parameter inspection** | Auditor inspects the report parameters and source filters | Use when re-performance is impractical |
| **Source reconciliation** | Reconcile the report total to an authoritative source (e.g., system count) | Use for population reports |
| **System certification** | Rely on application's certified report (e.g., ERP standard report flagged "for audit use") | Rare; auditor must verify certification scope |
| **Spreadsheet inspection** | Validate spreadsheet formulas, inputs, and version | Use for EUC reports; least preferred |

### IPE register template

| IPE ID | Report name | Source system | Used in control(s) | C&A method | Owner | Last validated |
|---|---|---|---|---|---|---|
| IPE-001 | User Access Listing — ERP | Oracle Fusion | APD-003 | Re-performance | IT GRC | 2026-Q1 |
| IPE-002 | Production Deployment Log | ArgoCD | CM-001 | Re-performance | Platform Eng | 2026-Q1 |

---

## EUC inventory and risk-ranking

**End-User Computing (EUC)** = any user-developed application (spreadsheet, Access DB, Python notebook, BI dashboard, Power Query workbook) used in or supporting an in-scope process or control.

EUC is the highest-frequency PCAOB inspection finding for ITGC because:

- Spreadsheets are not change-controlled.
- Formulas can be silently modified.
- Inputs can be overwritten without audit trail.
- Access is rarely restricted beyond file-share permissions.

### EUC risk ranking

| Level | Criteria | Required controls |
|---|---|---|
| **High** | EUC produces a journal entry, account balance, or disclosure number; complex formulas; multiple users edit | Version control, input validation, formula protection, access restriction, independent review, change log |
| **Medium** | EUC supports a control with no direct GL impact; moderate complexity | Version control, access restriction, periodic review |
| **Low** | EUC is informational only; simple summation; no control reliance | Inventory only; minimal controls |

### EUC controls (minimum for High-risk)

1. **Inventory** — every High EUC is listed with owner, purpose, location.
2. **Access restriction** — file/folder permissions limit who can edit.
3. **Input controls** — data validation, locked cells for formulas.
4. **Change controls** — version history (SharePoint, OneDrive, Git), change log, approval for material changes.
5. **Independent review** — outputs reviewed by someone other than preparer.
6. **Periodic recertification** — annually confirm EUC is still in use and controls still operating.

### Reducing EUC

The cheapest way to pass EUC controls is to eliminate the EUC. Common paths:

- Move calculation into the source system (e.g., GL recalculation done in ERP, not in a spreadsheet).
- Move into a properly controlled BI tool with row/column-level access and change tracking.
- Replace with a scripted, version-controlled process.

---

## Materiality and de minimis thresholds

Auditors apply quantitative and qualitative materiality:

- **Overall materiality** (typically 5% of pre-tax income for public companies, with variation by auditor and risk profile) — accounts above this are presumed significant.
- **Performance materiality** (typically 50–75% of overall) — used to scope testing to provide adequate coverage.
- **Tolerable misstatement / de minimis** — typically 5% of performance materiality; misstatements below this need not be aggregated for evaluation.
- **Qualitative materiality** — even small amounts can be material if they affect earnings trends, debt covenant compliance, executive compensation, or regulatory metrics.

**For ITGC scoping**: do not unilaterally de-scope an application because its dollar value seems small. Confirm with the external auditor. Examples of qualitatively significant systems with small dollar value: equity compensation tracking, segment reporting tools, related-party transaction trackers.

---

## Scoping memo template

A scoping memo justifies the in-scope determination to the external auditor and internal audit. Minimum sections:

```
SOX ITGC Scoping Memo — FY{YYYY}

1. Purpose and scope
2. Methodology (top-down, risk-based per AS 2201)
3. Significant accounts and disclosures (table)
4. Significant processes (table)
5. Relevant assertions matrix (account × process × assertion)
6. Process-to-application mapping
7. In-scope application inventory with tier
8. Applications considered and excluded (with rationale)
9. Key report inventory (cross-ref to IPE register)
10. EUC inventory (cross-ref to EUC register)
11. SOC 1 / SOC 2 reliance (third-party service providers)
12. CUEC mapping
13. Materiality basis
14. Sign-offs: Controller, SOX PMO, Internal Audit, External Audit acknowledgment
```

Update the memo at least annually and whenever a material change occurs (new system, M&A, divestiture, process redesign).
