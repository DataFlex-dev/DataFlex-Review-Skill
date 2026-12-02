# False-positive guidance

Apply these gates before reporting a candidate finding.

## Evidence gates

1. **Name is not evidence.** Do not infer a secret, password, token, or dangerous operation from an identifier alone.
2. **Framework use is not custom misuse.** Confirm whether the code is standard DataFlex behaviour, generated code, or a project-specific override.
3. **Source-to-sink path is required.** Identify where attacker-controlled or sensitive data originates and where it reaches a security-sensitive operation.
4. **Provenance is required.** A database or API value is not attacker-controlled merely because it is dynamic. Establish the writer, privilege, validation, and trust boundary.
5. **Control awareness is required.** Check sanitisation, access control, output encoding, framework escaping, active DataFlex record filters, deployment boundaries, and configuration.
6. **Reachability matters.** Test-only, dead, disabled, migration-only, or unreachable code should not be rated as production-exploitable without evidence.
7. **Deployment assumptions must be labelled.** IIS headers, file ACLs, TLS, AV configuration, network restrictions, and secret-store permissions may not be visible in source.
8. **Best practice is not automatically a vulnerability.** Report material risk, not stylistic preference or a duplicate control with no demonstrated bypass.
9. **Coverage is per instance and branch.** A safe upload control, escaped query, generic login branch, local-buffer read, or correct WebProperty access does not clear other instances. Build a candidate inventory and explain every exception.

## Common false positives

- `DFConnID` treated as a credential.
- `psEncryptPassword` treated as end-user password storage.
- Studio-generated `LoginEncryptionKey.inc` or its compiled key treated as a custom hardcoded secret when it is used only for DataFlex database-login encryption.
- Different per-application login keys recommended without checking shared encrypted connection data and the test/production update process.
- Shared connection files treated as secret exposure without inspecting content and repository/build access boundaries.
- A server-side application-settings encryption password treated as exposed solely because it is embedded in source or reconstructable from an executable, when key, ciphertext, decryption, and plaintext access remain inside one trusted administrative boundary.
- Split or concatenated encryption-password literals treated either as a vulnerability by themselves or as proof that an otherwise evidenced exposure is fixed.
- Static SQL treated as SQL injection.
- `SQLStrLike` flagged for missing a second escaping call or a value incorrectly required to receive `SQLEscapedStr` as well.
- A canonical authenticated key in an active global/SQL record filter flagged as injection or missing authorisation without showing attacker control or a filter bypass.
- A server-side record filter ignored because the handler itself does not repeat the same ownership comparison.
- Database or API values treated as attacker-controlled without tracing their write path.
- A repository-documented localhost redirect or local service boundary treated as open redirect, SSRF, or internet exposure without a controllable path across the boundary.
- Hidden controls treated as secret disclosure without determining whether the value reaches the client; note that `pbRender=False` is materially different from merely hiding a rendered field.
- Global-buffer access reported without an authorisation-relevant record mismatch.
- A generic error logger reported for exposing technical details when details stay server-side.
- Framework session objects reported solely because default properties are unknown.
- Ordinary `Set` or `Get` use treated as a process-pooling vulnerability when the property is not an enabled Web Property, is request-local, is reloaded safely before use, or is deliberately immutable/process-global and cannot vary by user or request.
- Missing `Cache-Control`/`Pragma` in source treated as proof of missing IIS/deployment headers when authoritative deployment configuration was unavailable.
- Public static responses treated as sensitive authenticated responses solely because they lack cache headers.
- Example, test, archived, generated, or compiler-output code reported as independently deployed production code.

## Confidence labels

- **High:** direct evidence and clear exploitable path.
- **Medium:** strong evidence with one deployment or runtime assumption.
- **Low:** plausible concern requiring verification; normally place under manual verification rather than confirmed findings.

Low-confidence candidates belong in manual verification, not in confirmed severity totals or management risk counts.

## Reassessment response

For a challenged finding, return:

- Decision: Confirmed / Likely valid / Insufficient evidence / False positive
- Evidence reviewed
- DataFlex framework context
- Why the original rule does or does not apply
- Any residual hardening recommendation, clearly labelled as non-finding
