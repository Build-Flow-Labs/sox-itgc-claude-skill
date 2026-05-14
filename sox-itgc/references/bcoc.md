# Build Chain of Custody (BCoC) — Forensic Attestation for Modern SOX ITGC

A control design pattern for satisfying SOX change management and access controls in modern engineering environments (continuous deployment, GitOps, IaC, ephemeral infrastructure) where traditional ticket-based CAB approval is impractical or destroys the value of automation.

**Note**: BCoC is a pattern, not a vendor product. This reference describes the design pattern, the evidence schema, and how to defend it to an external auditor. Specific implementations vary by organization.

## Table of contents

1. [The problem this pattern solves](#the-problem-this-pattern-solves)
2. [Core principle: forensic attestation](#core-principle-forensic-attestation)
3. [BCoC evidence schema](#bcoc-evidence-schema)
4. [Control redesign — traditional vs BCoC](#control-redesign--traditional-vs-bcoc)
5. [Implementation requirements](#implementation-requirements)
6. [Defending BCoC to an auditor](#defending-bcoc-to-an-auditor)
7. [What BCoC does NOT replace](#what-bcoc-does-not-replace)

---

## The problem this pattern solves

Traditional SOX change management was designed for waterfall IT: a developer submits a ticket, a CAB meets weekly, an approved change is scheduled, a release engineer deploys it during a maintenance window.

Modern engineering looks nothing like this. A typical day might involve:

- 50+ deployments to production across teams.
- Pipelines that deploy directly from a merged pull request with no human in the path.
- Ephemeral infrastructure spun up and torn down hourly.
- Infrastructure as code where a Terraform PR modifies dozens of cloud resources simultaneously.
- Feature flags gating user-visible changes independent of deployment.

Forcing this model into a ticket-based change management framework either:

1. Defeats the purpose of CI/CD (everything queues for CAB; deployments collapse to weekly).
2. Generates fake tickets (developer files a ticket after the fact; auditor inspects ticket-to-deployment alignment and finds it fine because the system was designed to produce that alignment).
3. Creates a parallel evidence universe (the real engineering history lives in Git and the deployment pipeline; SOX evidence lives in ServiceNow and the two never quite agree).

None of these serve the financial reporting risk SOX is intended to address.

---

## Core principle: forensic attestation

BCoC replaces *human approval gates* with *cryptographic evidence chains*. Instead of asking "did a human approve this change?", the control asks "can we forensically reconstruct, after the fact, every action that produced this production state?"

If yes, and the chain is tamper-evident, the auditor can verify the same evidence they would have collected from a CAB record: who initiated the change, who reviewed it, what tests passed, who deployed it, and whether the actor was authorized.

The advantage: the evidence is generated automatically as a byproduct of normal engineering work. There is no separate evidence collection step. The audit trail IS the system of work.

---

## BCoC evidence schema

Every production-affecting change emits an evidence record with the following minimum fields:

```yaml
change_id: <UUID>
timestamp: <ISO 8601, UTC>
target_environment: production | staging | <other>
target_system: <in-scope application or infrastructure>
change_type: code | config | infrastructure | data | schema
artifact:
  type: container_image | deployment_manifest | terraform_plan | sql_script | other
  identifier: <hash, digest, or version>
source:
  repository: <git repo URL>
  commit_sha: <full SHA>
  branch: <branch name>
  pull_request: <PR number and URL>
author:
  identity: <verified identity, e.g., SSO subject claim>
  commit_signed: true | false
  signature_verified: true | false
reviewers:
  - identity: <verified identity, distinct from author>
    approval_timestamp: <ISO 8601>
    approval_method: github_pr_review | gitlab_mr_approval | signed_attestation
checks_passed:
  - name: <check name, e.g., unit_tests>
    status: passed | failed | waived
    timestamp: <ISO 8601>
    evidence_ref: <link to log/artifact>
deployment_actor:
  type: human | service_account | automated_pipeline
  identity: <verified identity>
  authorized: true | false
  authorization_basis: <role assignment, JIT grant, etc.>
related_change_request: <ticket ID if exists, or null>
attestation_signature: <signature over the canonical form of this record>
```

This record is emitted at deployment time, stored in append-only storage (immutable object store, append-only log, or distributed ledger), and indexed for query by the auditor or SOX PMO.

---

## Control redesign — traditional vs BCoC

### CM-001 Change approval

**Traditional**: Every change has a ticket; ticket has CAB approval; CAB meets weekly; tester reconciles deployment log to tickets.

**BCoC**: Every deployment emits an evidence record with author + reviewer + check results + deployment actor. Reviewer ≠ author is enforced by branch protection. Auditor queries the evidence store for the period and tests:

1. **Population completeness**: deployment log from the orchestrator (ArgoCD, Spinnaker, etc.) reconciles to the evidence store.
2. **Per-deployment attributes**: each record has author identity, reviewer identity, reviewer ≠ author, checks_passed includes required checks, deployment_actor is authorized.
3. **Tamper evidence**: signature verification on each record; storage immutability.

Sample of N (per AICPA sample size table) provides operating effectiveness assertion. The walkthrough confirms design effectiveness.

### CM-002 Code review

**Traditional**: Same — pull request with approval. Already aligns with BCoC.

**BCoC enhancement**: Reviewer identity is captured in evidence record with cryptographic attestation, not just GitHub UI screenshot. Resistant to "approver was a junior" critique by capturing role at time of approval.

### CM-003 Environment segregation

**Traditional**: Access matrix shows developers have no production write access; release engineer or pipeline deploys.

**BCoC**: Same controls plus the evidence record's `deployment_actor` field. Sampled deployment with `deployment_actor.type: human` and `deployment_actor.identity: <developer>` is an exception. The evidence is queryable, not buried in CloudTrail or audit logs across multiple systems.

### CM-004 Emergency changes

**Traditional**: Emergency change procedure with PIR.

**BCoC**: Emergency changes are marked in the evidence record (`change_type: emergency` or via attestation). The PIR is itself an attestation appended to the change record within the defined window. Auditor queries for all emergency-flagged records and verifies PIR attestation timestamp within window.

### APD-001/002 Provisioning and termination

**Traditional**: Tickets in ServiceNow, with HR feeding terminations.

**BCoC**: For systems where access is managed declaratively (e.g., access-as-code repos, IGA workflows that emit attestations), each access grant or revocation emits an evidence record with the same schema. Reconciles to HR for terminations; reconciles to ticket system for grants.

This is most powerful when access changes themselves are pull requests against an access-as-code repo. Then APD controls reuse the CM evidence chain entirely.

---

## Implementation requirements

For BCoC to be defensible, the implementation must satisfy:

1. **Tamper evidence**: append-only storage with cryptographic signatures over each record. Reviewer can detect modification.
2. **Identity verification**: actor identities are tied to a verified identity source (SSO, signed commits with verified keys, attested service accounts). Anonymous or self-attested identities are not acceptable.
3. **Completeness**: every production-affecting change must emit a record. A change that bypasses the pipeline must either be impossible (no out-of-band production access) or generate a high-severity alert that itself becomes part of the evidence.
4. **Independence**: the evidence emission system cannot be modified by the same actors whose actions it records, except through a separately controlled change process for the evidence system itself.
5. **Queryability**: auditor can query the evidence store and reconstruct any change without relying on tribal knowledge or system tours.
6. **Retention**: evidence retained for 7 years in immutable storage.
7. **Coverage map**: documented coverage of which in-scope systems are within the BCoC framework. Systems outside it fall back to traditional change management.

---

## Defending BCoC to an auditor

External auditors are conservative; SOX is not a domain for novelty. A successful BCoC defense covers:

### Walkthrough preparation

Run an actual production deployment in front of the auditor. Show:
1. Pull request created → reviewer assigned → review approved by ≠ author.
2. PR merged → pipeline triggers → checks run → deployment executes.
3. Evidence record emitted to the store → query the store and show the record.
4. Attempt to modify the record (should fail).
5. Attempt to deploy bypassing the pipeline (should fail or alert).

### Coverage assertion

A coverage memo lists every in-scope system and identifies whether each is fully under BCoC, partially under BCoC (with traditional controls for gaps), or fully under traditional controls. No system can be "uncovered."

### Mapping to control objectives

For each ITGC the BCoC pattern claims to satisfy, a mapping memo explains:
- The control objective (the financial reporting risk).
- How the traditional control addressed it.
- How the BCoC evidence addresses the same objective.
- The evidence the auditor will sample.
- The C&A validation method for the population extract.

### Independence and segregation

Demonstrate that:
- The evidence-emitting infrastructure is under separate change management from the application infrastructure.
- The infra team that runs the evidence store cannot also modify the application code being attested (or appropriate compensating monitoring exists).
- The cryptographic keys used to sign evidence records are managed with appropriate key management controls (HSM, KMS with audit logging).

### Reference auditor language

Auditors are familiar with **SLSA (Supply-chain Levels for Software Artifacts)** and **NIST SSDF (Secure Software Development Framework, SP 800-218)**. BCoC concepts align with SLSA L3+ (hermetic, provenance, two-person review) and SSDF practice families (PS, PW, RV). Referencing these frameworks signals BCoC is not a homegrown invention.

---

## What BCoC does NOT replace

BCoC is a CM and APD pattern. It does **not** replace:

- **Scoping** — top-down risk-based scoping per AS 2201 still required.
- **Process-level controls** — application-level reconciliations, journal entry reviews, manual approvals for financially-relevant transactions.
- **IPE C&A validation** — the evidence store contents are themselves IPE; the auditor will validate the queries used to extract evidence.
- **SoD analysis** — toxic combinations of permissions across systems still require analysis.
- **Computer Operations controls** — batch monitoring, backup, incident management.
- **SDLC controls** — new system selection, UAT, migration reconciliation, go-live approval.

A program that adopts BCoC for CM should test the resulting controls against AS 2201 and confirm with the external auditor before relying on it for the year's audit.

---

## Anti-pattern: ticket-laundering

A common failure mode is to keep the ticket system AND build the evidence pipeline AND require both. This produces:

- Duplicate evidence with reconciliation overhead.
- Auditor confusion about which is authoritative.
- Engineering frustration that incentivizes shortcuts in both.
- Worse SOX posture than either alone.

**Pick one as authoritative for each control.** If a ticket system is authoritative for CM-001, the evidence chain is supplementary (and may not need to be SOX-grade). If the evidence chain is authoritative, the ticket system is informational (and the auditor should be told this explicitly).
