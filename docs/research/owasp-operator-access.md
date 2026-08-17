# OWASP guidance for Operator access

Researched 2026-08-17 for [Research OWASP guidance for Operator access](https://github.com/jornedesmedt/vibe-traders/issues/23).

## Conclusion

Vibe Traders can keep authentication small without making possession of a credential equal unrestricted authority. Use opaque, high-entropy, server-recorded credentials per Operator client; store only a keyed hash of each credential; and resolve every valid credential to the one Operator plus a mutable, server-side permission grant. This gives immediate revocation and permission changes without JWT complexity. Authorization remains deny-by-default and is checked server-side on every request, even though the installation has only one Operator. This follows OWASP's separation of authentication from authorization and its guidance to apply least privilege, deny by default, and validate permission on every request ([OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)).

The recommended baseline is:

1. HTTPS for every remotely reachable Operator API connection, including a LAN or WireGuard path. Bind to loopback/private interfaces by default and make public binding an explicit setting. OWASP requires HTTPS for protected REST services and recommends keeping management endpoints off the Internet or strongly authenticating and network-restricting them ([OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)).
2. Separate credentials per Operator client, with a name, creation time, last-used time, expiry policy, permission grant, and revocation state. Do not put credentials in URLs. Bearer credentials confer access to whoever possesses them, so protect them in transport and storage ([RFC 6750](https://www.rfc-editor.org/rfc/rfc6750)).
3. Use a short-lived, single-use enrollment transaction for QR pairing. The QR carries only an enrollment secret or reference, never a normal access credential. After an authenticated Operator approves the pairing, the mobile app exchanges it once for its own credential. Bind the transaction to the intended client, expire it quickly, rate-limit attempts, make consumption atomic, and show enough context on both devices for the Operator to detect the wrong device. RFC 8628 is not a required protocol here, but its device-flow threats are directly relevant: device/user codes need sufficient entropy, rate limiting, expiry, and a binding mechanism, while QR codes do not by themselves stop remote phishing ([RFC 8628, sections 5.1 and 5.4](https://www.rfc-editor.org/rfc/rfc8628#section-5.1)).
4. Keep authorization state in the backend. A token identifies an Operator client credential; it does not embed permanent permissions. Evaluate endpoint, action, resource, Guardrail, and relevant context against current backend policy. Centralize enforcement and test every protected route. OWASP API Security 2023 highlights broken object-, property-, and function-level authorization as separate leading risks ([OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)).
5. Make revocation immediate. Provide an authenticated client/session inventory and revoke one credential without affecting others. Rotate a credential by issuing a replacement before retiring the old one; never reveal stored credential material again. Security-sensitive changes and credential creation/recovery should require recent re-authentication or another deliberate local proof rather than only a long-lived session ([OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)).
6. Treat recovery as a separate high-risk design. Do not use security questions. Recovery must not reveal whether identities exist, must use random single-use expiring tokens, must be rate-limited, and must invalidate or offer to invalidate existing sessions after reset ([OWASP Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html)). For this single-Operator self-hosted system, a locally held recovery code or host-console recovery procedure is preferable to inventing an email-based identity service, but its exact bootstrap and recovery ceremony still requires a decision.

## Credential and session choices

### Opaque credentials over self-contained JWTs

Nothing in the current constraints requires OAuth or JWT. A random opaque credential backed by a database row is the smallest design that supports server-side permissions, per-client audit identity, expiry, and immediate revocation. Generate secrets with a cryptographically secure random generator and enough entropy to resist guessing. Store only a keyed hash or slow password hash as appropriate; never log the presented value. JWTs would add signing-key, claim-validation, expiry, and denylist concerns without removing the need to consult current permission and revocation state. OWASP notes that an explicitly terminated JWT otherwise remains valid until expiry and therefore needs a denylist ([OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html#jwt)).

### Web Operator client

Prefer a server-managed session in a cookie marked `Secure`, `HttpOnly`, and `SameSite`, with a narrow host/path scope and a cryptographically random session identifier. Regenerate it after authentication or privilege changes and enforce idle and absolute timeouts server-side. These controls follow the [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html).

Cookie authentication requires CSRF protection for state-changing requests. Use a framework-supported synchronizer token or a signed double-submit pattern, reject unsafe requests with a missing/invalid token, verify Origin/Fetch Metadata as defense in depth, and never use `GET` for state changes. `SameSite` is helpful but is not a complete CSRF defense ([OWASP CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)). If the web app instead holds a bearer token in JavaScript-accessible storage, CSRF risk changes but token theft through XSS becomes more damaging; do not choose that trade solely to avoid CSRF controls.

### Mobile, CLI, and TUI Operator clients

Give each installed client its own revocable credential. Mobile clients should store it using platform-protected credential storage and exclude it from ordinary backups and logs; the OWASP Mobile Application Security project requires sensitive data to be securely stored and leakage prevented ([OWASP MASVS-STORAGE](https://mas.owasp.org/MASVS/03-Storage/)). CLI/TUI clients should use an OS credential store where available, otherwise a permission-restricted credential file with an explicit warning and no shell-history exposure. Never pass credentials on a command line or URL.

## QR enrollment requirements

Model enrollment as a backend state machine, not as a QR feature:

- `Pending` contains a random secret hash, creation/expiry times, initiating authenticated session, requested client name/type, and attempt count.
- The QR can encode an HTTPS deep link or structured payload containing the public transaction identifier and secret. Because URLs can enter logs and browser history, the scanned app should parse the secret locally and send it in a protected request body or header; a fragment may keep it out of an HTTP request but must still be handled carefully.
- Scanning identifies the pending transaction but does not silently grant access. The web Operator client shows the requesting device and asks for explicit approval; for stronger binding, both clients display a short derived confirmation code.
- Approval creates a new client credential with the minimum initial permission grant. Redemption is atomic and succeeds once. Expired, denied, consumed, or repeatedly guessed transactions fail generically.
- Log creation, approval, denial, redemption, expiry, and suspicious retries without recording either secret.

RFC 8628's complete OAuth device authorization grant would be unnecessary machinery unless Vibe Traders later adopts an OAuth authorization server. Its security analysis is still a good threat model for this custom pairing flow ([RFC 8628](https://www.rfc-editor.org/rfc/rfc8628)); modern OAuth deployments should also follow the current OAuth security best practice, [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html), rather than older implicit or password grants.

## Swagger, health, and diagnostics

The repository and checked-in OpenAPI document may be public; obscuring API shapes is not an access control. A deployed Swagger UI is different because it is an interactive console attached to a specific installation. Keep it disabled by default in production. When enabled, require normal authentication plus an explicit diagnostic/documentation permission, apply the same CORS/CSRF rules as other browser UI, and never prepopulate or persist credentials in the page. Protect the raw deployed OpenAPI endpoint the same way if it reveals enabled or preview operations. OWASP recommends automatically generated API documentation while making it available only to parties authorized to use the API ([OWASP API9:2023 Improper Inventory Management](https://owasp.org/API-Security/editions/2023/en/0xa9-improper-inventory-management/)).

Expose minimal unauthenticated liveness only if deployment tooling needs it. Detailed health, configuration, queue state, logs, support bundles, metrics, and stack traces are management data: authenticate and authorize them separately, redact secrets and personal/system-sensitive fields, and prefer network restriction for remote deployments. Do not return stack traces through the Operator API. OWASP calls out exposed stack traces, unnecessary features, missing TLS, and permissive CORS as security misconfiguration ([OWASP API8:2023 Security Misconfiguration](https://owasp.org/API-Security/editions/2023/en/0xa8-security-misconfiguration/)).

## Logging and audit

Structured JSON Lines is compatible with OWASP guidance, provided the schema distinguishes operational logs from a security audit trail. Record authentication success/failure, enrollment and recovery transitions, permission changes, credential issue/revoke/rotate, authorization failures, diagnostics access, and administrative configuration changes. Include time, interaction/correlation ID, event type, result, reason code, client credential ID, source context, and affected resource—never the credential itself.

OWASP says logs should not directly contain access tokens, session identifiers, passwords, database connection strings, encryption keys, or other primary secrets; sanitize untrusted fields against log injection, restrict log access, detect tampering, and ensure logging failure cannot take down the application ([OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)). A developer mode may raise verbosity, but it must not weaken authentication, expose stack traces to clients, or log secrets.

## Secure defaults and verification

- Default to private/local binding, Swagger and detailed diagnostics off, CORS off unless explicitly configured, narrow allowed origins when enabled, HTTPS at every exposed boundary, and authentication on everything except deliberately minimal liveness.
- Rate-limit login, enrollment, recovery, credential validation failures, and expensive diagnostic operations. Apply request/body limits and bounded work to reduce resource-exhaustion risk.
- Return generic authentication/recovery errors and stable correlation IDs; keep technical detail server-side.
- Inventory stable, preview, and retired API versions and deployed management endpoints. Remove preview/debug endpoints from production unless explicitly enabled and protected.
- Validate content types, allowed HTTP methods, request schemas, workflow ordering, and permission checks on every route. Treat SpaceTraders responses as untrusted external input.
- Use the current [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) as an acceptance-test catalog for authentication, session management, access control, API, logging, and configuration controls; use [OWASP MASVS](https://mas.owasp.org/MASVS/) for the Android Operator client. The OWASP Top Ten lists are risk-awareness aids, not complete verification standards.

## Decisions enabled

The authentication grilling can now decide:

1. the initial Operator authentication and host-local bootstrap ceremony;
2. recovery-code versus host-console recovery and how it invalidates existing credentials;
3. the backend permission vocabulary and which sensitive actions require recent re-authentication;
4. web cookie/session details and whether any browser use case truly needs a JavaScript-held bearer token;
5. exact QR enrollment approval and device-binding UX;
6. credential expiry/rotation defaults and secure storage support for each Operator client;
7. which health, Swagger, logs, and diagnostics capabilities receive distinct permissions and network restrictions.

The evidence supports a dedicated authentication/authorization capability boundary, but does not by itself prove that it should be a separate Core module. Make that ownership decision with the broader backend module contracts rather than naming a module from security terminology alone.
