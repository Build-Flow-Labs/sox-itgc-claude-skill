# Contributing

Thanks for your interest in improving the SOX ITGC Claude Skill.

## Ways to contribute

- **Open an issue** for: regulatory changes (PCAOB, COSO, SEC updates), incorrect citations, missing controls, unclear language, or test prompts that produce poor output.
- **Submit a pull request** for: content additions, citation corrections, new cross-framework mappings, new policy templates, or eval improvements.

## What stays in scope

- Public-company SOX 404 ITGC under US securities law.
- COSO 2013 (and any successor framework once SEC accepts).
- PCAOB AS 2201 and related auditing standards.
- Cross-framework alignment with SOC 2, ISO 27001, NIST CSF, NIST 800-53, COBIT.
- J-SOX (Japan), NI 52-109 (Canada), UK Audit Reform — analogous regimes.

## What's out of scope

- Specific vendor product recommendations.
- Legal advice on disclosure decisions (10-K, 8-K, proxy).
- Audit firm-specific methodologies (PwC's vs Deloitte's interpretation of a control should be presented as variation, not preference).
- Proprietary implementations behind any commercial offering.

## Style conventions

- Cite the source: PCAOB AS 2201 paragraph, COSO principle number, AICPA AAG-SAM table, or specific control ID.
- Tag every control with: domain (APD/CM/CO/SDLC), type (preventive/detective), method (manual/automated/ITDM), frequency.
- Flag IPE and EUC explicitly when relevant.
- Use 🔴 / 🟡 / 🟢 for gap status.
- Always include the "this is not legal advice / not a substitute for your external auditor" disclaimer where the topic warrants it.

## Pull request process

1. Fork and create a feature branch (`feat/add-jsox-mapping`, `fix/as2201-citation`).
2. Edit the skill content in `sox-itgc/`.
3. Rebuild the `.skill` file:
   ```bash
   cd sox-itgc-repo-root
   python3 -c "
   import zipfile
   from pathlib import Path
   skill = Path('sox-itgc')
   out = Path('sox-itgc.skill')
   with zipfile.ZipFile(out, 'w', zipfile.ZIP_DEFLATED) as z:
       for f in sorted(skill.rglob('*')):
           if f.is_file():
               z.write(f, f.relative_to(skill.parent))
   "
   ```
4. Verify the `description` field in `SKILL.md` frontmatter is under 1024 characters (Claude's hard limit).
5. Test by installing the rebuilt `.skill` and running a few sample prompts.
6. Open the PR with a clear description of what changed and why.

## Code of conduct

Be helpful. Be precise. Cite your sources. Don't dunk on other frameworks or auditors.
