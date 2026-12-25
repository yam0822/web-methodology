# Cross-Site Scripting (XSS)

Attacker-controlled data is returned in a page and interpreted as script by a victim's browser. Impact
is whatever JavaScript can do in that origin: steal sessions, act as the user, rewrite the page.

## Types
- **Reflected** — payload travels in the request and bounces straight back in the response. Needs the
  victim to open a crafted link.
- **Stored** — payload is saved (comment, profile, filename) and served to every viewer. Highest impact.
- **DOM-based** — the sink is client-side JavaScript writing attacker data into the DOM; the payload may
  never reach the server.

## Finding it
1. Inject a unique marker (`xsstest123"'<>`) into every parameter, header, and stored field.
2. Find the marker in the response and note **where** it lands: HTML body, tag attribute, `<script>`
   block, URL, or an HTML comment. Context dictates the payload.
3. See which characters survive — if `<`, `>`, `"`, `'` come back unencoded, you likely have XSS.

## Context → break-out
| Context | Needed to escape | Example idea |
|---|---|---|
| HTML body | introduce a tag | `<img src=x onerror=...>` |
| Tag attribute | close the attribute/tag | `"><svg onload=...>` |
| Inside `<script>` | close the string/statement | `';alert(document.domain)//` |
| URL / `href` | a script scheme | `javascript:...` |
| DOM sink | reach `innerHTML`/`eval` style sinks | depends on the JS |

Prefer event handlers (`onerror`, `onload`) and non-`<script>` vectors — they survive many filters.

## Proving it safely
Use `alert(document.domain)` or a console log to confirm execution in the target origin. Demonstrate
impact (e.g. reading a non-`HttpOnly` cookie) only within scope.

## Bypassing filters
- Alternate casing, split keywords, and encodings (HTML entities, URL, unicode) where the sink decodes.
- Event handlers when `<script>` is blocked; `javascript:` where a URL is expected.
- Mismatched encode/decode layers between the filter and the sink.

## Defense (for the report)
Context-aware output encoding, a strict Content-Security-Policy, `HttpOnly` cookies, and trusted-types
/ framework auto-escaping. Sanitize on output, not just input.