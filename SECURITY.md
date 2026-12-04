# Security Policy

## Content Security Policy

The public site enforces a strict Content-Security-Policy via meta tag (and should be mirrored as a response header on the edge).

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none'
```

Notes:
- `frame-ancestors 'none'` is response-header-only; browsers ignore it in a meta policy. The edge (GitHub Pages / Cloudflare / Vercel) should set the full header including this directive.
- The inline bootstrap script is hashed; no `'unsafe-inline'` or `'unsafe-eval'`.
- Contact form is restricted to Formspree.

## Review Findings (2026-12-04)

Security-minded review of every line of the public site (index.html, assets/js/main.js, assets/css/main.css, config):

- No client-side XSS vectors (no eval, innerHTML, document.write, or untrusted DOM sinks).
- Contact form uses FormData + JSON POST to Formspree; CSP connect-src and form-action correctly limit the destination.
- External resources limited to Google Fonts (preconnect + stylesheet) and Formspree.
- All media (images, video, CSS, JS) are self-hosted.
- No live status, portal connection health, or keep-awake endpoints exist on the public site (portal is a separate private local service). The hero status-line is purely cosmetic.
- GitHub code scanning: no open alerts (Advanced Security not reporting issues).
- Open Dependabot PR #12 (qs 6.14.0 → 6.14.1) should be merged for dependency hygiene.
- SECURITY.md was previously a placeholder; this update satisfies the CSP regression tests.

Report vulnerabilities to info@gerdsen.ai.
