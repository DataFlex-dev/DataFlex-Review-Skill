# DataFlex full-review checklist

Use this checklist for comprehensive repository reviews. Mark items as reviewed, not applicable, or requiring runtime verification.

## Application and trust boundaries

- Identify WebApp, Windows, service, API, batch, and integration components.
- Identify externally reachable views, endpoints, uploads, downloads, and callbacks.
- Identify user roles, tenant boundaries, administrator functions, and service accounts.
- Identify where browser data becomes server-side state.

## Authentication and account recovery

- Equalise login responses for invalid, locked, and wrong-password cases.
- Enumerate all login failure exits and compare message text, status/payload, and password-work timing for unknown, wrong-password, locked, disabled, and expired cases.
- Review password length, breached-password checks, and password reuse.
- Review reset-password host/referrer construction and token handling.
- Review 2FA retry limits, cooldown, expiry, and replay resistance.
- Review session invalidation after password changes and new logins.

## Authorisation and data access

- Review `OnAllowAccess`, `HasRights`, role checks, per-record ownership checks, and active global/SQL record filters.
- Verify server-side checks; client visibility or disabled controls are not authorisation, but active DataFlex record filters may be.
- For find, reread, save, and delete paths, determine whether canonical session/record filters remain active before demanding a duplicate handler check.
- Inventory security-relevant global field reads; for each, determine whether the active local DDO buffer can hold another record and whether that mismatch changes authorisation or data integrity.
- Review multi-tenant queries and object identifiers for IDOR-style access.
- Inventory every `WebPublishProcedure`/`WebPublishFunction`, overridden client-invokable event (`OnClick`, `OnChange`, ...), and custom `serverAction(...)` call. Treat each as callable from the browser console regardless of `pbEnabled`/`pbVisible`/`pbRender`; verify its operation-level rights check and server-side validation of every parameter (DFSEC-022).

## Input and output

- Trace web forms, URLs, headers, files, database values, and integration payloads.
- For database/API values, identify the writer, privilege, validation, and trust boundary before calling them attacker-controlled.
- Inventory every dynamic SQL statement and `psSQLFilter`; inspect each web, settings, database, API, and integration value independently for parameter binding, exactly-once `SQLEscapedStr` in value contexts, `SQLStrLike` without an extra escape call, or a strict identifier allow-list. Establish database-value provenance before calling it attacker-controlled.
- Inventory configurable file and directory settings, including `UploadDirPath` and `DownloadDirPath`; establish the intended base-directory boundary, editor privileges, canonicalisation, and containment enforcement.
- Review HTML/JavaScript output and unsafe rendering or script construction.
- Review command execution, process invocation, and external tools.
- Review URL fetching and server-side outbound requests for SSRF.

## Uploads and files

- Inventory every upload control, subclass, wrapper, and `OnFileFinished` handler. A SecureUpload flow does not clear a remaining plain `cWebFileUploadButton` or `cWebFileUploadForm`.
- Verify extension/type, size, filename, duplicate, and destination checks.
- Verify uploaded files are not directly executable or served with unsafe content types.
- Verify AVWork and quarantine configuration without assuming deployment state.

## Sessions, cookies, and headers

- Review timeout and configurable upper limit.
- Review `HttpOnly`, `Secure`, and `SameSite` behaviour.
- Review framing protection (`frame-ancestors` or `X-Frame-Options`) on every `indexHtml` page, plus HSTS,
  X-Content-Type-Options, Referrer-Policy, and Permissions-Policy. DataFlex adds none of these; they must be in
  `AppHtml\web.config` or the IIS site configuration (DFSEC-015).
- When a running instance is in scope, read the final headers with `curl.exe -s -D - -o NUL` for `Index.html`,
  `LoadWebApp`, a real `DfResource` download, each `.wso` service and each handler route.
- For authenticated or sensitive API/WebApp responses and downloads, require `Cache-Control: no-store` and `Pragma: no-cache`; inspect `WebServiceDispatcher.wso`, `DfResource`, equivalent routes, and SSO login/logout/invalid-session redirects including `Libraries/SSO Lib/AppSrc/SSO/CallbackHandler.wo`. `no-cache` alone is insufficient; `no-cache,no-store` (handler value plus configured value) is sufficient.
- Treat deployment-only controls as manual verification when not present in source; do not infer missing headers solely from their absence in application code.

## WebApp process pooling

- Treat a WebApp as pooled by default: a later client request or event may run in another server process.
- Inventory every property, local variable, and object state written before a client round trip and read afterward, plus every enabled `{ WebProperty=... }` declaration and all `Set`/`Get`/`WebSet`/`WebGet` accesses.
- Require server-side Web Properties with consistent `WebSet`/`WebGet` for request- or user-varying state; ordinary properties are not reliable cross-request storage.
- Trace the producer, client round trip, consumer, user/request variance, and stale/missing/cross-session value into authorisation, tenant/record selection, output, paths, SQL, and secrets before assigning security impact.
- Exclude request-local state, documented immutable process-global configuration, and ordinary properties whose values cannot vary by user or request or are reloaded safely before use.
## Secrets and database access

- Apply safe-pattern exclusions for `DFConnID`, `psEncryptPassword`, and Studio-generated `LoginEncryptionKey.inc`.
- Verify whether applications share encrypted connection data before recommending key rotation, externalisation, or different per-application keys.
- Treat compilation of the DataFlex database-login key into the executable as normal unless separate exposure or misuse is evidenced.
- Distinguish database-login encryption, server-side application-settings encryption, custom JWT/API/OAuth secrets, and end-user password handling.
- For embedded application-settings encryption passwords, map who can access source/build artifacts, executables, ciphertext, decryption operations, and plaintext. Do not report recoverability from the executable alone when all remain inside one trusted administrative boundary.
- Treat split or concatenated literals as obfuscation: neither a finding by itself nor mitigation for a proven exposure path.
- Look for actual plaintext secrets, decrypted-value logging, browser disclosure, ineffective source/build/ACL boundaries, attacker-controlled configuration, and lower-trust access to both embedded key material and encrypted settings.
- Review least-privilege database accounts and separation across environments.

## Errors and logging

- Ensure technical SQL and framework errors stay server-side.
- Ensure logs do not contain passwords, session IDs, tokens, personal data, or decrypted database credentials.
- Check that security events are useful without exposing secrets.

## Email and integrations

- Clear SMTP credentials when server identity changes.
- Review autocomplete and credential handling in administrative views.
- Review TLS validation and authentication for outbound integrations.
- Check EASendMail version only when the component is used; do not invent a safe version.

## Dependencies and deployment

- Review third-party libraries, package manifests, binaries, and known scanner results.
- Do not invent fixed versions.
- When the DFSecurity library is detected (`Security - Core`/`CNG`/`Libsodium`), check `AppHTML` for a `QRCode` demo folder and `jquery*.js` files (DFSEC-021).
- Review IIS/web.config, Docker, CI/CD, service permissions, and environment separation when present.

## Report consistency

- Capture one local timestamp after decisions are final.
- Create new technical and management filenames with the same `YYYYMMDD_HHMMSS`; never overwrite an older report.
- Derive both reports from one candidate ledger.
- Count only open confirmed findings.
- Reconcile finding status, totals, DFSEC coverage, priorities, resolved items, and false-positive decisions across both reports.
