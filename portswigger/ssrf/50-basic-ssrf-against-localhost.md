# Basic SSRF Against the Local Server

- **Lab:** Basic SSRF against the local server
- **Platform:** PortSwigger Web Security Academy
- **Category:** Server-Side Request Forgery (OWASP A10:2021, SSRF; CWE-918), against the loopback interface
- **Difficulty:** Apprentice
- **Tool:** Burp Suite Community (Repeater)
- **URL:** https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-localhost

## Environment & Scope

Isolated training lab on PortSwigger's Web Security Academy. Each lab runs on a dedicated, disposable instance tied to my own account. No third-party or production systems were involved.

## Objective

The stock check feature fetches stock data from an internal system, and it does so by requesting a full URL that the client supplies in a `stockApi` parameter. Because the server will fetch whatever URL it is given, it can be pointed back at its own loopback interface. The admin interface at `http://localhost/admin` is restricted to requests from the local machine, but a request the server makes to itself satisfies that condition. The goal is to reach the admin panel through the server and delete the user `carlos`.

## Reconnaissance

Checking stock on a product sends:

```
POST /product/stock
Content-Type: application/x-www-form-urlencoded

stockApi=http://stock.weliketoshop.net:8080/product/stock/check?productId=4&storeId=3
```

The whole target URL sits in `stockApi`, and the server fetches it server-side and returns the result. That is the SSRF primitive: a server-side request to a destination the client controls. The admin interface is documented as available only to local users, and a request originating from the server's own loopback counts as local, so the fetch can be aimed there.

## Exploitation

### Step 1: Point the fetch at the local admin interface

I sent the request to Repeater and replaced the `stockApi` value with the loopback admin URL:

```
stockApi=http://localhost/admin
```

The server fetched its own admin panel and returned the HTML, which listed the users along with delete links. Access that is refused from outside was granted because the request came from the server to itself.

### Step 2: Delete carlos through the same fetch

I then set `stockApi` to the delete endpoint read from that admin page:

```
stockApi=http://localhost/admin/delete?username=carlos
```

The response was `302 Found` with `Location: /admin`, the admin panel's redirect after a successful delete. `carlos` was removed and the lab registered as solved. Where the body parser mishandled the raw `?` and `=`, the URL-encoded form `http%3a%2f%2flocalhost%2fadmin%2fdelete%3fusername%3dcarlos` worked identically.

## Impact

SSRF turns the server into a proxy that reaches inside its own trust boundary. The admin interface relied on network position for access control, trusting any request that arrives over loopback, and SSRF supplies exactly that: a request from the server to itself. The same primitive reaches any service that listens only on localhost, such as databases, cloud metadata endpoints or internal APIs, and in its broader form it can scan and reach other hosts that the server can see but the attacker cannot.

## Remediation

- **Do not let user input set the destination of a server-side request.** If the stock service is fixed, hardcode its address and accept only the data values (`productId`, `storeId`) from the client, never a full URL. This removes the vulnerability and is the root-cause fix.
- **If a URL must be supplied, enforce a strict allowlist** of permitted hosts and schemes, resolve the name and then check the resolved address, and reject loopback, link-local and private ranges so the request cannot be turned inward.
- **Do not gate admin access on network origin alone.** Require authentication and server-side authorisation on the admin interface so that a request arriving from localhost is not automatically trusted.

## Key takeaway

The stock checker fetched whatever URL the client put in `stockApi`, so aiming it at `http://localhost/admin` made the server request its own loopback-only admin panel, and `/admin/delete?username=carlos` deleted the user. SSRF defeats access control that trusts network position: never let user input choose a server-side request's destination, and never gate admin access on origin alone.
