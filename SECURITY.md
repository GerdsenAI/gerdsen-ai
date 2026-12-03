# Security Policy

## Content Security Policy

The site ships a strict meta Content-Security-Policy that permits only the resources actually used:

```
default-src 'self';
script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk=';
style-src 'self' https://fonts.googleapis.com;
font-src 'self' https://fonts.gstatic.com;
img-src 'self' data:;
connect-src 'self' https://formspree.io;
base-uri 'self';
form-action 'self' https://formspree.io;
frame-ancestors 'none';
```

`frame-ancestors` is response-header-only. Browsers ignore it in a meta policy. The production deployment (GitHub Pages behind Cloudflare) should therefore emit the full policy, including `frame-ancestors 'none'`, as a true HTTP response header.

## Recommended response headers

Configure Cloudflare (or equivalent) to add:

- `Content-Security-Policy`: the policy above
- `X-Frame-Options: DENY` (defense in depth)
- `X-Content-Type-Options: nosniff`
- `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=()`

## Contact form

The contact form posts JSON to the existing Formspree endpoint. No server-side secrets are present in the repository. Rate limiting and abuse protection are the responsibility of Formspree.

## Reporting

Report security issues to the repository owners via GitHub private vulnerability reporting or by email to the address listed on the site.
