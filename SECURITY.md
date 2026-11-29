# Security Review — Gerdsen AI Public Site

**Last reviewed:** 2026-11-29 (follow-up)

## Scope
Public static site at https://gerdsen.ai (GitHub Pages + Cloudflare). Related: portal.gerdsen.ai, status.gerdsen.ai, keepawake.gerdsen.ai, grumman.ai, and associated repositories.

## Live Status (2026-11-29)
- **https://gerdsen.ai/** → HTTP/2 200 via Cloudflare + GitHub Pages. Healthy.
  - Headers present: `access-control-allow-origin: *` (GitHub Pages default), cache-control, Cloudflare ray. **Missing** production security headers: no Strict-Transport-Security, no Content-Security-Policy (response header), no X-Frame-Options, no X-Content-Type-Options, no Referrer-Policy, no Permissions-Policy.
  - Meta CSP is present in `index.html` (defense-in-depth only).
- **https://portal.gerdsen.ai/** → HTTP 401 Cloudflare Access. `WWW-Authenticate: Bearer realm="OAuth"` with resource_metadata. Edge healthy and protected. Some headers: Referrer-Policy: same-origin, X-Frame-Options: SAMEORIGIN.
- **https://status.gerdsen.ai** and **https://keepawake.gerdsen.ai** → no DNS resolution / connection failure. No public status or keep-awake endpoints configured.
- **https://grumman.ai/** → HTTP 200 with strong header set (HSTS max-age=63072000 includeSubDomains preload, tight CSP with frame-ancestors 'none' and require-trusted-types-for 'script', Permissions-Policy, Referrer-Policy: no-referrer, X-Content-Type-Options: nosniff, Cross-Origin-Opener/Resource-Policy).

## Portal Connection Health & Keep-Awake
- `GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal`: still empty repository (GitHub API returns 409 on tree).
- `GerdsenAI/GerdsenAI_KeepAwake`: still contains only LICENSE (no application code).

## Security Alerts (authenticated check)
- **Dependabot**: 4 open alerts, all **development scope** (`package-lock.json` / `http-server` local tooling):
  - qs < 6.14.1 (GHSA-6rw7-vpxm-498p / CVE-2025-15284) — arrayLimit bypass (medium)
  - qs <= 6.14.1 (GHSA-w7fw-mjwx-w883 / CVE-2026-2391) — comma parsing arrayLimit bypass (low)
  - follow-redirects <= 1.15.11 (GHSA-r4q5-vmmm-2653 / CVE-2026-40895) — custom auth header leak on cross-domain redirect (medium)
  - qs >= 6.11.1 <= 6.15.1 (GHSA-q8mj-m7cp-5q26 / CVE-2026-8723) — stringify TypeError DoS on null/undefined in comma + encodeValuesOnly (medium)
- No open code-scanning or secret-scanning alerts.
- No published repository security advisories.
- Open Dependabot PR #12 addresses one qs bump (6.14.0 → 6.14.1). Production site is pure static HTML/JS/CSS with no server-side runtime; risk is low.

## Code Review (every line of current main-branch `index.html` + `assets/js/main.js`)
Pure static site. No server-side code.

- Contact form posts to Formspree (`https://formspree.io/f/xeozyrwa`) over HTTPS via `fetch` with JSON body. Status messages are static strings (no user-controlled HTML / no innerHTML of form data). CSP allows the Formspree connect-src and form-action.
- Inline bootstrap script (`document.documentElement.classList.add("js");`) is hashed in the meta CSP (`script-src 'self' 'sha256-...'`).
- No `eval`, `innerHTML` of untrusted data, dynamic script injection, or other obvious XSS sinks.
- Particles, navigation, reveal animations, and service toggles are client-side only and safe.
- Fonts loaded from Google Fonts (allowed in CSP).
- No secrets or credentials in source.

## Recommendations
1. **Configure proper security headers on the Cloudflare zone for gerdsen.ai** (mirror the strong set on grumman.ai): HSTS, CSP response header, X-Frame-Options / frame-ancestors, X-Content-Type-Options, Referrer-Policy, Permissions-Policy. Meta CSP is defense-in-depth only.
2. Merge Dependabot PR #12 (and address remaining qs / follow-redirects alerts) or remove the unused `http-server` npm dependency if local preview uses Python `http.server` instead.
3. Restore meaningful content to this SECURITY.md (this PR does so; prior merge left only PLACEHOLDER).
4. Portal and KeepAwake repositories remain stubs; no public status/keep-awake endpoints configured.

Live checks performed 2026-11-29 ~16:17 UTC.
