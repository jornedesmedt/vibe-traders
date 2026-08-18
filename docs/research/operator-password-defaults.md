# Operator password defaults

Research date: 2026-08-18

## Question

What current authoritative guidance should determine the default Operator
password policy, storage, breached-password screening, throttling,
reauthentication, and recovery behavior for Vibe Traders' single-Operator,
self-hosted installation?

## Source status

[NIST SP 800-63B-4](https://csrc.nist.gov/pubs/sp/800/63/b/4/final) is the
current final NIST authentication guideline. It was published on 2025-07-31
and supersedes SP 800-63B (2020). This research uses the final text, not the
earlier draft.

The OWASP Cheat Sheet Series is living guidance rather than a versioned
standard. The cited Authentication, Password Storage, Forgot Password, and
Session Management pages were checked on 2026-08-18. Their source files had
last been updated on
[2026-08-12](https://github.com/OWASP/CheatSheetSeries/commit/42c5166b5bb085bb81a46cef930286f01b4348c6),
[2026-06-24](https://github.com/OWASP/CheatSheetSeries/commit/a6eb0c6a95f5b056d057d3b6e4e6a3c6b20b8597),
[2026-06-29](https://github.com/OWASP/CheatSheetSeries/commit/be046be989b58343d56053c2ed93f4402fb0d6cb),
and
[2026-08-13](https://github.com/OWASP/CheatSheetSeries/commit/7deb20b3217026015921ee88293bb7384b30247d),
respectively.

## Recommended MVP defaults

### Password policy

Use these shipped defaults for the password-only Operator authenticator:

| Setting | Default |
| --- | --- |
| Minimum length | 15 Unicode code points after NFC normalization |
| Maximum length | 128 Unicode code points after NFC normalization |
| Pre-normalization input limit | 1,024 UTF-8 bytes |
| Character restrictions | None beyond requiring well-formed Unicode input |
| Composition rules | None |
| Scheduled expiry | None |
| Common/compromised-password check | Required at password creation and change |

The 15-character minimum is normative NIST guidance for a password used as a
single authentication factor. NIST permits shorter passwords only when they
are part of multi-factor authentication, which the MVP does not provide. It
also says implementations should permit at least 64 characters, must verify
the whole password without truncation, must not impose composition rules, and
must not require periodic changes. OWASP now gives the same 15/64 guidance for
password-only authentication. See [NIST password verifier requirements](https://pages.nist.gov/800-63-4/sp800-63b.html#passwordver)
and [OWASP password strength controls](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html#implement-proper-password-strength-controls).

The 128-code-point product maximum and 1,024-byte request guard are Vibe
Traders choices, not values prescribed by NIST. They leave substantially more
room than the 64-character minimum while rejecting unreasonably large inputs
before an expensive hash operation. Reject an overlong password explicitly;
never truncate it.

Accept whitespace, printing ASCII, and Unicode. Count Unicode code points, not
UTF-8 bytes, for the user-facing length policy. Apply Unicode NFC once before
the length, blocklist, and hash operations. Otherwise preserve the normalized
password exactly: do not trim whitespace, fold case, collapse repeated spaces,
or perform compatibility normalization. NIST recommends NFC when Unicode is
accepted and permits—but does not require—limited typo allowances; exact
handling is less surprising and gives one canonical password value. OWASP's
storage guidance additionally requires a library capable of the full Unicode
range, including embedded NUL input. See [NIST Unicode handling](https://pages.nist.gov/800-63-4/sp800-63b.html#passwordver)
and [OWASP international-character handling](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html#international-characters).

Allow paste, browser autofill, and password managers. Offer a temporary
show-password control. Do not add security questions, password hints, or a
password-strength meter to the MVP. The first two behaviors follow explicit
[NIST password-manager guidance](https://pages.nist.gov/800-63-4/sp800-63b.html#passwordver);
the omitted strength meter is an optional usability enhancement, not a
substitute for the length and blocklist rules.

### Offline-capable common and compromised-password screening

Password acceptance must never depend on a live third-party service. Ship a
versioned local hash set with each Vibe Traders release containing the 100,000
highest-prevalence entries from a recorded Have I Been Pwned Pwned Passwords
snapshot, plus a small context-specific set for Vibe Traders, SpaceTraders,
the installation hostname, and predictable variants. Store no plaintext
passwords in that artifact. Record its source snapshot date and checksum and
show the installed list version in diagnostics.

At creation or change, normalize the proposed password, calculate the lookup
hash in memory, compare the **entire** password against the local sets, and
discard the lookup value. Do not reject merely because a substring is a word
or appears in the list. Give the Operator an actionable but non-revealing
reason when the password is rejected.

This is deliberately a high-prevalence subset rather than the complete breach
corpus. NIST requires a blocklist of common, expected, and compromised values,
but says an excessively large list adds little benefit when online guesses are
already throttled. The 100,000-entry cutoff is therefore a small, deterministic
Vibe Traders baseline suitable for an ARM host; its effectiveness should be
tested and the cutoff changed if measurements justify it. See [NIST blocklist guidance](https://pages.nist.gov/800-63-4/sp800-63b.html#passwordver)
and [NIST's rationale](https://pages.nist.gov/800-63-4/sp800-63b.html#blocklists).

HIBP publishes UTF-8 password hashes with prevalence counts, supports
privacy-preserving range queries, and provides an official downloader for
hosting the corpus locally. OWASP explicitly identifies it as a source for
breached-password screening. See [HIBP Pwned Passwords API and offline download](https://haveibeenpwned.com/API/v3#PwnedPasswords)
and [OWASP's breached-password options](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html#implement-proper-password-strength-controls).
Using SHA-1 for an exact HIBP lookup is not password storage; the stored
Operator credential remains Argon2id.

A future admin workflow may install a newer signed blocklist package without
upgrading the application. A live HIBP lookup can be an optional enhancement,
but it must not replace the local baseline or silently weaken acceptance when
the network is unavailable.

### Password storage and upgrades

Hash the normalized UTF-8 password with Argon2id and a fresh random salt using
a maintained library. Start with OWASP's minimum profile:

```text
Argon2id: memory=19 MiB, iterations=2, parallelism=1
```

The application must benchmark the actual ARM host during setup and may tune
memory and iterations upward while keeping an individual verification below
one second. It must never tune below 19 MiB, two iterations, and one lane.
Bound concurrent password verifications so the memory-hard function cannot
exhaust the host. OWASP recommends Argon2id with this minimum and says the
work factor must be balanced against server performance, generally keeping a
hash below one second. See [OWASP Argon2id parameters](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html#argon2id)
and [OWASP work-factor guidance](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html#using-work-factors).

Store the algorithm, version, salt, and cost parameters with the hash in a
standard self-describing encoded form. Store a current recommended hashing
profile separately. After a successful login, rehash atomically when the
stored profile is weaker or obsolete. Never downgrade an existing stronger
hash merely because the current host benchmark is lower. If an algorithm must
be retired before the Operator next logs in, require the host-console recovery
flow to set a new password. OWASP recommends retaining the algorithm and work
factor with each hash and upgrading on the next successful authentication; see
[upgrading the work factor](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html#upgrading-the-work-factor)
and [upgrading legacy hashes](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html#upgrading-legacy-hashes).

Do not add a pepper to the MVP. OWASP describes peppering as optional defense
in depth, but a compromised pepper cannot be changed without the plaintext
password and forces a password reset. Reusing the rotatable installation root
key as a pepper would therefore create the wrong lifecycle coupling. See
[OWASP peppering requirements](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html#peppering).

### Online throttling

Persist throttling state for the single Operator password authenticator. Use
these initial defaults:

- Allow five consecutive failures without an account delay.
- Starting with failure six, impose a server-side exponential delay of 1, 2,
  4, 8, ... seconds, capped at five minutes between attempts.
- At 100 consecutive failures, disable the password authenticator and require
  the host-console recovery flow to bind a new password.
- Reset the consecutive-failure count after successful password
  authentication or completed host-console recovery.
- Also apply a per-source-address token bucket (burst 10, refill one attempt
  every 30 seconds) and a small global concurrency bound around Argon2 work.
- Return a generic response and `Retry-After` while throttled; never reveal a
  password, hash, or internal counter in logs.

NIST requires effective rate limiting and caps consecutive failures for one
authenticator at 100; it explicitly allows lower limits and increasing waits
such as 30 seconds through one hour. OWASP says the counter must be associated
with the account rather than only the source IP, recommends considering the
threshold, observation window, and duration, and describes exponential
lockout. The concrete five-failure trigger, five-minute delay cap, and source
bucket are Vibe Traders defaults to validate on the target board. See [NIST rate limiting](https://pages.nist.gov/800-63-4/sp800-63b.html#throttle)
and [OWASP login throttling](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html#login-throttling).

This layered policy slows guesses early, complies with NIST's absolute upper
bound, resists trivial source-address rotation, limits hashing denial of
service, and still has a recovery path that an attacker on the network cannot
invoke.

### Sessions and recent-password reauthentication

For ordinary Operator browser sessions, ship a 30-minute idle timeout and a
24-hour absolute timeout. These are conservative Vibe Traders choices within
NIST's AAL1 recommendation of an overall timeout no longer than 30 days. A
separately enrolled, read-only display client is not an Operator browser
session and follows its own revocable client-credential lifecycle. See
[NIST AAL1 reauthentication](https://pages.nist.gov/800-63-4/sp800-63b.html#aal1reauth)
and [OWASP session expiration](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html#session-expiration).

Require the Operator password again when its most recent successful use in the
session is more than five minutes old before password/authenticator changes,
client enrollment or revocation, permission changes, backup recovery-key
operations, root-key rotation, TLS weakening, or another security-boundary
change. Rotate the session identifier after reauthentication or any privilege
change. The five-minute freshness window is a Vibe Traders choice; OWASP
requires reauthentication for sensitive features and after recovery,
credential changes, or suspicious events but does not prescribe one window.
See [OWASP sensitive-feature reauthentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html#require-re-authentication-for-sensitive-features)
and [OWASP reauthentication after risk events](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html#reauthentication-after-risk-events).

### Change and host-console recovery behavior

An ordinary password change from an authenticated administration session must:

1. require a password authentication no more than five minutes old;
2. apply the current policy and produce a new Argon2id hash;
3. invalidate all Operator browser sessions, including the current one, and
   all pending password-recovery transactions;
4. require a normal login with the new password; and
5. preserve independently enrolled Operator-client credentials unless the
   Operator explicitly revokes them.

Lost-password recovery remains host-console-only. The console creates one
cryptographically random 256-bit, single-use recovery transaction with a
15-minute lifetime and prints a link whose secret is in the URL fragment. The
server stores only a hash of the recovery secret. Creating a replacement
invalidates the prior transaction; completion invalidates the transaction,
all browser sessions, all enrolled Operator-client credentials, and all
pending bootstrap and enrollment transactions, then requires normal login.
SpaceTraders credentials and application history remain intact.

OWASP requires random, sufficiently long, securely stored, single-use,
expiring reset tokens; applying the normal password policy; and ordinary login
after reset. It recommends invalidating existing sessions. See [OWASP forgot-password guidance](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html#forgot-password-service)
and [OWASP reset-token requirements](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html#general-security-practices).
The stronger revocation of independently enrolled client credentials is the
already chosen Vibe Traders recovery policy: host access is the last-resort
proof of Operator control, so recovery returns every remote access path to a
known state.

### Configurable policy without silent weakening

Keep the policy explicitly versioned and expose it in the administration UI
and diagnostics. The Operator may change the minimum length between 8 and the
configured maximum. The configurable maximum range is 64–256 code points;
the 1,024-byte pre-normalization request guard is not configurable. A
password-only minimum below 15, a disabled local blocklist, or throttling
weaker than the shipped profile is an explicit insecure opt-out that requires
recent password reauthentication, an exact confirmation, an audit event, and
a persistent warning in first-party clients and diagnostics.

Do not make composition rules, scheduled expiry, Unicode rejection, paste
blocking, or silent truncation configurable: current NIST guidance says not to
do these. Do not permit Argon2id below the compiled OWASP minimum; allow only
safe upward tuning or a future replacement profile.

When an upgrade changes the recommended policy, record that the existing
password was set under an older policy and prompt the Operator to update it,
but do not lock out the installation or force a surprise expiry. Apply the new
rules the next time a password is set. Force recovery only for evidence of
compromise or retirement of the stored hashing algorithm. This preserves the
agreed explicit-opt-out posture while making every deviation visible and
reversible.

## Decision summary

The MVP should use one configurable password authenticator for the one
Operator: 15–128 NFC-normalized Unicode code points by default, no composition
or periodic rotation, local high-prevalence compromised-password screening,
Argon2id at no less than 19 MiB/2 iterations/1 lane with safe host calibration,
progressive account throttling ending in host recovery at 100 failures,
five-minute recent-password checks for sensitive actions, and comprehensive
session/client invalidation on lost-password recovery. Passkeys remain a later
authenticator behind the same session-creation boundary; none of these choices
preclude adding them.
