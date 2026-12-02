# Review method

## Table of contents

- Scope
- Evidence standard
- Framework-aware false-positive controls
- Candidate decision ledger
- Severity and confidence
- Review order
- Remediation
- Dual-report consistency

## Scope

State exactly what was reviewed: repository, commit range, branch diff, configuration files, generated code exclusions, dependency manifests, and unavailable runtime or deployment information.

## Evidence standard

A finding requires all of the following:

1. A security-relevant source or condition.
2. A sensitive sink, protected operation, or violated security control.
3. A plausible path between them.
4. Missing or ineffective mitigation.
5. Specific repository evidence.

When one element cannot be proven statically, classify it as `Manual review required`, not as a confirmed vulnerability. Do not count it in confirmed severity totals or present it to management as established exposure.


## Framework-aware false-positive controls

Apply `dataflex-safe-patterns.md` before classifying database connections, generated login encryption, SQL/filter, framework, or deployment-boundary patterns as vulnerabilities.

The presence or reuse of `DFConnID` is not evidence of secret exposure. `psEncryptPassword` and Studio-generated `LoginEncryptionKey.inc` are expected DataFlex behaviour for encrypting and decrypting the database password needed by the compiled application at runtime. Applications that share encrypted login data may need compatible key material so authorised maintainers can update test and production connections.

Do not report these patterns unless the repository contains separate, concrete evidence of exposure, unsafe modification, client delivery, logging, plaintext storage, ineffective access boundaries, or use outside the intended database-connection purpose. Name the concrete misuse in the finding. Do not name the supported framework feature itself as the vulnerability.

Likewise, test active global and SQL record filters before claiming missing record ownership, and establish who can write a database/API value before calling it attacker-controlled. If the filter lifecycle or data provenance is unavailable, use manual verification.

For embedded application-settings encryption passwords, map source/build access, executable distribution, ciphertext access, decryption reachability, and plaintext exposure. Treat the pattern as a false positive when all remain inside one trusted administrative boundary and the password is not used for authentication, signing, or end-user password handling. String fragmentation is obfuscation: it neither creates a finding by itself nor closes an evidenced exposure path.

## Coverage-completeness pass

Before candidate classification, build these explicit inventories:

1. Every upload control, wrapper, subclass, and completion handler.
2. Every login failure exit and its message, status/payload, and password-work behaviour.
3. Every configurable file or directory path and its intended containment boundary.
4. Every dynamic SQL statement and `psSQLFilter` interpolation.
5. Every security-relevant global-buffer read where a DDO owns the active record.
6. Every enabled Web Property and every `Set`/`Get`/`WebSet`/`WebGet` access to it.
7. Every WebApp property, local variable, or object state that crosses a client request/event boundary, including its producer, consumer, and process-pooling impact.
8. Every authenticated or sensitive response/download/redirect surface and its `Cache-Control`/`Pragma` controls, including deployment configuration.
9. Every `WebPublishProcedure`/`WebPublishFunction`, overridden client-invokable event, and custom `serverAction(...)` call, with its rights check and parameter validation (DFSEC-022).
10. When DFSecurity is detected, every `QRCode` folder and `jquery*.js` file under `AppHTML` (DFSEC-021).

Resolve each entry independently as safe, candidate, not applicable, or unavailable. Do not infer full coverage from representative examples or from a secure majority; one remaining plain upload control, distinguishable login branch, unvalidated path setting, unescaped query, stale buffer read, incorrectly accessed WebProperty, cross-request ordinary property, unverified sensitive-response cache policy, or unguarded published web method can be the actual defect.

## Candidate decision ledger

Maintain one internal ledger throughout the review:

| Candidate | Decision | Severity | Counted | Evidence/control note |
|---|---|---|---|---|
| C-001 | Confirmed / Manual review required / False positive / Remediated/closed | Critical-Informational or N/A | Yes/No | Exact source, sink, control, and status |

Assign final `F-###` identifiers only to confirmed findings, or keep an existing identifier when reporting a remediated finding for continuity. False positives and manual-review items may use `FP-###` and `M-###` identifiers. Only open confirmed findings are counted in the current severity totals and overall risk.

Before writing reports, reconcile every item across the executive conclusion, severity table, detailed sections, DFSEC coverage, and priorities. A rule cannot remain marked `Finding` when its only finding is closed. A false positive cannot remain in remediation priorities as a required fix.

## Severity and confidence

Severity:

- **Critical**: practical unauthenticated compromise, broad remote code execution, systemic authentication bypass, or exposure of highly sensitive data at scale.
- **High**: practical privilege escalation, significant data access, exploitable injection, malicious file execution, or major account compromise.
- **Medium**: meaningful security weakness requiring conditions, limited privileges, or constrained impact.
- **Low**: defence-in-depth weakness or limited information exposure with low practical impact.
- **Informational**: verified hardening recommendation without a demonstrated vulnerability.

Consider exploitability, privileges, user interaction, exposure, affected data, blast radius, and existing mitigations. Internal rule priority informs but does not automatically determine severity.

Confidence:

- **High**: complete code path and missing mitigation are visible.
- **Medium**: strong evidence exists, but a runtime, framework, or deployment assumption remains.
- **Low**: plausible concern requiring manual validation. Place it under manual review rather than confirmed findings.

## Review order

1. Authentication and session management.
2. Authorisation and record ownership.
3. WebProperty state and WebApp process-pooling boundaries.
4. File upload, file paths, and downloads.
5. SQL and command execution.
6. Secrets, credentials, and external services.
7. Error handling and information exposure.
8. Browser and IIS controls.
9. Dependencies and deployment configuration.
10. Business logic and race conditions.

## Remediation

Give a minimal, repository-compatible change. Explain why it closes the attack path. Note operational steps such as IIS configuration, secret rotation, session invalidation, or antivirus folder setup separately from code changes.

## Dual-report consistency

Capture one local timestamp only after the candidate ledger is reconciled. Use it for both filenames and include the full date, time, and UTC offset in both documents.

Generate the technical report first from the ledger, then derive the management report from the same final facts. The management report is not a second scan. It must preserve finding IDs, status, current counts, overall risk, scope, and remediation order while translating technical impact into plain business language.

The management summary must answer:

- What was reviewed?
- What confirmed business exposure remains open?
- What are the top three actions at most?
- What was resolved or determined to be a false positive?
- What could not be verified?
- Which meaningful controls were observed?

Do not claim the application is secure. Do not let closed findings, false positives, or manual-review items inflate open finding totals.
