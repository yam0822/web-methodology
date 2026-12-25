# SQL Injection

User input alters the structure of a SQL query. Leads to data theft, authentication bypass, and
sometimes code execution on the database host.

## Detect
- Append a single quote `'` to each parameter; a SQL error or a broken response suggests injection.
- Confirm with logic: `' OR '1'='1` vs `' AND '1'='2`, or balance the quote with `'-- -`.
- For numeric inputs, try arithmetic (`id=2-1` returning record 1) and `OR 1=1`.

## Classify the injection
- **In-band / UNION** — results come back in the page.
- **Blind boolean** — page differs for true vs. false conditions.
- **Blind time-based** — a conditional sleep delays the response.
- **Error-based** — the DB echoes data inside error messages.
- **Out-of-band** — DB makes a DNS/HTTP request you control.

## UNION workflow
1. **Column count** — `ORDER BY n` until it errors, or `UNION SELECT NULL,NULL,...` until it succeeds.
2. **Find reflected columns** — place markers to see which appear in the response.
3. **Fingerprint** version/current DB/user via built-in functions.
4. **Enumerate schema** from `information_schema` (tables, then columns).
5. **Extract** the data of interest, concatenating columns into a reflected position.

## Blind workflow
Ask yes/no questions one bit at a time — compare substrings/character codes and read the page's
true/false tell, or use a conditional `SLEEP` when there is no visible difference. Automate the
bit-by-bit extraction.

## Authentication bypass
Classic `admin' -- -` or `' OR 1=1 -- -` in a login form comments out the password check — only works
when the query is built by string concatenation.

## Notes
- Syntax differs by engine (string concat, comments, stacked queries, time functions) — fingerprint
  first.
- Stacked queries and file/ command primitives depend on the DBMS and privileges.

## Defense
Parameterized queries / prepared statements everywhere, least-privilege DB accounts, allow-list input
validation, and disabling detailed SQL errors in production. An ORM is not automatically safe if it
interpolates raw strings.