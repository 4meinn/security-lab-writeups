# Authentication Bypass via Information Disclosure

- **Lab:** Authentication bypass via information disclosure
- **Platform:** PortSwigger Web Security Academy
- **Category:** Information Disclosure (OWASP A05:2021, Security Misconfiguration), TRACE method reflecting an internal authorisation header
- **Difficulty:** Practitioner
- **Tool:** Burp Suite Community (Repeater)
- **URL:** https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-authentication-bypass

## Environment & Scope

Isolated training lab on PortSwigger's Web Security Academy. Each lab runs on a dedicated, disposable instance tied to my own account. No third-party or production systems were involved.

## Objective

The admin panel at `/admin` is restricted to "local users". The front-end attaches an internal header carrying the client's IP address, and the back-end trusts that header to decide whether the request is local. The header's name is not something the interface reveals, so it cannot simply be guessed. The HTTP `TRACE` method, however, echoes the request back as the server received it, including headers added downstream by the front-end. This is information disclosure through a method left enabled in production. The goal is to recover the header, forge it as a loopback address, reach the admin panel, and delete the user `carlos`.

## Reconnaissance

Logged in as `wiener:peter` and browsed to `/admin`. Access was refused:

```
Admin interface only available to local users
```

So the application makes a "local or not" decision on each request. That decision has to be driven by something the front-end knows, most likely a header it injects based on the source IP, but the header's name is not shown anywhere in the response. To read what the front-end actually sends to the back-end, the `TRACE` method is useful: it reflects the received request in the response body.

## Exploitation

### Step 1: Reveal the hidden header with TRACE

I sent `GET /admin` to Repeater. The connection defaulted to HTTP/2, where the method lives in the `:method` pseudo-header and cannot be retyped on the request line, so I switched the request to HTTP/1 first (Inspector, Request attributes, Protocol, set to HTTP/1). I then changed the method to `TRACE` and sent it:

```
TRACE /admin HTTP/1.1
Host: <lab-id>.web-security-academy.net
Cookie: session=<session>
```

The response had `Content-Type: message/http` and its body echoed the request exactly as the back-end received it, with one extra header the front-end had added:

```
X-Custom-IP-Authorization: 95.117.6.249
```

That is the header the back-end reads for the local check, and its value here is my own public IP. The lab instance is disposable, so the address is throwaway.

### Step 2: Spoof the header to pose as a local user

Back on the `GET /admin` request (still HTTP/1), I added the header with the loopback address:

```
GET /admin HTTP/1.1
Host: <lab-id>.web-security-academy.net
Cookie: session=<session>
X-Custom-IP-Authorization: 127.0.0.1
```

The response was the admin panel itself, listing the users `wiener` and `carlos`, each with a `Delete` link.

### Step 3: Delete carlos

I requested the delete endpoint with the same forged header in place:

```
GET /admin/delete?username=carlos HTTP/1.1
Host: <lab-id>.web-security-academy.net
Cookie: session=<session>
X-Custom-IP-Authorization: 127.0.0.1
```

The server returned `302 Found` with `Location: /admin`. `carlos` was deleted and the lab registered as solved.

## Impact

The back-end delegates an authorisation decision to a header that the client ultimately controls. Once the header's name is known, anyone can set it to `127.0.0.1` and inherit the "local user" privilege, which here is unauthenticated-equivalent admin access: reading the user list and deleting accounts.

Two failures chain together. The `TRACE` method was left enabled and reflected an internal header, which is the information disclosure that hands over the header's name. The access decision then trusts an inbound request header that the client can forge, which is the broken access control that turns that name into a full bypass. Neither flaw alone is as damaging; together they convert an unguessable header into an admin takeover.

## Remediation

- **Do not base access control on request headers the client can set.** Derive "local" from the real connection source at a trusted layer, or require genuine authentication and server-side authorisation for the admin interface. This is the root-cause fix.
- **Disable the `TRACE` method in production.** It has no legitimate use on a live application and reflects request content, including headers injected downstream, that should never be exposed to the client.
- **Make front-end-to-back-end trust signals unforgeable.** If the edge must pass a header such as the client IP to the back-end, strip any client-supplied copy at the edge and sign the value or pass it out of band, so an inbound header cannot impersonate the front-end.

## Key takeaway

The admin gate trusted an internal `X-Custom-IP-Authorization` header, and `TRACE` gave away its name by echoing the request back. Setting that header to `127.0.0.1` turned "local users only" into full admin and let me delete `carlos`. Access control must never rest on client-settable headers, and `TRACE` does not belong in production.
