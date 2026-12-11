# Security Policy and Review Notes

## Reporting

Report security issues to security@gerdsen.ai or via GitHub Security Advisories.

## 2026-12-11 Review (Gerdsen AI / Grumman AI public site)

### Live status
- **https://gerdsen.ai/** returns HTTP/2 200 via Cloudflare + GitHub Pages (last-modified ~2026-11-22). Site is healthy and serving the static content.
- Response headers on gerdsen.ai are minimal (Cloudflare defaults). No HSTS, no X-Frame-Options, no CSP in response headers (CSP exists only as a meta tag), and `Access-Control-Allow-Origin: *` is present.
- **https://grumman.ai** demonstrates the target security posture with strong headers:
  - `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`
  - Full CSP including `frame-ancestors 'none'`, `require-trusted-types-for 'script'`
  - `Cross-Origin-Opener-Policy: same-origin`
  - `Cross-Origin-Resource-Policy: same-origin`
  - `Permissions-Policy` restricting camera/mic/geo/etc.
  - `Referrer-Policy: no-referrer`
  - `X-Content-Type-Options: nosniff`

### Portal connection health
- **https://portal.gerdsen.ai/** returns HTTP/2 401 with Cloudflare Access (Bearer realm / resource_metadata). Edge is healthy and correctly protected.

### Keep-awake and status
- **https://status.gerdsen.ai** and **https://keepawake.gerdsen.ai** have no DNS resolution (connection failed). Related repositories (`GerdsenAI_KeepAwake`, `GerdsenAI-ShepherdMCP-Cloudflare-Portal`) appear empty or minimal.

### Dependabot / security alerts
4 open alerts, all **development scope** (local `http-server` / related in `package-lock.json`):
1. qs (GHSA-6rw7-vpxm-498p / CVE-2025-15284) medium — arrayLimit bypass in bracket notation
2. qs (GHSA-w7fw-mjwx-w883 / CVE-2026-2391) low — arrayLimit bypass in comma parsing
3. follow-redirects (GHSA-r4q5-vmmm-2653 / CVE-2026-40895) medium — custom auth headers leak on cross-domain redirect
4. qs (GHSA-q8mj-m7cp-5q26 / CVE-2026-8723) medium — stringify TypeError DoS on null/undefined in comma + encodeValuesOnly

Production site is pure static HTML/CSS/JS served from GitHub Pages; **runtime risk is low**. Open Dependabot PR: **#12** (Bump qs 6.14.0 → 6.14.1). Consider updating further or removing the unused `http-server` dependency (prefer Python `http.server` for local preview).

No open code scanning or secret scanning alerts.

### Code review (every line of public site)
- Static site; no server-side rendering or dynamic backend.
- CSP meta tag present with hashed inline bootstrap script, no `'unsafe-inline'` or `'unsafe-eval'`.
- `assets/js/main.js`: no `eval`, no `innerHTML` with untrusted input, proper event handling, Formspree contact form posts JSON over HTTPS with error handling.
- Accessibility: skip link, ARIA attributes, semantic structure.
- Contact form action is the expected Formspree endpoint.
- No dangerous patterns found. FontAwesome dependency is unused in source.

### Recommendations
1. Configure matching security headers on the Cloudflare zone for gerdsen.ai (HSTS, full CSP with `frame-ancestors 'none'`, COOP, CORP, Permissions-Policy, Referrer-Policy, X-Content-Type-Options). Meta CSP is defense-in-depth only; response headers are preferred.
2. Merge or update Dependabot PR #12 and consider pruning dev dependencies.
3. Restore full documentation so local regression tests (`python3 -m unittest discover -s tests`) pass (they expect this file to contain the CSP policy block and framing notes).
4. Decide on status/keep-awake subdomains or remove related empty repos.

## Recommended response headers (for Cloudflare)

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none'; object-src 'none';
```

(Note: `frame-ancestors` is response-header-only; browsers ignore it in a meta policy.)

Add HSTS, COOP, CORP, Permissions-Policy, Referrer-Policy, and X-Content-Type-Options as demonstrated on grumman.ai.
