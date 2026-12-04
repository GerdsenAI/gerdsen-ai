# Security Policy

## Content Security Policy

The site ships a strict Content-Security-Policy via `<meta http-equiv>` in `index.html`:

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io;
```

Recommended additional directives that can only be enforced via response headers (browsers ignore them in a meta policy):

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none';
```

`frame-ancestors` is response-header-only. Browsers ignore it in a meta policy. GitHub Pages / Cloudflare should be configured to emit the full policy (or at least the framing directive) as a response header when possible.

No `'unsafe-inline'` or `'unsafe-eval'` in script-src. The single inline bootstrap script is hash-pinned.

## Other Controls

- Contact form posts only to the known Formspree endpoint; CSP `connect-src` / `form-action` restrict it.
- Static site; no server-side runtime in production.
- Local regression tests in `tests/test_csp.py` enforce the meta policy and the documented header form.

## Reporting

Please open a private security advisory or contact info@gerdsen.ai for vulnerabilities.

## Status

Live site (gerdsen.ai) is served via GitHub Pages + Cloudflare. Dependabot alerts exist on transitive development dependencies in package-lock.json (qs, follow-redirects); they do not affect the static production assets but should be resolved.
