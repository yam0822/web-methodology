# 4. Injection & Input Handling

A single idea underlies most high-impact web bugs: **user input crossing into an interpreter without a
boundary**. The interpreter changes (SQL, shell, HTML/JS, a template engine, an XML parser, a URL
fetcher), but the method of finding it does not.

## General method
1. **Find the sinks.** From your map, list every place input is reflected, stored, queried, rendered,
   executed, parsed, or used to fetch a resource.
2. **Send a safe probe** that would be meaningful only to that interpreter — a quote for SQL, a bracket
   for templates, an entity for XML, a tag for HTML.
3. **Read the reaction.** An error, a changed response length, a timing difference, or a reflected
   transformation tells you the input reached the interpreter.
4. **Confirm with a benign proof**, then assess real impact. Prove the class without causing damage.
5. **Map input to context.** The same payload behaves differently in an HTML body, an attribute, a
   JSON field, a header, or a SQL string — fix the context before escalating.

## Detection signals by interpreter
| Interpreter | Safe probe | What a positive looks like |
|---|---|---|
| SQL database | `'` then `' -- -` | SQL error, or a quote breaks/fixes the query |
| OS shell | `;`, `|`, `` `id` ``, `$(id)` | command output or a measurable delay |
| HTML / JS | `<x>"'` | characters returned unencoded in the response |
| Template engine | `{{7*7}}`, `${7*7}` | arithmetic evaluated to `49` |
| XML parser | a custom `<!ENTITY>` | entity expands in the output |
| URL fetcher | a URL you control | an inbound request to your listener |

## Blind variants
When nothing is reflected, lean on **out-of-band** interactions (DNS/HTTP callbacks) and **time-based**
payloads (conditional sleeps). No output is not the same as no bug.

## From there
Follow the dedicated reference for the confirmed class:
[XSS](../vulnerabilities/xss.md) ·
[SQLi](../vulnerabilities/sql-injection.md) ·
[Command Injection](../vulnerabilities/command-injection.md) ·
[SSRF](../vulnerabilities/ssrf.md) ·
[SSTI](../vulnerabilities/ssti.md) ·
[XXE](../vulnerabilities/xxe.md)