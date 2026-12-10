# File Path Traversal, Validation of File Extension with Null Byte Bypass

- **Lab:** File path traversal, validation of file extension with null byte bypass
- **Platform:** PortSwigger Web Security Academy
- **Category:** Path Traversal (OWASP A01:2021, Broken Access Control), traversal-filter bypass (null byte)
- **Difficulty:** Apprentice
- **Tool:** Web browser (DevTools)
- **URL:** https://portswigger.net/web-security/file-path-traversal/lab-validate-file-extension-null-byte-bypass

## Environment & Scope

Isolated training lab on PortSwigger's Web Security Academy. Each lab runs on a dedicated, disposable instance tied to my own account. No third-party or production systems were involved.

## Objective

This time the image endpoint requires the file name to end in an expected extension, such as `.png`, before it reads it. The check is defeated with a null byte: a `%00` placed after the real target and before a trailing `.png` satisfies the extension check as a string, but terminates the path at the null byte when it reaches the file system, so the file actually read is the one before `.png`. This is a path traversal flaw behind an extension check. The goal is to read `/etc/passwd`.

## Reconnaissance

Images load from `/image?filename=NAME`, and the application now insists the name ends in an image extension. A null byte, `%00`, is the classic way to split what the validator sees from what the file system reads: many file APIs treat a null as the end of the string, so everything after it is ignored at read time, while the application's own string check still sees the whole value, trailing extension included.

## Exploitation

### Step 1: Terminate the path before the extension

I traversed to the target, then appended a null byte and the required extension:

```
GET /image?filename=../../../etc/passwd%00.png
```

### Step 2: Two readings of the same string

The extension check saw a name ending in `.png` and allowed it. When the path reached the file system, the `%00` cut it off, so the file opened was `../../../etc/passwd`. The response body was `/etc/passwd`, beginning:

```
root:x:0:0:root:/root:/bin/bash
```

The lab registered as solved.

## Impact

A null-byte split lets one string pass a validator as a `.png` and be read as something else entirely, which neutralises an extension allowlist and restores the full arbitrary-file-read: configuration, credentials, keys, source code. The underlying cause is a mismatch between how the application interprets the string and how the lower-level file API does; wherever two layers read the same bytes differently, a check on one is not a check on the other.

## Remediation

- **Do not build a path from input.** Map an identifier to a known file server-side, so neither traversal nor a null byte has anything to act on. This is the root-cause fix.
- **Use a platform and APIs that reject or safely handle null bytes in file names,** and validate on the decoded, canonicalised path rather than the raw string.
- **Validate the extension after resolving the path,** and confirm the resolved file sits inside the intended directory.
- **Run the service with least privilege.**

## Key takeaway

A null byte can make the same value read as two different things: `../../../etc/passwd%00.png` passes a `.png` extension check but is read as `/etc/passwd` once the null terminates the string in the file API. An allowlist on the raw string is not an allowlist on the file that is opened; resolve the path, reject null bytes, and confirm the destination stays inside the allowed directory.
