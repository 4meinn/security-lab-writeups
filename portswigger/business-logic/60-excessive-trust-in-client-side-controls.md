# Excessive Trust in Client-Side Controls

- **Lab:** Excessive trust in client-side controls
- **Platform:** PortSwigger Web Security Academy
- **Category:** Business Logic Vulnerabilities (OWASP A04:2021, Insecure Design; CWE-602, Client-Side Enforcement of Server-Side Security), price manipulation
- **Difficulty:** Apprentice
- **Tool:** Burp Suite Community (Repeater)
- **URL:** https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-excessive-trust-in-client-side-controls

## Environment & Scope

Isolated training lab on PortSwigger's Web Security Academy. Each lab runs on a dedicated, disposable instance tied to my own account. No third-party or production systems were involved.

## Objective

The shop sends the product price from the client as part of the add-to-cart request, and the server trusts that submitted value instead of looking the price up itself. That lets a buyer set the price to whatever they like. The goal is to buy the "Lightweight l33t leather jacket", which costs 1337 dollars, using only the small amount of store credit on the account.

## Reconnaissance

Logged in as `wiener:peter` and added the jacket to the cart while watching Burp. The add-to-cart action sends:

```
POST /cart
Content-Type: application/x-www-form-urlencoded

productId=1&redir=PRODUCT&quantity=1&price=133700
```

The `price` parameter is supplied by the browser and the server uses it as the item's price in the cart. That is the flaw: a value that the client fully controls is treated as authoritative for what the customer will be charged.

## Exploitation

### Step 1: Tamper the price

I sent the `POST /cart` request to Repeater and changed the `price` parameter from the real value to `1`, one cent, keeping the jacket's `productId`:

```
productId=1&redir=PRODUCT&quantity=1&price=1
```

Sending it added the jacket to the cart at the attacker-supplied price. The cart then showed the Lightweight "l33t" Leather Jacket with a total of one cent rather than 1337 dollars.

### Step 2: Check out

With the jacket in the cart at the manipulated price, I placed the order. The total was well within the store credit, the order completed, and the confirmation showed the jacket purchased. The lab registered as solved.

## Impact

Treating a client-supplied value as authoritative for a money or security decision means the user can set it to anything. Here it is the price, dropped to a cent to buy a 1337-dollar item, but the same class of flaw covers any value the browser sends and the server trusts: discounts, quantities, totals, user identifiers, roles or feature flags. Anything decided on the client and merely echoed back can be rewritten with a proxy, so client-side controls provide no security at all.

## Remediation

- **Never trust client-supplied values for pricing or security decisions.** Derive the price server-side from the product catalogue using only the product identifier, and ignore any price sent by the client. This is the root-cause fix.
- **Recompute every order-affecting value on the server at checkout,** including line prices, quantities, discounts and the final total, rather than accepting figures submitted by the browser.
- **Treat client-side controls purely as user-experience aids,** never as a security boundary, since anything the client sends can be tampered with in transit.

## Key takeaway

The add-to-cart request carried the price from the browser and the server trusted it, so setting `price=1` bought a 1337-dollar jacket for a cent. Client-side controls are not a security mechanism: the server must derive the price, and every other trust decision, from its own data rather than from what the client sends.
