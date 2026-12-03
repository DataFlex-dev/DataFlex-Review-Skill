# DataFlex security rules

## Table of contents

- DFSEC-001 Secure file upload
- DFSEC-002 Trusted password-reset base URL
- DFSEC-003 Password policy and breach checking
- DFSEC-004 Uniform login failure behaviour
- DFSEC-005 Session inactivity timeout
- DFSEC-006 Clear SMTP credentials on server change
- DFSEC-007 Keep local paths server-side
- DFSEC-008 Validate user-controlled file paths
- DFSEC-009 Suppress technical error details
- DFSEC-010 Enforce view and operation authorisation
- DFSEC-011 Protect two-factor authentication flows
- DFSEC-012 Use the active local record buffer
- DFSEC-013 Maintain supported EASendMail
- DFSEC-014 Prevent SQL injection
- DFSEC-015 Configure defensive HTTP response headers
- DFSEC-016 Secure session cookies
- DFSEC-017 Prevent immediate password reuse
- DFSEC-018 Manage concurrent sessions
- DFSEC-019 Invalidate sessions after password change
- DFSEC-020 Preserve WebProperty state across process pooling
- DFSEC-021 Remove DFSecurity demo assets from AppHTML
- DFSEC-022 Validate rights and parameters in published web methods

These rules are review guidance, not automatic proof of vulnerability. Verify applicability and code evidence.

## DFSEC-001 Secure file upload

**Intent:** Prevent malicious, oversized, misleading, duplicate, or unsafe uploads from reaching application storage or disrupting the application process.

**Look for:** `cWebFileUploadButton`, `cWebFileUploadForm`, direct moves from temporary upload paths, extension-only checks, missing size limits, weak filenames, no antivirus workflow, or client-controlled destinations.

**Preferred control:** Use the SecureUpload library and secure upload controls. Verify antivirus scanning, controlled AV work and quarantine folders, file type and extension checks, size limits, filename limits, duplicate handling, and registered upload folders. Confirm `OnFileFinished` forwards to the secure implementation.

**Typical impact:** Malicious file storage, content-type confusion, malware delivery, denial of service, or unsafe server-side processing.

**Coverage requirement:** Inventory every upload control and handler independently. SecureUpload use in one flow does not make plain `cWebFileUploadButton` or `cWebFileUploadForm` instances elsewhere safe. Trace aliases, subclasses, and wrapper packages, and record each instance as secure, unsafe, or requiring runtime verification.

## DFSEC-002 Trusted password-reset base URL

**Intent:** Build password-reset links from trusted configuration, not request headers.

**Look for:** `HTTP_REFERER`, `HTTP_HOST`, forwarded host headers, or request-derived origins used in reset links.

**Preferred control:** Read the canonical base URL from protected application configuration, environment configuration, or a database setting controlled by administrators.

**Typical impact:** Host-header poisoning, reset-link leakage, phishing, or account takeover.

## DFSEC-003 Password policy and breach checking

**Intent:** Accept strong passphrases without unnecessary composition rules and reject known-compromised passwords.

**Preferred control:** Minimum 12 characters; maximum between 64 and 128; no mandatory capitals or special characters; check new passwords against a breach service through the approved password checker; optionally provide a strength meter.

**Look for:** Short maximum length, restrictive composition rules, silent truncation, plaintext handling, or missing compromised-password checks at password creation and reset entry points.

## DFSEC-004 Uniform login failure behaviour

**Intent:** Prevent account enumeration through messages and timing.

**Look for:** Different responses for unknown, locked, inactive, and wrong-password accounts; password hashing skipped when the account does not exist; different HTTP statuses or response shapes.

**Preferred control:** Return the same generic result and perform comparable password-hash work for all failure paths. Do not reveal whether an account exists or is locked.

**Coverage requirement:** Enumerate every failure exit in login and recovery code, including unknown user, wrong password, locked, disabled, expired, and provider failures. Compare displayed text, returned status or payload, and expensive password work across branches. One generic branch does not compensate for a distinguishable branch elsewhere.

## DFSEC-005 Session inactivity timeout

**Intent:** Limit the lifetime of unattended authenticated sessions.

**Preferred control:** Configurable inactivity timeout no longer than two hours; 30–60 minutes is generally preferable depending on risk.

