# SOX Deficiency Classification

The reference for evaluating ICFR control deficiencies under PCAOB AS 2201 ¶A1–A11. Used during management testing, internal audit testing, and external audit findings response.

## Table of contents

1. [Definitions (PCAOB AS 2201)](#definitions)
2. [The likelihood × magnitude framework](#the-likelihood--magnitude-framework)
3. [Compensating controls](#compensating-controls)
4. [Aggregation rules](#aggregation-rules)
5. [Material weakness — disclosure consequences](#material-weakness--disclosure-consequences)
6. [Remediation planning](#remediation-planning)
7. [Severity memo template](#severity-memo-template)

---

## Definitions

Verbatim from PCAOB AS 2201:

- **Control deficiency (DD)**: "A deficiency in internal control over financial reporting exists when the design or operation of a control does not allow management or employees, in the normal course of performing their assigned functions, to prevent or detect misstatements on a timely basis." (AS 2201 ¶A3)

- **Significant deficiency (SD)**: "A significant deficiency is a deficiency, or a combination of deficiencies, in internal control over financial reporting that is less severe than a material weakness, yet important enough to merit attention by those responsible for oversight of the company's financial reporting." (AS 2201 ¶A11)

- **Material weakness (MW)**: "A material weakness is a deficiency, or a combination of deficiencies, in internal control over financial reporting, such that there is a reasonable possibility that a material misstatement of the company's annual or interim financial statements will not be prevented or detected on a timely basis." (AS 2201 ¶A7)

**Key phrase**: "reasonable possibility" means "more than remote" — a low threshold. A MW does not require that a misstatement actually occurred.

---

## The likelihood × magnitude framework

Evaluate every deficiency along two axes:

### Likelihood

| Level | Definition | Examples |
|---|---|---|
| **Remote** | Chance of misstatement is slight | Control failure on one isolated transaction with no pattern |
| **More than remote** (= "reasonable possibility") | More than slight but less than probable | Recurring exception with no compensating control |
| **Probable** | Likely to occur | Systemic control absence |

### Magnitude

Evaluated against materiality. Could the deficiency, if exploited, result in:

| Level | Definition |
|---|---|
| **Inconsequential** | Below tolerable misstatement |
| **More than inconsequential** | Above tolerable misstatement but below material |
| **Material** | At or above overall materiality |

### Classification matrix

| | Inconsequential | More than inconsequential | Material |
|---|---|---|---|
| **Remote** | DD | DD | DD |
| **More than remote** | DD | SD | **MW** |
| **Probable** | DD | SD | **MW** |

**Note**: This is a starting framework. The auditor's professional judgment applies factors like:
- Account susceptibility to fraud or error
- Subjectivity of judgments
- Volume of activity in the account
- Compensating controls
- Prior-year deficiency history

---

## Compensating controls

A compensating control is a control that achieves the same objective as a deficient control, sufficient to reduce the risk of material misstatement to an acceptable level.

**Requirements for a compensating control to downgrade severity:**

1. **Operates at sufficient frequency and precision** — a monthly review cannot fully compensate for a continuous access control if the access could be exploited in days.
2. **Independent from the deficient control** — same person/system can't be the failsafe.
3. **Designed to detect the specific risk** — generic monitoring doesn't compensate for a specific access gap.
4. **Operating effectively** — tested and confirmed.
5. **Documented as compensating** — not retrofitted after the deficiency is found.

**Common ITGC compensating controls:**

- **UAR catches access deprovisioning gaps** — only compensates if performed at sufficient frequency relative to the population turnover.
- **SoD violation report catches access provisioning gaps** — only if reviewed promptly.
- **Post-deployment review (PIR) catches missing change approvals** — only if PIR actually triggers reversal of unauthorized changes.
- **Database audit log review catches direct production data changes** — only if reviewed at sufficient frequency.

Be careful: auditors are skeptical of compensating controls invoked only after a deficiency is identified.

---

## Aggregation rules

A combination of deficiencies in the same area can rise to SD or MW even if each is individually a DD.

**Aggregate when:**

- Multiple DDs affect the same significant account or assertion.
- Multiple DDs reflect the same root cause (e.g., consistent failures in access termination across multiple apps suggest a process-level weakness).
- DDs span the same process or system.
- DDs cluster temporally (e.g., several control failures in the same quarter).

**Do not aggregate** unrelated deficiencies across disparate systems or processes.

---

## Material weakness — disclosure consequences

If management or the external auditor concludes a material weakness exists at fiscal year-end:

1. **10-K Item 9A** — management must disclose the MW, its effect on ICFR, and the remediation plan.
2. **External auditor opinion** — adverse opinion on ICFR. The financial statements may still receive an unqualified opinion if no actual misstatement is found, but the ICFR opinion is adverse.
3. **Audit committee** — must be informed in writing.
4. **SOX 302** — CEO/CFO certifications must acknowledge the MW.
5. **Investor communication** — typically requires explanation in earnings calls and 8-K.
6. **Market reaction** — historical data shows stock price impact varies but can be significant for ICFR adverse opinions.
7. **Cost of capital** — long-term MW disclosures correlate with higher debt costs.
8. **Officer liability** — Section 304 clawback provisions apply if MW relates to misconduct.

**For a SD** (less severe): audit committee disclosure required; no 10-K disclosure mandated but companies may choose to disclose.

---

## Remediation planning

Every deficiency requires a remediation plan with:

- **Root cause** (not just symptom).
- **Corrective actions** (specific, with owners and target dates).
- **Compensating controls** in place during remediation period.
- **Testing plan** post-remediation — typically requires at least 3 months of operation under the remediated control before the auditor will retest for the current period.
- **Sign-off** — control owner attests remediation is complete.

**For MW**: remediation must be completed and tested before the auditor can remove the MW disclosure. This typically means remediation in Q1–Q2 with testing in Q3–Q4 for the auditor to conclude MW remediated as of fiscal year-end.

---

## Severity memo template

```
SOX Deficiency Severity Memo — {Control ID} — {Date}

1. Deficiency description
   - Control: ID, objective, activity
   - Failure observed: what went wrong, how it was identified
   - Period affected
   - Population impacted

2. Root cause analysis
   - Direct cause
   - Underlying cause
   - Contributing factors

3. Likelihood assessment
   - Likelihood of misstatement: Remote | More than remote | Probable
   - Rationale

4. Magnitude assessment
   - Potential misstatement: Inconsequential | More than inconsequential | Material
   - Quantitative analysis (dollars at risk, accounts affected)
   - Qualitative factors

5. Compensating controls
   - Identified compensating controls
   - Frequency, precision, independence assessment
   - Conclusion on adequacy

6. Aggregation
   - Related deficiencies
   - Aggregated severity assessment

7. Severity classification: DD | SD | MW
   - AS 2201 citation
   - Rationale

8. Remediation plan
   - Corrective actions, owners, dates
   - Interim compensating controls
   - Post-remediation testing plan

9. Sign-offs
   - SOX PMO
   - Control owner
   - Internal audit
   - External audit acknowledgment
```
