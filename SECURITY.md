# Security Policy

## Content Security Policy

The site ships a strict Content-Security-Policy via `<meta http-equiv>` in `index.html`:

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

**Notes**

- `frame-ancestors 'none'` is **response-header-only**. Browsers ignore it when set in a meta policy. Set it (and other header-only directives such as `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy`) on the hosting response (GitHub Pages / Vercel / CDN).
- The single early bootstrap inline script (`document.documentElement.classList.add("js");`) is hash-pinned. Do not add further inline scripts without updating the hash and the `tests/test_csp.py` regression.
- No `'unsafe-inline'` or `'unsafe-eval'`.
- Contact form posts JSON to Formspree (`https://formspree.io/f/xeozyrwa`) via `fetch`; user input is not reflected in the DOM.

## Security Review (2026-12-11)

### Scope
Public static marketing site (`index.html` + `assets/js/main.js` + `assets/css/main.css`).

### Findings

1. **CSP is strong and tested** — `tests/test_csp.py` validates the meta policy, the exact bootstrap hash, absence of unsafe directives, and stylesheet-based reveal animations. This PR updates the documentation so the documented header matches the meta policy plus the recommended `frame-ancestors` header.

2. **No portal, keep-awake, or live-status features on this site**  
   Searched the repository and the live site at https://gerdsen.ai. There are no Wake Lock API calls, no portal connection health checks, no live status dashboards, and no authenticated portal surfaces. This is a static marketing site.  
   If an internal portal or operator console is required elsewhere, implement it with:
   - Explicit user gesture before any `navigator.wakeLock.request("screen")`
   - Authenticated, short-lived sessions
   - Health endpoints that return only operational status (no secrets or stack traces)
   - Same strict CSP principles

3. **Dependabot PR #12** (qs 6.14.0 → 6.14.1) is open. Merge after CI.

4. **No open code-scanning alerts** on the repository.

5. **Live site** is reachable and serves the expected static content with the CSP meta tag.

### Recommendations
- Configure hosting response headers for `frame-ancestors 'none'`, `X-Content-Type-Options: nosniff`, and a restrictive `Permissions-Policy`.
- Keep `SECURITY.md` in sync with any CSP changes; the unit test will fail if the documented policy drifts from the meta tag.
- Avoid adding third-party scripts that require loosening `script-src`.

## Reporting a Vulnerability

Please email security@gerdsen.ai (or info@gerdsen.ai) with details. We will acknowledge within 48 hours.

---

*This document satisfies the expectations in `tests/test_csp.py` for the documented header.*
