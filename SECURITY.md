# Security Policy

## Content Security Policy

The site ships a strict Content-Security-Policy via `<meta http-equiv>` in `index.html`. The policy (meta form) is:

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io;
```

The corresponding response-header form (for deployment) additionally includes framing protection. Browsers ignore `frame-ancestors` in a meta policy; it is response-header-only:

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none';
```

- No `'unsafe-inline'` or `'unsafe-eval'`.
- The single early bootstrap inline script is hashed.
- Contact form posts only to the known Formspree endpoint.
- Styles and fonts are limited to self + Google Fonts.
- Images: self + data:.

Source tests in `tests/test_csp.py` enforce exact match between the meta policy and this document (after stripping the header-only `frame-ancestors`).

## Reporting

Report security issues to security@gerdsen.ai or via the contact form on https://gerdsen.ai/.

## Dependencies

Runtime is static HTML/CSS/JS. DevDependencies (http-server, etc.) and lockfile transitive packages (qs, follow-redirects) have open Dependabot alerts; they do not run in production. Review and update via the existing Dependabot PR(s) when convenient.

## Live status / Portal / Keep-Awake

This public marketing site does not expose portal connection health, keep-awake state, or live operational status. Those are internal to private Portal systems (see GerdsenAI-Local). No public status endpoint is present or required here.
