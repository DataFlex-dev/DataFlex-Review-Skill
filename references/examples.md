# Calibrated examples

## False positive: shared DataFlex connection configuration

**Decision:** False positive

`DFConnID` is used as a shared DataFlex connection identifier and `psEncryptPassword` is used only for the encrypted database-connection password. No plaintext password, browser disclosure, logging, or untrusted modification path is evidenced. Do not create a security finding.

Optional hardening may be mentioned only if file ACLs or deployment secret management were not verifiable.

## False positive: LoginEncryptionKey.inc in source and executable

**Decision:** False positive

The Studio-generated include assigns the key used by `psEncryptPassword` for the application's encrypted database login. The applications share encrypted connection data, so compatible key material is required for normal runtime access and for authorised maintainers to update test or production credentials. Its presence in the authorised internal source repository and compiled executable is not a custom hardcoded-secret finding. Do not reproduce the value and do not recommend per-application keys without mapping the shared connection lifecycle.

Escalate only separate evidence such as client/log disclosure, access outside the documented source/build boundary with a practically recoverable paired credential, attacker-controlled configuration, plaintext credentials, or reuse as an unrelated application secret.

## False positive: embedded application-settings encryption password

**Decision:** False positive

An embedded password encrypts only server-side integration settings. Source/build artifacts, the executable, settings storage, decryption operation, and plaintext are restricted to the same trusted administrators and service identity. No lower-trust user can retrieve ciphertext, invoke decryption, or receive plaintext. Recoverability of the password from source or executable strings alone is not a confirmed exposure.

Splitting and concatenating the literal may hinder casual string extraction but does not change this decision. Reassess if executable or settings access crosses the trusted boundary, if decryption is reachable by lower-trust users, or if the password is reused for authentication, signing, or end-user password storage.

## Valid finding: decrypted database password logged

**Severity:** High  
**Confidence:** High  
**Category:** Sensitive-data exposure  
**CWE:** CWE-532

The connection setup writes the decrypted database password to a diagnostic log. Anyone with log access can recover production database credentials. Remove the value from logging, rotate the credential, and review historical log access.

The finding is the logging of the decrypted credential—not use of `psEncryptPassword`.

## Valid finding: unrelated signing key compiled into an application

**Severity:** Critical or High according to reachability and impact  
**Confidence:** High when the validation path is complete

A custom JWT signing constant is accepted by a reachable service and permits token forgery. The `LoginEncryptionKey.inc` exclusion does not apply: this is application authentication material, not DataFlex database-login encryption. Report the token-forgery path, redact the value, rotate it, and move it to a protected deployment secret.

## False positive: ownership enforced by active DataFlex filters

**Decision:** False positive

A delete handler loads an upload by UID without repeating an explicit client comparison, but active global and SQL filters constrain the table to the canonical office and client from the authenticated session during the find and delete. The UI list is not the only control. Do not report cross-client deletion without showing a way to disable, bypass, or poison those filters.

## Insufficient evidence: stored XSS provenance unavailable

**Decision:** Manual review required

A formatter inserts database/API metadata into raw HTML, but the reviewed scope does not show who can create or edit those fields. Do not count stored XSS as confirmed merely because the sink is raw HTML. Trace the write path and permissions; confirm the finding only if an attacker or lower-trust actor can persist unsafe characters that reach the browser without effective encoding.

## Valid finding: login enumeration by timing

**Severity:** Medium  
**Confidence:** High  
**DFSEC:** DFSEC-004

The non-existent-user branch returns before password comparison while valid-user failures perform an expensive hash comparison. An attacker can distinguish registered accounts by timing repeated requests. Execute comparable password work and return the same generic response for all failure cases.

## Valid finding: one plain upload form remains

- **Severity:** According to reachable file handling and impact
- **Confidence:** High when the handler and missing controls are visible
- **DFSEC:** DFSEC-001

Most upload paths use SecureUpload, but one reachable `cWebFileUploadForm` still accepts files and its `OnFileFinished` path does not forward to secure scanning and validation. Review upload controls per instance; SecureUpload elsewhere is not a compensating control for this form.

## Valid finding: one distinguishable login failure remains

- **Severity:** Low or Medium according to exposure and rate limits
- **Confidence:** High
- **DFSEC:** DFSEC-004

Wrong-password failures return a generic message, while the locked or unknown-user branch returns different text or status. An attacker can still distinguish account state. Enumerate and equalise every failure exit rather than sampling the main credential branch.

## Valid finding: configurable path escapes its approved root

- **Severity:** According to reachable file operations
- **Confidence:** High when the configured value reaches the operation
- **DFSEC:** DFSEC-008

`UploadDirPath` or `DownloadDirPath` is intended to select a directory below an approved application root, but save or use logic accepts traversal, absolute, drive, or UNC paths without canonical containment. Administrator-only editing affects exploitability and severity; it does not replace the documented directory boundary.

Do not report an operator-selected unrestricted deployment directory unless such containment is actually required.

