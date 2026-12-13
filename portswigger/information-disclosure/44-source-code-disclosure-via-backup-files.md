# Source Code Disclosure via Backup Files

- **Lab:** Source code disclosure via backup files
- **Platform:** PortSwigger Web Security Academy
- **Category:** Information Disclosure (OWASP A05:2021, Security Misconfiguration), exposed backup files
- **Difficulty:** Apprentice
- **Tool:** Web browser
- **URL:** https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-via-backup-files

## Environment & Scope

Isolated training lab on PortSwigger's Web Security Academy. Each lab runs on a dedicated, disposable instance tied to my own account. No third-party or production systems were involved.

## Objective

The site leaves a backup of a source file reachable over the web, in a directory that `robots.txt` points straight at. The backup is served as text rather than executed, so its contents, the application's source, are readable, and that source has database credentials hard-coded in it. This is information disclosure through an exposed backup file. The goal is to recover the hard-coded database password.

## Reconnaissance

`robots.txt` names a directory the site would rather crawlers left alone:

```
User-agent: *
Disallow: /backup
```

A `Disallow` entry is not access control, it is a signpost. Browsing to `/backup` returned a directory listing with one file:

```
Index of /backup
ProductTemplate.java.bak   1647B
```

A `.bak` file is not mapped to the application runtime, so instead of executing, the server hands it back as plain text, source code included.

## Exploitation

### Step 1: Read the leaked source

Opening `/backup/ProductTemplate.java.bak` returned the Java source. It builds a database connection with the parameters inline:

```java
ConnectionBuilder connectionBuilder = ConnectionBuilder.from(
    "org.postgresql.Driver",
    "postgresql",
    "localhost",
    5432,
    "postgres",
    "postgres",
    "mfen16a961bj0hqosori7gk0sp67jck3"
).withAutoCommit();
```

### Step 2: Submit the hard-coded password

The last argument is the database password, written into the source: `mfen16a961bj0hqosori7gk0sp67jck3`. I submitted it and the lab registered as solved. The credential is from a disposable lab instance and is already dead.

## Impact

Two mistakes compound here. First, a backup file left in the web root is served as text, so anyone can read the source, and `robots.txt` advertised exactly where to look. Second, the source carries a plaintext database password, so reading the file hands the credential over directly. Source disclosure on its own exposes logic, routes and other secrets; with a hard-coded database password in it, the attacker reaches the database.

## Remediation

- **Keep backup and temporary files out of the web root entirely.** A `.bak`, `.old`, `.zip` or editor swap file anywhere the server will serve it is a disclosure; they do not belong in a web-reachable directory. This is the root-cause fix.
- **Disable directory listings, and do not rely on `robots.txt` to hide anything;** its `Disallow` entries only tell an attacker where to look.
- **Do not hard-code secrets in source.** Load the database password from configuration or a secrets manager, and rotate any credential that has been exposed.

## Key takeaway

A backup file in the web root is source disclosure waiting to happen: `robots.txt` pointed at `/backup`, `ProductTemplate.java.bak` was served as text, and the source had the database password written into it. Keep backups out of the web root, never treat `robots.txt` as a control, and never hard-code secrets in code.
