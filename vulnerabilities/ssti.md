# Server-Side Template Injection (SSTI)

User input is embedded into a server-side template and evaluated by the template engine. Because
template engines expose language objects, SSTI often escalates to remote code execution.

## Where it lives
Anywhere user data is rendered through a template: customizable emails, name/greeting personalization,
export/report generators, error pages, and any "preview" built from user content.

## Detect
Send an expression the engine would evaluate and look for the computed result:
```
{{7*7}}        ${7*7}        #{7*7}        <%= 7*7 %>
```
If `49` appears in the output, input is being evaluated. If it is printed literally, it is not.

## Identify the engine
The exact syntax that evaluates (and the errors produced) narrows the engine. A quick decision probe:
- `{{7*7}}` -> 49 but `${7*7}` literal -> a Jinja/Twig-style engine.
- `${7*7}` -> 49 -> a JSP/EL or Freemarker-style engine.
- `#{7*7}` / `<%= 7*7 %>` point at other engines.
Confirm the engine before reaching for payloads — they are engine-specific.

## Escalate
Once the engine is known, walk its object model to reach built-ins, the filesystem, or OS command
execution. The path differs per engine; the methodology is the same: from arithmetic, to object
introspection, to a sensitive call. Keep proofs benign (e.g. read a constant or a non-sensitive value)
before demonstrating command execution within scope.

## Not to be confused with XSS
`{{7*7}}` evaluating to `49` on the **server** is SSTI. The same braces reflected and run in the
**browser** is client-side template injection / XSS — check where the evaluation happens.

## Defense
Never pass user input as part of the template itself — pass it as data to a pre-compiled template. Use
a logic-less or sandboxed engine, and validate/escape where dynamic templates are unavoidable.
