# Reflected XSS in Canonical Link Tag

- **Lab:** Reflected XSS in canonical link tag
- **Platform:** PortSwigger Web Security Academy
- **Category:** Cross-Site Scripting (OWASP A03:2021, Injection), reflected, HTML attribute context (link tag)
- **Difficulty:** Practitioner
- **Tool:** Web browser (DevTools)
- **URL:** https://portswigger.net/web-security/cross-site-scripting/contexts/lab-canonical-link-tag

## Environment & Scope

Isolated training lab on PortSwigger's Web Security Academy. Each lab runs on a dedicated, disposable instance tied to my own account. No third-party or production systems were involved.

## Objective

The home page reflects the query string into the `href` of a canonical link tag in the document head. Angle brackets are escaped, so no new tag can be injected, but the value sits inside the existing `<link>` element, and I can close the attribute and add attributes of my own. By adding an `accesskey` and an `onclick`, a single key press activates the element and runs script. This is reflected cross-site scripting in an attribute context where there is no clickable element, solved with an access key. The goal is to inject an attribute that calls `alert`.

## Reconnaissance

The home page echoes the query string into the canonical link:

```html
<link rel="canonical" href='https://LAB-ID.web-security-academy.net/?PAYLOAD'/>
```

Angle brackets come back escaped, so I cannot open a tag, and a `<link>` in the head is not something a user would click. But the `href` value is attacker-controlled and I am already inside a tag: closing the attribute with a quote lets me append new attributes to the `<link>`. A `<link>` has no natural click, so I give it one with `accesskey`, which binds the element to a key press, and attach an `onclick` to run on that activation.

## Exploitation

### Step 1: Inject accesskey and onclick into the link

I loaded the home page with this query string:

```
/?'accesskey='x'onclick='alert(1)
```

The canonical link became:

```html
<link rel="canonical" href='...?'accesskey='x'onclick='alert(1)'/>
```

The leading `'` closed the `href`, `accesskey='x'` bound the element to the X key, and `onclick='alert(1)` attached the handler, with the tag's original closing quote finishing it.

### Step 2: Fire it with the access key

I pressed the access key combination (`ALT+SHIFT+X` on Windows/Linux Chrome). That activated the link element, its `onclick` ran, `alert(1)` fired, and the lab registered as solved.

## Impact

Reflecting input into a tag's attribute is exploitable even when angle brackets are encoded and the element is not normally interactive. An attacker crafts a link with the payload in the query string, and a victim who opens it and presses the access key, a single plausible key press, runs the attacker's script in their session. `accesskey` is the lever here: it manufactures an interaction on an element that otherwise has none, so even a `<link>` in the head becomes a trigger. Encoding only angle brackets, while reflecting into a quoted attribute, is not enough.

## Remediation

- **Encode for the attribute context, not just the body.** HTML-encode the quote that delimits the attribute, so the value cannot be closed and new attributes cannot be added. This is the root-cause fix.
- **Do not reflect request input into head elements like canonical links;** derive the canonical URL server-side from a known-safe value.
- **Validate or allowlist the value's format** where it is known, as defence in depth.
- **Set a Content-Security-Policy** that blocks inline event handlers, so an injected `onclick` does not run.

## Key takeaway

Angle-bracket encoding guards against new tags, not against new attributes on an existing one. Here the query string was reflected into a canonical `<link>`'s `href` with the quote left raw, so `'accesskey='x'onclick='alert(1)` closed the attribute and added a key-triggered handler to a tag that is never normally clicked. In an attribute context the delimiting quote must be encoded too, and `accesskey` shows that even a non-interactive element can be made to fire.
