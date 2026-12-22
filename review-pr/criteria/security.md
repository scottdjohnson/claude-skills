# Security

Can this change be abused?

- Injection: SQL, command, template, XSS.
- Authentication and authorization gaps; spoofing and identity confusion.
- Secrets or sensitive data in code, logs, errors or responses.
- SSRF, path traversal, unsafe deserialization.
- Missing input validation at trust boundaries.
- New dependencies: known vulnerabilities, unpinned or untrusted sources.
- Permissions, CORS, and defaults that are wider than needed.
