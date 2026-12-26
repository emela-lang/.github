# Security Policy

## Reporting a vulnerability

Do not open a public issue, discussion or pull request for a vulnerability.

Open the **Security** tab of the affected repository and choose
**Report a vulnerability**. If you are not sure which repository is affected,
report it to [emela-lang/emela](https://github.com/emela-lang/emela/security/advisories/new).

Include the affected version (`emela --version`), the steps to reproduce it,
and its impact.

## What to expect

- We acknowledge a report within 7 days.
- We agree on a disclosure date with you, at most 90 days after the report.
- We publish an advisory with the fix, and credit you unless you ask us not to.

## Supported versions

Emela is experimental. Only the latest release receives security fixes.

## Scope

In scope:

- Code execution or file access while checking, formatting or building
  untrusted source, or opening it in the language server
- Bypassing the checksum verification of Pomes, or tampering with the proxy
  or the checksum database
- Generated code that breaks a safety guarantee of the specification
- The installer, the release artifacts and the GitHub Actions we publish

Out of scope (report these as ordinary issues):

- A crash or a hang of the compiler without further impact
- What a program does when you choose to run it with `emela run`
