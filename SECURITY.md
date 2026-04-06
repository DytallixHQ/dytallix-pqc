# Security Policy

This repository contains post-quantum cryptographic code. Report security
issues privately.

Do not open a public GitHub issue for security vulnerabilities.

## Reporting A Vulnerability

Report vulnerabilities by sending a direct message to the maintainer on
[Discord](https://discord.gg/eyVvu5kmPG).

Include:

- the affected primitive or module
- a clear description of the issue
- reproduction steps or proof of concept when available
- your assessment of severity and exploitability
- whether you want public credit after disclosure

## Scope

The following areas are in scope:

- signature key generation, signing, and verification
- key exchange generation and encapsulation flows
- key serialization and persistence behavior
- bridge signing and replay-protection logic
- benchmarking helpers when they affect cryptographic correctness

## Disclosure

We follow responsible disclosure and ask for a reasonable window to investigate
and ship a fix before public disclosure.
