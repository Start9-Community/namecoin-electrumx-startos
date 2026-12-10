# Security Policy

This policy covers the Namecoin ElectrumX StartOS package: the code in this
repository, any patches it carries, and how it configures and runs ElectrumX.

A vulnerability in ElectrumX itself belongs with its upstream project. Follow
[ElectrumX's security
policy](https://github.com/spesmilo/electrumx/security/policy) as the primary
reporting channel.

## Reporting a vulnerability

For a vulnerability in this StartOS packaging, use these private backup
contacts. Never report a vulnerability in a public issue, pull request, or
discussion:

- Email: [ctim69945@gmail.com](mailto:ctim69945@gmail.com)
- OpenPGP key: [mstrofnone's public key](https://github.com/mstrofnone.gpg)
- OpenPGP fingerprint: `B8E9 861C 8B84 BD61 0A42 848D 4091 07B0 0C16 B500`
- Optional Nostr DM: `m@testls.bit`

Encrypt sensitive email reports with the OpenPGP key when possible.

Include:

- The package version exactly as StartOS shows it, such as `1.2.3:0`.
- What an attacker gains, and what access they need to start.
- Steps to reproduce, ideally from a fresh install.
- Whether you want credit in the release notes, and the name to use.
