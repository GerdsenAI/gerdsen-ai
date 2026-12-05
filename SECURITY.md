# Security Policy

## Content Security Policy

The site enforces a strict Content Security Policy via a meta tag in `index.html`. Because some directives (notably `frame-ancestors`) are ignored by browsers when delivered in a meta element, the full recommended policy for response headers is documented below.

### Meta CSP (current, in index.html)

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io;
```

### Recommended response-header policy (includes frame-ancestors)

Browsers ignore `frame-ancestors` in a meta policy; it is response-header-only.

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none';
```

## Other Security Notes

- Contact form posts to Formspree (`https://formspree.io/f/xeozyrwa`) over HTTPS. No sensitive credentials are collected.
- Inline bootstrap script is hashed; no `unsafe-inline` or `unsafe-eval`.
- External resources limited to Google Fonts and Formspree.
- Dependabot is enabled for dependency updates (see open PRs).
- No user-generated content is rendered unsanitized.
- Videos and assets are self-hosted under `/assets/`.

## Reporting Vulnerabilities

Please report security issues privately to info@gerdsen.ai. Do not open public issues for undisclosed vulnerabilities.

Last reviewed: 2026-12-05.
