# Passkeys for the self-hosted Operator

Research for [Research passkeys for the self-hosted Operator](https://github.com/jornedesmedt/vibe-traders/issues/28).

## Recommendation

Passkeys are feasible as an optional authentication method for the one Operator in the web client. They should not initially replace the Operator password, host-console recovery, or the independently revocable credentials issued to native and terminal clients.

Keep one Operator identity with a collection of authentication methods:

- one password hash;
- zero or more individually named and revocable WebAuthn credentials; and
- host-console recovery, which can reset the password and revoke sessions and credentials.

The web client can offer password or passkey login. A passkey should create the same capability-bearing server-side browser session as a password login; it is not a new identity, role, client capability, or long-lived API bearer token. The Android, CLI, and TUI clients should continue to enroll as distinct Operator clients and use independent opaque credentials after enrollment. This retains a clean seam for native passkey support or browser-assisted reauthentication later without making WebAuthn a protocol every client must implement.

Do not make an initial release depend on passkeys. A private, self-hosted installation has unusually sharp TLS trust and hostname-lifecycle constraints, and native Android passkeys add a domain-to-app association requirement. Implement the identity/authentication-method model first; add the web ceremony when the deployment has a stable canonical hostname and a certificate trusted by the Operator's browsers.

## Why the web case is feasible

WebAuthn is a public-key challenge-response protocol. The authenticator retains the private key; Vibe Traders stores a credential ID and public key and verifies signed challenges. A discoverable credential (the standards term that includes a passkey) can be selected without the server first supplying credential IDs, which permits a username-less login for the single Operator. WebAuthn defines backup-eligibility and backup-state flags but does not give the relying party the credential's private key. [W3C WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/)

For this system, registration should request:

- `residentKey: "required"` so the credential is discoverable;
- `userVerification: "required"` for both registration and authentication;
- no authenticator-attachment restriction, so platform authenticators and roaming security keys remain usable; and
- no attestation (`none`) unless a later threat model establishes a concrete hardware-policy need.

An authentication request can then leave `allowCredentials` empty and resolve the returned user handle to the sole Operator. The server must still verify the challenge, exact expected origin, RP ID hash, signature, user-presence flag, and required user-verification flag. The W3C specification defines these checks and warns relying parties to validate expected origins rather than accepting arbitrary subdomains. [W3C WebAuthn Level 3: verifying an authentication assertion](https://www.w3.org/TR/webauthn-3/#sctn-verifying-assertion)

Use a maintained JVM WebAuthn server library behind a small authentication-method interface rather than implementing CBOR, COSE, and ceremony verification directly. Library choice is an implementation decision and is not required to settle the domain model.

## Secure context and local TLS constraints

WebAuthn is limited to secure contexts. For normal hosts, the origin scheme must be HTTPS; plain HTTP is allowed only for `localhost`. The RP ID is a domain name and cannot be an IP address. [W3C WebAuthn Level 3: RP ID](https://www.w3.org/TR/webauthn-3/#relying-party-identifier)

Consequences for Vibe Traders:

1. Passkey enrollment and login must be disabled when the explicit insecure-HTTP deployment option is active, except for a loopback-only development origin using `localhost`.
2. The installation needs a stable canonical DNS hostname before creating passkeys. An IP-address URL is not a valid long-term RP ID.
3. A private CA is compatible with WebAuthn when the Operator's device and browser trust that CA and the server certificate is valid for the canonical hostname. A raw self-signed certificate cannot be assumed to work until it has been explicitly trusted; browsers otherwise show certificate errors and may refuse the connection. Mozilla's browser guidance recommends installing a trusted authority (or explicitly adding a local certificate) for controlled LAN sites. [Mozilla: troubleshoot certificate errors](https://support.mozilla.org/en-US/kb/error-codes-secure-websites) [Mozilla: configure private certificate authorities](https://support.mozilla.org/en-US/kb/setting-certificate-authorities-firefox)
4. The first-run UI should report whether WebAuthn is available and explain that the local CA/certificate must be trusted before enrollment. Password login and host-console recovery remain available while trust is being established.

Renewing or replacing a TLS certificate does not itself invalidate a passkey. What matters to WebAuthn is that the browser accepts the connection and the RP ID and expected origin remain valid.

## Origin, RP ID, and server migration

A WebAuthn credential is permanently scoped to its RP ID. The default RP ID is the caller's effective domain; a caller may instead use the same domain or a registrable parent suffix. The RP ID contains neither scheme nor port, while the signed client data contains the full origin and the server must validate it. [W3C WebAuthn Level 3: RP ID](https://www.w3.org/TR/webauthn-3/#relying-party-identifier) [W3C WebAuthn Level 3: origin validation](https://www.w3.org/TR/webauthn-3/#sctn-validating-origin)

Therefore:

- A backup restored to a new machine under the same canonical hostname and RP ID can retain enrolled passkeys, provided the restored database contains their public-key records and TLS is trusted.
- Moving to a different hostname normally requires authenticating through the password or host console and enrolling new passkeys.
- A port change does not change the RP ID, but it changes the origin. The server must deliberately update its exact expected-origin configuration.
- The configured RP ID and allowed origins must not be inferred from an untrusted `Host` or forwarded header.

WebAuthn Level 3 defines Related Origin Requests: a browser may allow another origin to use an existing RP ID after fetching `https://<rp-id>/.well-known/webauthn`. This is optional client behavior and depends on the old RP-ID host remaining reachable over HTTPS. Chrome documents support, but the standard explicitly handles clients that do not support it by rejecting the request. It is useful as an assisted migration feature, not as the recovery plan for a failed or decommissioned host. [W3C WebAuthn Level 3: related origins](https://www.w3.org/TR/webauthn-3/#sctn-related-origins) [Chrome: Related Origin Requests](https://developer.chrome.com/blog/passkeys-updates-chrome-129)

The durable operational rule should be: choose a canonical hostname before passkey enrollment; preserve that hostname during ordinary server migrations; use the password/host-console path to re-enroll after an unavoidable hostname change.

## Multiple authenticators, sync, and recovery

Store multiple WebAuthn credential records under the one Operator. Each record should have its credential ID, public key, user handle, creation and last-use timestamps, optional human-readable name, transports, signature-counter data as required by the chosen library, and backup-eligibility/state observations. Google likewise recommends a dedicated credential table because one account can have multiple passkeys. [Google: server-side passkey registration](https://developers.google.com/identity/passkeys/developer-guides/server-registration)

The WebAuthn specification recommends allowing multiple credentials because loss of a single authenticator can otherwise lock out the user. It defines no relying-party protocol for exporting or restoring private keys. [W3C WebAuthn Level 3: credential loss and key mobility](https://www.w3.org/TR/webauthn-3/#sctn-credential-loss-key-mobility)

Some credential providers synchronize passkeys through their own account ecosystems; roaming security keys and other passkeys may remain device-bound. FIDO distinguishes synced and device-bound passkeys, and sync/recovery behavior belongs to the provider rather than Vibe Traders. [FIDO Alliance: passkeys](https://fidoalliance.org/passkeys/) [FIDO Alliance: synced-passkey deployment guidance](https://fidoalliance.org/wp-content/uploads/2024/05/Synced-Passkey-Deployment_-Emerging-Practices-for-Consumer-Use-Cases_2024-Final.pdf)

Vibe Traders should consequently:

- encourage at least two independent passkeys if the Operator wants to rely on them heavily;
- show whether a credential reported itself backup-eligible/backed-up, but not promise that this guarantees recovery;
- let the Operator name and revoke each passkey independently in the admin UI;
- preserve public-key records in database backups; and
- keep password and host-console recovery independent of passkey-provider sync.

The installation recovery key protects server-held recoverable secrets; it does not back up an authenticator's private passkey. Restoring a database only restores Vibe Traders' half of the credential.

For the initial model, do not allow disabling the Operator password. A later decision may permit passkey-only operation after the Operator has enrolled multiple authenticators and acknowledged the hostname and recovery constraints, but no current requirement needs that complexity.

## Android, CLI, and TUI

### Android

Native Android passkeys are technically feasible through Credential Manager on Android 9 and newer. Android requires a Digital Asset Links association between the relying-party website and the signed Android application, hosted as `https://<rp-domain>/.well-known/assetlinks.json`. [Android: create a passkey](https://developer.android.com/identity/passkeys/create-passkeys) [Android: Credential Manager prerequisites](https://developer.android.com/identity/credential-manager/prerequisites)

That association is a poor baseline assumption for arbitrary private self-hosted installations. Android's association guidance requires HTTPS and cautions against publishing app manifests with hosts that are accessible only through a VPN. A private hostname, private CA, or generated self-signed certificate may therefore require device-specific trust and may prevent reliable association verification. [Android: configure website associations](https://developer.android.com/training/app-links/configure-assetlinks)

Do not promise native Android passkey login in the first architecture. The Android app should enroll as an Operator client and receive its own revocable opaque credential. If a future stable, verifiable domain strategy makes Digital Asset Links reliable, native passkeys can call the same server ceremony and attach to the same Operator identity; the backend must then allow and verify the Android app's signing-certificate-derived origin in addition to its web origins. Browser-based approval/enrollment is another future option that avoids teaching the native app to authenticate every API request with WebAuthn. [Android: sign in with a passkey](https://developer.android.com/identity/passkeys/sign-in-with-passkeys)

### CLI and TUI

WebAuthn is mediated by a user agent and authenticator, not a general bearer-token mechanism for unattended API calls. Building direct [CTAP](https://fidoalliance.org/specs/fido-v2.2-ps-20250714/fido-client-to-authenticator-protocol-v2.2-ps-20250714.html) support into terminal clients would create a second client-platform implementation, cover roaming authenticators rather than every platform's synchronized passkey provider, and still not replace their need for a durable, revocable credential after enrollment.

Keep CLI and TUI authentication as already designed: an authorized Operator client approves enrollment, then the server issues a distinct opaque client credential with explicit capabilities. A future command may open a system browser for interactive Operator reauthentication or enrollment approval, following the external-browser and loopback-redirect pattern standardized for native applications, but that should terminate in the same client-credential issuance flow rather than export or reuse a passkey. Headless use could instead show a short-lived verification URI and code. These are later enrollment transports, not reasons to redesign the credential model. [RFC 8252: OAuth for native apps](https://www.rfc-editor.org/rfc/rfc8252.html) [RFC 8628: device authorization](https://www.rfc-editor.org/rfc/rfc8628.html)

## Minimal architecture seam

Model these concepts without implementing every method immediately:

```text
Operator (exactly one)
  ├─ OperatorAuthenticationMethod
  │    ├─ PasswordHash (exactly one initially)
  │    └─ WebAuthnCredential (zero or more)
  ├─ BrowserSession (short-lived, capability-bearing)
  └─ OperatorClientCredential (zero or more, hashed, revocable)
```

Authentication methods establish that the human is the Operator. Sessions and client credentials authorize a particular interface with its current server-side capability grant. A passkey never grants capabilities by itself and is never sent as an API credential.

Retain configuration for a canonical external HTTPS origin and RP ID, validated at startup. Treat changing the RP ID as a security migration requiring explicit confirmation and re-enrollment guidance. Keep WebAuthn ceremony verification behind an authentication service so web and possible future Android adapters share server policy without sharing transport-specific code.

This seam supports passkeys later while the initial secure default remains straightforward: password login for the web, opaque credentials for enrolled clients, trusted HTTPS where available, and host-console recovery.
