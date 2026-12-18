# Blind OS Command Injection with Output Redirection

- **Lab:** Blind OS command injection with output redirection
- **Platform:** PortSwigger Web Security Academy
- **Category:** OS Command Injection (OWASP A03:2021, Injection; CWE-78), blind, output redirected to a web-readable file
- **Difficulty:** Practitioner
- **Tool:** Burp Suite Community (Repeater), web browser
- **URL:** https://portswigger.net/web-security/os-command-injection/lab-blind-output-redirection

## Environment & Scope

Isolated training lab on PortSwigger's Web Security Academy. Each lab runs on a dedicated, disposable instance tied to my own account. No third-party or production systems were involved.

## Objective

The feedback form runs a shell command on the back-end and returns nothing in the response, so the OS command injection here is blind. Unlike the time-delay case, the goal this time is to recover the actual output of a command, not just prove execution. The application serves user content from a writable directory, so the plan is to redirect a command's output into a file in that directory and then fetch the file over HTTP. The target command is `whoami`.

## Reconnaissance

The "Submit feedback" page sends `POST /feedback/submit` with `csrf`, `name`, `email`, `subject` and `message`, and the response is a bare `{}` with no command output, the same blind behaviour as the time-delay lab.

The useful extra detail is how images are served. Product images load through an endpoint of the form:

```
GET /image?filename=<name>
```

That endpoint reads files from the server's images directory, which on these labs is `/var/www/images/` and is writable by the application's low-privileged user. So anything written into `/var/www/images/` can be read back through `/image?filename=`. That gives a place to drop command output and a way to retrieve it.

## Exploitation

### Step 1: Redirect command output into the images directory

I sent the feedback request to Repeater and injected into the `email` parameter, redirecting `whoami` into a file under the images directory:

```
email=||whoami>/var/www/images/output.txt||
```

The `>` writes the command's standard output to `output.txt` instead of the terminal, and the surrounding `||` operators neutralise the application's own command on either side so the line stays valid. The response was the usual empty `{}`; nothing is reflected, as expected for a blind injection.

### Step 2: Read the file back through the image endpoint

I then requested the file I had just written, through the image-serving endpoint:

```
GET /image?filename=output.txt
```

The response body contained the command output:

```
peter-vmyVBl
```

That is the OS user the application runs as, the output of `whoami` captured from the back-end. Retrieving it solved the lab. The value is from a disposable lab instance.

## Impact

This is the step up from a blind time delay: not only does the command run, its output comes back in full. Any command the application user can run is now both executable and readable, turning a feedback form into an arbitrary read of command results, for example `cat` of configuration files, directory listings, or the output of internal network probes. The two ingredients that make it work, a feature that writes attacker-controlled data and a directory that is both writable and web-served, are common in real applications, which is why output redirection is a reliable fallback whenever a command result is not reflected directly.

## Remediation

- **Do not pass user input to a shell.** Perform the underlying task (sending mail here) through a library or API that takes data as parameters, so no command string is built. This removes the vulnerability class and is the root-cause fix.
- **If a command is unavoidable, invoke it without a shell,** passing each argument as a separate array element so that `|`, `||`, `&`, `;`, `>` and backticks are never interpreted.
- **Do not serve files from a writable directory.** Keep the web-served media directory read-only to the application, and serve uploads and generated files from a location that cannot be written by request-handling code, so a redirected file cannot be fetched back. This is defence in depth against the retrieval half of the attack.

## Key takeaway

The feedback handler shelled out and returned nothing, but the images directory was both writable and served through `/image?filename=`. Redirecting `whoami` into `/var/www/images/output.txt` and then fetching it returned `peter-vmyVBl`, the command output in full. Blind does not mean unreadable: keep user input out of shells, and never let request-handling code write into a web-served directory.
