# 05 — Security Baseline

Generated code that works is frequently insecure. Controlled benchmarks (*Asleep at the Keyboard?*, Veracode GenAI reports 2025–2026) and studies of AI snippets in real GitHub projects find common weaknesses (injection, weak crypto, missing validation, hard-coded secrets) — and newer or larger models are not automatically safer. Security must be an explicit decision every time, not an accident of the prompt.

Use the **CWE** vocabulary (https://cwe.mitre.org/) and **OWASP Top 10 / ASVS** as reference when describing issues.

---

## 1. Non-negotiables

| Area | Rule | Common CWE |
|---|---|---|
| **Injection** | Parameterised queries / ORM bindings only. Never build SQL, NoSQL queries, shell commands, LDAP, XPath or template strings from untrusted input. Use argument arrays for subprocesses, never `shell=True` with input. | CWE-89, 78, 77, 943 |
| **XSS / output encoding** | Rely on the framework's auto-escaping. Avoid `dangerouslySetInnerHTML`, `v-html`, `innerHTML`, `|safe`, `{!! !!}`, `Html.Raw` with untrusted data; if unavoidable, sanitise with a vetted library. | CWE-79 |
| **Input validation** | Validate type, length, range, format and allowed values at every trust boundary (HTTP, queue, file, CLI, webhook). Use allow-lists. Reject, don't "fix", invalid input. | CWE-20 |
| **Authentication** | Use the framework's / a vetted library's auth. Hash passwords with Argon2id, bcrypt or scrypt. Rate-limit login, OTP and reset flows. Secure, HttpOnly, SameSite cookies. | CWE-287, 307, 916 |
| **Authorization** | Check permission for **this user, this action, this resource** server-side on every request. Never trust IDs, roles or prices from the client. Prevent IDOR by scoping queries to the owner/tenant. | CWE-862, 863, 639 |
| **Secrets** | Never in source, tests, logs, error messages, client bundles or commits. Load from env/secret manager. Provide `.env.example` with placeholders. | CWE-798, 532, 200 |
| **Cryptography** | Use the platform's vetted libs. No MD5/SHA-1 for security, no ECB, no custom crypto, no static IVs. Use CSPRNG (`secrets`, `crypto.randomBytes`/`randomUUID`, `SecureRandom`, `OsRng`) for tokens. | CWE-327, 330, 338 |
| **Deserialization** | Never `pickle`/`yaml.load`/Java native serialization/`BinaryFormatter`/`unserialize` on untrusted data. Use safe loaders and schemas. | CWE-502 |
| **Files & paths** | Normalise and confine paths to an allowed root; never join raw user input into paths. Validate upload type by content, limit size, store outside web root, randomise names. | CWE-22, 434 |
| **SSRF** | When fetching user-supplied URLs, allow-list hosts/schemes, block internal IP ranges and metadata endpoints, disable redirects or re-validate them. | CWE-918 |
| **CSRF** | Use framework CSRF protection for cookie-based sessions on state-changing requests. | CWE-352 |
| **CORS** | Never `*` with credentials. Allow-list origins. | CWE-942 |
| **Errors** | Generic messages to clients; detailed logs server-side without secrets/PII. No stack traces in production responses. | CWE-209 |
| **Resource limits** | Limit request body size, pagination size, upload size, regex complexity (ReDoS), recursion depth, and timeouts on outbound calls. | CWE-400, 1333 |
| **Dependencies** | Prefer maintained packages; verify names (typosquatting/hallucinated packages); run the ecosystem's audit tool; don't pin to vulnerable versions. | CWE-1104, 1357 |
| **Memory safety** (C/C++/unsafe Rust) | Bounds checks, no unchecked `strcpy`/`sprintf`/`gets`, RAII/smart pointers, check integer overflow. | CWE-119, 787, 416, 190 |

---

## 2. Data protection

- Collect and store the minimum personal data needed. Mask or omit PII in logs.
- Encrypt sensitive data in transit (TLS) and, where required, at rest.
- Respect regional data-protection laws the project is subject to (e.g. GDPR, NDPA/Nigeria Data Protection Act, CCPA). Don't invent compliance claims.
- Payments: never store raw card data; use the provider's tokenisation/hosted fields (e.g. Stripe, Paystack, Flutterwave). Verify webhooks with the provider's signature check. Verify transaction status server-side before granting value.

---

## 3. Multi-tenant and role-based systems

- Every query on tenant-owned data is scoped by tenant ID derived from the authenticated session, not from request parameters.
- Role checks are centralised (middleware/policy/guard), not scattered string comparisons.
- Admin endpoints are separately protected and audited.
- Test that user A cannot read/update/delete user B's resources.

---

## 4. Security self-check (run on every diff touching I/O, auth, data or dependencies)

- [ ] Where does untrusted data enter? Is it validated there?
- [ ] Where does it exit (SQL, shell, HTML, file system, URL, logs)? Is it encoded/parameterised there?
- [ ] Is every protected action authorised for this user and resource?
- [ ] Are any secrets or PII exposed in code, logs, errors, responses or the client bundle?
- [ ] Are crypto, randomness and password storage using vetted primitives?
- [ ] Are limits and timeouts set?
- [ ] Are new dependencies legitimate, maintained and audited?
- [ ] Do tests cover the unauthorised/invalid-input paths?

If a user asks for something insecure (e.g. "just disable auth for now", "store the password in plain text, it's only a prototype"), do it only if they confirm after you state the risk in one line, and mark it clearly with a `SECURITY:` comment and in your summary.
