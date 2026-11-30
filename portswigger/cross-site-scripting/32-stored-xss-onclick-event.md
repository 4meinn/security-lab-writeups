# Stored XSS into onclick Event with Angle Brackets and Double Quotes HTML-Encoded and Single Quotes and Backslash Escaped

- **Lab:** Stored XSS into onclick event with angle brackets and double quotes HTML-encoded and single quotes and backslash escaped
- **Platform:** PortSwigger Web Security Academy
- **Category:** Cross-Site Scripting (OWASP A03:2021, Injection), stored, HTML event-handler attribute context
- **Difficulty:** Practitioner
- **Tool:** Web browser (DevTools)
- **URL:** https://portswigger.net/web-security/cross-site-scripting/contexts/lab-onclick-event-angle-brackets-double-quotes-html-encoded-single-quotes-backslash-escaped

## Environment & Scope

Isolated training lab on PortSwigger's Web Security Academy. Each lab runs on a dedicated, disposable instance tied to my own account. No third-party or production systems were involved.

## Objective

A blog comment's website field is stored and later written into the author link's `onclick` handler. The usual breakout characters are locked: angle brackets and double quotes are HTML-encoded, single quotes and backslash are escaped. But the `onclick` is an HTML attribute, and the HTML parser decodes character references in an attribute before the JavaScript runs, so an HTML entity for a single quote reaches the JavaScript as a real quote. This is stored cross-site scripting in an event-handler attribute context. The goal is to call `alert`.

## Reconnaissance

A comment's author name is rendered as a link, and the website I supply is placed inside the `onclick`, in a single-quoted JavaScript string:

```html
<a href="..." onclick="var tracker={track(){}};tracker.track('WEBSITE');">metin</a>
```

Testing the filter: `<`, `>` and `"` come back HTML-encoded, and a raw `'` is escaped to `\'`. So I cannot close the JavaScript string with a literal quote. The way in is the layering: `onclick` is an HTML attribute, and the HTML parser resolves character references in attribute values before any script runs. An HTML entity for a quote, `&apos;`, is decoded to `'` at parse time and lands in the JavaScript as a string terminator, which the server-side escaping never saw.

## Exploitation

### Step 1: Supply an entity-encoded breakout in the website field

The website field validates as a URL, so the payload starts with a scheme and carries the breakout in the query string:

```
http://foo?&apos;-alert(1)-&apos;
```

### Step 2: The entity decodes into the JavaScript

Rendered, the handler read:

```html
onclick="var tracker={track(){}};tracker.track('http://foo?&apos;-alert(1)-&apos;');"
```

When the browser parsed the attribute, each `&apos;` became a literal `'`, so the JavaScript the engine actually ran was:

```js
tracker.track('http://foo?'-alert(1)-'');
```

The first `'` closed the string, `-alert(1)-` evaluated `alert(1)`, and the trailing `''` kept the statement valid.

### Step 3: Fire the handler

I posted the comment, then clicked the author name link on the post. The `onclick` ran, `alert(1)` fired, and the lab registered as solved.

## Impact

The server escaped quotes, but that was undone one layer up: the value lives in an HTML attribute, and the HTML parser decodes `&apos;` to a quote before the JavaScript engine sees it, so the escaping never applied to the character that mattered. A stored payload like this runs for any user who clicks the author link on the post, in their session, with no attacker infrastructure. The lesson is that defences have to account for every decoding step between storage and execution: a value that is safe as stored can become unsafe once the parser that reads it decodes entities.

## Remediation

- **Encode for the final context, the event-handler attribute, counting the HTML entity decode.** Escaping the JavaScript string is not enough when an HTML entity can reintroduce the quote; HTML-encode so an entity cannot reintroduce it, or do not place input in an event handler at all. This is the root-cause fix.
- **Do not build inline event handlers from user input.** Attach handlers in separate script and keep data in an HTML data attribute the handler reads as text.
- **Validate or allowlist the value** (here, a real URL) strictly, as defence in depth.
- **Set a Content-Security-Policy** that blocks inline event handlers, which removes the sink.

## Key takeaway

A value can be decoded more than once between the database and the JavaScript engine. Here single quotes were escaped at the server, but the payload sat in an `onclick` attribute, and the HTML parser decodes `&apos;` to a real `'` before the script runs, so `&apos;-alert(1)-&apos;` broke out of the string the escaping was meant to protect. Output encoding has to survive every decoding layer the data passes through, not just the innermost one.
