# File Path Traversal, Traversal Sequences Stripped Non-Recursively

- **Lab:** File path traversal, traversal sequences stripped non-recursively
- **Platform:** PortSwigger Web Security Academy
- **Category:** Path Traversal (OWASP A01:2021, Broken Access Control), traversal-filter bypass (non-recursive strip)
- **Difficulty:** Apprentice
- **Tool:** Web browser (DevTools)
- **URL:** https://portswigger.net/web-security/file-path-traversal/lab-sequences-stripped-non-recursively

## Environment & Scope

Isolated training lab on PortSwigger's Web Security Academy. Each lab runs on a dedicated, disposable instance tied to my own account. No third-party or production systems were involved.

## Objective

The image endpoint reads a client-supplied file name, and this time the filter removes `../` sequences from it before use. But it strips them in a single pass, without re-checking the result, so a sequence that reconstitutes a `../` after one removal survives. Nesting the dots and slashes is enough to leave a working traversal behind. This is a path traversal flaw behind a non-recursive strip. The goal is to read `/etc/passwd`.

## Reconnaissance

Images load from `/image?filename=NAME`, and a plain `../` is removed on the way in. The weakness is that the strip runs once: it scans the string, deletes each `../` it finds, and uses what is left without scanning again. So if removing an inner `../` leaves a new one behind, that one is never caught. `....//` is built for exactly this, since it contains a `../` in the middle, and once that is deleted the outer dots and slash close up into `../`:

```
....//  ->  (inner ../ removed)  ->  ../
```

## Exploitation

### Step 1: Nest the sequence so one survives the strip

I searched with nested sequences, one layer per directory I wanted to climb:

```
GET /image?filename=....//....//....//etc/passwd
```

### Step 2: The strip leaves a working path

The single pass removed the inner `../` from each `....//`, and what remained was `../../../etc/passwd`. The server read that path, and the response body was `/etc/passwd`, beginning:

```
root:x:0:0:root:/root:/bin/bash
```

The lab registered as solved.

## Impact

Stripping `../` once is a fix that undoes itself: the act of removing the sequence can create a fresh one that the single pass never revisits. The arbitrary-file-read impact is unchanged, configuration, credentials, keys, source code, and the bypass is a short, well-known string. A sanitiser that rewrites input has to assume its own output may still be dangerous.

## Remediation

- **Do not sanitise by deleting bad sequences.** Map an identifier to a known file server-side so no path is built from input at all. This is the root-cause fix.
- **If input must be cleaned, apply the removal repeatedly until the string stops changing,** then canonicalise the resolved path and confirm it stays inside the intended directory. A canonicalisation check catches what a single strip misses.
- **Run the service with least privilege,** so a traversal that slips through reaches as little as possible.

## Key takeaway

A one-pass strip of `../` is defeated by making the removal produce a new `../`. Here `....//` collapses to `../` after a single deletion, so `....//....//....//etc/passwd` became `../../../etc/passwd` and read the system file. Removing dangerous substrings is fragile because the cleaned output can be dangerous again; resolve the path and verify it stays in the allowed directory instead.