**Look for:** Unlimited sessions, very long defaults, client-only timeout, or administrator configuration capable of exceeding the maximum without enforcement.

## DFSEC-006 Clear SMTP credentials on server change

**Intent:** Prevent credentials for one mail server from being sent to another server.

**Look for:** SMTP host changes that retain username or password, browser autofill on SMTP credentials, or automatic testing against a newly supplied server with old credentials.

**Preferred control:** Clear username and password immediately when the server changes. Disable automatic filling and require an explicit action before editing credentials.

## DFSEC-007 Keep local paths server-side

**Intent:** Avoid disclosing server filesystem structure to clients.

**Look for:** Physical paths in web properties, hidden controls, table columns, JSON responses, HTML, download links, or logs returned to users. `pbRender=False` is relevant because merely hiding a field may still send it to the client.

**Preferred control:** Store physical paths only in server-side properties or derive them from server-controlled identifiers.

## DFSEC-008 Validate user-controlled file paths

**Intent:** Prevent traversal and access outside intended directories.

**Look for:** User input included in paths, `../`, `..\`, absolute paths, drive letters, UNC paths, encoded traversal, or filename-to-path concatenation.

**Preferred control:** Use allow-listed characters and server-side identifiers, canonicalise, enforce an approved base directory, reject traversal, and verify the final canonical path remains within that directory.

**Coverage requirement:** Treat administrator-entered settings such as `UploadDirPath` and `DownloadDirPath` as path input too. Determine whether the setting is intended to name an unrestricted server directory or a location below an approved root. For root-relative settings, require canonical containment rather than checking only literal `../`; include backslash, absolute, drive, UNC, and encoded traversal forms. Do not report an unrestricted operator-only deployment path merely because it is configurable; establish the intended boundary and who can edit it.

## DFSEC-009 Suppress technical error details

**Intent:** Prevent disclosure of SQL, database, framework, stack, and filesystem details.

**Look for:** SQL messages sent to users, raw exceptions, test-mode IIS errors, stack traces, connection details, or `cSQLExecutor` without an `OnSQLError` handler.

**Preferred control:** Log detailed errors server-side and send a generic user-facing error. Configure IIS production error handling. Ensure logs do not contain secrets.

## DFSEC-010 Enforce view and operation authorisation

**Intent:** Ensure only approved user types and record owners can access views and sensitive operations.

**Look for:** Missing `OnAllowAccess`, UI-only restrictions, role checks without object or record ownership checks, direct endpoint calls, and inconsistent access rules.

**Preferred control:** Enforce authorisation server-side at every sensitive view and operation, using the application's approved rights model such as `HasRights`. Deny by default.

## DFSEC-011 Protect two-factor authentication flows

**Intent:** Prevent brute force and abuse of one-time codes.

**Preferred control:** Lock or delay after 3–10 failed codes, rate-limit code generation with a cooldown, and expire codes after a short period such as 20 minutes. Codes must be single-use and bound to the intended user and purpose.

**Look for:** Unlimited attempts or sends, long-lived or reusable codes, predictable codes, detailed failure messages, or bypass paths.

## DFSEC-012 Use the active local record buffer

**Intent:** Prevent authorisation and data-integrity errors caused by reading a stale or unrelated global buffer.

**Look for:** Direct global field access such as `Customer.Name` in data-maintenance and security-sensitive flows when the active record is managed by a Data Dictionary.

**Preferred control:** Read the current local Data Dictionary value, for example through `Field_Current_Value`, and verify record ownership before sensitive actions.

**Coverage requirement:** Enumerate direct global field reads in web methods, view actions, authorisation checks, and save/delete workflows. For each candidate, identify the DDO that owns the active record and whether the global and local buffers can diverge at that point. Do not approve all global-buffer use because other paths correctly use `Field_Current_Value`, and do not report it when record identity cannot affect security or integrity.

## DFSEC-013 Maintain supported EASendMail

**Intent:** Avoid unsupported or known-vulnerable mail components.

**Preferred control:** Use EASendMail major version 6 or newer and verify the exact installed version against current vendor security information. Do not assume the historical version recorded in the source document is still current.

**Look for:** Bundled old DLLs, unpinned deployment dependencies, or unknown runtime versions.

## DFSEC-014 Prevent SQL injection

**Intent:** Prevent untrusted data from changing SQL structure.

**Look for:** User- or database-controlled values concatenated into `psSQLFilter`, `SQLExecDirect`, dynamic order or column names, and queries assembled from strings. Trace web forms, URLs, headers, settings, database fields, APIs, and integration payloads to each interpolation; database origin alone is not proof of attacker control.

**Preferred control:** Use parameterised SQL whenever the API supports it. When a DataFlex filter must be built as a string and the value is not fully controlled by the programmer, apply `SQLEscapedStr` exactly once for that string value; it replaces a single quote with two single quotes. Do not call it again for the same value, and do not use it when setting `SQLStrLike`, because `SQLStrLike` performs the relevant escaping itself. Escaping values does not make dynamic identifiers safe; allow-list identifiers.

**Coverage requirement:** Inventory every dynamic SQL and `psSQLFilter` construction and inspect the final statement. Review each interpolated value independently for parameter binding, correctly placed `SQLEscapedStr`, `SQLStrLike`, or a strict identifier allow-list. Do not infer that safe helpers used in most queries protect an unescaped query elsewhere. Fix only when the source, sink, attacker or lower-trust influence, and missing control are established.

## DFSEC-015 Configure defensive HTTP response headers

**Intent:** Reduce browser attack surface: framing (clickjacking), MIME sniffing, referrer leakage, transport
downgrade, and storage of sensitive responses in browser and proxy caches.

**Framework default:** DataFlex Web applications do not add security headers. The Web project template's
`AppHtml\web.config` contains only `dataflexHttpModule` routes. WebApp JSON responses (`LoadWebApp`, `CallAction`)
carry `Cache-Control: no-cache` only. Every header below must come from the application's `web.config` or the
IIS site/server configuration.

**Review:** for the application and its IIS site:

- Framing: `Content-Security-Policy` with `frame-ancestors 'self'` (or `'none'`), or `X-Frame-Options: SAMEORIGIN`
  / `DENY` for older clients. Required on the page that hosts the Web UI (`Index.html` and every other
  `indexHtml` page), since that page receives the clicks.
- `X-Content-Type-Options: nosniff`.
- `Referrer-Policy: strict-origin-when-cross-origin` or stricter.
- HSTS on HTTPS-only deployments.
- A restrictive `Permissions-Policy`.

**Sensitive-response caching:** For authenticated or otherwise sensitive API and WebApp responses, require
`Cache-Control` containing `no-store`, plus `Pragma: no-cache`, so browsers and intermediary proxies do not retain
inventory, order, invoice, document, or similar data. Check WebServiceDispatcher endpoints, `DfResource`
downloads, `cWebHttpHandler` routes, SOAP `.wso` services and SSO redirects independently; one route being
correct says nothing about the others.

**IIS/deployment control:** Headers go in `<system.webServer><httpProtocol><customHeaders>` directly under
`<configuration>` in `AppHtml\web.config` (applies to the whole application, including `.wso` and
`dataflexHttpModule` routes), or in the site configuration.

```xml
<system.webServer>
  <httpProtocol>
    <customHeaders>
      <remove name="Cache-Control" />
      <remove name="Pragma" />
      <add name="Cache-Control" value="no-store" />
      <add name="Pragma" value="no-cache" />
      <add name="X-Content-Type-Options" value="nosniff" />
      <add name="Content-Security-Policy" value="frame-ancestors 'self'" />
      <add name="Referrer-Policy" value="strict-origin-when-cross-origin" />
    </customHeaders>
  </httpProtocol>
