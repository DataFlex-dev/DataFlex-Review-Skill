# DataFlex Review Skill

Evidence-based review skill for DataFlex repositories. The Markdown files are the single source of truth; `references/security-rules.md` (DFSEC-001 to DFSEC-022) is the authoritative rulebook. The skill produces timestamped technical and management reports. It is audit-only by default: it does not modify code unless the prompt asks for fixes.

## What is in this ZIP

```text
dataflex-review/
  SKILL.md
  README.md
  REVIEW-GUIDE.md
  agents/openai.yaml
  assets/templates/
  references/
```

- `SKILL.md` — control workflow.
- `REVIEW-GUIDE.md` — provider-neutral guide: review modes, ready prompts, evidence gates, output checks.
- `INSTALL-PROMPT.md` — copy-paste prompt that makes an AI agent install or sync this skill (repository only; not part of the installed skill).
- `references/security-rules.md` — internal DFSEC rules.
- `references/dataflex-safe-patterns.md` — mandatory framework exclusions.
- `references/dataflex-review-checklist.md` — full-review coverage.
- `references/general-security-rules.md` — additional material vulnerability classes.
- `references/report-template.md` — timestamped technical and management report formats.
- `assets/templates/` — copy-ready technical and management report files.

## Requirements

An AI coding client that supports Agent Skills: Codex, Claude Code, omp (oh-my-pi), or OpenCode.

## Install

The quickest way: paste [`INSTALL-PROMPT.md`](INSTALL-PROMPT.md) into your coding agent. It copies the skill into the right skills root for the current client, compares with existing copies, backs up before overwriting, and never runs scripts.

Manual install: extract the ZIP so the folder `dataflex-review/` (containing `SKILL.md` directly) sits inside the client's personal skills root. Do not nest it: `skills/dataflex-review/dataflex-review/SKILL.md` is wrong.

| Client | Personal skills root |
| --- | --- |
| Codex | `~/.agents/skills` |
| Claude Code | `$CLAUDE_CONFIG_DIR/skills`, or `~/.claude/skills` |
| omp / oh-my-pi | `~/.omp/agent/skills` |
| OpenCode | `$XDG_CONFIG_HOME/opencode/skills`, or `~/.config/opencode/skills` |

Examples (Claude Code shown; substitute the root):

- Windows PowerShell: `Expand-Archive .\dataflex-review.zip -DestinationPath "$env:USERPROFILE\.claude\skills"`
- macOS/Linux: `unzip dataflex-review.zip -d ~/.claude/skills`

Then restart the client.

Upgrade: delete the existing `dataflex-review` folder in the skills root, then extract the new ZIP. If that folder is a symlink or junction, remove the link only, not its target.

## Invoke the skill

- Codex: `/skills` or `$dataflex-review`
- Claude Code: `/dataflex-review`
- omp: `/skill:dataflex-review`
- OpenCode: ask its skill tool to load `dataflex-review` (OpenCode V2 also supports `@dataflex-review`)

Clients also auto-load the skill for requests matching its description (DataFlex code reviews, repository audits, DFSEC checks, false-positive reassessment). Run the client from the root of the DataFlex repository to review.

## Typical requests

```text
Perform a comprehensive review of this repository using the
DataFlex Review skill. Do not modify code. Write timestamped technical and management reports.
```

- `references/prompts.md` — full review, branch/PR review, review-and-fix, scanner-finding reassessment, process pooling, SQL injection, authenticated-response caching.
- `REVIEW-GUIDE.md` sections 2-6 — review modes, ready prompts, evidence gates, output checks. Its section 7 refers to the separate GitLab companion skill and does not apply to ZIP installs.

## Review output

Each review captures one local timestamp and creates both:

```text
REVIEW_TECHNICAL_YYYYMMDD_HHMMSS.md
REVIEW_MANAGEMENT_YYYYMMDD_HHMMSS.md
```

Both reports come from one reconciled finding ledger and share the same timestamp, scope, finding status, totals, and priorities. Existing reports are never overwritten.

## False-positive protection

The skill explicitly recognises normal DataFlex connection, settings-encryption, and authorisation behaviour:

- `DFConnID` may be shared across applications in a project.
- `psEncryptPassword` may encrypt/decrypt the database-connection password required by the application.
- Studio-generated `LoginEncryptionKey.inc` is expected to be included in source and compiled into the executable for that purpose.
- Applications sharing encrypted connection data may require compatible key material so authorised maintainers can update test and production credentials.
- A server-side application-settings encryption password is not exposed solely because it is reconstructable from source or an executable when key, ciphertext, decryption, plaintext, and artifacts stay inside one trusted administrative boundary.
- Splitting or concatenating such a literal is obfuscation: neither a finding by itself nor a fix for a proven exposure.
- Active global and SQL filters using canonical authenticated record keys may enforce server-side ownership.
- Database/API values are not assumed attacker-controlled until their write path and permissions are traced.
- These are not findings without separate evidence of exposure, bypass, attacker influence, or misuse.

Full reviews use per-instance inventories for upload controls, login failure exits, configurable paths, dynamic SQL/filters, security-relevant global-buffer reads, WebApp state crossing client request/event boundaries under process pooling, enabled Web Properties, and authenticated or sensitive response/download/redirect cache controls. This prevents secure examples in one path from hiding an unsafe outlier elsewhere.
