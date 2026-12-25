# 3. Access Control

Authentication proves *who* you are; authorization decides *what* you may do. Access-control flaws are
among the most impactful and the most commonly missed, because they require testing the same action as
different users.

## Set up for it
Hold at least two accounts of each role (two low-priv, one admin). For every sensitive action, capture
the request as the authorized user, then replay it as everyone else.

## Horizontal (IDOR / BOLA)
Same privilege level, someone else's object. Change an identifier (`id`, `uuid`, `account`, filename)
to one you don't own and see if the server checks ownership or just existence.
- Enumerate sequential IDs; decode encoded ones (base64, hashes) and reconstruct them.
- Test every verb — a read may be protected while the matching `PUT`/`DELETE` is not.

## Vertical (privilege escalation)
Lower privilege reaching higher-privilege function.
- Call admin endpoints directly while authenticated as a normal user — the UI hides them, the server
  may not enforce them (broken function-level authorization).
- Submit fields the UI omits (`role`, `isAdmin`, `active`) on create/update requests.
- Look for role names and admin paths discovered during recon (especially in JS).

## Other trust gaps
- **Forced browsing** to post-authorization pages without completing earlier steps.
- **Parameter-based access** (`?admin=true`, `?debug=1`).
- **Referer/Origin or client-side checks** that the server relies on but an attacker controls.

## Confirming impact
An access-control bug is proven by *doing* the unauthorized thing as the lower-privileged account —
reading another user's data, or performing an admin action — not by a theoretical path.