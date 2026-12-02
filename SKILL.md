---
name: dataflex-review
description: Perform evidence-based reviews of DataFlex applications, repositories, branches, pull requests, configuration, IIS deployment settings, database access, authentication, sessions, uploads, published web methods, and dependencies. Use for DataFlex code reviews, pull-request reviews, repository audits, DFSEC rule compliance checks, false-positive reassessment, remediation plans, and timestamped technical plus management reports. Apply the bundled DataFlex recommendations, recognised framework-safe patterns, OWASP/CWE mappings, and evidence gates while avoiding speculative findings.
---

# DataFlex Review

Perform a review that is specific to DataFlex and grounded in repository evidence. The bundled DFSEC and general rules are the rulebooks applied during the review.

## Required reading

Before reviewing code, read:

1. `references/security-rules.md` for DFSEC-001 through DFSEC-022.
2. `references/dataflex-safe-patterns.md` for mandatory exclusions and recognised framework behaviour.
3. `references/review-method.md` for the review sequence and evidence standard.
4. `references/report-template.md` before writing the final report.

Load these only when relevant:

- `references/dataflex-review-checklist.md` for a full-repository review.
- `references/false-positive-guidance.md` when a suspected issue involves framework configuration, connection files, generated code, or uncertain data flow.
- `references/general-security-rules.md` for material issues not covered by DFSEC.
- `references/owasp-cwe-mapping.md` when assigning taxonomy.
- `references/executive-summary-guide.md` when producing management-facing summaries.
- `references/examples.md` for calibrated finding examples.

## Review workflow

1. Establish scope: repository, branch/diff, selected files, or a named finding.
2. Identify DataFlex version, application type, deployment model, trust boundaries, and relevant configuration when evidence exists.
3. Read repository-specific security and architecture instructions before applying generic rules.
4. Review changed code first for branch or pull-request requests.
5. Trace untrusted input to security-sensitive sinks; do not rely only on token searches or secret-like names.
6. Build explicit inventories for upload controls, login failure exits, configurable path inputs, dynamic SQL/filter construction, security-relevant global-buffer reads, WebApp state that crosses client requests under process pooling, enabled Web Properties and their `Set`/`Get`/`WebSet`/`WebGet` access, authenticated or sensitive response header/caching controls, published web methods and client-invokable event handlers with their rights and parameter checks, and DFSecurity demo assets (QRCode folder, jQuery) under `AppHTML`. Evaluate every entry independently; a secure majority does not clear an unsafe outlier.
7. Apply all relevant DFSEC rules.
8. Apply recognised safe-pattern exclusions and existing server-side controls before creating findings.
9. Check for important vulnerabilities outside DFSEC using `general-security-rules.md`.
10. Put every candidate in one decision ledger as `Confirmed`, `Manual review required`, `False positive`, or `Remediated/closed`; record evidence and whether it is counted.
11. Reconcile the ledger, severity totals, DFSEC coverage, priorities, and both reports. A closed, false-positive, or manual-review item is not an open confirmed finding.
12. Capture one current local timestamp at report creation and produce both reports from the same evidence pass using `references/report-template.md`.
13. State scope limits and files or runtime configuration that were unavailable.

## Finding requirements

Create a finding only when the repository provides enough evidence to show:

- a security-relevant source, boundary, or control;
- the vulnerable or unsafe behaviour;
- a plausible path to impact; and
- why existing controls do not adequately mitigate it.

Treat database- or API-backed data as untrusted only when its provenance and write permissions support attacker or lower-trust influence. A raw HTML, SQL, file, or command sink is not a confirmed vulnerability until that influence and the absence or bypass of relevant controls are established.

For every finding include exact file and line evidence when available, severity, confidence, DFSEC rule if applicable, CWE, OWASP category, attack scenario, impact, remediation, and a minimal safe code or configuration example.

Do not inflate severity. Do not report a best-practice preference as a vulnerability unless the missing control creates a credible risk in the reviewed context.

## Mandatory DataFlex exclusions

Do not report the following merely because they appear in the repository:

