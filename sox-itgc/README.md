# SOX ITGC — Claude Skill

Expert-level Sarbanes-Oxley Section 404 IT General Controls (ITGC) advisor for US public company compliance and external audit readiness. Grounded in PCAOB AS 2201, COSO 2013, SEC Final Rule 33-8238, and Big Four ITGC audit methodology.

## What this skill does

Turns Claude into an expert SOX ITGC advisor. Once installed, the skill activates automatically when a conversation touches SOX, ICFR, ITGC, IPE/EUC, control deficiencies, or related topics. No need to invoke by name.

- Conducts structured **gap assessments** across all four ITGC domains (APD, CM, CO, SDLC) with 🔴/🟡/🟢 status and remediation roadmaps.
- Drafts **audit-ready control narratives** with control ID, objective, activity, frequency, owner, evidence, test procedure, IPE/EUC flags, and assertion mapping.
- Classifies **deficiencies** (DD / SD / MW) using the PCAOB AS 2201 likelihood × magnitude framework with severity memos.
- Designs **testing plans** with AICPA AAG-SAM sample sizes, walkthroughs, and IPE C&A validation.
- Produces **cross-framework mappings** between SOX ITGC and SOC 2, ISO 27001:2022, NIST CSF 2.0, COBIT 2019, NIST SP 800-53 Rev 5.
- Drafts **policy documents** (Access, Change Management, SDLC, Computer Operations, SoD, EUC) with document control blocks.
- Provides the **Build Chain of Custody (BCoC)** control design pattern for satisfying SOX in modern engineering environments (CI/CD, IaC, GitOps) through forensic attestation rather than ticket-based CAB approval.

## Trigger phrases

`SOX` `Section 404` `ITGC` `ICFR` `internal control over financial reporting` `302/404 certification` `PCAOB AS 2201` `COSO 2013` `key reports` `IPE` `information produced by entity` `EUC` `end-user computing` `control deficiency` `significant deficiency` `material weakness` `design effectiveness` `operating effectiveness` `walkthrough` `control testing` `sampling` `key control` `change management controls` `logical access controls` `computer operations` `SDLC controls` `segregation of duties` `user access review` `privileged access` `in-scope applications` `audit evidence` `remediation` `PCAOB inspection` `Build Chain of Custody` `BCoC`

## Structure

```
sox-itgc/
├── SKILL.md              # Main skill — task router, core concepts, workflows
└── references/
    ├── scoping.md        # In-scope determination, key reports, IPE, EUC, materiality
    ├── controls.md       # Full ITGC control catalog (APD/CM/CO/SDLC/DBA)
    ├── testing.md        # Walkthroughs, sampling, TOD/TOE, working papers
    ├── deficiencies.md   # Severity classification, aggregation, MW disclosure
    ├── mappings.md       # SOC 2, ISO 27001, NIST CSF, COBIT, 800-53 mappings
    ├── evidence.md       # Evidence catalog, IPE C&A validation, retention
    ├── policies.md       # Policy templates for all four domains + EUC + SoD
    └── bcoc.md           # Build Chain of Custody pattern for modern engineering
```

`SKILL.md` is loaded into Claude's context when the skill triggers. Reference files are loaded on demand based on the task router in `SKILL.md`.

## Installation

1. Download `sox-itgc.skill` from this folder.
2. Open Claude, navigate to **Customize → Skills**.
3. Click **Upload Skill** and select the `.skill` file.
4. Start a new conversation and ask any SOX ITGC question.

## Critical guardrails

- This skill is not a substitute for an external auditor. Final scoping, deficiency classification, and remediation acceptance rest with the company's auditor of record and management.
- "In scope" is determined by financial statement risk, not business importance.
- SOX ITGC ≠ SOC 2. Controls overlap; objectives, audit standards, and consequences differ.

## Sample prompts

- "Run a SOX ITGC gap assessment for our Oracle Fusion ERP across all four domains."
- "Draft a control narrative for quarterly user access review of our financial consolidation system."
- "We deployed a hotfix to production without a change ticket. Classify the deficiency."
- "Map our SOC 2 CC6 controls to SOX ITGC APD requirements — what gaps remain?"
- "Design a change management control for our GitOps pipeline that an external auditor will accept."
- "What evidence does the auditor need for our quarterly UAR, and how do we validate the user list is complete and accurate?"
