# Security Review — Gerdsen AI Public Website

**Last reviewed:** 2026-12-02 (UTC)

## Live Status

| Endpoint | Status | Notes |
|----------|--------|-------|
| https://gerdsen.ai/ | HTTP 200 | Cloudflare + GitHub Pages. Last-Modified: 2026-11-22. No response security headers (CSP meta present in HTML). |
| https://www.gerdsen.ai/ | HTTP 301 → gerdsen.ai | Correct redirect. |
| https://portal.gerdsen.ai/ | HTTP 401 | Cloudflare Access (OAuth Bearer challenge). Edge healthy and protected. |
| https://status.gerdsen.ai | No DNS | Not configured. |
| https://keepawake.gerdsen.ai | No DNS | Not configured. |
| https://grumman.ai/ | HTTP 200 | Strong header set (HSTS preload, full CSP with frame-ancestors 'none', COOP/CORP, Permissions-Policy, nosniff, no-referrer). |

## Security Alerts (gerdsen-ai)

- **Dependabot**: 4 open alerts, all **development scope** (local `http-server` / related transitive deps):
  - `qs` < 6.14.1 — arrayLimit bypass (medium)
  - `qs` <= 6.14.1 — comma parsing arrayLimit bypass (low)
  - `follow-redirects` <= 1.15.11 — custom auth header leak on cross-domain redirect (medium)
  - `qs` >= 6.11.1 <= 6.15.1 — stringify TypeError DoS on null/undefined in comma + encodeValuesOnly (medium)
- Production site is pure static HTML/JS/CSS with no server-side runtime. Risk is low.
- No open code-scanning or secret-scanning alerts.
- No published repository security advisories.
- Open Dependabot PR: #12 (qs 6.14.0 → 6.14.1). Additional bumps recommended for remaining alerts.

## Portal / Keep-Awake / Grumman AI

- **Portal**: `GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal` repository is empty. Live portal endpoint is behind Cloudflare Access (expected).
- **Keep-awake**: `GerdsenAI/GerdsenAI_KeepAwake` contains only a LICENSE file. No public subdomain.
- **Grumman AI**: No public surface or alerts exposed on gerdsen.ai. Private repos (GrummanAI-Agent, grumman-research-skills, etc.) are unrelated to this website and not exposed.

## Code Review (public static site)

Reviewed every line of `index.html`, `assets/js/main.js`, CSS, and supporting files.

- CSP meta tag present with strict policy (script-src self + exact sha256 for the tiny bootstrap inline script; no unsafe-inline/unsafe-eval).
- Contact form posts to Formspree (`https://formspree.io/f/xeozyrwa`) over HTTPS. JS uses `fetch` with JSON, no dangerous sinks (`eval`, `innerHTML` with user data, etc.).
- No secrets, API keys, or sensitive data in the repository.
- Good ARIA usage, reduced-motion handling, deferred local JS.
- `SECURITY.md` previously overwritten to PLACEHOLDER; restored here.

## Recommendations

1. Merge or extend Dependabot PR #12 and bump remaining vulnerable dev dependencies (or remove unused `http-server` if Python `http.server` is preferred).
2. Configure response security headers on the Cloudflare zone for gerdsen.ai (preferred over meta CSP for framing/HSTS/etc.):
   ```
   default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none'
   ```
   (response-header-only directives like `frame-ancestors` are ignored in meta policies; browsers ignore them in a meta policy).
3. Keep the CSP meta as defense-in-depth.
4. Portal and Keep-Awake repos remain empty/minimal — no action needed for the public site.

Production risk remains low. Site is security-minded static content.
