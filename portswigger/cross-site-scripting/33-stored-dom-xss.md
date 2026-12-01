# Stored DOM XSS

- **Lab:** Stored DOM XSS
- **Platform:** PortSwigger Web Security Academy
- **Category:** Cross-Site Scripting (OWASP A03:2021, Injection), stored, DOM-based (innerHTML sink)
- **Difficulty:** Practitioner
- **Tool:** Web browser (DevTools)
- **URL:** https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-dom-xss-stored

## Environment & Scope

Isolated training lab on PortSwigger's Web Security Academy. Each lab runs on a dedicated, disposable instance tied to my own account. No third-party or production systems were involved.

## Objective

Blog comments are stored on the server, but they are rendered into the page by client-side JavaScript rather than by the server. The script runs each comment through a weak HTML-escaping routine and then writes it out with an innerHTML-style sink, so a payload that survives the escaping executes when the comment is displayed. This is stored DOM-based cross-site scripting: the data is stored server-side, but the sink that runs it is in the browser. The goal is to post a comment that calls `alert` when the post is viewed.

## Reconnaissance

The comment list is built client-side: the page takes the stored value, passes it through a home-grown `escapeHTML`, and writes the result into the DOM with `innerHTML`. That escaping is the only guard, and it is incomplete. An empty tag at the start of the payload, `<>`, is not handled the way a real tag is, and it throws the escaper off enough that a following real tag is written through unescaped. That is the gap: I do not need to beat the server, only the client-side escaper.

## Exploitation

### Step 1: Post a payload that survives the escaper

I submitted a comment containing:

```
<><img src=1 onerror=alert(1)></>
```

The leading `<>` slips past the escaping, so the `<img>` reaches the DOM as a real element rather than text.

### Step 2: View the post to render it

Posting only stores the comment; the sink runs when the comment is displayed. I returned to the blog post, and as the comment list was built client-side, the `<img>` was inserted into the DOM. Its `src` could not load, a request to `/1` returned `404`, so the `onerror` handler ran, `alert(1)` fired, and the lab registered as solved.

## Impact

The server encoded the stored comment, but that protection was moot because the page re-parsed the value in the browser through a flawed client-side escaper and an `innerHTML` sink. A stored DOM payload runs for every visitor who views the post, in their session, with no interaction and no attacker infrastructure. The instructive point is where the real sink lives: server-side encoding does nothing when the client takes the value and writes it into the DOM itself, so the client code is where both the vulnerability and the fix sit.

## Remediation

- **Treat the client-side sink as the real control.** Write user data with `textContent`, not `innerHTML`, so the browser never parses it as markup. This is the root-cause fix.
- **Do not rely on a hand-rolled `escapeHTML`.** If markup must be built, sanitise with a vetted library such as DOMPurify.
- **Encode or validate server-side too,** as defence in depth, but understand it does not cover a client-side DOM sink.
- **Set a Content-Security-Policy** that blocks inline event handlers, so an injected `onerror` has no effect.

## Key takeaway

Stored XSS is not always a server-side sink. Here the comment was stored and even encoded by the server, but the page rebuilt the comment list in the browser through a weak `escapeHTML` and an `innerHTML` assignment, so `<><img src=1 onerror=alert(1)></>` slipped past the escaper and ran on view. When the DOM write happens client-side, that is where the flaw is: the fix is `textContent` or a real sanitiser in the client, not more server encoding.
