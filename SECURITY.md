# Security Status — Gerdsen AI Public Website

**Last reviewed:** 2026-12-08 UTC

This is a pure static site (GitHub Pages + Cloudflare). No server-side runtime in production.

## Live Status

| Endpoint | Status | Notes |
|----------|--------|-------|
| https://gerdsen.ai/ | HTTP/2 200 | Cloudflare + GitHub Pages. Last-Modified: 2026-11-22. No response security headers (HSTS, CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy). |
| https://www.gerdsen.ai/ | HTTP/2 301 → apex | Correct redirect. |
| https://portal.gerdsen.ai/ | HTTP/2 401 | Cloudflare Access (expected healthy protected state). Has Referrer-Policy: same-origin, X-Frame-Options: SAMEORIGIN. |
| https://grumman.ai/ | HTTP/2 200 | Strong header set: HSTS preload, full CSP (frame-ancestors 'none'), COOP, CORP, Permissions-Policy, X-Content-Type-Options, Referrer-Policy: no-referrer. |
| https://status.gerdsen.ai/ | Unresolved / no public page | No public status page configured. |

## Dependabot / Security Alerts (gerdsen-ai)

**4 open Dependabot alerts**, all **development scope** (local `http-server` / related transitive deps in `package-lock.json`):

- `qs` < 6.14.1 — arrayLimit bypass (medium, GHSA-6rw7-vpxm-498p / CVE-2025-15284)
- `qs` <= 6.14.1 — comma parsing arrayLimit bypass (low, GHSA-w7fw-mjwx-w883 / CVE-2026-2391)
- `follow-redirects` <= 1.15.11 — custom auth header leak on cross-domain redirect (medium, GHSA-r4q5-vmmm-2653 / CVE-2026-40895)
- `qs` >= 6.11.1 <= 6.15.1 — stringify TypeError DoS on null/undefined in comma + encodeValuesOnly (medium, GHSA-q8mj-m7cp-5q26 / CVE-2026-8723)

**No open code-scanning or secret-scanning alerts.**
**No published repository security advisories.**

Production site has no server-side runtime; these affect only local `npm run dev` / `npx http-server`. Recommend merging Dependabot PR #12 and/or removing the unused `http-server` dependency (prefer Python `http.server` or similar for local serving).

## Portal Connection Health

`GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal` remains empty (no content beyond creation). Edge for portal.gerdsen.ai is healthy and protected by Cloudflare Access.

## Keep-awake

`GerdsenAI/GerdsenAI_KeepAwake` contains **only a LICENSE file**. No implementation.

## Code Review (full static site)

Reviewed `index.html`, `assets/js/main.js`, `assets/css/main.css`, `robots.txt`, `package.json`, workflows, and related assets.

**Positive findings:**
- Meta CSP present and correctly hashed for the single inline script (`document.documentElement.classList.add("js");` → sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk=).
- Contact form posts to Formspree over HTTPS via `fetch` with JSON; no sensitive data hardcoded.
- No `eval`, `innerHTML` with untrusted input, `document.write`, or dynamic script injection.
- Good ARIA, reduced-motion handling, skip link, semantic structure.
- Local assets only (images, videos, CSS, JS); Google Fonts allowed in CSP.
- No secrets or credentials in the repository.

**Recommendations:**
1. Configure response security headers on the Cloudflare zone for gerdsen.ai (mirror the strong set already present on grumman.ai): HSTS, CSP (including frame-ancestors), X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy, COOP/CORP as appropriate. Meta CSP is defense-in-depth but does not cover all directives.
2. Merge Dependabot PR #12 (or update/remove the local-dev dependency).
3. Consider a public status page or health endpoint if operational monitoring is desired.
4. Keep SECURITY.md updated on future reviews.

**Risk assessment:** Low for the public static site. Primary residual risks are missing response headers (clickjacking, MIME sniffing, etc.) and the development-only Dependabot alerts.
