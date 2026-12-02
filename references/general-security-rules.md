# General security rules outside DFSEC

Use these only when repository evidence supports a material issue not already covered by a DFSEC rule.

## GSEC-001 Command execution

Report attacker-controlled data reaching shell commands, process arguments, scripts, or executable paths without strict allow-listing and safe argument handling. Map to CWE-78 or CWE-88 as appropriate.

## GSEC-002 Server-side request forgery

Report attacker-controlled URLs, hosts, schemes, redirects, or network destinations used by the server without destination restrictions. Consider loopback, metadata services, private networks, DNS rebinding, and redirect handling. Map to CWE-918.

## GSEC-003 Cross-site scripting

Report untrusted data rendered into HTML, attributes, URLs, JavaScript, or CSS without context-appropriate encoding or safe framework rendering. Map to CWE-79.

## GSEC-004 Cross-site request forgery

Report state-changing browser requests that rely on cookies and lack an effective anti-CSRF design, unless SameSite and request design demonstrably prevent the attack. Map to CWE-352.

## GSEC-005 Broken object-level authorisation

Report user-controlled identifiers that select records or files without server-side ownership, tenant, or role validation. Map to CWE-639 or CWE-862.

## GSEC-006 Unsafe deserialisation or parser configuration

Report untrusted structured data processed by an unsafe deserialiser or parser configuration that enables object construction, external entities, or code execution. Map to CWE-502 or CWE-611.

## GSEC-007 Cryptographic misuse

Report hardcoded keys when they establish authentication or signing trust, cross a documented source/build or runtime boundary, or combine with reachable ciphertext/decryption into plausible exposure. Also report predictable security tokens, obsolete password hashing, disabled certificate validation, insecure random generators for security decisions, or encryption without integrity where exploitation is plausible. A server-side settings-encryption password recoverable only inside the same trusted administrative boundary is not a finding by itself. Use the most specific CWE.

## GSEC-008 Sensitive-data exposure

Report sensitive values exposed to browsers, logs, URLs, errors, telemetry, broadly accessible source/build artifacts, or unauthorised users. Do not report DataFlex connection identifiers, encrypted database-password configuration, or server-side settings-encryption passwords without evidence that the relevant key, ciphertext, decryption path, or plaintext crosses its intended access boundary.

## GSEC-009 Race condition or workflow bypass

Report check-then-act gaps or replayable workflows that allow duplicate use, privilege changes, balance manipulation, or bypass of intended state transitions. Map to CWE-362, CWE-367, or business-logic categories.

## GSEC-010 Insecure dependency or binary

Report only when a known vulnerable component and affected version are evidenced by manifests, scanner output, or advisory data. Do not guess CVEs or fixed versions.