</system.webServer>
```

`<remove>` only removes entries inherited from parent configuration. It does not remove a header that the
DataFlex handler writes itself. WebApp responses then carry `Cache-Control: no-cache,no-store`; this is effective
and is not a finding. A single clean value needs an IIS URL Rewrite outbound rule; do not require it.

**Evidence gate:**

- Confirmed missing: the authoritative `web.config` is in the repository and has no `customHeaders` for the
  header, **and** the site/server configuration is known not to add it (or a runtime check shows it missing).
- Runtime check, when a running instance is in scope: read the final headers with
  `curl.exe -s -D - -o NUL <url>` for `Index.html`, `WebServiceDispatcher.wso/LoadWebApp/JSON` (POST), one real
  `DfResource` download, every `.wso` service and every custom handler route. The runtime result is the evidence;
  configuration only explains it.
- Header absent from the repository and no authoritative deployment configuration or runtime check: manual
  review, not a finding.
- `DfResource` error responses (404) were observed with `Cache-Control: private` even with the block above;
  check a real download before concluding that `DfResource` is covered.

**Severity:** Missing framing protection on a page with state-changing actions: Medium (Low when every action
needs typed input that cannot be clickjacked). Sensitive responses without `no-store`: Low to Medium by data
sensitivity and whether shared machines or proxies are in the deployment. Missing `nosniff`, `Referrer-Policy`,
`Permissions-Policy`: Low/Informational. CWE-1021 (framing), CWE-525 (cacheable sensitive data), CWE-693
(protection mechanism failure).

**Redirect control:** Inspect SSO login, logout, and invalid-session redirect paths, including
`Libraries/SSO Lib/AppSrc/SSO/CallbackHandler.wo` when present. Require `no-store` in `Cache-Control` together
with `Pragma: no-cache` on sensitive redirects. Treat public static responses separately from authenticated or
sensitive responses.

**CSP caution:** Do not blindly copy a policy. `frame-ancestors` alone does not affect scripts and is safe to add.
A full policy (`script-src`, `style-src`) must be built for the deployed DataFlex version and application
resources and checked in a browser. Avoid `unsafe-eval` when the framework version no longer requires it. Treat
`unsafe-inline` as a compatibility exception, not a harmless default.

**HSTS caution:** Enable only on HTTPS-only deployments and confirm subdomain scope before using
`includeSubDomains`.

## DFSEC-016 Secure session cookies

**Intent:** Protect session cookies from script access and insecure transport and reduce cross-site request exposure.

**Preferred control:** Set HttpOnly and Secure; use an appropriate SameSite policy, at least Lax unless the application requires a stricter or explicitly cross-site flow. For modern DataFlex, verify session-manager properties such as `pbSessionCookieHttpOnly` and `pbSessionCookieSecure`. For older ASP applications, verify equivalent IIS outbound rules.

**Look for:** Cookies without flags, duplicate or malformed rewritten attributes, Secure disabled on HTTPS, or cross-site flows that require explicit CSRF analysis.

## DFSEC-017 Prevent immediate password reuse

**Intent:** Ensure a password-change operation does not accept the current password as the new password.

**Preferred control:** Compare through the password-verification mechanism, not plaintext. Consider password-history requirements only when business policy requires them and storage is implemented safely.

## DFSEC-018 Manage concurrent sessions

**Intent:** Give users and administrators control over active sessions and reduce persistence after credential theft.

**Preferred control:** Apply a risk-based concurrent-session limit, expose active-session information, and allow revocation. A new login may invalidate older sessions where appropriate, but do not apply that behaviour blindly to applications that intentionally support multiple devices.

**Look for:** No session inventory, no server-side revocation, unlimited sessions, or session identifiers that cannot be invalidated independently.

## DFSEC-019 Invalidate sessions after password change

**Intent:** Remove access from stolen or previously authorised sessions after credential change.

**Preferred control:** Invalidate other active sessions immediately, revoke or regenerate tokens, rotate the current session identifier, and require re-authentication for sensitive operations. Define whether the current session remains active according to product policy.

**Look for:** Password update without session-version change, token revocation, server-side session deletion, or re-authentication.

## DFSEC-020 Preserve WebProperty state across process pooling

**Intent:** Prevent stale or cross-session state when a pooled DataFlex WebApp process handles requests for different users or when later requests run in another process.

**Look for:** Treat a WebApp as pooled by default: a later client request or event can execute in another server process. Inventory every property, local variable, and object state written in one request/event and read after a client round trip. Flag enabled `{ WebProperty=True }` (or another enabled `WebProperty` mode) accessed with `Get` or `Set`, ordinary process-local properties used as cross-request state, mixed `Set`/`Get` and `WebSet`/`WebGet` access to the same property, and security decisions that assume one process remains bound to one session.

**Preferred control:** Store request-, user-, tenant-, authorisation-, record-, path-, and secret-related state in an appropriate server-side Web Property and use `WebSet` and `WebGet` consistently. Initialise request-local state on every request. Keep deliberately process-global immutable configuration separate and document any intentional ordinary-property use.

**Evidence gate:** Trace the producer event, client round trip, consumer event, property declaration/owner, and value provenance. Confirm that the value can differ by request or user and that stale, missing, or another session's value reaches disclosure, authorisation, file, SQL, or other sensitive behaviour. A suspicious accessor or ordinary property alone is not proof; if the lifecycle or impact cannot be established, require manual review. In fix mode, change only a demonstrated defect.

**Typical impact:** Cross-user or cross-tenant data disclosure, incorrect authorisation, actions against the wrong record, unsafe path or query selection, or intermittent security failures that depend on process assignment.

## DFSEC-021 Remove DFSecurity demo assets from AppHTML

**Intent:** Keep the DFSecurity library's QRCode demo folder and its outdated jQuery out of the publicly served web root.

**Applicability:** Only when the DFSecurity library is in use. Markers, any one suffices: a library named `Security - Core`, `Security - CNG`, or `Security - Libsodium`; a matching library entry in the `.sws` or workspace configuration; a `Use` of one of its packages; or the library folder name. No marker: mark the rule Not applicable.

**Look for:** A `QRCode` folder at any depth under `AppHTML`, and `jquery*.js` or `jquery*.min.js` anywhere under `AppHTML`. Record each path and the jQuery version from the file banner.

**Preferred control:** Remove the QRCode demo folder and the jQuery files from `AppHTML` and from deployment packaging. The library's QRCode support does not use them; they exist only for the demo.

**Evidence gate:** Before reporting, grep `AppHTML` (`.html`, `.js`, `.css`) and `AppSrc` (`.wo`, `.src`, `.pkg`) for references to these files, ignoring references from inside the `QRCode` demo folder itself. Application code loads them: classify as Manual review required and recommend upgrading jQuery, not deleting it. Name CVEs only after the recorded version is checked against advisories; never invent a version. jQuery outside this DFSecurity demo context falls under the general vulnerable-dependency rule, not DFSEC-021.

**Severity:** High by default: a very old, publicly served jQuery with known XSS-class advisories. CWE-1104.

**Typical impact:** Client-side script injection through known jQuery flaws, and an enlarged public attack surface from unused files.

## DFSEC-022 Validate rights and parameters in published web methods

**Intent:** Ensure every server method the browser can invoke checks rights and validates its parameters, because anyone can call it from the browser console with arbitrary arguments.

**Look for:** Inventory:

- every `WebPublishProcedure` / `WebPublishFunction` declaration and its implementation;
- every project override of a client-invokable framework event, such as `OnClick`, `OnChange`, list/grid row events, and `OnFileFinished`;
- `serverAction(...)` call sites in custom `.js` under `AppHTML`;
- `WebGet` reads of client-synchronised web properties; these values are client input too.

Treat every such handler in a view the user can load as directly callable, framework event or custom method alike. `pbEnabled`, `pbVisible`, `pbRender`, hidden controls, and menu state are not controls.

**Preferred control:** Per handler, server-side:

- a rights check for the specific operation, via `HasRights` or the application's rights model. View-level `OnAllowAccess` suffices only when every user allowed into the view may perform that operation;
- validation of every parameter: type, length, range, or allow-list;
- an ownership or tenant check on client-supplied record IDs, keys, or serialised data (IDOR). Active DataFlex record filters may satisfy this; see `dataflex-safe-patterns.md` §3.

**Coverage requirement:** Assess each handler independently. A guarded majority does not clear an unguarded outlier.

**Evidence gate:** Report only when the handler performs a sensitive action (save, delete, disclosure, file, SQL, privilege, or state change) and the rights check or validation is missing or bypassable. Handlers that only adjust the UI are not findings. A central gate that every published call verifiably passes through satisfies this rule.

**Severity:** According to the reachable action. CWE by missing control: rights check CWE-862, ownership check CWE-639, parameter validation CWE-20; several missing: use the one that enables the reachable action.

**Typical impact:** Privilege escalation, unauthorised save or delete, cross-user or cross-tenant data access, and injection through unvalidated parameters.
