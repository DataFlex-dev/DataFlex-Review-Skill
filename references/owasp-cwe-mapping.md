# OWASP and CWE mapping guide

Choose the most specific CWE supported by the evidence. OWASP categories are broader labels and should not replace the technical weakness.

| Topic | Common CWE | OWASP Top 10 area |
|---|---:|---|
| SQL injection | CWE-89 | A03 Injection |
| OS command injection | CWE-78 | A03 Injection |
| Cross-site scripting | CWE-79 | A03 Injection |
| Path traversal | CWE-22 | A01 Broken Access Control |
| Missing authorisation | CWE-862 | A01 Broken Access Control |
| IDOR / user-controlled key | CWE-639 | A01 Broken Access Control |
| CSRF | CWE-352 | A01 Broken Access Control |
| User enumeration | CWE-204 | A07 Identification and Authentication Failures |
| Weak password recovery | CWE-640 | A07 Identification and Authentication Failures |
| Session not invalidated | CWE-613 | A07 Identification and Authentication Failures |
| Hardcoded credential | CWE-798 | A02 Cryptographic Failures / A07 depending context |
| Cleartext secret storage | CWE-312 | A02 Cryptographic Failures |
| Sensitive error details | CWE-209 | A05 Security Misconfiguration |
| Missing security headers | CWE-693 or specific control | A05 Security Misconfiguration |
| Unrestricted upload | CWE-434 | A04 Insecure Design / A05 |
| SSRF | CWE-918 | A10 Server-Side Request Forgery |
| XXE | CWE-611 | A05 Security Misconfiguration |
| Unsafe deserialisation | CWE-502 | A08 Software and Data Integrity Failures |
| Vulnerable dependency | CWE-1104 | A06 Vulnerable and Outdated Components |
| Exposed unused demo/third-party files | CWE-1104 | A06 Vulnerable and Outdated Components |
| Improper input validation | CWE-20 | A03 Injection |

Do not force a CWE when the issue is a policy gap without a concrete weakness. Use `N/A` and explain when necessary.
