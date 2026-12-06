# File Path Traversal, Traversal Sequences Blocked with Absolute Path Bypass

- **Lab:** File path traversal, traversal sequences blocked with absolute path bypass
- **Platform:** PortSwigger Web Security Academy
- **Category:** Path Traversal (OWASP A01:2021, Broken Access Control), traversal-filter bypass (absolute path)
- **Difficulty:** Apprentice
- **Tool:** Web browser (DevTools)
- **URL:** https://portswigger.net/web-security/file-path-traversal/lab-absolute-path-bypass

## Environment & Scope

Isolated training lab on PortSwigger's Web Security Academy. Each lab runs on a dedicated, disposable instance tied to my own account. No third-party or production systems were involved.

## Objective

The product image endpoint again reads a client-supplied file name from disk, but this time it strips or rejects `../` traversal sequences, so climbing out of the images directory with relative steps is blocked. The filter only considers relative traversal, though, and does nothing about an absolute path: naming the target from the filesystem root reaches it without a single `../`. This is a path traversal flaw behind an incomplete filter. The goal is to read `/etc/passwd`.

## Reconnaissance

Images load the same way as the simple case:

```
GET /image?filename=72.jpg
```

A relative traversal is now caught: `filename=../../../etc/passwd` is blocked. But the block is aimed at the `../` sequence, not at where the path resolves. An absolute path contains no `../`, so it slips past the filter while still pointing the read at any file on disk.

## Exploitation

### Step 1: Use an absolute path

Instead of climbing with `../`, I named the file from the root:

```
GET /image?filename=/etc/passwd
```

### Step 2: Read the file

There is no `../` for the filter to strip, so the request passed, the server read the absolute path, and the response body was `/etc/passwd`, beginning:

```
root:x:0:0:root:/root:/bin/bash
```

The lab registered as solved.

## Impact

A filter that blocks `../` but accepts an absolute path stops one way of naming a file outside the directory and leaves another wide open. The same arbitrary-file-read impact as an unfiltered endpoint remains: configuration, credentials, keys, source code. Blocklisting a single traversal pattern is a textbook incomplete fix, because the goal, escaping the intended directory, has more than one syntax.

## Remediation

- **Do not build a filesystem path from user input.** Map an identifier to a known file server-side. This is the root-cause fix, and it closes both the relative and the absolute trick at once.
- **If a name must be used, canonicalise the resolved path and confirm it stays inside the intended directory,** rather than pattern-matching for `../`. A canonicalisation check rejects an absolute path too, because it resolves outside the allowed directory.
- **Run the service with least privilege,** so a traversal that slips through reaches as little as possible.

## Key takeaway

Blocking `../` only blocks relative traversal; an absolute path reaches the same files with no traversal sequence at all. Here `../../../etc/passwd` was rejected but `/etc/passwd` was served. The fix is not to chase individual patterns but to resolve the path and check it stays inside the allowed directory, or better, never derive a path from user input.
