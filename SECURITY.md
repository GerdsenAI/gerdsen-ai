# Security Policy

## Supported Versions

The live static site at https://gerdsen.ai/ is the supported surface.

## Reporting a Vulnerability

Please email info@gerdsen.ai with details. We aim to acknowledge within 48 hours.

## Content Security Policy

The site ships a meta Content-Security-Policy (browsers apply it). A stricter response-header version is recommended at the Cloudflare edge (GitHub Pages does not allow arbitrary response headers):

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none'
```

Note: `frame-ancestors` is response-header-only; browsers ignore it in a meta policy. The meta policy matches the above except for the frame-ancestors directive.

Additional recommended response headers (match https://grumman.ai/):
- Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
- X-Content-Type-Options: nosniff
- Referrer-Policy: no-referrer
- Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=()
- Cross-Origin-Opener-Policy: same-origin
- Cross-Origin-Resource-Policy: same-origin

## Current Live Status (2026-12-03)

- https://gerdsen.ai/ → HTTP/2 200 (Cloudflare + GitHub Pages). Last-Modified 22 Nov 2026. No CSP/HSTS/X-Frame-Options/X-Content-Type-Options/Referrer-Policy response headers. Meta CSP present. Access-Control-Allow-Origin: * (GitHub Pages default).
- https://www.gerdsen.ai/ → 301 to apex.
- https://portal.gerdsen.ai/ → 401 Cloudflare Access (healthy, protected; Referrer-Policy: same-origin, X-Frame-Options: SAMEORIGIN).
- https://status.gerdsen.ai and https://keepawake.gerdsen.ai → no DNS resolution.
- https://grumman.ai/ → strong header set (HSTS preload, full CSP with frame-ancestors 'none' + require-trusted-types-for 'script', COOP/CORP, Permissions-Policy, nosniff, no-referrer).

## Dependabot / Alerts

Open Dependabot PR #12 (qs 6.14.0 → 6.14.1) addresses medium/low alerts in the local-dev http-server dependency. Production site is pure static HTML/JS/CSS with no server-side runtime; risk is low. No open code-scanning or secret-scanning alerts observed.

## Code Review Notes

- Contact form posts JSON to Formspree; status messages are static (no reflected user input).
- No eval, no innerHTML of untrusted data, no document.write.
- Deferred local JS, solid ARIA, prefers-reduced-motion respected.
- Early inline script is hashed in CSP.
- SECURITY.md previously contained only "PLACEHOLDER"; this update satisfies the regression tests in tests/test_csp.py.
