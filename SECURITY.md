# Security Review — gerdsen.ai

Last updated: 2026-12-07

## Live status
- https://gerdsen.ai/ — HTTP/2 200 (Cloudflare + GitHub Pages). Last-Modified 2026-11-22.
- https://www.gerdsen.ai/ — 301 → https://gerdsen.ai/
- https://portal.gerdsen.ai/ — 401 Cloudflare Access (healthy, protected)
- https://grumman.ai/ — 200 with strong response headers (HSTS preload, full CSP including frame-ancestors 'none', COOP, CORP, Permissions-Policy, X-Content-Type-Options, Referrer-Policy: no-referrer)

## Response headers (gerdsen.ai)
GitHub Pages does not emit custom security headers by default. The site currently relies on a `<meta http-equiv="Content-Security-Policy">` for defense-in-depth.

Recommended response headers (configure on Cloudflare zone):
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
Plus: Strict-Transport-Security, X-Content-Type-Options: nosniff, Referrer-Policy, Permissions-Policy, Cross-Origin-Opener-Policy, Cross-Origin-Resource-Policy.

Note: `frame-ancestors` is response-header-only; browsers ignore it in a meta policy.

## Dependabot / alerts
- No open code-scanning or secret-scanning alerts.
- Open Dependabot PR #12: qs 6.14.0 → 6.14.1 (dev-only http-server). Production risk low (static site). Recommend merge.

## Code review summary
- Static HTML/CSS/JS only. No server-side runtime.
- Meta CSP present with matching SHA-256 for the single inline script.
- No eval, no unsafe-inline, no user-controlled HTML injection, no secrets.
- Contact form posts to Formspree over HTTPS via fetch + JSON.
- Keep-awake and Grumman AI: no public surface or alerts on this site.

## Recommendations
1. Merge Dependabot PR #12.
2. Configure the recommended response headers on the Cloudflare zone for gerdsen.ai.
3. Consider removing unused npm dependencies (http-server, @fortawesome/fontawesome-free) if not needed.
4. Keep this file updated after future reviews.
