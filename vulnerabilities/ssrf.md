# Server-Side Request Forgery (SSRF)

The server fetches a URL you control, letting you reach resources the server can see but you cannot:
internal services, cloud metadata, and localhost admin panels. Can also be used to port-scan the
internal network.

## Where it lives
Anything that takes a URL, hostname, or file reference: webhooks, URL preview/"import from URL", PDF or
image generation from a link, document fetchers, and integrations that call out.

## Detect
Point the fetch at a listener you control and watch for the inbound request:
```
http://YOUR-HOST/unique-token
```
An inbound hit (even just a DNS lookup) confirms SSRF, including blind cases where the response is not
shown.

## What to target
- **Internal services** — `http://127.0.0.1:PORT/`, `http://localhost/`, and internal hostnames /
  RFC1918 ranges discovered during recon.
- **Cloud metadata** — the instance metadata endpoint can expose credentials and config in many
  environments. Reading it is a high-impact proof.
- **Non-HTTP schemes** — where the fetcher allows them, `file://` reads local files, and `gopher://`
  can craft requests to other TCP services.

## Bypassing URL filters
Allow-list/blocklist checks on the host are frequently weak:
- Alternate IP encodings (decimal, octal, hex, IPv6-mapped) and `0.0.0.0`.
- Redirects — give an allowed URL that 302s to an internal one.
- Credential or fragment tricks (`http://allowed@internal/`, `http://internal#.allowed/`).
- DNS rebinding where the host is re-resolved between check and fetch.

## Impact
Confirm by retrieving something only the server can reach (an internal page's content, a metadata
response). Chain to credential theft or internal exploitation as scope allows.

## Defense
Allow-list destinations, resolve and validate the final IP (reject internal ranges after redirects),
disable unused URL schemes, block access to metadata endpoints, and isolate the fetcher's network.