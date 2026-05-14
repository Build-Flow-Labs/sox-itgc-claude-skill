# SOX ITGC Testing Methodology

The reference for walkthroughs, design effectiveness, operating effectiveness, sampling, and working paper standards.

## Table of contents

1. [Walkthroughs](#walkthroughs)
2. [Test of design (TOD)](#test-of-design)
3. [Test of operating effectiveness (TOE)](#test-of-operating-effectiveness)
4. [Sample size guidance (AICPA AAG-SAM)](#sample-size-guidance)
5. [Working paper standards](#working-paper-standards)
6. [Test exception evaluation](#test-exception-evaluation)
7. [Roll-forward procedures](#roll-forward-procedures)

---

## Walkthroughs

A walkthrough traces a single transaction end-to-end through a process to confirm the auditor's understanding of control design. Required by PCAOB AS 2201 at least annually for each significant process.

**Steps:**

1. Select one transaction from the period (preferably mid-period and ordinary in nature).
2. Trace it through every step of the process from initiation to recording in the GL.
3. At each step, identify what control(s) operated and observe the evidence.
4. Document inquiries (who you asked, what they said), observations (what you saw), inspections (artifacts examined), and re-performance (calculations or comparisons re-done).
5. Identify any control gaps, design deficiencies, or undocumented controls revealed by the walkthrough.

**For ITGC walkthroughs specifically**, the transaction is typically an access event (new hire, terminate, role change) or a change event (a deployment from request to production), traced through all relevant ITGC.

---

## Test of design

Test of design (TOD) evaluates whether a control, **if operated as designed and described**, would prevent or detect a misstatement.

**Methods**:
- **Inquiry** — ask the control owner and operator how it works. Lowest evidence value alone.
- **Inspection** — examine the documented procedure and a sample of evidence to see how the control is configured.
- **Observation** — watch the control operate in real time.
- **Re-performance** — re-execute the control's logic on a single instance.

**Standard**: PCAOB requires evidence beyond inquiry alone for TOD. At minimum, inquiry + inspection.

A control can pass TOD but fail TOE — design is sound but execution is inconsistent.

---

## Test of operating effectiveness

Test of operating effectiveness (TOE) evaluates whether the control operated **consistently** throughout the audit period.

**Required components:**

1. **Population definition** — define the complete population of control instances for the period (e.g., all production deployments, all new hires, all terminations).
2. **Population C&A validation** — verify the population extract is complete and accurate (this is an IPE C&A step).
3. **Sample selection** — use a defensible sampling approach (random, systematic, stratified).
4. **Sample size** — use AICPA AAG-SAM guidance (see below).
5. **Test attributes** — for each sampled item, test the defined attributes (approval present? approver appropriate? timestamp before deployment? evidence retained?).
6. **Documentation** — working paper for each tested item.
7. **Conclusion** — pass/fail at the control level based on attribute results.

---

## Sample size guidance

Industry standard per AICPA Audit Guide on Sampling (AAG-SAM), with auditor judgment applied:

| Control frequency | Population | Minimum sample size |
|---|---|---|
| Continuous / many times daily | Continuous | 25 |
| Daily | 250+ | 25 |
| Weekly | ~52 | 5–15 (commonly 8) |
| Monthly | 12 | 2–4 (commonly 2) |
| Quarterly | 4 | 2 |
| Annually | 1 | 1 |
| Event-driven | Variable | Depends on event count; apply daily/weekly/monthly bands |

**Adjustments:**
- **Higher-risk controls** — increase sample (e.g., privileged access controls).
- **Automated controls** — if ITGCs are effective, can rely on testing 1 instance per period (benchmark).
- **First-year testing** — auditor may require larger samples until baseline is established.
- **Prior-year exceptions** — increase sample in the affected control.

**Population validation is non-negotiable.** A small sample from a complete population is reliable; the entire population sampled from an incomplete extract is not.

---

## Working paper standards

Every test must produce a working paper that satisfies the documentation standard "skeptical reviewer reperforms":

- **Header**: control ID, period, tester, reviewer, test date.
- **Population**: description, source, count, C&A method, attached extract.
- **Sample**: method, size, sampling rationale.
- **Tested attributes**: list with pass/fail criteria.
- **Per-item results**: tested item ID, evidence reviewed, attribute results, exceptions noted.
- **Conclusion**: pass/fail at control level, with rationale.
- **Exceptions**: each exception documented with severity assessment.
- **Cross-references**: to IPE register, to source evidence in evidence vault.
- **Sign-offs**: tester, reviewer, date.

---

## Test exception evaluation

When a test attribute fails on a sampled item, evaluate:

1. **Isolated or systemic?** A single exception may be isolated; a pattern suggests a design or operating deficiency.
2. **Root cause** — process gap, training gap, system bug, deliberate override.
3. **Magnitude** — could this exception, projected to the population, result in a material misstatement?
4. **Compensating controls** — does another control catch what this control missed?
5. **Severity classification** — DD, SD, or MW. Load `references/deficiencies.md` for the framework.

**Common ITGC exceptions and typical classification (before compensating controls):**

| Exception | Common classification |
|---|---|
| Single access termination delayed 1 day; no GL impact | DD |
| Quarterly UAR not performed for one Tier 2 app | DD or SD |
| Quarterly UAR not performed for ERP | SD or MW |
| Change deployed to production without ticket | DD if isolated, SD/MW if pattern |
| Developer with direct production write access used for unauthorized change | MW |
| Privileged access not reviewed for a year | SD or MW depending on system tier |

---

## Roll-forward procedures

If TOE is performed at an interim date (e.g., Q3) and the auditor needs assurance for the remainder of the period (Q4), perform roll-forward:

- **Inquiry** with control owner about changes since interim.
- **Observation** of one or more instances in the roll-forward period.
- **Sample** a small set from the roll-forward period (typically 1–5 items depending on frequency).
- **Population update** — re-extract for the full year at year-end and reconcile to interim population.

If material changes occurred (system upgrade, control redesign, personnel change), re-test rather than roll forward.
