# Management report guide

Write the separate timestamped management report for a project manager, product owner, technical lead, or other decision-maker who may not know DataFlex internals. Derive it from the final technical-review ledger; do not perform a second independent scan.

Include six elements:

1. **Overall conclusion:** one sentence stating the current open confirmed risk.
2. **Business exposure:** describe affected data, users, systems, or operations for confirmed findings only.
3. **Top priorities:** no more than three remediation or validation themes, ordered exactly as in the technical report.
4. **Confidence and coverage:** say what was reviewed and what required deployment/runtime verification.
5. **Resolved or rejected concerns:** mention material remediation and false-positive decisions that affect management action.
6. **Positive controls:** mention meaningful protections actually observed.

Avoid:

- listing every CWE in the opening paragraph;
- calling every recommendation critical;
- claiming the system is secure because no source-code findings were found;
- treating `DFConnID`, normal `psEncryptPassword`, or `LoginEncryptionKey.inc` database-login use as credential exposure;
- treating manual-review items as confirmed business risk;
- counting remediated or false-positive items as open findings;
- burying scope limitations.

Suggested risk language:

- **Critical:** immediate, credible compromise with severe impact.
- **High:** exploitable weakness with substantial confidentiality, integrity, or availability impact.
- **Medium:** meaningful weakness requiring conditions, limited privilege, or moderate impact.
- **Low:** limited impact or defence-in-depth gap.
- **Informational:** verified hardening opportunity, not a vulnerability.
