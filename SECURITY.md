# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| main    | :white_check_mark: |

This is a static marketing site. There is no application runtime to patch on the production edge.

## Reporting a Vulnerability

Email info@gerdsen.ai with details. We will acknowledge within 48 hours and provide a status update within 7 days.

Do not open public issues for unpatched vulnerabilities.

## Current Security Posture (reviewed 2026-11-28)

### Live site (https://gerdsen.ai)
- HTTP/2 200 via Cloudflare + GitHub Pages.
- Meta Content-Security-Policy present (defense-in-depth):
  `default-src 'self'; script-src 'self' 'sha256-…'; style-src 'self' https://fonts.googleapis.com; … connect-src / form-action allow formspree.io`.
- No response-header CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, or Permissions-Policy observed.
- `Access-Control-Allow-Origin: *` (GitHub Pages default).
- www.gerdsen.ai correctly 301s to the apex.
- securityheaders.com grade remains F until Cloudflare headers are configured.

### Portal
- https://portal.gerdsen.ai returns HTTP 401 with Cloudflare Access (Bearer realm=OAuth, resource_metadata present). Edge is reachable and protected as expected.
- `GerdsenAI-ShepherdMCP-Cloudflare-Portal` repository is empty (409 on tree).

### Keep-awake / Status
- https://status.gerdsen.ai and https://keepawake.gerdsen.ai do not resolve (no DNS).
- `GerdsenAI_KeepAwake` contains only a LICENSE file.

### Code review (index.html + assets/js/main.js)
- Pure static site. No eval, no untrusted innerHTML/outerHTML, no document.write, no dynamic script injection of user data.
- Contact form posts to Formspree over HTTPS; CSP permits it.
- Inline bootstrap script is hashed in the CSP meta.
- Good ARIA, reduced-motion handling, no secrets in the repository.

### Dependabot / alerts
- Open PR #12 bumps qs 6.14.0 → 6.14.1 (local-dev http-server DoS). Production risk is low.
- No open code-scanning or secret-scanning alerts.
- No published repository security advisories.

### Recommendations
1. Merge Dependabot PR #12 (or drop the unused http-server devDependency).
2. Configure Cloudflare security headers on the gerdsen.ai zone to match the strong set on grumman.ai (HSTS with preload, CSP response header with frame-ancestors 'none', X-Content-Type-Options, Referrer-Policy, Permissions-Policy).
3. Keep the meta CSP as defense-in-depth.
4. Portal and Keep-Awake remain stubs; no public status or keep-awake endpoints are configured.

Live checks: 2026-11-28 ~23:12 UTC.
