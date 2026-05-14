# SOX ITGC Cross-Framework Mappings

Bidirectional mappings between SOX ITGC and common adjacent frameworks. Use when integrating compliance programs to avoid duplicate evidence collection.

## Table of contents

1. [SOX ITGC ↔ SOC 2 Trust Services Criteria](#sox-itgc--soc-2-trust-services-criteria)
2. [SOX ITGC ↔ ISO 27001:2022 Annex A](#sox-itgc--iso-270012022-annex-a)
3. [SOX ITGC ↔ NIST CSF 2.0](#sox-itgc--nist-csf-20)
4. [SOX ITGC ↔ COBIT 2019](#sox-itgc--cobit-2019)
5. [SOX ITGC ↔ NIST SP 800-53 Rev 5](#sox-itgc--nist-sp-800-53-rev-5)
6. [Integration notes — what does NOT map](#integration-notes--what-does-not-map)

---

## SOX ITGC ↔ SOC 2 Trust Services Criteria

SOC 2 (AICPA TSC 2017 / 2022 PoF) is the closest framework to SOX ITGC. CC6 (Logical and Physical Access) and CC8 (Change Management) are nearly direct overlays.

| SOX ITGC | SOC 2 TSC | Notes |
|---|---|---|
| APD-001 New user access | CC6.2, CC6.3 | SOC 2 includes physical access; SOX typically does not |
| APD-002 User termination | CC6.2, CC6.3 | Direct overlap |
| APD-003 UAR | CC6.2, CC6.3 | SOC 2 typically annual; SOX expects quarterly for Tier 1 |
| APD-004 Privileged access | CC6.1, CC6.3 | Direct overlap |
| APD-005 Authentication | CC6.1, CC6.6, CC6.7 | SOC 2 broader (includes encryption in transit/rest under CC6.7) |
| APD-006 SoD | CC6.1, CC6.3 | SOC 2 lighter touch on SoD; SOX driven by financial fraud risk |
| APD-007 Shared accounts | CC6.1 | Direct overlap |
| CM-001 Change approval | CC8.1 | Direct overlap |
| CM-002 Code review | CC8.1 | Direct overlap |
| CM-003 Environment segregation | CC8.1, CC6.1 | Direct overlap |
| CM-004 Emergency changes | CC8.1 | Direct overlap |
| CM-005 Version control | CC8.1 | Direct overlap |
| CO-001 Batch jobs | A1.2 (Availability) | SOC 2 may include if Availability TSC selected |
| CO-002 Backup/recovery | A1.2, A1.3 | SOC 2 Availability |
| CO-003 Incident management | CC7.3, CC7.4 | Direct overlap |
| CO-004 Interface monitoring | CC7.2, PI1.1 (Processing Integrity) | PI required if elected |
| SDLC-001 to SDLC-004 | CC8.1 | SOC 2 covers via CC8.1 |

**Critical differences:**

- **SOX is mandatory** for US public companies; **SOC 2 is voluntary**.
- **SOX evidence must withstand external audit + PCAOB inspection**. SOC 2 evidence is reviewed by AICPA CPAs only.
- **SOX is scoped to financial reporting**. SOC 2 is scoped to the system providing service to user entities.
- **SOX UAR is typically quarterly for ERP-tier apps**; SOC 2 is typically annual.
- **SOX requires explicit IPE C&A validation**. SOC 2 is moving in this direction but historically lighter.
- **SOC 2 includes Availability, Confidentiality, Processing Integrity, Privacy** beyond Security CC — SOX ITGC scope does not extend to these unless they affect financial reporting.

---

## SOX ITGC ↔ ISO 27001:2022 Annex A

ISO 27001:2022 has 93 controls across 4 themes (Organizational, People, Physical, Technological). Many overlap with SOX ITGC.

| SOX ITGC | ISO 27001:2022 Annex A | Notes |
|---|---|---|
| APD-001 to APD-003 | A.5.15 Access control, A.5.16 Identity management, A.5.18 Access rights | Direct overlap |
| APD-004 Privileged access | A.8.2 Privileged access rights | Direct overlap |
| APD-005 Authentication | A.5.17 Authentication information, A.8.5 Secure authentication | Direct overlap |
| APD-006 SoD | A.5.3 Segregation of duties | Direct overlap |
| APD-007 Shared accounts | A.5.16 Identity management | ISO requires unique identification |
| CM-001 to CM-005 | A.8.32 Change management, A.8.31 Separation of development/test/production, A.8.30 Outsourced development | Direct overlap |
| CO-001 Batch monitoring | A.8.15 Logging, A.8.16 Monitoring activities | ISO broader monitoring scope |
| CO-002 Backup | A.8.13 Information backup | Direct overlap |
| CO-003 Incident management | A.5.24-A.5.27 Information security incident management | Direct overlap |
| CO-004 Interface monitoring | A.8.21 Security of network services | Partial overlap |
| SDLC-001 to SDLC-004 | A.8.25 Secure development lifecycle, A.8.27 Secure system architecture, A.8.29 Security testing | Direct overlap |

**Key difference**: ISO 27001 is risk-based and the SoA documents control applicability. SOX is rules-based and controls are non-negotiable for in-scope systems.

---

## SOX ITGC ↔ NIST CSF 2.0

NIST CSF 2.0 (February 2024) functions: GOVERN, IDENTIFY, PROTECT, DETECT, RESPOND, RECOVER.

| SOX ITGC | NIST CSF 2.0 subcategory | Notes |
|---|---|---|
| APD-001 to APD-007 | PR.AA (Identity Management, Authentication, Access Control) | Direct overlap |
| CM-001 to CM-005 | PR.PS (Platform Security), ID.AM-08 | CSF less prescriptive on change management |
| CO-001 Batch monitoring | DE.CM (Continuous Monitoring), PR.IR (Tech Infrastructure Resilience) | Partial overlap |
| CO-002 Backup | RC.RP (Recovery Plan), PR.DS-11 (Backups) | Direct overlap |
| CO-003 Incident management | RS.MA, RS.AN, RS.CO (Respond functions) | Direct overlap |
| SDLC | PR.PS (Platform Security), GV.SC (Supply Chain) | CSF lighter on SDLC |

CSF is a risk management framework, not a control framework — it tells you to manage risk, not how. Use for governance alignment, not as a direct SOX substitute.

---

## SOX ITGC ↔ COBIT 2019

COBIT was historically the framework many companies used for SOX ITGC mapping. Less common now but still seen in legacy programs.

| SOX ITGC domain | COBIT 2019 process |
|---|---|
| APD | DSS05 Managed Security Services, DSS06 Managed Business Process Controls |
| CM | BAI06 Managed IT Changes, BAI07 Managed IT Change Acceptance and Transitioning |
| CO | DSS01 Managed Operations, DSS02 Managed Service Requests and Incidents, DSS04 Managed Continuity |
| SDLC | BAI03 Managed Solutions Identification and Build, BAI05 Managed Organizational Change |

COBIT provides governance objectives and maturity model. Useful for IT governance alignment but heavier than needed for pure SOX ITGC.

---

## SOX ITGC ↔ NIST SP 800-53 Rev 5

For organizations supporting federal contracts (CMMC, FedRAMP) alongside SOX:

| SOX ITGC | NIST 800-53 Rev 5 |
|---|---|
| APD-001 to APD-007 | AC-2 Account Management, AC-3 Access Enforcement, AC-5 SoD, AC-6 Least Privilege, IA-2 Identification & Authentication |
| CM-001 to CM-005 | CM-3 Configuration Change Control, CM-4 Security Impact Analysis, CM-5 Access Restrictions for Change |
| CO-001 to CO-004 | AU-6 Audit Review, IR-4 Incident Handling, CP-9 System Backup |
| SDLC | SA-3 SDLC, SA-8 Security Engineering Principles, SA-10 Developer Configuration Management |

---

## Integration notes — what does NOT map

Be careful about claiming full integration. Several SOX-specific obligations have no direct equivalent in other frameworks:

1. **IPE C&A validation** — only SOX/PCAOB explicitly requires the auditor to validate completeness and accuracy of information used as evidence. SOC 2 is moving toward this but is not as rigorous.
2. **Quarterly UAR for Tier 1 financial systems** — most other frameworks accept annual.
3. **Deficiency severity classification (DD/SD/MW)** — unique to SOX.
4. **PCAOB inspection risk** — SOX evidence is reviewed by PCAOB independently of the auditor; other frameworks do not face this oversight layer.
5. **10-K Item 9A disclosure** — only SOX has SEC-mandated public disclosure of MWs.
6. **Section 302/404 certifications** — only SOX.

**Recommendation**: build an integrated control framework where one control satisfies multiple frameworks, but maintain SOX-specific evidence packs and IPE C&A documentation. Do not let SOC 2 evidence standards become the floor for SOX testing.
