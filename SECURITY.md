# Security Review — Gerdsen AI Website (gerdsen.ai)

**Review date:** 2026-12-10 (UTC)
**Scope:** Public static site at https://gerdsen.ai/ (GitHub Pages + Cloudflare). Related surfaces: portal.gerdsen.ai, keep-awake, Grumman AI branding/repos, Dependabot alerts.

## Live Status

| Endpoint | Status | Notes |
|----------|--------|-------|
| https://gerdsen.ai/ | HTTP/2 200 | Cloudflare + GitHub Pages. Last-Modified ~2026-11-22. No response security headers (HSTS, CSP header, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy). Meta CSP present. |
| https://portal.gerdsen.ai/ | HTTP/2 401 | Cloudflare Access (Bearer / resource_metadata). Edge healthy and protected. |
| https://status.gerdsen.ai | No DNS / connection failed | |
| https://keepawake.gerdsen.ai | No DNS / connection failed | |
| https://grumman.ai/ | HTTP/2 200 | Strong headers: HSTS preload, tight CSP (require-trusted-types-for 'script'), COOP/CORP, Permissions-Policy, nosniff, no-referrer. |

## Portal / Keep-Awake / Grumman AI

- **Portal:** `GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal` is an empty repository (409 on tree). No application code exposed.
- **Keep-awake:** `GerdsenAI/GerdsenAI_KeepAwake` contains only a LICENSE file. No implementation.
- **Grumman AI:** Private repos exist (e.g. GrummanAI-Agent, grumman-research-skills, Orin-Camera-Lab, Isaac-SHim, various skills). No public surface or alerts exposed on gerdsen.ai. Branding present in Agent-Skills and related private skills.

## Dependabot / Security Alerts (gerdsen-ai)

4 open alerts, **all development scope** (local `http-server` / package-lock.json):

1. **qs** GHSA-6rw7-vpxm-498p / CVE-2025-15284 (medium) — arrayLimit bypass in bracket notation. Patched ≥6.14.1.
2. **qs** GHSA-w7fw-mjwx-w883 / CVE-2026-2391 (low) — arrayLimit bypass in comma parsing. Patched ≥6.14.2.
3. **follow-redirects** GHSA-r4q5-vmmm-2653 / CVE-2026-40895 (medium) — custom auth header leak on cross-domain redirect. Patched ≥1.16.0.
4. **qs** GHSA-q8mj-m7cp-5q26 / CVE-2026-8723 (medium) — stringify TypeError DoS on null/undefined in comma + encodeValuesOnly. Patched ≥6.15.2.

Open Dependabot PR: **#12** (Bump qs from 6.14.0 to 6.14.1). Production site is pure static HTML/JS/CSS with no server-side runtime — risk is low. Recommend merging #12 or removing the npm `http-server` dependency (serve-local.sh already uses Python http.server).

No open code-scanning alerts. No secret-scanning alerts. No published repository security advisories.

## Code Review (line-by-line, main branch)

- **index.html**: Pure static markup. CSP meta tag (defense-in-depth) with SHA-256 for inline script. Form posts to Formspree (`https://formspree.io/f/xeozyrwa`) over HTTPS. No secrets. Schema.org structured data is clean.
- **assets/js/main.js**: No `eval`, `innerHTML` with untrusted input, `document.write`, or dynamic script loading. Form submission uses `fetch` with JSON. Good ARIA, reduced-motion handling (`prefers-reduced-motion`), passive scroll listeners, IntersectionObserver for reveals. Particles canvas is local-only.
- **assets/css/main.css**: Pure styles. No `expression()`, no external resources beyond local assets. Mobile opacity / backdrop-filter fallbacks present.
- **package.json**: Only `http-server` (dev) and `@fortawesome/fontawesome-free` (likely unused in production static build). No production runtime dependencies.
- **Other**: robots.txt, sitemap.xml, CNAME clean. No GitHub Actions that execute untrusted code. Jekyll workflow is standard.

**No new exploitable issues found.** Site is security-minded for a static public marketing site.

## Recommendations

1. **Cloudflare response headers** (preferred over meta CSP): Add HSTS (preload-ready), CSP header matching the meta policy (or tighter), X-Frame-Options: DENY / frame-ancestors 'none', X-Content-Type-Options: nosniff, Referrer-Policy: no-referrer or strict-origin-when-cross-origin, Permissions-Policy.
2. Merge Dependabot PR #12 (or drop the npm dependency).
3. Keep SECURITY.md updated with periodic reviews.
4. Portal and Keep-Awake remain non-public / minimal — continue to avoid exposing internals on the public site.

## History

Prior detailed review merged via PR #16 (2026-11-09 / 2026-11-22). This document replaces the previous PLACEHOLDER and captures the 2026-12-10 follow-up.
