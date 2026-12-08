# File Path Traversal, Traversal Sequences Stripped with Superfluous URL-Decode

- **Lab:** File path traversal, traversal sequences stripped with superfluous URL-decode
- **Platform:** PortSwigger Web Security Academy
- **Category:** Path Traversal (OWASP A01:2021, Broken Access Control), traversal-filter bypass (double URL-encoding)
- **Difficulty:** Apprentice
- **Tool:** Web browser (DevTools)
- **URL:** https://portswigger.net/web-security/file-path-traversal/lab-superfluous-url-decode

## Environment & Scope

Isolated training lab on PortSwigger's Web Security Academy. Each lab runs on a dedicated, disposable instance tied to my own account. No third-party or production systems were involved.

## Objective

The image endpoint reads a client-supplied file name, and the filter now blocks both a plain `../` and its URL-encoded form, so neither `../` nor `%2e%2e%2f` gets through. The flaw is that the application URL-decodes the value an extra time after that check, so a value that is still encoded when the filter inspects it, and only becomes a traversal on the later decode, slips past. Double-encoding is the lever. This is a path traversal flaw behind a filter that decodes more than once. The goal is to read `/etc/passwd`.

## Reconnaissance

Images load from `/image?filename=NAME`. A plain `../` is blocked, and so is the single URL-encoded `..%2f`, because by the time the filter sees the request the framework has already decoded it once to `../`. The gap is a second, superfluous decode the application performs afterwards. If I encode the payload twice, the first decode leaves it still encoded, so the filter sees harmless text, and the second decode turns it into a real traversal:

```
%252f  ->  (decode 1)  ->  %2f  ->  (decode 2)  ->  /
```

## Exploitation

### Step 1: Double-encode the slash

I kept the dots literal and double-encoded each slash, one sequence per level:

```
GET /image?filename=..%252f..%252f..%252fetc/passwd
```

### Step 2: Two decodes produce the traversal

The first decode turned `%252f` into `%2f`, which the filter had no reason to reject, and the application's extra decode then turned `%2f` into `/`, giving `../../../etc/passwd`. The server read that path, and the response body was `/etc/passwd`, beginning:

```
root:x:0:0:root:/root:/bin/bash
```

The lab registered as solved.

## Impact

Decoding user input more than once, especially after the security check has run, reopens every filter that check enforced: the value the filter approved is not the value the application finally uses. Here that gap restored full traversal and the usual arbitrary-file-read, configuration, credentials, keys, source code. Double and multiple encoding is a standard way to smuggle a blocked sequence past a filter that normalises its input only once.

## Remediation

- **Decode input exactly once, before validating, and validate the fully decoded value.** Never decode again after the check. This closes the gap directly.
- **Better, do not build a path from input at all:** map an identifier to a known file server-side.
- **Canonicalise the resolved path and confirm it stays inside the intended directory,** which catches a traversal however it was encoded.
- **Run the service with least privilege.**

## Key takeaway

If the application decodes input again after the filter runs, the filter is checking a different string from the one that reaches the filesystem. Here `../` and `%2e%2e%2f` were blocked, but `..%252f` passed the check as harmless text and the superfluous decode turned it back into `../`. Validate the once-decoded value and never decode after validating, or resolve the path and confirm it stays inside the allowed directory.
