# XML External Entities (XXE)

An XML parser processes attacker-defined external entities. Leads to local file disclosure, SSRF, and
sometimes denial of service or RCE, depending on the parser and its configuration.

## Where it lives
Any endpoint that accepts XML: SOAP services, SAML, RSS/XML import, document formats that are really XML
(e.g. office/SVG), and APIs that will parse an `application/xml` body even when the UI sends JSON — try
switching the content type.

## Detect
Define a custom entity and see if it expands in the response:
```xml
<!DOCTYPE t [ <!ENTITY x "injected"> ]>
<item>&x;</item>
```
If `injected` comes back where `&x;` was, entities are being processed.

## Exploit
- **Local file read** — point an entity at a file via the `file://` scheme and reflect it in a returned
  field.
- **Read source safely** — for files with XML-breaking characters, pull them through a base64 filter so
  they survive the parse.
- **SSRF** — aim an entity at an internal URL or cloud metadata endpoint; the parser makes the request.

## Blind / out-of-band
When nothing is reflected, use **parameter entities** and an **external DTD** hosted on your server to
exfiltrate data over an outbound request (OOB), or trigger **error-based** disclosure where the file
contents land inside a parser error message. A DNS/HTTP callback alone confirms blind XXE.

## Defense
Disable external entities and DTD processing in the parser (the single most effective control), prefer
less dangerous data formats where possible, and keep XML libraries patched.
