# 1. Recon & Mapping

Goal: enumerate the full attack surface before testing anything. Most missed findings are missed
because the endpoint was never discovered.

## Passive recon
- **DNS & subdomains** — certificate transparency logs, DNS brute-forcing, and search engines reveal
  hosts (`api.`, `dev.`, `staging.`, `admin.`). Staging/dev hosts are often weaker than production.
- **Technology fingerprinting** — response headers (`Server`, `X-Powered-By`, `Set-Cookie` names),
  cookie formats, error-page styling, favicon hashes, and framework-specific paths identify the stack.
- **Public exposure** — code search, package manifests, and archived pages can leak endpoints, keys,
  and internal hostnames.

## Active mapping
- **Spider the app** both authenticated and unauthenticated; the delta shows role-gated functionality.
- **Content discovery** — brute-force directories and files with a wordlist matched to the stack
  (`.php`, `.aspx`, `.json`). Watch for backups (`.bak`, `~`, `.old`), VCS folders (`.git/`), and
  config files.
- **Parameter discovery** — fuzz for hidden GET/POST parameters; apps often read params that no form
  exposes.
- **JavaScript analysis** — modern apps describe their own API in the front-end bundle. Extract
  endpoint paths, parameter names, feature flags, and role strings from JS. Source maps, when present,
  hand you the original source.

## Build the map
For each endpoint record: method(s) accepted, parameters, auth requirement, role requirement, and what
it reflects or stores. This table is the input to every later phase.

## Tells worth chasing
- Verbose errors and stack traces (leak paths, versions, queries).
- Differing responses for valid vs. invalid usernames (user enumeration).
- Numeric or guessable identifiers in URLs and bodies (access-control leads).
- Anything that fetches a URL, renders a template, or parses a file (SSRF / SSTI / XXE leads).