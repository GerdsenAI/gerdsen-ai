# Security Policy

## Content Security Policy

The site enforces a strict Content-Security-Policy via both a `<meta>` element and the response header.

Response header (authoritative for all directives):

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none';
```

The `frame-ancestors` directive is response-header-only. Browsers ignore it in a meta policy.

Inline scripts are limited to the exact early bootstrap (`document.documentElement.classList.add("js");`) covered by the SHA-256 hash. No `'unsafe-inline'` or `'unsafe-eval'`.

External resources are restricted to Google Fonts (styles/fonts) and Formspree (form submissions and connect).

## Reporting a Vulnerability

Please report security issues privately to info@gerdsen.ai. Do not open public issues for undisclosed vulnerabilities.

## Other Controls

- Contact form posts to Formspree (`https://formspree.io/f/xeozyrwa`) with JSON payload; no server-side processing on this static site.
- No third-party scripts.
- Static assets only; no user-generated content rendering.
- Tests in `tests/test_csp.py` enforce the policy and hash stay in sync with the source.
