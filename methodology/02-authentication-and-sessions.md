# 2. Authentication & Sessions

Goal: break the link between "the app thinks you are X" and "you are actually X".

## Authentication
- **Credential policy** — test for weak/absent password rules, and for username enumeration via
  different responses, timing, or error text on login, registration, and password reset.
- **Brute-force resistance** — is there rate limiting, lockout, or a CAPTCHA? Check whether limits are
  per-account, per-IP, or absent. Password reset and OTP endpoints are often unthrottled.
- **Reset flows** — predictable or non-expiring reset tokens, host-header poisoning of reset links, and
  reset-token reuse are common. Short numeric OTPs with no rate limit are brute-forceable.
- **Multi-factor** — can MFA be skipped by hitting the post-MFA endpoint directly, replaying a code, or
  abusing "remember this device"?

## Sessions
- **Token strength** — session identifiers should be long, random, and server-side. Decode anything
  structured (e.g. JWTs) and inspect claims.
- **JWT pitfalls** — `alg: none` accepted, weak HMAC secrets, algorithm confusion (RS256 verified as
  HS256 using the public key as the secret), and unvalidated `kid`/`jku` headers.
- **Lifecycle** — does logout actually invalidate the token server-side? Do tokens expire? Are they
  rotated on privilege change?
- **Cookie flags** — `HttpOnly`, `Secure`, and a sensible `SameSite` reduce theft and CSRF. Note their
  absence.

## Logic to probe
- Registering a privileged role directly if the field is accepted (mass assignment).
- Account state bypasses (unverified accounts that still authenticate).
- Response differences that confirm "which step failed" and leak valid accounts.