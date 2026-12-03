# Security Policy and Review Notes

This is a static GitHub Pages + Cloudflare site. Production has no server-side runtime.

## Reporting

Please report security issues to info@gerdsen.ai.

## Current Review (2026-12-03)

### Live status
- **https://gerdsen.ai/** → HTTP/2 200 via Cloudflare + GitHub Pages.
  - Last-Modified: Sun, 22 Nov 2026 21:34:57 GMT (post-PR #16).
  - Access-Control-Allow-Origin: * (GitHub Pages default).
  - **No response security headers**: missing Strict-Transport-Security, Content-Security-Policy (header), X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy.
  - Meta CSP is present (defense-in-depth).
- **https://www.gerdsen.ai/** → HTTP 301 to apex (correct).
- **https://portal.gerdsen.ai/** → HTTP 401 Cloudflare Access (WWW-Authenticate: Bearer realm="OAuth", resource_metadata present). Edge healthy and protected. Some headers: Referrer-Policy: same-origin, X-Frame-Options: SAMEORIGIN.
- **https://status.gerdsen.ai/** and **https://keepawake.gerdsen.ai/** → no DNS / connection failure.
- **https://grumman.ai/** → HTTP 200 with strong header set (HSTS preload, full CSP with frame-ancestors 'none', COOP, CORP, Permissions-Policy, X-Content-Type-Options, Referrer-Policy: no-referrer).

securityheaders.com grade for gerdsen.ai remains **F** (missing response headers).

### Dependabot / security alerts (gerdsen-ai)
4 open alerts, all **development scope** (local http-server / related):
- qs < 6.14.1 — arrayLimit bypass (medium)
- qs <= 6.14.1 — comma parsing arrayLimit bypass (low)
- follow-redirects <= 1.15.11 — custom auth header leak on cross-domain redirect (medium)
- qs >= 6.11.1 <= 6.15.1 — stringify TypeError DoS on null/undefined in comma + encodeValuesOnly (medium)

Production site is pure static HTML/JS/CSS with no server-side runtime. Risk is low. Existing Dependabot PR #12 addresses one of the qs issues; recommend merging it and updating remaining deps.

Code scanning alerts: none open.
Secret scanning alerts: none open.

### Portal connection health
GerdsenAI-ShepherdMCP-Cloudflare-Portal: private, previously empty. No public surface.

### Keep-awake
GerdsenAI/GerdsenAI_KeepAwake: private, contains only LICENSE. No public surface or alerts.

### Grumman AI
No public surface or alerts exposed on gerdsen.ai. Private repos exist but are unrelated to this website and not exposed.

### Code review (every line)
- Static site only. No server-side code.
- Contact form posts to Formspree (https://formspree.io/f/xeozyrwa) via fetch with JSON; CSP allows it.
- Inline script limited to one hashed bootstrap (`document.documentElement.classList.add("js");`).
- No eval, no dynamic script injection, no user-controlled HTML insertion.
- Assets under /assets/. Videos and images self-hosted.
- robots.txt present (not an access control).
- Local serve via package.json http-server or serve-local.sh (Python http.server). Prefer Python for local to reduce dep surface.

### Recommended response headers (Cloudflare Transform Rules or similar; GitHub Pages alone cannot set these)
```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none'
```
Plus:
- Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
- X-Content-Type-Options: nosniff
- Referrer-Policy: no-referrer
- Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=()
- Cross-Origin-Opener-Policy: same-origin
- Cross-Origin-Resource-Policy: same-origin

Note: frame-ancestors is response-header-only; browsers ignore it in a meta policy.

### Recommendations
1. Merge Dependabot PR #12 and update remaining qs / follow-redirects to patched versions (or remove http-server if unused).
2. Configure the above security headers on the Cloudflare zone for gerdsen.ai (match grumman.ai posture).
3. Keep SECURITY.md current; the local CSP regression test expects the documented header block above.
4. No further code changes required for the static surface at this time.

Last reviewed: 2026-12-03.
