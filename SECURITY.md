# Security Policy

## Scope

Kanban-San is a static, single-file client-side application. There is no backend, no authentication, and no user data leaves the browser. The realistic attack surface is therefore small, and is limited to:

- Client-side script injection through card titles, card notes, or column names
- Malicious or corrupted data in `localStorage` causing unexpected behaviour on load
- Supply-chain risk from the Google Fonts CDN (the only external resource)

## Supported versions

The `main` branch is the only supported version. Fixes ship to `main`.

## Reporting a vulnerability

Please **do not open a public issue** for a security problem.

Use GitHub's [private vulnerability reporting](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability) on this repository, or email the address listed on the maintainer's GitHub profile.

Please include: what you found, how to reproduce it, and what an attacker could do with it. A working proof of concept is appreciated but not required.

Expect an acknowledgement within a few days. There is no bug bounty — this is a hobby project — but you will be credited in the release notes unless you'd rather not be.

## Known limitations

These are documented rather than hidden:

- **Card content is user-editable via `contenteditable`.** Rendering is escaped through `esc()`, but the escape/round-trip path between edit and re-render is not yet fully normalized. Tracked as item 5.6 in [docs/IMPROVEMENTS.md](docs/IMPROVEMENTS.md).
- **`localStorage` contents are trusted on load.** A malformed payload falls back to defaults, but the parse path deserves hardening and a schema version check. Tracked as item 0.4.
- **No Content-Security-Policy header** is set, since the app ships as a bare file. A CSP meta tag is worth adding.

Since there is no server and no shared state, exploiting any of the above generally requires an attacker to already have access to your browser or your local machine.
