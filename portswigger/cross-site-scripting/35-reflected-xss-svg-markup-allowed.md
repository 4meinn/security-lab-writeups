# Reflected XSS with Some SVG Markup Allowed

- **Lab:** Reflected XSS with some SVG markup allowed
- **Platform:** PortSwigger Web Security Academy
- **Category:** Cross-Site Scripting (OWASP A03:2021, Injection), reflected, tag-filter bypass (allowlist gap)
- **Difficulty:** Practitioner
- **Tool:** Web browser (DevTools)
- **URL:** https://portswigger.net/web-security/cross-site-scripting/contexts/lab-some-svg-markup-allowed

## Environment & Scope

Isolated training lab on PortSwigger's Web Security Academy. Each lab runs on a dedicated, disposable instance tied to my own account. No third-party or production systems were involved.

## Objective

The search term is reflected into the page, and a server-side filter blocks tags it does not permit, answering a disallowed tag with "Tag is not allowed". The filter is an allowlist with gaps: it rejects the common tags and events but misses a set of SVG elements and their animation events. Finding one allowed tag with one allowed event is enough to run script. This is reflected cross-site scripting past a tag filter. The goal is to call `alert`.

## Reconnaissance

Reflecting a plain tag confirms the filter. A search for `<script>` was rejected outright:

```
"Tag is not allowed"
```

and the request came back `400`. So common tags are blocked by name rather than encoded, which means the way through is a tag the filter does allow, not an escape. SVG is the usual gap: the filter permits some SVG elements and some of their event attributes. Working down the allowed SVG tags and events (the methodical way is Burp Intruder driven by the XSS cheat sheet's tag and event lists), the pairing that lands is `<svg>` containing `<animatetransform>` with the `onbegin` event, which fires when the animation starts.

## Exploitation

### Step 1: Use an allowed SVG tag and event

I searched:

```
<svg><animatetransform onbegin=alert(1)>
```

Each part is on the filter's allowlist, so none of it was stripped.

### Step 2: The event fires

Reflected into the page, the `<animatetransform>` began, its `onbegin` handler ran, `alert(1)` fired, and the lab registered as solved. No blocked tag or event was needed; the payload stayed entirely inside what the filter permits.

## Impact

A tag filter that works by allowlist is only as strong as its list is complete, and markup is large: SVG alone carries many elements and animation events that a filter built around HTML tags tends to miss. Here an attacker crafts a link with an allowed SVG tag and event in the search parameter, and a victim who opens it runs the attacker's script in their session. A blocklist, or a partial allowlist, of tags is a fragile defence: every element and event the author did not think to cover is a way through.

## Remediation

- **Do not filter by tag name.** Encode the output for its context so no input becomes markup; reflecting into HTML means HTML-encoding `<`, `>`, `&`, `"` and `'`. This is the root-cause fix.
- **If markup must be allowed, sanitise with a vetted, maintained library** (such as DOMPurify) that tracks the full tag and event surface, rather than a hand-rolled list.
- **Validate or allowlist the value's format** where it is known, as defence in depth.
- **Set a Content-Security-Policy** that blocks inline event handlers, so a handler that slips through does not run.

## Key takeaway

An allowlist of tags fails on the tags it forgot, and SVG is a big blind spot: it brings its own elements and animation events, like `animatetransform` with `onbegin`, that a filter aimed at HTML misses. Here `<script>` was rejected but `<svg><animatetransform onbegin=alert(1)>` sailed through. Blocking or allowing by tag name does not scale to the size of the markup language; context-aware output encoding, or a real sanitiser, is what actually holds.
