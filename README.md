# Web Application Security — Methodology & Reference

A practical, field-tested approach to testing the security of web applications, written as a working
reference rather than a checklist to tick. It is organised two ways so you can navigate by *where you
are in an engagement* or by *the bug you're chasing*.

Everything here is vendor-neutral and tool-agnostic — the commands are examples, the thinking is the
point.

## How to use this

Testing a web app is a loop, not a line: map the surface, pick a component, probe how it handles input
and trust, then feed what you learn back into the map. These notes follow that loop.

## Methodology — by phase
Work top to bottom on a new target; circle back as you learn more.
- [1. Recon & Mapping](methodology/01-recon-and-mapping.md) — find the attack surface
- [2. Authentication & Sessions](methodology/02-authentication-and-sessions.md) — who you are
- [3. Access Control](methodology/03-access-control.md) — what you're allowed to do
- [4. Injection & Input Handling](methodology/04-injection-and-input.md) — how input is trusted

## Vulnerabilities — by class
Jump straight to a bug when you have a lead.
- [Cross-Site Scripting (XSS)](vulnerabilities/xss.md)
- [SQL Injection](vulnerabilities/sql-injection.md)
- [Command Injection](vulnerabilities/command-injection.md)
- [Server-Side Request Forgery (SSRF)](vulnerabilities/ssrf.md)
- [Server-Side Template Injection (SSTI)](vulnerabilities/ssti.md)
- [XML External Entities (XXE)](vulnerabilities/xxe.md)
- [File Upload](vulnerabilities/file-upload.md)
- [CSRF & CORS](vulnerabilities/csrf-and-cors.md)

## Principles
- **Map before you poke.** You cannot test what you haven't found.
- **One variable at a time.** Change a single input, observe a single effect.
- **Think in trust boundaries.** Every bug is data from one side being trusted on the other.
- **Read the response, not just the status code.** Length, timing, errors, and headers all talk.
- **Test authorization per role, per object.** Authentication is not authorization.

---
*Reference notes for authorized security testing and learning. Test only systems you own or are
explicitly permitted to assess.*