# Basic SSRF Against Another Back-End System

- **Lab:** Basic SSRF against another back-end system
- **Platform:** PortSwigger Web Security Academy
- **Category:** Server-Side Request Forgery (OWASP A10:2021, SSRF; CWE-918), against an internal back-end host
- **Difficulty:** Apprentice
- **Tool:** Burp Suite Community (Intruder, Repeater)
- **URL:** https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-backend-system

## Environment & Scope

Isolated training lab on PortSwigger's Web Security Academy. Each lab runs on a dedicated, disposable instance tied to my own account. No third-party or production systems were involved.

## Objective

The stock check feature fetches data from an internal system using a full URL supplied by the client in a `stockApi` parameter. This time the admin interface is not on the application's own loopback but on a separate internal host, somewhere in the `192.168.0.0/24` range on port 8080 at `/admin`, which is not reachable directly from outside. The host's exact address is unknown, so the task is to sweep the range through the SSRF to find the admin server and then delete the user `carlos`.

## Reconnaissance

Checking stock sends `POST /product/stock` with the target URL in `stockApi`:

```
stockApi=http://192.168.0.1:8080/product/stock/check?productId=3&storeId=1
```

The server fetches whatever URL it is given, which means it can be aimed at the internal network it sits on. The admin interface is known to live at `http://192.168.0.X:8080/admin` for some unknown last octet `X`, so the server can be used to probe each address in the `/24` range in turn, something an outside attacker cannot do directly because the range is non-routable.

## Exploitation

### Step 1: Sweep the internal range for the admin host

I sent the request to Intruder and set the `stockApi` value to the admin URL with the last octet marked as the single payload position (Sniper):

```
stockApi=http://192.168.0.§1§:8080/admin
```

Payloads were Numbers from 1 to 255 with step 1. The attack runs throttled in Burp Community, so the 255 requests took a few minutes. Sorting the results by status code made the outlier obvious: octet `115` returned `200` with a response length of 3378, while every other address returned `500` with a length of 2581. The admin server is therefore `192.168.0.115`.

### Step 2: Delete carlos on the back-end host

In Repeater I pointed `stockApi` at the delete endpoint on that host:

```
stockApi=http://192.168.0.115:8080/admin/delete?username=carlos
```

The response was `302 Found` with `Location: http://192.168.0.115:8080/admin`, the admin panel's redirect after a successful delete. `carlos` was removed and the lab registered as solved.

## Impact

SSRF reaches not only the server's own loopback but any host the server can route to, including internal back-end systems kept deliberately off the public network. Such systems often treat network isolation as their security boundary and expose sensitive, unauthenticated functions on the assumption that nobody outside can reach them. Here the application server became both a scanner and a proxy into the `192.168.0.0/24` segment: an attacker with no route to that network enumerated it, located the admin host and operated its interface. The same technique maps internal hosts, ports and services that were never meant to be exposed.

## Remediation

- **Do not let user input set the destination of a server-side request.** Accept only the data values from the client and build the internal request server-side against a fixed, trusted endpoint. This removes the vulnerability and is the root-cause fix.
- **If a URL must be accepted, enforce a strict allowlist** of permitted hosts and schemes, and reject loopback, link-local and private ranges; resolve the name first and then check the resolved address to defeat DNS rebinding.
- **Do not rely on network isolation as the only access control.** Internal services, including this back-end admin interface, should require authentication and server-side authorisation so that an SSRF-relayed request cannot act on them even when it reaches the host.

## Key takeaway

The stock checker fetched whatever URL the client supplied, so sweeping `stockApi` across `192.168.0.1` to `192.168.0.255` on port 8080 found the admin host at `.115`, the lone `200` among a wall of `500`s, and `/admin/delete?username=carlos` on it deleted the user. SSRF turns the server into a gateway onto internal networks the attacker cannot reach: never let user input choose a request's destination, and never treat network isolation as sufficient access control.
