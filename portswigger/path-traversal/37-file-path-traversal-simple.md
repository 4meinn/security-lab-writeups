# File Path Traversal, Simple Case

- **Lab:** File path traversal, simple case
- **Platform:** PortSwigger Web Security Academy
- **Category:** Path Traversal (OWASP A01:2021, Broken Access Control), unconstrained file name
- **Difficulty:** Apprentice
- **Tool:** Web browser (DevTools)
- **URL:** https://portswigger.net/web-security/file-path-traversal/lab-simple

## Environment & Scope

Isolated training lab on PortSwigger's Web Security Academy. Each lab runs on a dedicated, disposable instance tied to my own account. No third-party or production systems were involved.

## Objective

The shop serves product images through an endpoint that takes the file name as a parameter and reads it straight from disk, with no check that the name stays inside the images directory. That lets me walk up out of the directory with `../` sequences and read arbitrary files on the server. This is a path traversal flaw. The goal is to read `/etc/passwd`.

## Reconnaissance

Each product image loads from an endpoint that names the file in the query string:

```
GET /image?filename=1.jpg
```

The `filename` is handed to the server's file read as it arrives. If it is used to build a path without normalising it or checking it against an allowlist, I can prefix `../` to climb from the images directory up to the filesystem root and then back down to any file.

## Exploitation

### Step 1: Traverse to /etc/passwd

I changed the filename to climb out of the images directory and target the system file:

```
GET /image?filename=../../../etc/passwd
```

### Step 2: Read the file

The server resolved the path and returned the file. The browser could not render it as an image, since the bytes are text rather than a picture, but the response body was `/etc/passwd`, beginning:

```
root:x:0:0:root:/root:/bin/bash
```

The lab registered as solved.

## Impact

An endpoint that reads a client-supplied file name without constraining it to a safe directory exposes any file the application's account can read: configuration with credentials, source code, keys, and here `/etc/passwd`. No authentication bypass is needed, only a parameter edit, and the technique generalises to any path the attacker can name. On a real system this is a direct route to secrets and often to deeper compromise.

## Remediation

- **Do not pass user input into a filesystem path.** Serve images by an identifier mapped server-side to a known file, not by a client-supplied name. This is the root-cause fix.
- **If a name must be used, validate it against an allowlist** and reject any path separator or `../` sequence, then canonicalise the result and confirm it still sits inside the intended directory.
- **Run the service with least privilege,** so a traversal that does slip through reaches as little as possible.

## Key takeaway

Path traversal is the server trusting a client to name a file and then reading whatever it names. Here the image endpoint took `filename` straight to disk, so `../../../etc/passwd` climbed out of the images directory and read a system file. The fix is to never build a path from user input: map an identifier to a file server-side, or validate, canonicalise, and confirm the resolved path stays inside the allowed directory.
