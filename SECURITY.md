# Security Review

Last updated: 2026-12-05.

## Content-Security-Policy

The public site uses a meta-tag CSP for defense-in-depth. Preferred enforcement is via response headers (Cloudflare Transform Rules or equivalent).

**Note:** `frame-ancestors` is response-header-only; browsers ignore it in a meta policy.

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none'
```

The inline bootstrap script hash matches `document.documentElement.classList.add("js");`.

## Live Status (2026-12-05)

- **https://gerdsen.ai/** : HTTP/2 200 via Cloudflare + GitHub Pages. Last-Modified: Sun, 22 Nov 2026 21:34:57 GMT. Cache-Control: max-age=600. **Missing response security headers** (no CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy). Access-Control-Allow-Origin: *. Meta CSP is present.
- **https://portal.gerdsen.ai/** : HTTP 401 Cloudflare Access (WWW-Authenticate Bearer realm="OAuth", resource_metadata present). Edge healthy and protected. Headers include Referrer-Policy: same-origin, X-Frame-Options: SAMEORIGIN.
- **https://grumman.ai/** : HTTP 200 with strong headers: HSTS (max-age=63072000; includeSubDomains; preload), tight CSP (default-src 'self'; ... frame-ancestors 'none'; require-trusted-types-for 'script'), Permissions-Policy (camera/mic/geo/etc. disabled), Referrer-Policy: no-referrer, X-Content-Type-Options: nosniff, Cross-Origin-Opener/Resource-Policy.
- **https://status.gerdsen.ai** and **https://keepawake.gerdsen.ai** : no DNS resolution / connection failed.

## Portal Connection Health

`GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal` remains an empty repository (GitHub API returns 409 on tree).

## Keep-Awake

`GerdsenAI/GerdsenAI_KeepAwake` still contains only a LICENSE file (no application code).

## Dependabot / Alerts

Open Dependabot PR #12: bump `qs` 6.14.0 → 6.14.1 (transitive via local-dev `http-server`). Production site is pure static HTML/JS/CSS with no server-side runtime. Risk is low. Recommend merging or closing if unused.

No other open code scanning alerts observed on the repository.

## Code Review (every line of current main-branch assets)

- **index.html**: Static markup. Single hashed inline script for JS class. Form posts to Formspree (`https://formspree.io/f/xeozyrwa`) over HTTPS. No user-controlled HTML injection. CSP meta present and matches tests. Schema.org JSON-LD is static.
- **assets/js/main.js**: No `eval`, `innerHTML` with untrusted input, `document.write`, or dynamic script insertion. Uses `textContent`, FormData, fetch to Formspree, IntersectionObserver, canvas particles (client-only). Menu and form handling is safe. Visibilitychange for animation is fine.
- **assets/css/main.css**: Pure styles; no security issues.
- **package.json / package-lock.json**: Local-dev only (`http-server`, fontawesome). No production dependencies that execute on the static site.
- **.github/workflows/jekyll-gh-pages.yml**: Standard GitHub Pages deploy with least-privilege permissions.
- **tests/test_csp.py**: Validates CSP meta, hashed script, form destination, and this SECURITY.md documentation. Currently fails on main because SECURITY.md was a placeholder; this update restores it.

## Recommendations

1. Merge or address Dependabot PR #12.
2. Add response-level security headers on the Cloudflare zone for gerdsen.ai (mirror the strong set on grumman.ai): HSTS, CSP (including frame-ancestors), X-Content-Type-Options, Referrer-Policy, Permissions-Policy.
3. Populate or archive the empty portal and keep-awake repositories if they are no longer needed.
4. Consider a simple status page or health endpoint if live monitoring is desired.
5. Keep the meta CSP in sync with any header policy.

No high-severity issues found in the production static site code.
