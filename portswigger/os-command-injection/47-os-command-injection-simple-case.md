# OS Command Injection, Simple Case

- **Lab:** OS command injection, simple case
- **Platform:** PortSwigger Web Security Academy
- **Category:** OS Command Injection (OWASP A03:2021, Injection; CWE-78)
- **Difficulty:** Apprentice
- **Tool:** Burp Suite Community (Repeater)
- **URL:** https://portswigger.net/web-security/os-command-injection/lab-simple

## Environment & Scope

Isolated training lab on PortSwigger's Web Security Academy. Each lab runs on a dedicated, disposable instance tied to my own account. No third-party or production systems were involved.

## Objective

The product stock checker runs a shell command on the back-end, embedding the user-supplied `productId` and `storeId` as arguments to a stock-report script. Because that input reaches the shell without sanitisation, a shell metacharacter can append an attacker-controlled command. The goal is to run `whoami` and read the name of the OS user the application runs as.

## Reconnaissance

The product page has a "Check stock" feature that sends a POST request:

```
POST /product/stock
Content-Type: application/x-www-form-urlencoded

productId=1&storeId=1
```

The response is a bare stock number returned as `text/plain`, not a rendered page. That shape, a raw value with no surrounding markup, is a strong hint that the figure comes straight from a back-end command such as `stockreport.pl <productId> <storeId>` rather than from a database query inside a template. If those arguments are passed to a shell unquoted, the endpoint is injectable.

## Exploitation

### Step 1: Inject a shell separator

I sent the `POST /product/stock` request to Repeater and changed the `storeId` parameter to carry a pipe followed by my own command:

```
productId=1&storeId=1|whoami
```

The `|` ends the stock script's argument and pipes its output into `whoami`. `whoami` ignores that input and simply prints the current user, which is returned in the HTTP response in place of the stock figure.

### Step 2: Read the command output

The response confirmed arbitrary command execution:

```
HTTP/2 200 OK
Content-Type: text/plain; charset=utf-8
Content-Length: 13

peter-LcK6l9
```

Instead of a stock count, the body held the OS username `peter-LcK6l9`, the output of `whoami`. The lab registered as solved. The value is from a disposable lab instance.

## Impact

Running arbitrary operating-system commands as the application's user is one of the most severe outcomes in web security. `whoami` is harmless, but the same injection point will run anything that account can: reading local files, reaching internal-only services, opening a reverse shell, or pivoting deeper into the network. A feature that looked read-only, a stock lookup, in effect handed a shell to the back-end.

## Remediation

- **Do not pass user input to a shell.** The cleanest fix is not to shell out at all: look up stock through a native database query or an internal API rather than invoking a command-line script. This removes the vulnerability class entirely and is the root-cause fix.
- **If a system command is unavoidable, call it without a shell.** Pass the arguments as a parameter array directly to the OS (for example `execFile`-style APIs) so no shell parses the string and metacharacters such as `|`, `;` and `&` carry no special meaning.
- **Validate input against a strict allowlist** as defence in depth. Here `productId` and `storeId` are integers, so reject any value that is not purely numeric. This backs up the primary control rather than replacing it.

## Key takeaway

The stock checker built a shell command from unsanitised input, so `1|whoami` in `storeId` ran my own command and the response returned `peter-LcK6l9` instead of a stock number. User input must never reach a shell: call an API or pass arguments as an array, and keep allowlist validation as a backstop.
