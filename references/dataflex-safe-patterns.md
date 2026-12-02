# DataFlex recognised safe patterns

Use this file as a mandatory false-positive filter. A recognised pattern is not automatically secure in every context, but its presence alone is not evidence of a vulnerability.

## Contents

1. Database connection configuration
2. Data dictionaries and buffers
3. SQL helpers and record filters
4. Session and web framework objects
5. Data provenance and deployment boundaries
6. Shared packages and generated code
7. Escalation conditions

## 1. Database connection configuration

### DFConnID

`DFConnID` may identify a DataFlex database connection and may be stored in a shared package or file that is reused by several applications in the same project or workspace.

Do not report:

- the existence of a `DFConnID`;
- reuse of the same identifier across applications;
- storage of the identifier in a shared connection file;
- a connection package being present in source control;
- an identifier that is not itself a password, token, or connection string.

Report only when evidence shows a separate security issue, for example:

- the file contains a plaintext database password or other secret;
- an untrusted user can modify the connection target or identifier and redirect the application;
- the identifier exposes a sensitive connection string that includes credentials;
- permissions on a deployed configuration file allow unauthorised modification;
- the value is exposed to a browser or external caller when it need not be.

### psEncryptPassword

`psEncryptPassword` is used by DataFlex connection handling to encrypt and decrypt the database password needed by the application to access the database. It can be reused by multiple applications within the same project.

Do not report:

- use of `psEncryptPassword` for the database-connection password;
- the property name appearing in connection packages;
- normal application startup access to the decrypted database password;
- reuse of the same DataFlex connection configuration within a trusted project boundary.

Do not confuse this property with storage or hashing of end-user passwords.

Report only when evidence shows misuse or exposure, such as:

- plaintext database credentials committed to source;
- decrypted credentials written to logs, errors, telemetry, files, command lines, or client responses;
- untrusted users can invoke decryption or retrieve the plaintext;
- the property is repurposed for end-user password storage;
- weak access controls allow unauthorised changes to the encrypted value or related key material.

### LoginEncryptionKey.inc

DataFlex Studio may generate `LoginEncryptionKey.inc` with the key assigned to `psEncryptPassword`. The key enables the compiled application to decrypt the encrypted database-login password at runtime.

Do not report:

- the generated include or embedded key material solely because it is committed to an authorised internal source repository;
- the key being compiled into an executable;
- the same key being shared by applications that consume or update the same encrypted database-login configuration;
- a stable key being retained across builds so authorised maintainers can update shared test or production connection credentials.

Do not recommend deleting the include, moving each application to a different key, or rotating it as an isolated code fix. First establish which applications and maintenance tools read or rewrite the same encrypted login data. Compatible key material is an operational requirement; a mismatch can make encrypted database credentials unreadable and can leave only the application or maintainer with the compatible build able to update an environment.

This exclusion applies only to the DataFlex database-login encryption mechanism. It does not cover custom JWT signing keys, OAuth secrets, API credentials, end-user password encryption keys, or unrelated application secrets.

Escalate only the evidenced misuse or exposure, for example:

- the key is delivered to a browser, response, log, or unauthorised party;
- repository or build-artifact access is broader than the documented trusted boundary and the paired encrypted database credential is practically recoverable;
- an untrusted actor can change the key or encrypted login configuration;
- the value is reused as an unrelated application credential;
- plaintext database credentials are present.

### Application settings encryption passwords

A custom encryption password embedded in a server application may protect settings such as integration credentials from casual disclosure in a settings table. Its presence in source or recoverability from a compiled executable is not, by itself, a reportable vulnerability when source/build artifacts, encrypted settings, and decryption operations remain inside the same trusted administrative boundary.

Classify this pattern as a false positive when evidence shows all relevant conditions:

- the password is used only for server-side settings encryption, not password hashing, authentication, token signing, or another trust-establishing purpose;
- lower-trust users cannot retrieve the encrypted settings, invoke decryption, or receive plaintext;
- source, build artifacts, executable files, settings storage, and their permissions remain inside the documented trusted boundary; and
- no log, response, URL, client property, export, or broadly accessible file exposes the key, ciphertext, or plaintext.

