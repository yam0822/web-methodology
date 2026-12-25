# CSRF & CORS

Two distinct cross-origin issues often confused. CSRF abuses a user's *outgoing* authenticated request;
CORS misconfiguration lets a malicious site *read* a response it should not.

## Cross-Site Request Forgery (CSRF)
A malicious page causes the victim's browser to send a state-changing request to a site where they are
logged in, riding on their cookies.

**Preconditions:** a state-changing action, reliance on an automatically-sent credential (a cookie),
and no unpredictable per-request token.

**Test:**
- Does the sensitive action require a CSRF token? Remove it, reuse another user's token, or empty it —
  if the action still succeeds, it is vulnerable.
- Can a `GET` perform the state change? Then a simple link or image tag is enough.
- Is `SameSite` set on the session cookie? `Lax`/`Strict` blocks many cross-site sends.

**Proof:** host an auto-submitting form (or image for GET) that performs the action; load it as the
victim and confirm the change.

**Defense:** unpredictable, per-session (ideally per-request) CSRF tokens validated server-side, plus
`SameSite` cookies; require re-authentication for the most sensitive actions.

## CORS misconfiguration
CORS *relaxes* the same-origin policy for reading responses. Misconfiguration lets an attacker origin
read authenticated data.

**Test:** send requests with varied `Origin` headers and inspect the response:
- `Access-Control-Allow-Origin` that **reflects any origin** you send — especially combined with
  `Access-Control-Allow-Credentials: true` — is the critical case: a malicious site can read the
  victim's authenticated responses.
- A literal `*` wildcard cannot be combined with credentials by the browser, but is still worth noting
  for sensitive data.
- Weak origin validation (substring/suffix matching) that accepts a lookalike domain.

**Defense:** reflect only an explicit allow-list of trusted origins, never echo arbitrary origins, and
pair credentialed CORS with strict origin checks.
