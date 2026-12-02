# Reflected DOM XSS

- **Lab:** Reflected DOM XSS
- **Platform:** PortSwigger Web Security Academy
- **Category:** Cross-Site Scripting (OWASP A03:2021, Injection), reflected, DOM-based (eval sink)
- **Difficulty:** Practitioner
- **Tool:** Web browser (DevTools)
- **URL:** https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-dom-xss-reflected

## Environment & Scope

Isolated training lab on PortSwigger's Web Security Academy. Each lab runs on a dedicated, disposable instance tied to my own account. No third-party or production systems were involved.

## Objective

The search feature sends the term to the server and gets back a JSON response, which the client-side JavaScript then runs through `eval`. The server reflects the term into that JSON, escaping the double quote but not the backslash, so I can turn its own escaping against it, break out of the JSON string, and have `eval` execute my expression. This is reflected DOM-based cross-site scripting: the server reflects the value, but the sink that runs it, `eval`, is in the browser. The goal is to call `alert`.

## Reconnaissance

Searching a term triggers a request to `/search-results`, and the response is JSON that reflects the term:

```json
{"searchTerm":"metinwashere", "results":[]}
```

The client passes this response to `eval` to read it back into an object. The server escapes a double quote in my term to `\"`, which would keep me inside the string, but it does not escape a backslash. So if I send a backslash of my own in front of a quote, the server escapes only the quote: my `\"` is reflected as `\\"`, which in the string is an escaped backslash followed by an unescaped quote that closes the string. From there, `eval` runs whatever I append.

## Exploitation

### Step 1: Break out of the JSON string

I searched:

```
\"-alert(1)}//
```

Reflected, the response read roughly:

```json
{"searchTerm":"\\"-alert(1)}//", ...}
```

### Step 2: eval runs the expression

When the client `eval`'d the response, `\\"` closed the `searchTerm` string, `-alert(1)` was evaluated as an expression (so `alert(1)` ran), `}` closed the object, and `//` commented out the trailing text so the syntax stayed valid. The alert fired and the lab registered as solved. The result heading then read "0 search results for 'NaN'", because the `searchTerm` value became the string minus `alert`'s return of `undefined`, which is `NaN`, a clear sign the expression was executed rather than printed.

## Impact

Running a server response through `eval` turns any reflected value in it into code. The term is reflected into JSON and the browser evals the JSON, so the attacker writes directly into an execution sink. An attacker crafts a link with the payload in the search parameter, and a victim who opens it runs the attacker's code on page load, in their session. `eval` on data is the core mistake: once untrusted input can reach it, string escaping on the server is a weak and bypassable guard, as the unescaped backslash showed.

## Remediation

- **Do not `eval` a response.** Parse JSON with `JSON.parse`, which treats the input as data and never executes it. This is the root-cause fix.
- **Do not reflect untrusted input into a format that will be `eval`'d;** if a value must appear, encode it for that context and escape the backslash as well as the quote.
- **Validate or allowlist** where the format is known, as defence in depth.
- **Set a Content-Security-Policy** that forbids `eval` (no `unsafe-eval`), which removes the sink.

## Key takeaway

A reflected DOM XSS needs no script tag when the client evals a server response: the value is reflected into JSON and `eval` runs it. Here the server escaped the quote but not the backslash, so `\"-alert(1)}//` turned the escaping against itself, closed the string, and `eval` executed `alert(1)`. The fix is to stop treating data as code: parse with `JSON.parse` instead of `eval`, and encode every character that matters, the backslash included.
