# Security Review — GERDSEN AI Website (gerdsen.ai)

**Date:** 2026-12-08  
**Scope:** Public static site at https://gerdsen.ai (GitHub Pages + Cloudflare). Related surfaces: portal.gerdsen.ai, status/keepawake subdomains, GerdsenAI-ShepherdMCP-Cloudflare-Portal, GerdsenAI_KeepAwake, Grumman AI references.

## Live Site Status
- **https://gerdsen.ai/** returns HTTP/2 200 via Cloudflare + GitHub Pages. Pure static HTML/CSS/JS (index.html + assets). No server-side runtime. Last-Modified: 2026-11-22.
- **Meta CSP** present (defense-in-depth).
- **No response-level security headers** observed (curl -I):
  - Missing: Content-Security-Policy (header), Strict-Transport-Security, X-Frame-Options / frame-ancestors, X-Content-Type-Options, Referrer-Policy, Permissions-Policy, Cross-Origin-Opener-Policy, etc.
- securityheaders.com grade remains low (F) due to missing headers. Primary remaining gap.

## Recommended response-header-only CSP
Browsers ignore frame-ancestors in a meta policy; it is response-header-only. Configure this (or stronger) at the Cloudflare zone:

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none'
```

## Code Review (every line of current main-branch assets)
- **index.html**: Static markup. Single inline script (`document.documentElement.classList.add("js");`) covered by CSP sha256 hash. Deferred external `assets/js/main.js`. Contact form posts JSON to `https://formspree.io/f/xeozyrwa` (HTTPS). No eval, innerHTML with untrusted data, document.write, or dynamic script injection.
- **assets/js/main.js**: Client-side only (nav, smooth scroll, IntersectionObserver reveals, particles canvas, Formspree fetch). No secrets, no third-party trackers, respects prefers-reduced-motion. Form payload constructed from FormData (user-controlled but sent only to Formspree).
- **assets/css/main.css**: Pure styles; reveal animations CSS-based (CSP-compatible).
- **package.json / package-lock.json**: http-server is a local devDependency only. Not used in production.
- No XSS vectors, no sensitive data, no open redirects, no mixed content.

## Dependabot / Security Alerts (gerdsen-ai)
4 open development-scope alerts (local http-server transitive):
- qs < 6.14.1 — arrayLimit bypass (medium)
- qs <= 6.14.1 — comma parsing arrayLimit bypass (low)
- follow-redirects <= 1.15.11 — custom auth header leak on cross-domain redirect (medium)
- qs >= 6.11.1 <= 6.15.1 — stringify TypeError DoS on null/undefined in comma + encodeValuesOnly (medium)

**Open PR:** #12 (qs 6.14.0 → 6.14.1). Production risk is effectively zero (static site). Recommend merge or remove the npm dependency if Python `http.server` is preferred for local serving.

## Portal Connection Health
- **https://portal.gerdsen.ai/** returns HTTP 401 with Cloudflare Access (Bearer realm, resource_metadata). Protected and healthy.
- Repo `GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal`: still empty (GitHub API 409 on tree).

## Keep-Awake / Live Status
- **https://status.gerdsen.ai/** and **https://keepawake.gerdsen.ai/**: no DNS / no response.
- Repo `GerdsenAI/GerdsenAI_KeepAwake`: contains only LICENSE (no application code).
- No live status dashboard or keep-awake implementation present on the public site or related public surfaces.

## Grumman AI Reference
- **https://grumman.ai/** serves strong security headers (HSTS preload, tight CSP with frame-ancestors 'none' and require-trusted-types-for 'script', COOP/CORP, Permissions-Policy, nosniff, no-referrer). Model for gerdsen.ai Cloudflare configuration.

## Recommendations
1. **Configure Cloudflare zone response headers** for gerdsen.ai (Transform Rules or Pages _headers):
   - Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
   - Content-Security-Policy: (the response-header-only policy above)
   - X-Content-Type-Options: nosniff
   - Referrer-Policy: no-referrer or strict-origin-when-cross-origin
   - Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=()
   - Cross-Origin-Opener-Policy: same-origin
   - Cross-Origin-Resource-Policy: same-origin
2. Merge Dependabot PR #12 (or drop the unused http-server dependency).
3. Keep this security documentation current.
4. Portal and Keep-Awake repos remain stubs; no further action required until implementation begins.

## Conclusion
The public website is security-minded (strict meta CSP, no dynamic code risks, Formspree over HTTPS). The outstanding items are Cloudflare response headers and the low-risk development Dependabot alerts. No new code vulnerabilities found.
