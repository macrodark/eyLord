# Security

![Security and isolation](architecture/diagrams/15-security-isolation.svg)

| Control | What the code does |
|---|---|
| Session cookie | `__Host-` prefix, HttpOnly, Secure, SameSite=Strict; the database stores only a hash of the token; 12-hour sessions |
| Writes | Must come from the same origin; signed-in writes also need the session's CSRF token |
| Passwords | PBKDF2-SHA256 with a per-user salt; unknown accounts cost the same work; repeated failures lock the account for a period |
| Tenant | Compiled into the build; a tenant field sent in a request body is rejected |
| Roles | Protected routes check the caller's role on the server; public sign-up always creates a Member |
| Ownership | The owner id comes from the session; another owner's object answers 404 |
| Bot protection | Bot challenge on sign-up, listing inquiries and password reset; the contact form uses a hidden trap field, a signed time token and a per-IP limit |
| Payments | The server computes every amount; provider calls are limited to an allowlist of endpoints; provider events must carry a valid signature and are de-duplicated, and only test-mode events are accepted in this build |
| Feature flags | Compiled in code; a change needs a new build |
| Errors | JSON error codes for the API and the HTML shell for pages, without internal details |
| Verification data | Private proof storage; government ID proofs deleted at the decision; no personal data in the verification log |
