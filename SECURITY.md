# Security Policy

## Supported Versions

The Gerdsen AI website is a static site. We apply dependency and content updates as needed.

## Reporting a Vulnerability

Please report security vulnerabilities privately to info@gerdsen.ai. We will acknowledge receipt and work to resolve confirmed issues.

## Content Security Policy

The site enforces a strict Content Security Policy. The meta element in `index.html` contains:

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none'
```

`frame-ancestors` is response-header-only; browsers ignore it in a meta policy. Production hosting should also send the equivalent `Content-Security-Policy` (or `Content-Security-Policy-Report-Only` during validation) HTTP response header so framing protection is enforced.

Other notes:

- No `'unsafe-inline'` or `'unsafe-eval'` in script-src.
- Contact form posts only to the documented Formspree endpoint allowed by `connect-src` / `form-action`.
- Inline bootstrap script is hashed; no other executable inline scripts are present.
- External resources are limited to Google Fonts (styles/fonts) and Formspree.
