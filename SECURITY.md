# Security Review — GERDSEN AI public site

**Last reviewed:** 2026-12-11 (independent re-check)

## Scope
Public static site at https://gerdsen.ai/ (GitHub Pages + Cloudflare).
Line-by-line review of `index.html`, `assets/js/main.js`, supporting configs, and live status of related endpoints.
Grumman AI private repositories and portal/keep-awake surfaces.

## Live status
- **https://gerdsen.ai/** → HTTP/2 200 via Cloudflare + GitHub Pages (Varnish). Last-Modified 2026-11-22. No CSP / HSTS / X-Frame-Options / X-Content-Type-Options / Referrer-Policy response headers observed. CSP present only as meta tag (defense-in-depth).
- **https://portal.gerdsen.ai/** → HTTP/2 401 Cloudflare Access (Bearer realm / resource_metadata). Edge healthy and protected.
- **https://status.gerdsen.ai** and **https://keepawake.gerdsen.ai** → connection failed / no resolution (503 or NXDOMAIN).

## Dependabot / security alerts
4 open alerts, all **development scope** (local `http-server` / related `qs`):
- qs GHSA-q8mj-m7cp-5q26 / CVE-2026-8723 (medium) — stringify TypeError DoS on null/undefined in comma + encodeValuesOnly.
- qs GHSA-6rw7-vpxm-498p / CVE-2025-15284 (medium) — arrayLimit bypass in bracket notation.
- qs GHSA-w7fw-mjwx-w883 / CVE-2026-2391 (low) — arrayLimit bypass in comma parsing.
- (additional related qs DoS variants).

Production site is pure static HTML/JS/CSS; no server-side query parsing. Risk is low. Prefer merging Dependabot PR #12 and/or removing the unused `http-server` / `@fortawesome/fontawesome-free` dependencies (neither is referenced in the production site).

## Portal / Keep-awake / related repos
- `GerdsenAI-ShepherdMCP-Cloudflare-Portal` remains minimal / empty of application code.
- `GerdsenAI_KeepAwake` contains only LICENSE (or equivalent).
- No public exposure of portal internals on gerdsen.ai.

## Grumman AI
No public surface or alerts exposed on gerdsen.ai. Related private repositories (GrummanAI-Agent, GrummanAI-Orin-Camera-Lab, etc.) are not served by this static site.

## Code review summary
- Static site; no dynamic user-controlled HTML generation, no `eval` / `Function`, no `innerHTML` with untrusted data.
- Contact form posts to Formspree (`https://formspree.io/f/xeozyrwa`) over HTTPS via `fetch` (allowed by CSP `connect-src` / `form-action`).
- Single inline script is the early bootstrap `document.documentElement.classList.add("js");` protected by CSP hash.
- CSP meta tag present and correctly hashed. Preferred long-term: enforce equivalent policy (plus `frame-ancestors 'none'`) as a response header on the Cloudflare zone.

## Recommended response headers (Cloudflare)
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
`frame-ancestors` is response-header-only; browsers ignore it in a meta policy.

## Recommendations
1. Merge Dependabot PR #12 (or remove the local-dev `http-server` dependency entirely if Python `http.server` is preferred).
2. Configure the above security headers (and HSTS, X-Content-Type-Options: nosniff, Referrer-Policy) on the Cloudflare zone for gerdsen.ai.
3. Keep SECURITY.md current after each material change.
4. status.gerdsen.ai and keepawake.gerdsen.ai currently do not resolve; confirm intentional or restore DNS if those surfaces are still required.

Production risk remains low. The site is appropriately security-minded for a static marketing presence.
