# Information Disclosure in Error Messages

- **Lab:** Information disclosure in error messages
- **Platform:** PortSwigger Web Security Academy
- **Category:** Information Disclosure (OWASP A05:2021, Security Misconfiguration), verbose error messages
- **Difficulty:** Apprentice
- **Tool:** Web browser
- **URL:** https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-in-error-messages

## Environment & Scope

Isolated training lab on PortSwigger's Web Security Academy. Each lab runs on a dedicated, disposable instance tied to my own account. No third-party or production systems were involved.

## Objective

The shop returns a verbose error, a full stack trace, when a parameter it expects to be numeric is given a non-numeric value. That stack trace names the third-party framework and its exact version, which is enough to look up known vulnerabilities for it. This is information disclosure through an unhandled error. The goal is to read the framework version from the error and submit it.

## Reconnaissance

Products load by a numeric id:

```
GET /product?productId=1
```

The id is parsed as an integer, so a value that is not a number should break that parse. Replacing it with text is the trigger.

## Exploitation

### Step 1: Force a type error

I set the product id to a non-numeric value:

```
GET /product?productId=metin
```

### Step 2: Read the stack trace

The server could not parse the value and returned an unhandled exception as a full stack trace:

```
Internal Server Error: java.lang.NumberFormatException: For input string: "metin"
    at java.base/java.lang.Integer.parseInt(Integer.java:661)
    ...
Apache Struts 2 2.3.31
```

The last line names the framework and version: `Apache Struts 2`, version `2.3.31`. I submitted `2.3.31` and the lab registered as solved.

## Impact

A stack trace handed to the client is a free map of the stack: here it named the exact framework and version, `Apache Struts 2 2.3.31`, which an attacker looks straight up against known CVEs (this Struts line has critical remote-code-execution flaws). Verbose errors also leak file paths, class and method names, library versions, and sometimes query fragments or data, each of which narrows the next attack. The information is handed over for a single malformed request, with no authentication.

## Remediation

- **Do not return exception detail to the client.** Catch errors and show a generic message, logging the detail server-side only. This is the root-cause fix.
- **Turn off debug and development error pages in production,** and set the framework to its safe production error mode.
- **Keep third-party frameworks patched, and do not advertise their version;** a disclosed, outdated Struts is an immediate target.

## Key takeaway

An unhandled error that reaches the user is information disclosure: feeding `productId` a non-number returned a stack trace ending in `Apache Struts 2 2.3.31`, which is all an attacker needs to find matching exploits. Return generic errors to the client, log the detail server-side, and keep the disclosed components patched.
