# Security Review — Gerdsen AI Public Surfaces (2026-12-09)

## Live Status

| Surface | Status | Notes |
|---------|--------|-------|
| https://gerdsen.ai/ | 200 | GitHub Pages + Cloudflare. Last-Modified 22 Nov 2026. Meta CSP present. **No response-level security headers.** ACAO: * |
| https://grumman.ai/ | 200 | Strong headers: HSTS preload, full CSP (`frame-ancestors 'none'`), COOP, CORP, Permissions-Policy, X-Content-Type-Options, Referrer-Policy: no-referrer |
| https://portal.gerdsen.ai/ | 401 | Cloudflare Access (Bearer / OAuth). Healthy and protected. |
| https://status.gerdsen.ai | NXDOMAIN / fail | No resolution |
| https://keepawake.gerdsen.ai | NXDOMAIN / fail | No resolution |

## Meta CSP (gerdsen.ai)
```
default-src 'self';
script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk=';
style-src 'self' https://fonts.googleapis.com;
font-src 'self' https://fonts.gstatic.com;
img-src 'self' data:;
connect-src 'self' https://formspree.io;
base-uri 'self';
form-action 'self' https://formspree.io;
```
(Defense-in-depth only. Response headers preferred.)

## Code Review Summary (public static site)
- Pure static HTML/CSS/JS. No `eval`, no untrusted `innerHTML`, no dynamic script sources.
- Single inline script is hashed in CSP.
- Contact form posts JSON to Formspree over HTTPS; destination restricted by CSP.
- No client-side secrets or sensitive data exposure.
- Tests enforce CSP and form action.

## Open Items
- Dependabot PR #12 (`qs` bump for local `http-server`). Low production risk; merge for hygiene.
- `GerdsenAI-ShepherdMCP-Cloudflare-Portal` repo empty.
- `GerdsenAI_KeepAwake` contains only LICENSE.
- Response security headers still missing on gerdsen.ai (recommend Cloudflare Transform Rules / Workers or equivalent).

## Recommendations
1. Merge Dependabot PR #12.
2. Add response-level headers on the Cloudflare zone for gerdsen.ai (mirror grumman.ai set where possible).
3. Populate or archive the empty portal / keep-awake repositories.
4. Keep this file updated after each security pass.