Escalate only the concrete boundary failure or misuse, for example when a lower-trust actor can obtain both the embedded key material and encrypted secrets, call a decryption path, receive decrypted settings, alter security-sensitive ciphertext, or when reversible encryption is used instead of hashing end-user passwords.

Splitting a literal and concatenating its fragments can reduce casual string discovery, but it is obfuscation rather than a separate security boundary. Do not create a finding solely because the fragments can be reconstructed from an executable, and do not treat fragmentation as mitigation for an evidenced exposure path.

## 2. Data dictionaries and buffers

Data dictionaries and `Field_Current_Value` are normal DataFlex mechanisms. Prefer the active local Data Dictionary buffer when access-control decisions depend on the current record.

Do not report every direct field reference as a vulnerability. Report global-buffer use only when evidence shows it can select the wrong record and cause unauthorised access or action.

## 3. SQL helpers and record filters

`SQLStrLike` may perform its own escaping. Do not demand an additional `SQLEscapedStr` call without checking framework behaviour and call context; double escaping can be incorrect.

`SQLEscapedStr` is a DataFlex mitigation used by the internal recommendations. Do not claim it provides universal parameterisation. Assess the final SQL construction and whether user-controlled input can alter query structure.

Do not report static SQL strings or developer-controlled filters as injection merely because they are assembled as strings.

Active DataFlex global and SQL record filters can be server-side authorisation controls. When a canonical office, tenant, client, or user key comes from the authenticated session or a trusted record, evaluate whether the filter remains active for the actual find, reread, save, and delete operation. Do not dismiss it as a UI-only restriction or demand a duplicate ownership comparison without showing a bypass, stale context, attacker-controlled key, disabled filter, or unfiltered buffer.

## 4. Session and web framework objects

Standard `cWebSessionManager`, `cWebSessionManagerStandard`, `cSQLExecutor`, and related framework objects are not findings by themselves.

Check custom overrides and property values. Report only concrete unsafe behaviour, such as missing access checks, sensitive details returned to the client, insecure cookie configuration in the deployed context, or session invalidation failures.

A central rights and validation gate that every published web method and client-invokable event verifiably passes through satisfies DFSEC-022; do not demand a duplicate check in each handler.

## 5. Data provenance and deployment boundaries

Database, API, Windows-application, and integration values are not automatically attacker-controlled. Before confirming injection or stored XSS, trace who can create or change each value, at what privilege level, through which validation, and whether the value reaches the sink unchanged. If that path is unavailable, classify it as manual review rather than a confirmed finding.

Repository-documented local redirects, customer-local services, trusted network routes, and application boundaries are review evidence, not automatic vulnerabilities. Reassess the assumption and report only when an untrusted actor can control the target, cross the boundary, or bypass object/tenant authorisation. State when the deployed boundary itself needs manual validation.

## 6. Shared packages and generated code

Shared AppSrc packages, libraries, workspace configuration, and generated framework code are normal. Reuse is not a security weakness by itself.

Distinguish:

- reusable internal configuration from externally exposed secrets;
- generated framework code from custom overrides;
- a connection identifier from a credential;
- DataFlex database-login encryption from end-user password storage;
- a generated login encryption key from an unrelated application signing or encryption key.

Avoid recommending removal of required framework files merely to silence a scanner.

The DFSecurity library and its QRCode support inside the library folder are not findings. Only `QRCode` demo folders and jQuery copies under `AppHTML` fall under DFSEC-021.

## 7. Escalation conditions

A safe-pattern exclusion does not suppress a finding when evidence shows:

- plaintext or recoverable secrets exposed beyond the documented trusted runtime and source/build boundary;
- client-side disclosure;
- insecure file or directory permissions;
- attacker-controlled configuration;
- logging of decrypted values;
- cross-tenant or cross-user access;
- use outside the documented DataFlex purpose;
- a vulnerable custom override.

When escalating, describe the misuse—not the framework feature—as the vulnerability.
