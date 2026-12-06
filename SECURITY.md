# Security Review — gerdsen.ai

**Date**: 2026-12-06  
**Scope**: Public static site (GerdsenAI/gerdsen-ai), related private repos for portal / keep-awake, live status, Dependabot alerts.  
**Reviewer**: Security-minded code review of every line (index.html, assets/js/main.js, CSS, configs, tests).

## Live Status

- `https://gerdsen.ai/` returns **HTTP 200**.  
- Served via Cloudflare + GitHub Pages (x-github-request-id, Fastly cache headers present).  
- Last-modified aligns with prior merge (2026-11-22).  
- **No response-header security policies** observed (no CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, or Permissions-Policy in HTTP headers).  
- Meta CSP is present in the HTML (see below).

## Content-Security-Policy

Current meta policy (defense-in-depth; Cloudflare response headers preferred):

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none'
```

Notes:
- `frame-ancestors` is response-header-only; browsers ignore it in a meta policy.  
- No `'unsafe-inline'` or `'unsafe-eval'`.  
- Inline bootstrap script is hashed.  
- Contact form posts to Formspree (allowed in connect-src / form-action).  
- Google Fonts allowed only for styles/fonts.

Recommended response headers (Cloudflare Transform Rules or Page Rules):

- Content-Security-Policy: (the policy above)  
- Strict-Transport-Security: max-age=31536000; includeSubDomains; preload  
- X-Frame-Options: DENY  
- X-Content-Type-Options: nosniff  
- Referrer-Policy: strict-origin-when-cross-origin  
- Permissions-Policy: camera=(), microphone=(), geolocation=()

## Code Review Findings

**Positive**:
- Pure static site. No dynamic server-side code.  
- No `eval`, `innerHTML` with untrusted data, `document.write`, or other obvious XSS sinks in `assets/js/main.js`.  
- Form uses `fetch` with JSON to Formspree over HTTPS; inputs are not reflected unsafely.  
- CSP hash matches the only non-JSON inline script.  
- `tests/test_csp.py` enforces the policy and stylesheet reveal delays.  
- No secrets, API keys, or private tokens in the repository.  
- Videos and images are same-origin.

**Issues / Recommendations**:
- `SECURITY.md` was previously a placeholder; this update restores the expected documentation matching the CSP tests.  
- Dependabot PR #12 is open: bumps `qs` 6.14.0 → 6.14.1 (dev dependency of local `http-server`). Production risk is negligible (static site only). Merge for hygiene.  
- `package.json` lists `http-server` as a devDependency solely for local preview. Prefer Python's `http.server` or remove if unused to reduce alert surface.  
- Font Awesome is listed as a dependency but not referenced in the reviewed HTML/CSS/JS (dead dependency).  
- No Subresource Integrity (SRI) on the Google Fonts stylesheet (optional hardening).  
- `vercel.json` disables Vercel deployments; site is on GitHub Pages + Cloudflare. Confirm no accidental dual hosting.

## Related Repositories

| Repo | Status | Notes |
|------|--------|-------|
| `GerdsenAI-ShepherdMCP-Cloudflare-Portal` | Empty (409) | Portal connection health: no content. |
| `GerdsenAI_KeepAwake` | LICENSE only | Keep-awake: no implementation. |
| Other GrummanAI / skill repos | Private | Outside this public-site review. |

## Dependabot / Alerts

- One open Dependabot PR (#12) for `qs` (local-dev only).  
- No production runtime dependencies with known issues in the static assets.  
- GitHub Actions workflow (`.github/workflows/jekyll-gh-pages.yml`) is standard Pages deploy; permissions are scoped.

## Recommendations

1. Merge Dependabot PR #12.  
2. Configure the recommended response headers on the Cloudflare zone for `gerdsen.ai`.  
3. Consider removing unused npm dependencies (`http-server`, `@fortawesome/fontawesome-free`) if local serving uses `serve-local.sh` / Python.  
4. Keep this SECURITY.md in sync with any CSP changes (tests enforce it).  
5. For portal / keep-awake: populate or archive the empty private repos if they are no longer needed.

---

*This document is the source of truth for the public site's security posture. Review before any material change to headers, scripts, or external endpoints.*
