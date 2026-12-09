# File Path Traversal, Validation of Start of Path

- **Lab:** File path traversal, validation of start of path
- **Platform:** PortSwigger Web Security Academy
- **Category:** Path Traversal (OWASP A01:2021, Broken Access Control), traversal-filter bypass (start-of-path check)
- **Difficulty:** Apprentice
- **Tool:** Web browser (DevTools)
- **URL:** https://portswigger.net/web-security/file-path-traversal/lab-validate-start-of-path

## Environment & Scope

Isolated training lab on PortSwigger's Web Security Academy. Each lab runs on a dedicated, disposable instance tied to my own account. No third-party or production systems were involved.

## Objective

Here the image endpoint takes the full path as the file name and checks that it starts with the expected images directory before reading it. The check only looks at the beginning of the string, though, so a path that opens with the allowed prefix and then climbs out of it with `../` passes validation and still reaches any file. This is a path traversal flaw behind a start-of-path check. The goal is to read `/etc/passwd`.

## Reconnaissance

The image is requested by its full server path:

```
GET /image?filename=/var/www/images/1.jpg
```

So the application serves images from `/var/www/images` and validates that `filename` starts with that directory. The validation stops at the prefix: it does not care what follows, so once I begin with `/var/www/images` I am free to append `../` sequences that walk back up and out of it.

## Exploitation

### Step 1: Satisfy the prefix, then traverse

I started the path with the expected directory and then climbed out of it:

```
GET /image?filename=/var/www/images/../../../etc/passwd
```

### Step 2: Read the file

The path begins with `/var/www/images`, so the start-of-path check passed, and the `../../../` then climbed to the root and down to the system file. The response body was `/etc/passwd`, beginning:

```
root:x:0:0:root:/root:/bin/bash
```

The lab registered as solved.

## Impact

Checking only that a path starts with an allowed directory validates the wrong thing: the start of a path says nothing about where it ends up once `../` is involved. The intended-directory guarantee is lost, and the usual arbitrary-file-read remains, configuration, credentials, keys, source code. The flaw is validating the input as text rather than resolving it and checking the real destination.

## Remediation

- **Resolve the path first, then validate.** Canonicalise the full path and confirm the resolved result still sits inside the intended directory, instead of matching its prefix as a string. This is the root-cause fix.
- **Better, do not build a path from input at all:** map an identifier to a known file server-side.
- **Run the service with least privilege,** so a traversal that slips through reaches as little as possible.

## Key takeaway

A path that starts inside the allowed directory can still end outside it: `/var/www/images/../../../etc/passwd` begins with the right prefix and resolves to a system file. Validating the start of a path checks the string, not the destination; canonicalise the path and confirm the resolved location stays inside the allowed directory, or do not derive a path from user input at all.
