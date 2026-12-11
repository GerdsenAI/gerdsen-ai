# Security Review — Gerdsen AI Public Site

**Last reviewed:** 2026-12-11 (UTC)

## Scope
Public static marketing site (`https://gerdsen.ai`), related portal/status/keep-awake surfaces, and development dependencies.

## Live Status
- `https://gerdsen.ai/` → **HTTP/2 200** via Cloudflare + GitHub Pages.
- Last-Modified: Sun, 22 Nov 2026 21:34:57 GMT.
- Meta Content-Security-Policy is present and restrictive (see below).
- **No response-level security headers** observed: missing CSP (as header), HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy.
- `access-control-allow-origin: *` (GitHub Pages default; low impact on pure static).
- `https://www.gerdsen.ai/` correctly 301s to apex.
- `https://grumman.ai/` continues to serve strong headers (HSTS preload, tight CSP with `frame-ancestors 'none'`, COOP/CORP, Permissions-Policy, nosniff, no-referrer) — target posture for the gerdsen.ai zone.

## Portal / Keep-Awake / Status
- `https://portal.gerdsen.ai/` → **HTTP/2 401** Cloudflare Access (Bearer realm / resource_metadata). Edge is reachable and protected. Origin health behind Access not further verified.
- `GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal` remains empty (409 on tree).
- `https://status.gerdsen.ai` and `https://keepawake.gerdsen.ai` → no DNS / connection failed (unprovisioned).
- `GerdsenAI/GerdsenAI_KeepAwake` contains only a LICENSE file (no implementation).

## Dependabot / Alerts (gerdsen-ai)
4 open development-scope alerts (local `http-server` / related; production is pure static — **runtime risk low**):
1. qs GHSA-6rw7-vpxm-498p / CVE-2025-15284 (medium) — arrayLimit bypass in bracket notation.
2. qs GHSA-w7fw-mjwx-w883 / CVE-2026-2391 (low) — arrayLimit bypass in comma parsing.
3. follow-redirects GHSA-r4q5-vmmm-2653 / CVE-2026-40895 (medium) — custom auth header leak on cross-domain redirect.
4. qs GHSA-q8mj-m7cp-5q26 / CVE-2026-8723 (medium) — stringify TypeError DoS on null/undefined in comma + encodeValuesOnly.

Open Dependabot PR: **#12** (qs 6.14.0 → 6.14.1). Recommend merging or removing the unused `http-server` dependency (Python `http.server` via `serve-local.sh` is preferred).

No open code-scanning or secret-scanning alerts. No published repository security advisories.

## Code Review (line-by-line, main branch)
Pure static HTML/CSS/JS. No server-side runtime.

**index.html**
- Meta CSP present and covers the single inline bootstrap script via hash (`sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk=`).
- Contact form posts to `https://formspree.io/f/xeozyrwa` (HTTPS). No secrets.
- JSON-LD is static.

**assets/js/main.js**
- Client-side only: nav, smooth scroll, IntersectionObserver reveals, service accordion, Formspree fetch, canvas particles.
- No `eval`, `innerHTML` with untrusted data, `document.write`, or dynamic script injection.
- Form payload built from FormData; status messages are static strings (no reflected XSS).
- Respects `prefers-reduced-motion`.

**package.json**
- `http-server` (devDependency, unused in production).
- `@fortawesome/fontawesome-free` (dependency, unused in site markup/CSS/JS).

## Current CSP (meta)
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
Note: `frame-ancestors` is ignored in meta tags and must be set as a response header.

## Recommendations
1. **Highest priority**: Configure response security headers on the Cloudflare zone for `gerdsen.ai` (match or exceed `grumman.ai`):
   - `Content-Security-Policy` (header form, can strengthen with `frame-ancestors 'none'`)
   - `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`
   - `X-Frame-Options: DENY` (or rely on CSP frame-ancestors)
   - `X-Content-Type-Options: nosniff`
   - `Referrer-Policy: no-referrer` (or `strict-origin-when-cross-origin`)
   - `Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=()`
2. Merge Dependabot PR #12 or drop the `http-server` / `@fortawesome` dependencies.
3. Restore and keep this `SECURITY.md` current (was previously PLACEHOLDER).
4. Optional: self-host fonts to remove `fonts.googleapis.com` / `fonts.gstatic.com` from CSP.
5. Document or archive empty portal / keep-awake repos; provision or remove unresolvable subdomains.

## Residual Risk
Low. The production surface is a static marketing site with no user-controlled content injection, no secrets, and a locked-down meta CSP. Primary remaining gap is response-header hardening at the Cloudflare edge.