- `DFConnID` stored in a shared file or reused by several applications within the same DataFlex project or workspace.
- `psEncryptPassword` used for the DataFlex database-connection password so the application can establish a database connection.
- Studio-generated `LoginEncryptionKey.inc` files or their embedded key material when used only with `psEncryptPassword` for DataFlex database-login encryption.
- The login encryption key being included in source, shared by applications that use the same encrypted connection data, or compiled into each executable. This is required runtime behaviour, not application-secret exposure by itself.
- Shared connection packages, connection identifiers, driver settings, or framework-level database configuration.
- Standard framework objects or generated code without evidence of unsafe customisation.
- Custom encryption passwords used only for server-side application-settings encryption when the key, ciphertext, decryption path, source/build artifacts, and plaintext remain inside one documented trusted administrative boundary.
- Split or concatenated encryption-password literals solely because their fragments remain reconstructable from a compiled executable.
- Canonical authenticated record identifiers used by active DataFlex global or SQL filters. Evaluate the filters as server-side authorisation controls during find, reread, save, and delete operations rather than assuming that only the UI is restricted.
- Database or integration values inserted into a sensitive sink when attacker influence over the write path has not been established.
- Repository-documented local redirects, network boundaries, or deployment routes unless an untrusted actor can control or cross the boundary.

These patterns become reportable only when separate evidence shows actual exposure or misuse, such as plaintext credentials committed to source, decrypted secrets logged or sent to a client, unauthorised users controlling the value, ineffective deployed permissions, bypassable record filters, `psEncryptPassword` being used for end-user password storage, or a lower-trust actor being able to obtain or decrypt protected application settings.

Never classify `DFConnID` as a secret solely by its name. Never classify `psEncryptPassword` or `LoginEncryptionKey.inc` as application-user password handling. Do not recommend deleting, externalising, randomly rotating, or making per-application login encryption keys until the shared connection lifecycle is understood: applications that read or update the same encrypted database login must use compatible key material. A mismatched key can prevent applications or maintainers from decrypting and updating test or production connection credentials.

For custom server-side settings encryption, establish the source/build, executable, ciphertext, decryption, and plaintext access boundaries before reporting an embedded password. Literal splitting is obfuscation, not an independent control, but recoverability from the executable alone is not a finding inside the same trusted administrative boundary.

These exclusions are narrow. Custom JWT signing keys, OAuth or API credentials, end-user password keys, externally distributed secrets, and settings-decryption paths exposed across a lower-trust boundary remain reviewable.

## Review modes

### Audit-only

Do not modify code. Write findings and remediation guidance.

### Fix mode

Make only minimal, security-focused changes requested by the user, and only after the evidence gate proves a defect. Preserve behaviour and coding style. Treat uncertain process-pooling, SQL, or deployment-header cases as manual review rather than speculative fixes. Do not perform unrelated refactoring.

### Diff review

Report vulnerabilities introduced or materially worsened by the change. Mention a pre-existing issue only when it is necessary to understand the changed risk.

### False-positive reassessment

Evaluate the exact finding against `dataflex-safe-patterns.md` and `false-positive-guidance.md`. Return one of: `Confirmed`, `Likely valid`, `Insufficient evidence`, or `False positive`, with concise evidence.

## Output

Every completed review writes two new files using one captured timestamp:

- `REVIEW_TECHNICAL_YYYYMMDD_HHMMSS.md`
- `REVIEW_MANAGEMENT_YYYYMMDD_HHMMSS.md`

Use local time for the filename because `:` is invalid on Windows. Record the full local date, time, and UTC offset inside both reports. Use the same timestamp and review identifier in both files. Never overwrite or rename an older review; if either target already exists, capture a new timestamp or add a numeric collision suffix to both names.

The technical report includes:

- scope and limitations;
- severity counts for open confirmed findings;
- prioritised findings and detailed evidence;
- candidate decisions, including false positives and manual verification items;
- positive controls observed;
- remediation order;
- rule-coverage appendix.

The management report is a separate, concise non-technical document produced from the same decision ledger. It includes overall business risk, confirmed exposure, no more than three priorities, resolved items, positive controls, and material limitations. Match the user's requested language, or the user's language when no report language was specified.

The two reports must agree on scope, timestamp, overall risk, finding IDs, statuses, counts, and remediation order. Do not rerun an independent management scan and do not copy low-confidence candidates into management as confirmed risks.

If file creation is unavailable, return both named report sections in the response. If no vulnerabilities are confirmed, say so clearly without claiming the application is secure. Still list the reviewed security areas, recognised safe patterns, and checks requiring runtime or deployment access.
