# Ready-to-use prompts

## Full repository review

Perform a comprehensive review of this DataFlex repository using the DataFlex Review skill. Do not modify code. Apply all relevant DFSEC rules and recognised DataFlex safe-pattern exclusions. Build complete per-instance inventories for upload controls, login failure exits, configurable file paths, dynamic SQL and filters, security-relevant global-buffer reads, WebApp state crossing client request/event boundaries under process pooling, enabled Web Properties with their `Set`/`Get`/`WebSet`/`WebGet` access, and authenticated or sensitive response/download/redirect surfaces with cache headers. Identify material vulnerabilities outside DFSEC where evidence supports them. Capture one current timestamp and write `REVIEW_TECHNICAL_YYYYMMDD_HHMMSS.md` plus `REVIEW_MANAGEMENT_YYYYMMDD_HHMMSS.md` from the same finding ledger. Never overwrite an older review.

## Pull-request or branch review

Review the changes introduced by this branch for defects and vulnerabilities using the DataFlex Review skill. Focus on new or materially worsened risk, including inconsistent upload-control migration, login failure branches, path-setting validation, SQL escaping, local/global buffers, WebApp process-pool state, and authenticated-response cache headers. Do not report normal `DFConnID`, database-only `psEncryptPassword`, Studio-generated `LoginEncryptionKey.inc`, or trusted-boundary server-side settings-encryption passwords without separate exposure or misuse evidence. Do not modify code. Write timestamped technical and management reports with one shared timestamp and consistent findings.

## Review and fix

Review this repository using the DataFlex Review skill. Implement minimal fixes only for confirmed Critical and High findings, and only when the source-to-sink or lifecycle evidence proves the defect. For process pooling, do not change ordinary properties unless the value crosses a client request/event boundary and can vary by user/request; use server-side Web Properties with consistent `WebGet`/`WebSet` only for the demonstrated defect. For SQL filters, use `SQLEscapedStr` exactly once for uncontrolled string values and never add it to `SQLStrLike`. For authenticated or sensitive responses, verify `Cache-Control: no-store` and `Pragma: no-cache`, including WebServiceDispatcher, DfResource, and SSO redirect paths. Preserve behaviour and coding style, avoid unrelated refactoring, and run the relevant verification. Then write new timestamped technical and management reports from one reconciled finding ledger; do not overwrite earlier reports.

## Reassess a scanner finding

Reassess this finding as a possible DataFlex false positive. Apply `dataflex-safe-patterns.md` and return Confirmed, Likely valid, Insufficient evidence, or False positive. Explain the exact source-to-sink evidence, data provenance, active record filters, DataFlex framework context, and source/build/runtime access boundary. Distinguish normal `LoginEncryptionKey.inc` database-login encryption and trusted-boundary server-side settings encryption from authentication, signing, externally distributed, and end-user-password secrets.

## Focused process-pooling review

Investigate whether process pooling can cause a real defect. Treat a WebApp as pooled: a later client request or event may execute in another server process, so ordinary process-local properties and variables cannot reliably carry user-, tenant-, record-, authorisation-, path-, or secret-related state across a client round trip. Inventory the producer event, client round trip, consumer event, declaration/owner, and every `Get`/`Set`/`WebGet`/`WebSet` access. Require server-side Web Properties with consistent `WebGet`/`WebSet` when the value must survive and can vary by user or request. Do not report request-local values, immutable process-global configuration, or values reloaded safely before use. Fix only when stale, missing, or cross-session state reaches a sensitive operation; otherwise classify it as manual review.

## Focused SQL-injection review

Investigate every `psSQLFilter` and dynamic SQL construction. Trace values from web forms, URLs, headers, settings, database fields, APIs, and integrations. When the programmer does not have full control of a string value, use `SQLEscapedStr` exactly once; do not call it twice and do not use it with `SQLStrLike`, which escapes its own value. Prefer parameters where supported and allow-list dynamic identifiers. Confirm the final query, source provenance, and missing mitigation before fixing or reporting; static or fully developer-controlled SQL is not an injection finding.

## Focused authenticated-response caching review

Inspect authenticated or sensitive API/WebApp responses, downloads, and redirects for `Cache-Control: no-store` and `Pragma: no-cache`. Check `WebServiceDispatcher.wso`, `DfResource`, equivalent deployment routes, and SSO login, logout, and invalid-session redirects in `Libraries/SSO Lib/AppSrc/SSO/CallbackHandler.wo` when present. In IIS/web.config, verify existing `Cache-Control` and `Pragma` headers are removed before the no-store/no-cache values are added. Treat `no-cache` alone as insufficient, but classify missing source-visible deployment headers as manual review when authoritative IIS configuration is unavailable.
