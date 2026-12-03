# Security Status – gerdsen.ai

**Last reviewed:** 2026-12-03 UTC

## Live Site Status
- **https://gerdsen.ai/** → HTTP/2 200 via Cloudflare + GitHub Pages
- Last-Modified: Sun, 22 Nov 2026 21:34:57 GMT
- CSP meta tag present (defense-in-depth)
- No response-header CSP, HSTS, X-Frame-Options, X-Content-Type-Options, or Referrer-Policy observed
- Access-Control-Allow-Origin: * (GitHub Pages default)
- **https://www.gerdsen.ai/** → HTTP 301 to https://gerdsen.ai/ (correct)

## Portal Connection Health
- **https://portal.gerdsen.ai/** → HTTP 401 Cloudflare Access
  - WWW-Authenticate: Bearer realm="OAuth"
  - resource_metadata present
  - Edge healthy and protected (Referrer-Policy: same-origin, X-Frame-Options: SAMEORIGIN)
- GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal repository is empty (409 on tree)

## Keep-Awake
- GerdsenAI/GerdsenAI_KeepAwake contains only a LICENSE file
- status.gerdsen.ai and keepawake.gerdsen.ai have no DNS resolution / no response

## Grumman AI
- No public surface or alerts exposed on gerdsen.ai
- https://grumman.ai/ returns 200 with strong header set (HSTS preload, full CSP with frame-ancestors 'none', COOP, CORP, Permissions-Policy, X-Content-Type-Options, Referrer-Policy: no-referrer)
- Related private repos (Orin-Camera-Lab, research skills, etc.) are out of scope for this public static site

## Dependabot / Security Alerts
- Open Dependabot PR #12: Bump qs from 6.14.0 to 6.14.1 (local-dev http-server)
- Alerts are development-scope only; production site is pure static HTML/JS/CSS with no server-side runtime
- Risk to production is low
- No open code-scanning or secret-scanning alerts observed in this pass

## Code Review (every line)
- Static site; no server-side execution
- CSP meta enforces 'self' + hash for the single inline bootstrap script; no 'unsafe-inline'/'unsafe-eval'
- main.js: no eval, no innerHTML of untrusted data, clean event handling, reduced-motion support, ARIA
- Contact form posts JSON to Formspree over HTTPS (allowed by CSP connect-src / form-action)
- No secrets, no dynamic untrusted content loading
- Tests in tests/test_csp.py validate CSP, form destination, and styling

## Recommendations
1. Merge Dependabot PR #12 (or close if http-server is intentionally unused; prefer Python http.server for local).
2. Configure Cloudflare security headers for the gerdsen.ai zone (HSTS, full CSP including frame-ancestors, X-Content-Type-Options, Referrer-Policy).
3. Restore full security documentation (this file was previously populated; currently was a placeholder).
4. Consider removing unused npm dependency if not required for local preview.

Production exposure remains low. Portal edge is correctly protected.
