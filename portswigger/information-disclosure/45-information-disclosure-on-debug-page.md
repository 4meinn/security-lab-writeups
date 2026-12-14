# Information Disclosure on Debug Page

- **Lab:** Information disclosure on debug page
- **Platform:** PortSwigger Web Security Academy
- **Category:** Information Disclosure (OWASP A05:2021, Security Misconfiguration), exposed debug page
- **Difficulty:** Apprentice
- **Tool:** Web browser (DevTools)
- **URL:** https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-on-debug-page

## Environment & Scope

Isolated training lab on PortSwigger's Web Security Academy. Each lab runs on a dedicated, disposable instance tied to my own account. No third-party or production systems were involved.

## Objective

A debug page left in the application dumps its runtime environment, a phpinfo-style listing of every PHP setting and environment variable. One of those variables, `SECRET_KEY`, is a sensitive application secret. The page is not linked in the interface, but its location is given away in the page source. This is information disclosure through a debug page left reachable in production. The goal is to read the `SECRET_KEY` value.

## Reconnaissance

The debug page is not in the navigation, but a reference to it sits in the page source, pointing at a CGI script:

```
/cgi-bin/phpinfo.php
```

Browsing there returned a full phpinfo dump: PHP configuration, loaded modules, and, under Environment, every environment variable the process runs with.

## Exploitation

### Step 1: Open the debug page

I loaded `/cgi-bin/phpinfo.php` and went to the Environment table, which lists the process's variables and their values.

### Step 2: Read SECRET_KEY

Among the environment variables was the application secret:

```
SECRET_KEY    lz2wl7nurmsgcttwf7klza8h0zj6swea
```

I submitted that value and the lab registered as solved. The same page also exposed the OS user (`carlos`), the home directory and the script path, more than enough to profile the host. The value is from a disposable lab instance and is already dead.

## Impact

A phpinfo or debug page in production is a wholesale leak: it prints the full configuration and, as here, the process environment, where secrets such as `SECRET_KEY`, database URLs and API keys commonly live. `SECRET_KEY` in particular is typically used to sign sessions and tokens, so disclosing it can let an attacker forge them. The page needed no authentication, and its location was sitting in the page source for anyone who read it.

## Remediation

- **Remove debug and diagnostic pages from production.** A phpinfo page has no place on a live site; delete it rather than relying on it being unlinked. This is the root-cause fix.
- **Do not leave pointers to internal endpoints in the page source,** such as comments naming a debug path.
- **Keep secrets out of a place a debug page can print,** and rotate any that has been exposed, since a leaked signing key like `SECRET_KEY` can be used to forge signed data.

## Key takeaway

A debug page that prints the environment is a one-request secret dump: the source pointed at `/cgi-bin/phpinfo.php`, and its Environment table held `SECRET_KEY` in the clear. Debug and phpinfo pages do not belong in production, unlinked is not hidden, and any exposed signing secret must be rotated.
