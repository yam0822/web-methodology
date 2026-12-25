# File Upload

Insecure handling of uploaded files. Impact ranges from stored XSS to full remote code execution when a
server-executable file lands in a reachable, executable location.

## Threat model
Ask three questions of every upload:
1. **What does the server accept?** (type/extension/content checks)
2. **Where does it store the file, and is that path web-reachable?**
3. **Will the server execute or render it** when requested?
RCE needs all three to line up; the lesser bugs need fewer.

## Bypassing type checks
- **Client-side only** — remove or edit the check in the request; it never reached the server.
- **Extension allow/blocklist** — try alternate executable extensions for the stack, double extensions
  (`shell.jpg.php`), case variation, trailing characters, or null-byte tricks on legacy stacks.
- **Content-Type** — change the declared MIME type to an allowed one.
- **Magic bytes** — prepend valid file-signature bytes so content sniffing passes while the extension
  stays executable.
- **Polyglots** — a file valid as two types (e.g. an image that is also a valid script) to pass
  validators.

## Other impactful outcomes
- **Stored XSS** via uploaded HTML/SVG served inline, or via a malicious filename reflected in a page.
- **SVG -> XXE**, since SVG is XML.
- **Path traversal in the filename** (dot-dot-slash sequences) to write outside the intended directory.
- **Denial of service** via decompression bombs or no size limit.

## Finding the stored file
Note the returned URL or path; if it is not shown, brute-force the upload directory. Execution requires
requesting the file from a location the server will run (not just store) it.

## Defense
Validate type by content and re-encode/rewrite the file, generate a random server-side filename, store
outside the web root (or serve from a domain that never executes), enforce size limits, and set the
response to download rather than render.
