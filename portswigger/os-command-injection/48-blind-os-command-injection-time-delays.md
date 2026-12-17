# Blind OS Command Injection with Time Delays

- **Lab:** Blind OS command injection with time delays
- **Platform:** PortSwigger Web Security Academy
- **Category:** OS Command Injection (OWASP A03:2021, Injection; CWE-78), blind, confirmed by time delay
- **Difficulty:** Practitioner
- **Tool:** Burp Suite Community (Repeater)
- **URL:** https://portswigger.net/web-security/os-command-injection/lab-blind-time-delays

## Environment & Scope

Isolated training lab on PortSwigger's Web Security Academy. Each lab runs on a dedicated, disposable instance tied to my own account. No third-party or production systems were involved.

## Objective

The feedback form runs a shell command on the back-end to send the submitted feedback as mail, embedding the form fields into that command. The command's output is never returned in the HTTP response, so any injection here is blind: there is no reflected result to read. The goal is to prove OS command execution anyway, by injecting a command that makes the response hang for a measurable ten seconds.

## Reconnaissance

The "Submit feedback" page sends a POST request:

```
POST /feedback/submit
Content-Type: application/x-www-form-urlencoded

csrf=<token>&name=metin&email=metinsen@metinsen.de&subject=test&message=test
```

The response is an empty JSON object, `{}`, with no stock figure or command output of any kind. That matters: even if a command runs, its output will not come back, so the simple-case trick of reading the result in the response does not apply. Confirmation needs a side effect that is observable without any output, and the simplest is timing: inject a command that blocks for a known duration and watch the response time.

## Exploitation

### Step 1: Inject a time-delay command

I sent the request to Repeater and appended a shell payload to the `email` parameter, keeping the real address in front of it:

```
email=metinsen@metinsen.de||ping+-c+10+127.0.0.1||
```

In the raw body the `@` is URL-encoded as `%40`. The `||` operator runs the next command when the preceding one finishes or fails, so after the mail command deals with the address, `ping -c 10 127.0.0.1` runs. That sends ten packets to loopback at roughly one per second, blocking the process for about ten seconds. The trailing `||` absorbs whatever the application appends after the email value, so the line stays syntactically valid.

### Step 2: Measure the delay

The unmodified request returned instantly. With the payload, the response took about ten seconds before coming back with the same empty `{}` body. The delay is the whole signal: nothing is printed, but the back-end clearly executed the injected `ping`. The lab registered as solved.

## Impact

Blind does not mean harmless. The injected command runs with the application's privileges exactly as in the non-blind case; the only difference is that an attacker confirms and steers it through side effects rather than by reading the response. A controllable ten-second delay is the foothold: from here the same injection can time out true or false conditions to extract data one bit at a time, redirect command output into a file served by the web root, or open an out-of-band channel over DNS or HTTP. Reliable execution is reliable execution whether or not the output is visible.

## Remediation

- **Do not pass user input to a shell.** Send mail through a mail library or API that takes the address and body as data, not by building and running a shell command. This removes the vulnerability class and is the root-cause fix.
- **If a command is unavoidable, invoke it without a shell,** passing each argument as a separate array element directly to the OS so that `|`, `||`, `&`, `;` and backticks are never interpreted.
- **Validate each field against its expected format** as defence in depth, for example rejecting an `email` value that is not a well-formed address.

## Key takeaway

The feedback handler shelled out and returned nothing, so the injection was blind. Appending `||ping -c 10 127.0.0.1||` to the email made the response hang for ten seconds, proving execution through timing alone. Invisible output is not safety: keep user input out of shells, and pass arguments as an array so metacharacters carry no meaning.
