# Security Policy

## Supported Versions

The live site at https://gerdsen.ai is the production deployment of the static content on the `main` branch of this repository.

## Reporting a Vulnerability

Email info@gerdsen.ai with details. Do not open public issues for undisclosed vulnerabilities.

## Content Security Policy

The site ships a Content-Security-Policy via `<meta http-equiv>` for defense-in-depth. Preferred enforcement is via response headers (Cloudflare Transform Rules or similar). `frame-ancestors` is response-header-only; browsers ignore it in a meta policy.

Documented policy (response headers should match this, including the frame-ancestors directive):

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none'
```

## Security Review Notes (2026-12-05)

### Live status
- https://gerdsen.ai returns HTTP 200.
- Served via Cloudflare + GitHub Pages.
- CSP meta tag present and matches the hash of the early bootstrap script.
- No HSTS, X-Content-Type-Options, X-Frame-Options, or Referrer-Policy observed in response headers.
- `access-control-allow-origin: *` is present.

### Security alerts
- Open Dependabot PR #12: bump `qs` 6.14.0 → 6.14.1 (dev dependency of local `http-server`). Production site is pure static; risk is limited to local development. Recommend merge.

### Portal connection health
- `GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal` repository is empty.

### Keep-awake
- `GerdsenAI/GerdsenAI_KeepAwake` exists (private) and previously contained only a LICENSE file.

### Code review (every line of public site)
- Static HTML/CSS/JS only. No server-side code.
- Contact form posts JSON to Formspree (`https://formspree.io/f/xeozyrwa`) over HTTPS; CSP `connect-src` and `form-action` allow it.
- Early inline script is hashed (`sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk=`). No `unsafe-inline` or `unsafe-eval`.
- No `eval`, `innerHTML` with untrusted data, or dynamic script loading observed in `assets/js/main.js`.
- External resources limited to Google Fonts (stylesheet + font files) and Formspree.
- Tests in `tests/test_csp.py` enforce the CSP hash, resource allowances, and this documentation.

### Recommendations
1. Merge Dependabot PR #12.
2. Configure Cloudflare security headers (HSTS, X-Content-Type-Options: nosniff, Referrer-Policy: strict-origin-when-cross-origin, Permissions-Policy, and the full CSP including `frame-ancestors 'none'`).
3. Consider removing the unused `@fortawesome/fontawesome-free` and `http-server` dependencies if local preview uses Python `http.server`.
4. Add a honeypot field or rate-limiting note for the Formspree form.
5. Update `sitemap.xml` lastmod dates.

Last reviewed: 2026-12-05.
