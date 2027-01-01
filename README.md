# Security Lab Write-ups

Documented hands-on web security labs. For each finding I record my notes, the exploitation steps, and the fix. All work is performed in isolated, disposable training environments. No third-party or production systems are involved.

**GitHub:** [@4meinn](https://github.com/4meinn)

## Write-ups

| # | Vulnerability | Platform | Difficulty |
|---|---------------|----------|------------|
| 1 | [SQL Injection: WHERE clause, hidden data](portswigger/sql-injection/01-where-clause-retrieve-hidden-data.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 2 | [SQL Injection: login bypass](portswigger/sql-injection/02-login-bypass.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 3 | [SQL Injection: UNION attack, column count](portswigger/sql-injection/03-union-determine-columns.md) | PortSwigger Web Security Academy | ![Practitioner](assets/badges/practitioner.svg) |
| 4 | [SQL Injection: UNION attack, text column](portswigger/sql-injection/04-union-find-text-column.md) | PortSwigger Web Security Academy | ![Practitioner](assets/badges/practitioner.svg) |
| 5 | [SQL Injection: UNION attack, read another table](portswigger/sql-injection/05-union-retrieve-data.md) | PortSwigger Web Security Academy | ![Practitioner](assets/badges/practitioner.svg) |
| 6 | [SQL Injection: examining the database, listing contents](portswigger/sql-injection/06-examining-db-listing-contents.md) | PortSwigger Web Security Academy | ![Practitioner](assets/badges/practitioner.svg) |
| 7 | [SQL Injection: blind, time delays](portswigger/sql-injection/07-blind-time-delays.md) | PortSwigger Web Security Academy | ![Practitioner](assets/badges/practitioner.svg) |
| 8 | [SQL Injection: blind, conditional responses](portswigger/sql-injection/08-blind-conditional-responses.md) | PortSwigger Web Security Academy | ![Practitioner](assets/badges/practitioner.svg) |
| 9 | [SQL Injection: filter bypass via XML encoding](portswigger/sql-injection/09-filter-bypass-xml-encoding.md) | PortSwigger Web Security Academy | ![Practitioner](assets/badges/practitioner.svg) |
| 10 | [Access Control: unprotected admin functionality](portswigger/access-control/10-unprotected-admin-functionality.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 11 | [Access Control: unprotected admin functionality with unpredictable URL](portswigger/access-control/11-unprotected-admin-functionality-unpredictable-url.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 12 | [Access Control: user role controlled by request parameter](portswigger/access-control/12-user-role-controlled-by-request-parameter.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 13 | [Access Control: user ID controlled by request parameter (IDOR)](portswigger/access-control/13-user-id-controlled-by-request-parameter.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 14 | [Access Control: user ID controlled by request parameter, with unpredictable user IDs](portswigger/access-control/14-user-id-controlled-by-request-parameter-with-unpredictable-user-ids.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 15 | [Access Control: user ID controlled by request parameter with data leakage in redirect](portswigger/access-control/15-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 16 | [Access Control: user ID controlled by request parameter with password disclosure](portswigger/access-control/16-user-id-controlled-by-request-parameter-with-password-disclosure.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 17 | [Access Control: URL-based access control can be circumvented](portswigger/access-control/17-url-based-access-control-can-be-circumvented.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 18 | [Access Control: method-based access control can be circumvented](portswigger/access-control/18-method-based-access-control-can-be-circumvented.md) | PortSwigger Web Security Academy | ![Practitioner](assets/badges/practitioner.svg) |
| 19 | [Access Control: multi-step process with no access control on one step](portswigger/access-control/19-multi-step-process-with-no-access-control-on-one-step.md) | PortSwigger Web Security Academy | ![Practitioner](assets/badges/practitioner.svg) |
| 20 | [Access Control: user role can be modified in user profile](portswigger/access-control/20-user-role-can-be-modified-in-user-profile.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 21 | [Access Control: insecure direct object references (IDOR)](portswigger/access-control/21-insecure-direct-object-references.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 22 | [Access Control: Referer-based access control](portswigger/access-control/22-referer-based-access-control.md) | PortSwigger Web Security Academy | ![Practitioner](assets/badges/practitioner.svg) |
| 23 | [Cross-Site Scripting: reflected XSS into HTML context with nothing encoded](portswigger/cross-site-scripting/23-reflected-xss-html-context-nothing-encoded.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 24 | [Cross-Site Scripting: stored XSS into HTML context with nothing encoded](portswigger/cross-site-scripting/24-stored-xss-html-context-nothing-encoded.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 25 | [Cross-Site Scripting: DOM XSS in document.write sink using source location.search](portswigger/cross-site-scripting/25-dom-xss-document-write-sink-location-search.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 26 | [Cross-Site Scripting: DOM XSS in innerHTML sink using source location.search](portswigger/cross-site-scripting/26-dom-xss-innerhtml-sink-location-search.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 27 | [Cross-Site Scripting: DOM XSS in jQuery anchor href attribute sink using location.search source](portswigger/cross-site-scripting/27-dom-xss-jquery-href-attribute-sink-location-search.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 28 | [Cross-Site Scripting: reflected XSS into attribute with angle brackets HTML-encoded](portswigger/cross-site-scripting/28-reflected-xss-attribute-angle-brackets-html-encoded.md) | PortSwigger Web Security Academy | ![Practitioner](assets/badges/practitioner.svg) |
| 29 | [Cross-Site Scripting: reflected XSS into a JavaScript string with angle brackets HTML encoded](portswigger/cross-site-scripting/29-reflected-xss-javascript-string-angle-brackets-html-encoded.md) | PortSwigger Web Security Academy | ![Practitioner](assets/badges/practitioner.svg) |
| 30 | [Cross-Site Scripting: reflected XSS into a JavaScript string with single quote and backslash escaped](portswigger/cross-site-scripting/30-reflected-xss-javascript-string-single-quote-backslash-escaped.md) | PortSwigger Web Security Academy | ![Practitioner](assets/badges/practitioner.svg) |
| 31 | [Cross-Site Scripting: reflected XSS into a template literal with angle brackets, single, double quotes, backslash and backticks Unicode-escaped](portswigger/cross-site-scripting/31-reflected-xss-template-literal.md) | PortSwigger Web Security Academy | ![Practitioner](assets/badges/practitioner.svg) |
| 32 | [Cross-Site Scripting: stored XSS into onclick event with angle brackets and double quotes HTML-encoded and single quotes and backslash escaped](portswigger/cross-site-scripting/32-stored-xss-onclick-event.md) | PortSwigger Web Security Academy | ![Practitioner](assets/badges/practitioner.svg) |
| 33 | [Cross-Site Scripting: stored DOM XSS](portswigger/cross-site-scripting/33-stored-dom-xss.md) | PortSwigger Web Security Academy | ![Practitioner](assets/badges/practitioner.svg) |
| 34 | [Cross-Site Scripting: reflected DOM XSS](portswigger/cross-site-scripting/34-reflected-dom-xss.md) | PortSwigger Web Security Academy | ![Practitioner](assets/badges/practitioner.svg) |
| 35 | [Cross-Site Scripting: reflected XSS with some SVG markup allowed](portswigger/cross-site-scripting/35-reflected-xss-svg-markup-allowed.md) | PortSwigger Web Security Academy | ![Practitioner](assets/badges/practitioner.svg) |
| 36 | [Cross-Site Scripting: reflected XSS in canonical link tag](portswigger/cross-site-scripting/36-reflected-xss-canonical-link-tag.md) | PortSwigger Web Security Academy | ![Practitioner](assets/badges/practitioner.svg) |
| 37 | [Path Traversal: file path traversal, simple case](portswigger/path-traversal/37-file-path-traversal-simple.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 38 | [Path Traversal: file path traversal, traversal sequences blocked with absolute path bypass](portswigger/path-traversal/38-file-path-traversal-absolute-path-bypass.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 39 | [Path Traversal: file path traversal, traversal sequences stripped non-recursively](portswigger/path-traversal/39-file-path-traversal-sequences-stripped-non-recursively.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 40 | [Path Traversal: file path traversal, traversal sequences stripped with superfluous URL-decode](portswigger/path-traversal/40-file-path-traversal-superfluous-url-decode.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 41 | [Path Traversal: file path traversal, validation of start of path](portswigger/path-traversal/41-file-path-traversal-validate-start-of-path.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 42 | [Path Traversal: file path traversal, validation of file extension with null byte bypass](portswigger/path-traversal/42-file-path-traversal-null-byte-bypass.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 43 | [Information Disclosure: information disclosure in error messages](portswigger/information-disclosure/43-information-disclosure-in-error-messages.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 44 | [Information Disclosure: source code disclosure via backup files](portswigger/information-disclosure/44-source-code-disclosure-via-backup-files.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 45 | [Information Disclosure: information disclosure on debug page](portswigger/information-disclosure/45-information-disclosure-on-debug-page.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 46 | [Information Disclosure: authentication bypass via information disclosure](portswigger/information-disclosure/46-authentication-bypass-via-information-disclosure.md) | PortSwigger Web Security Academy | ![Practitioner](assets/badges/practitioner.svg) |
| 47 | [OS Command Injection: OS command injection, simple case](portswigger/os-command-injection/47-os-command-injection-simple-case.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 48 | [OS Command Injection: blind OS command injection with time delays](portswigger/os-command-injection/48-blind-os-command-injection-time-delays.md) | PortSwigger Web Security Academy | ![Practitioner](assets/badges/practitioner.svg) |
| 49 | [OS Command Injection: blind OS command injection with output redirection](portswigger/os-command-injection/49-blind-os-command-injection-output-redirection.md) | PortSwigger Web Security Academy | ![Practitioner](assets/badges/practitioner.svg) |
| 50 | [SSRF: basic SSRF against the local server](portswigger/ssrf/50-basic-ssrf-against-localhost.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 51 | [SSRF: basic SSRF against another back-end system](portswigger/ssrf/51-basic-ssrf-against-backend-system.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 52 | [XXE: exploiting XXE using external entities to retrieve files](portswigger/xxe/52-exploiting-xxe-to-retrieve-files.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 53 | [XXE: exploiting XXE to perform SSRF attacks](portswigger/xxe/53-exploiting-xxe-to-perform-ssrf.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 54 | [XXE: exploiting XInclude to retrieve files](portswigger/xxe/54-exploiting-xinclude-to-retrieve-files.md) | PortSwigger Web Security Academy | ![Practitioner](assets/badges/practitioner.svg) |
| 55 | [XXE: exploiting XXE via image file upload](portswigger/xxe/55-exploiting-xxe-via-image-file-upload.md) | PortSwigger Web Security Academy | ![Practitioner](assets/badges/practitioner.svg) |
| 56 | [XXE: blind XXE exfiltration via malicious external DTD](portswigger/xxe/56-blind-xxe-exfiltration-via-malicious-external-dtd.md) | PortSwigger Web Security Academy | ![Practitioner](assets/badges/practitioner.svg) |
| 57 | [XXE: blind XXE data retrieval via error messages](portswigger/xxe/57-blind-xxe-data-retrieval-via-error-messages.md) | PortSwigger Web Security Academy | ![Practitioner](assets/badges/practitioner.svg) |
| 58 | [XXE: exploiting XXE to retrieve data by repurposing a local DTD](portswigger/xxe/58-exploiting-xxe-repurposing-local-dtd.md) | PortSwigger Web Security Academy | ![Expert](assets/badges/expert.svg) |
| 59 | [File Upload: remote code execution via web shell upload](portswigger/file-upload/59-rce-via-web-shell-upload.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 60 | [Business Logic: excessive trust in client-side controls](portswigger/business-logic/60-excessive-trust-in-client-side-controls.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |
| 61 | [File Upload: web shell upload via Content-Type restriction bypass](portswigger/file-upload/61-web-shell-upload-via-content-type-bypass.md) | PortSwigger Web Security Academy | ![Apprentice](assets/badges/apprentice.svg) |

## Structure

Write-ups are grouped by platform and vulnerability class. Each one follows the same format: objective, reconnaissance, exploitation, impact, and remediation.

Difficulty badges follow the PortSwigger scale: ![Apprentice](assets/badges/apprentice.svg) ![Practitioner](assets/badges/practitioner.svg) ![Expert](assets/badges/expert.svg)