## Valid finding: unescaped dynamic SQL outlier

- **Severity:** According to source provenance and query capability
- **Confidence:** High only when influence and final SQL are proven
- **DFSEC:** DFSEC-014

Most filters use `SQLEscapedStr`, `SQLStrLike`, or parameters, but one dynamic statement inserts a web, settings, database, or integration value directly into a SQL value context. Assess that statement independently. Use parameters where supported or the approved helper exactly once where DataFlex filter construction requires it.

## Valid finding: stale global buffer bypasses active DDO context

- **Severity:** According to the affected action or disclosure
- **Confidence:** High when both record identities and the sensitive use are visible
- **DFSEC:** DFSEC-012

A web action is driven by a local DDO record but reads a security-relevant field directly from the global buffer. Navigation or an earlier operation can leave that global buffer on another record, and the value controls authorisation, ownership, output, save, or delete behaviour. Read the active value through the owning DDO, such as `Field_Current_Value`.

Do not report global-buffer syntax where the buffers cannot diverge at that point or where record identity has no security or integrity effect.

## Valid finding: pooled WebProperty accessed with Set/Get

- **Severity:** According to the affected decision or data
- **Confidence:** High when the cross-request flow is visible
- **DFSEC:** DFSEC-020

An enabled `{ WebProperty=True }` property stores user-, tenant-, record-, path-, or authorisation-specific state, but code writes it with `Set` or reads it with `Get`. The ordinary property value belongs to a pooled process rather than reliably to the active web client/session. Use `WebSet` and `WebGet` consistently and trace stale or cross-session values to the affected operation.

Do not report ordinary `Set`/`Get` for immutable process-global configuration or for a property that is not an enabled Web Property and cannot vary by request.

## Valid finding: sensitive response permits storage

- **Severity:** According to the sensitivity and reachability of the response
- **Confidence:** High when the authoritative response or deployment configuration is visible
- **DFSEC:** DFSEC-015

An authenticated API, WebApp response, sensitive `DfResource` download, or SSO login/logout/invalid-session redirect lacks `Cache-Control: no-store` and `Pragma: no-cache`, or retains only `no-cache`. Verify the final response and intermediary configuration; public static responses do not require this treatment merely because they lack the headers.

## Valid finding: cross-request state kept in ordinary property

- **Severity:** According to the affected decision or data
- **Confidence:** High when the producer, client round trip, consumer, and impact are visible
- **DFSEC:** DFSEC-020

A pooled WebApp stores user-, tenant-, record-, authorisation-, path-, or secret-related state in an ordinary process-local property or variable before a client round trip, then reads it later without a server-side Web Property and consistent `WebGet`/`WebSet` flow. Fix only the demonstrated cross-request lifecycle; request-local state, immutable process-global configuration, and state safely reloaded before use are not findings.

## Insufficient evidence: IIS headers absent from source

Do not state that CSP, HSTS, or cookie flags are missing merely because they are not in the repository when the
site or server configuration is unknown. Put them under manual deployment verification. When the repository
contains the application's `AppHtml\web.config` and a runtime check (or the site configuration) shows the
header missing, report it: DataFlex itself adds none of these headers.

## False positive: Cache-Control "no-cache,no-store" on WebApp responses

The DataFlex handler writes `Cache-Control: no-cache`; a `customHeaders` entry adds `no-store`, and IIS sends
both. The response is not stored. Do not report the remaining `no-cache` or require a URL Rewrite rule.

## Valid finding: DFSecurity demo assets served from AppHTML

- **Severity:** High
- **Confidence:** High when a DFSecurity marker and the files are visible
- **DFSEC:** DFSEC-021

The workspace uses `Security - Core`, and `AppHTML/QRCode/` ships the library's demo with an old `jquery-1.x.min.js`. No `AppHTML` or `AppSrc` file outside the demo folder references either. The library's QRCode support does not need them, so the old jQuery is publicly served for no purpose. Remove both from `AppHTML` and deployment packaging. Name CVEs only for the version read from the file banner.

If application code loads the jQuery file, classify as Manual review required and recommend an upgrade instead of deletion.

## Valid finding: console-callable delete without rights check

- **Severity:** According to the deleted data; High for business records
- **Confidence:** High when the handler and missing checks are visible
- **DFSEC:** DFSEC-022

A view hides its delete button with `pbVisible False` for non-administrators, but the button's `OnClick` deletes the record for a client-supplied ID with no `HasRights` check and no ownership check. Any user who can load the view calls the event from the browser console and deletes arbitrary records. Add an operation-level rights check and validate the ID against the user's scope inside the handler.

## False positive: guarded or UI-only published method

**Decision:** False positive

A `WebPublishProcedure` only toggles panel visibility, or it saves data but first calls `HasRights` for that operation, validates each parameter's type and range, and resolves the record ID through an active session-scoped filter. Console invocation gains nothing beyond the user's own rights. Do not report.
