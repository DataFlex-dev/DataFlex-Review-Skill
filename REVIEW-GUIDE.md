# Use the DataFlex Review Skill with Any AI Assistant

This guide covers direct use of the `dataflex-review` skill with any AI coding client that
supports Agent Skills (for example Codex, Claude Code, omp, or OpenCode). The skill is
**audit-only by default**: it reads the repository, applies the DataFlex rules and
false-positive controls, and writes evidence-based findings. It does not modify source
unless a user explicitly requests fix mode.

For GitLab CI, use the companion
[`dataflex-security-review-gitlab`](../dataflex-security-review-gitlab/README.md) skill.
It adds non-interactive execution, JSON schema validation, artifacts, and deterministic
policy exits; it does not replace the DataFlex rules in this skill.

## 1. Make the skill available to your AI assistant

Keep the complete directory together in the skills root your client reads. The easiest
route is to paste [`INSTALL-PROMPT.md`](INSTALL-PROMPT.md) from the source repository into
your AI assistant: it detects the client, copies the skill, compares existing copies, and
backs up anything it replaces. For a manual install, see the install table in
[`README.md`](README.md#install) for the root of each client:

```text
dataflex-review/
├── SKILL.md
├── README.md
├── references/
└── assets/
```

Do not copy only `SKILL.md`; its required references and report templates are part of
the skill.

Add a routing entry to the reviewed repository's root instruction file (`AGENTS.md`,
`CLAUDE.md`, or your client's equivalent) so the assistant loads the skill for matching
requests:

```markdown
- For DataFlex code reviews, repository audits, DFSEC compliance checks,
  false-positive reassessments, remediation plans, or review reports, load the
  `dataflex-review` skill (`SKILL.md`) before reviewing code.
```

Start the assistant from the repository root, or provide the repository path explicitly.
If the skill lives outside the checkout, make it readable to the assistant using your
client's mechanism for additional directories.

## 2. Choose the review mode before prompting

State the mode and scope in the request. Do not make the AI assistant infer an unlimited scope.

- **Full review** — Use when a repository, application, or release needs broad coverage.
  Review applicable DataFlex code and configuration.
- **Diff review** — Use when assessing a branch, pull request, or commit range. Report
  only vulnerabilities introduced or materially worsened by the change.
- **False-positive reassessment** — Use for one named scanner or reviewer finding.
  Classify it with exact evidence.
- **Fix mode** — Use only when the user explicitly authorises remediation. Make minimal
  security-focused changes, preserve behaviour, and verify them.

For every request, identify the repository or paths, branch or commit range when relevant,
DataFlex version and deployment model when known, and unavailable runtime or deployment
information. Include repository-specific `AGENTS.md` instructions and any trusted
architecture context in the scope.

## 3. Use a ready-to-run prompt

### Full repository audit

```text
Perform a comprehensive review of this DataFlex repository using the
DataFlex Review skill.

Mode: audit-only.
Scope: [repository or explicit paths].
DataFlex version and deployment model: [known details, or state that they are unknown].

Read the skill's required references before reviewing code. Trace untrusted input to
security-sensitive sinks, apply all relevant DFSEC rules and recognised DataFlex
safe-pattern exclusions, and check material issues outside DFSEC when the evidence
supports them. Build complete per-instance inventories for upload controls, login failure
exits, configurable paths, dynamic SQL/filters, security-relevant global-buffer reads,
WebApp state crossing client request/event boundaries under process pooling, enabled
Web Properties with their `Set`/`Get`/`WebSet`/`WebGet` call sites, and authenticated or
sensitive response/download/redirect surfaces with `Cache-Control: no-store` and
`Pragma: no-cache`. Do not modify source. Do not report speculative risks or recognised
trusted-boundary patterns without separate misuse evidence.

Write new REVIEW_TECHNICAL_YYYYMMDD_HHMMSS.md and
REVIEW_MANAGEMENT_YYYYMMDD_HHMMSS.md reports from one reconciled decision
ledger. Use one local timestamp in both files, never overwrite an older report, redact
secrets, and state scope limitations and manual verification items.
```

### Branch or pull-request review

```text
Review the changes introduced by this branch using the DataFlex Review skill.

Base: [base commit or branch].
Head: [head commit or branch].
Mode: diff review.
Scope: [changed paths and any shared call paths that must be inspected].

Report only vulnerabilities introduced or materially worsened by the change. Do not
reopen unrelated pre-existing issues. Apply the required DataFlex rules, safe-pattern
exclusions, and evidence gates. Do not modify source. Write the two timestamped reports
from one reconciled ledger with consistent scope, finding IDs, statuses, totals, and
remediation order.
```

### False-positive reassessment

```text
Reassess this DataFlex finding using the DataFlex Review skill.

Finding: [scanner ID and complete description].
Evidence: [file paths, lines, configuration, and reported data flow].

Read dataflex-safe-patterns.md and false-positive-guidance.md. Trace the exact
source-to-sink path, data provenance, active DataFlex record filters, and framework
context. Return exactly one status: Confirmed, Likely valid, Insufficient evidence, or
False positive. Explain the evidence and identify the one missing verification step when
static evidence is insufficient. Do not modify source and do not reproduce secrets.
```

More prompt variants are in [`references/prompts.md`](references/prompts.md).

## 4. Preserve the DataFlex evidence gates

A confirmed finding requires repository evidence of all four elements:

1. a security-relevant source, boundary, or condition;
2. a sensitive sink, protected operation, or violated control;
3. a plausible path to impact; and
4. a missing or ineffective mitigation.

If a runtime, framework, deployment, or data-provenance assumption cannot be established
statically, classify the item as manual verification rather than a confirmed vulnerability.
Do not treat token names or sink names alone as proof of attacker control.

The skill's narrow DataFlex exclusions are important review controls. The following are
not findings by themselves:

- shared `DFConnID` values;
- `psEncryptPassword` used for the DataFlex database-connection password;
- Studio-generated `LoginEncryptionKey.inc` used for database-login encryption;
- server-side application-settings encryption passwords when key, ciphertext, decryption,
  plaintext, source/build artifacts, and executables remain inside one trusted
  administrative boundary;
- split or concatenated encryption-password literals;
- shared connection packages and framework-level database configuration;
- canonical authenticated record identifiers in active DataFlex global or SQL filters;
- database or integration values whose attacker-controlled write path is not established;
- ordinary `Set`/`Get` access to immutable process-global state that cannot vary by request.

Report these only with separate evidence of exposure, bypass, unsafe permissions, logging,
client delivery, unauthorised influence, lower-trust access to encrypted settings or
decryption, or use for authentication, signing, or end-user password handling. Literal
splitting is obfuscation rather than an independent security control. Custom JWT, OAuth,
API, externally distributed, and end-user-password secrets remain reviewable.

## 5. Review the output

A completed review should produce two new files with the same timestamp:

```text
REVIEW_TECHNICAL_YYYYMMDD_HHMMSS.md
REVIEW_MANAGEMENT_YYYYMMDD_HHMMSS.md
```

Check that:

- the technical report states exact scope, limitations, evidence, severity, confidence,
  applicable DFSEC/CWE/OWASP mappings, impact, and remediation;
- the management report describes only established current business risk and uses the
  same finding IDs, statuses, counts, priorities, and limitations;
- false positives, closed findings, and manual-review items are not counted as open
  confirmed findings;
- secrets are redacted; and
- an older report was not overwritten.

If no vulnerability is confirmed, the report must say so clearly while listing reviewed
areas, recognised safe patterns, and checks that require runtime or deployment access. It
must not claim that the application is secure.

## 6. Keep direct use safe

- Prefer a read-only sandbox and no-approval execution for audit-only runs.
- Never put credentials, encryption keys, or production data in a prompt or context file.
- Do not ask an audit-only review to edit, commit, or rotate secrets.
- Use fix mode only when explicitly requested; explain every changed file and run relevant
  verification before producing replacement reports.
- Keep CI automation separate from interactive review. The GitLab wrapper runs
  the AI assistant in a non-interactive, read-only mode, validates the structured result, and
  fails closed when the review is incomplete or contradictory.

## 7. When to use the GitLab companion skill

Use [`dataflex-security-review-gitlab`](../dataflex-security-review-gitlab/SKILL.md) when
the review must run in CI or gate a merge request. Configure repository-relative include
and exclude paths, compile targets, optional test targets, SBOM targets, protected AI-provider
credentials, and any approved baseline or context file. The CI job keeps DataFlex
compilation on Windows and runs the source review in an ephemeral Linux Docker job.

The CI policy is separate from the review conclusion:

- `0`: review complete and policy passed;
- `1`: review complete but a new open confirmed finding violated policy; and
- `2`: review incomplete, malformed, contradictory, or unable to run.

Do not interpret exit `0` as proof that the application is secure, or exit `1` as proof
that every reported candidate is a confirmed vulnerability. Read the JSON and both Markdown
artifacts before deciding remediation.
