# Timestamped review reports

Capture one local timestamp after evidence decisions are final:

- Technical: `REVIEW_TECHNICAL_YYYYMMDD_HHMMSS.md`
- Management: `REVIEW_MANAGEMENT_YYYYMMDD_HHMMSS.md`

Use the same timestamp and review ID in both. Record an ISO-style timestamp with UTC offset inside each report, for example `YYYY-MM-DD HH:MM:SS +02:00`. Never overwrite an existing report. If a collision occurs, recapture the time or append the same `_02`, `_03`, and so on to both filenames.

## Technical report template

```markdown
# Technical DataFlex Review

**Review ID:** YYYYMMDD_HHMMSS
**Review timestamp:** YYYY-MM-DD HH:MM:SS ±HH:MM
**Repository / workspace:** [...]
**Revision or comparison:** [...]
**Overall risk:** Critical / High / Medium / Low / No open confirmed findings

## Technical conclusion

[Concise conclusion. State open confirmed findings, highest impact, and whether prior findings were closed. Do not claim the application is secure.]

## Review scope

- **Review type:** Full repository / branch diff / pull request / selected files
- **DataFlex version:**
- **Application type:** Web / Windows / service / mixed / unknown
- **Reviewed areas:**
- **Excluded or unavailable areas:**
- **Trust and deployment assumptions:**
- **Source-rule synchronisation:** In sync / Out of sync / Not checked

## Open confirmed finding totals

| Severity | Count |
|---|---:|
| Critical | 0 |
| High | 0 |
| Medium | 0 |
| Low | 0 |
| Informational | 0 |

Closed, false-positive, and manual-review items are excluded from these totals.

## Prioritised actions

1. [Most urgent action for an open confirmed finding]
2. [Next action]
3. [Highest-value manual validation, clearly labelled]

## Confirmed findings

### [F-001] Finding title

- **Severity:**
- **Confidence:** High / Medium
- **Status:** Open / Remediated and verified / Remediated pending runtime verification
- **Internal rule:** DFSEC-### or Not covered
- **CWE:**
- **OWASP:**
- **Affected files:**

#### Evidence

[Exact file, symbol, line range, source, sink, existing controls, and unsafe behaviour. Include only short snippets when useful. Redact secrets.]

#### Security impact

[Realistic attack path, prerequisites, affected data/capability, and blast radius.]

#### Recommendation

[Smallest practical remediation, including separate operational steps where needed.]

#### Validation

[Exact compile, test, runtime, or deployment check. State only what was actually run.]

## Manual-review items

| ID | Item | Why static review is insufficient | Suggested validation |
|---|---|---|---|
| M-001 | | | |

## False positives and recognised safe patterns

| ID | Candidate | Decision evidence | Residual manual check, if any |
|---|---|---|---|
| FP-001 | | | |

Record material rejected candidates such as normal `LoginEncryptionKey.inc`, canonical session filters, or unproven data provenance so future reviews do not reopen them without new evidence. Never reproduce secret values.

## Resolved findings

[List prior or in-review findings that are closed. Preserve their IDs and state verification performed. Do not count them as open.]

## Positive controls observed

[List only controls verified in source, configuration, or runtime.]

## DFSEC coverage

| Rule | Applicable | Result | Evidence or note |
|---|---|---|---|
| DFSEC-001 | Yes / No / Unknown | Pass / Open finding / Manual review / False positive / Remediated / Not applicable | |

## Limitations

[Missing runtime configuration, IIS settings, secrets management, deployment topology, tests, scanner output, or inaccessible components.]

## Recommended next steps

[Ordered remediation and validation plan consistent with the status and counts above.]
```

## Management report template

```markdown
# Management DataFlex Review

**Review ID:** YYYYMMDD_HHMMSS
**Review timestamp:** YYYY-MM-DD HH:MM:SS ±HH:MM
**Repository / applications:** [...]
**Overall business risk:** Critical / High / Medium / Low / No open confirmed findings
**Open confirmed findings:** [count]

## Management summary

[Two to five short paragraphs: what was reviewed, confirmed exposure and business impact, what is already protected or resolved, and what remains unverified. Avoid CWE, code-level detail, and claims that the system is secure.]

## Business risk overview

| Priority | Confirmed risk | Business impact | Status |
|---|---|---|---|

Include open confirmed findings only. If there are none, say so.

## Required actions

1. [No more than three actions, in the same order as the technical report]

## Resolved or rejected concerns

[Summarise material remediated findings and false positives relevant to decisions. Explain normal DataFlex behaviour in plain language, including database-login encryption when it was assessed.]

## Controls working as intended

[List meaningful verified protections.]

## Scope and limitations

[Brief scope plus runtime, IIS, database, network, or deployment checks that were unavailable.]

## Management conclusion

[Current decision, residual risk, and ownership of the next validation or remediation step.]
```

## Final consistency gate

Before saving either file, verify:

- filenames share one timestamp and neither target exists;
- timestamps, review ID, scope, overall risk, finding IDs, statuses, counts, and priorities agree;
- only open confirmed findings contribute to risk totals;
- manual-review items are not phrased as established vulnerabilities;
- false positives are not prescribed as mandatory fixes;
- closed findings are absent from open totals and DFSEC rows no longer say `Open finding`;
- secrets are redacted.
