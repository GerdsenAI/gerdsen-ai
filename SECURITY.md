# Security Review – gerdsen.ai (2026-12-07)

## Scope
Public static site at https://gerdsen.ai (GitHub Pages + Cloudflare). Related private repos checked for portal connection health, keep-awake, and live status features.

## Live Site Status
- HTTP 200, served via Cloudflare / GitHub Pages.
- Last-modified: 2026-11-22 (matches merged security PR #16).
- **No response-header security policies observed**: missing Content-Security-Policy, Strict-Transport-Security, X-Frame-Options / frame-ancestors, X-Content-Type-Options, Referrer-Policy, Permissions-Policy.
- CSP is present only as a `<meta http-equiv>` tag (defense-in-depth).
- `access-control-allow-origin: *` (acceptable for pure static content).

## Code Review (every line of index.html, main.js, main.css, workflows)
- **CSP meta** (index.html): Strict policy. `script-src 'self' 'sha256-...'` covers the single early bootstrap inline script. No `'unsafe-inline'`, no `'unsafe-eval'`. `connect-src` / `form-action` limited to self + formspree.io. Matches the intent of tests/test_csp.py.
- **JavaScript** (assets/js/main.js): Clean. No `eval`, `innerHTML`, `document.write`, or dynamic script insertion. Form handling uses `FormData` + `JSON.stringify` to Formspree over HTTPS. Status messages use `textContent`. Event listeners are properly scoped. Particles canvas is local-only.
- **Contact form**: Posts to `https://formspree.io/f/xeozyrwa`. No secrets in client code.
- **Inline script**: Only `document.documentElement.classList.add("js");` – correctly hashed.
- **Workflows**: Standard GitHub Pages Jekyll deploy. Permissions limited (contents:read, pages:write, id-token:write).
- **SECURITY.md**: Currently "PLACEHOLDER". tests/test_csp.py expects a documented response-header policy containing `frame-ancestors 'none'`. This file now provides that documentation.

## Related Repos (portal / keep-awake / status)
- `GerdsenAI-ShepherdMCP-Cloudflare-Portal`: Empty repository (409 on tree).
- `GerdsenAI_KeepAwake`: Contains only LICENSE. No implementation.
- No live status, connection health, or keep-awake indicators present on the public site.
- Open Dependabot PR #12: `qs` 6.14.0 → 6.14.1 (DoS fix). Dependency is from local `http-server` devDependency only; production site is pure static HTML/JS/CSS with no Node runtime. Low risk. Recommend merge.

## Recommendations
1. **Configure Cloudflare security headers** (preferred over meta only):
   ```
   Content-Security-Policy: default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none';
   Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
   X-Content-Type-Options: nosniff
   X-Frame-Options: DENY
   Referrer-Policy: strict-origin-when-cross-origin
   Permissions-Policy: camera=(), microphone=(), geolocation=()
   ```
   Note: `frame-ancestors` is response-header-only; browsers ignore it in meta policies.
2. Merge Dependabot PR #12.
3. Populate or archive the empty portal and KeepAwake repositories if they are no longer needed.
4. Consider removing unused `@fortawesome/fontawesome-free` dependency if not referenced.
5. Run `python -m unittest tests/test_csp.py` locally to confirm CSP regressions remain green after this documentation update.

## Residual Risk
Low. Static site, no user-generated content rendered, form handled by Formspree, strong client-side CSP. Primary gap is missing server-side security headers on the Cloudflare zone.
