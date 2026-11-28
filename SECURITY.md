# Security Policy

## Supported Versions

Security fixes are applied on the `main` branch for the production site at https://gerdsen.ai/.

## Reporting a Vulnerability

Please report security issues privately to info@gerdsen.ai. Do not open public issues for vulnerabilities.

## Content Security Policy

The site ships a strict meta-tag CSP (see `index.html`). The recommended production response header (set at the edge / Cloudflare) is identical plus framing protection:

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none';
```

`frame-ancestors` is response-header-only. Browsers ignore it in a meta policy. The meta policy therefore omits it. Prefer setting the full header at the CDN/edge for clickjacking protection, HSTS, `X-Content-Type-Options: nosniff`, and `Referrer-Policy`.

Regression tests live in `tests/test_csp.py` and can be run with `python3 -m unittest tests/test_csp.py`.

## Current Review Findings (2026-11-28)

### Code review (every line of index.html + assets/js/main.js)
- No `eval`, `innerHTML` with untrusted data, `document.write`, or dynamic script insertion.
- Contact form uses `FormData` + `fetch` to the fixed Formspree endpoint (`https://formspree.io/f/xeozyrwa`). CSP `connect-src` / `form-action` restrict it.
- Inline bootstrap script is hashed; no `'unsafe-inline'` or `'unsafe-eval'`.
- Google Fonts are the only external style/font origin (explicitly allowed).
- Particle canvas and reveal animations are pure local DOM/canvas work.
- No third-party JavaScript.

### Live site (https://gerdsen.ai/)
- Returns HTTP 200. Last-Modified: 2026-11-22.
- Served via Cloudflare + GitHub Pages.
- **No security response headers** observed (CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy). Meta CSP is present and effective for most directives, but headers are stronger.

### Dependabot / alerts
- Open PR #12 bumps `qs` 6.14.0 → 6.14.1 (dev dependency of local `http-server`). Production site is pure static; risk is low. Recommend merging.
- No open code-scanning alerts.

### Portal connection health
- `GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal` is an empty repository (no commits).

### Keep-awake
- `GerdsenAI/GerdsenAI_KeepAwake` contains only a LICENSE file. No implementation.

### Live status on site
- No dynamic live status, portal health, or keep-awake indicators exist in the current site. The hero "status-line" is static marketing text ("Full-stack AI · Lafayette, LA").

## Recommendations
1. Merge Dependabot PR #12.
2. Configure the full CSP (including `frame-ancestors 'none'`) plus HSTS, `X-Content-Type-Options: nosniff`, and a restrictive Referrer-Policy as response headers on the Cloudflare zone for gerdsen.ai.
3. Populate or archive the empty Portal and KeepAwake repositories if they are no longer needed.
4. Consider removing the unused `http-server` / FontAwesome npm dependencies if local serving is done via the included `serve-local.sh` or Python `http.server`.
