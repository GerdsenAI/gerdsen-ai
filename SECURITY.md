# Security Review — gerdsen.ai

**Date read:** 2026-12-02  
**Scope:** Public static site at https://gerdsen.ai (GitHub Pages + Cloudflare). Related: portal connection health, keep-awake, Dependabot alerts.  
**Brand:** Gerdsen AI (owning org GerdsenAI). Grumman AI is the product brand for related work.

## Summary

Production site is pure static HTML/CSS/JS. No server-side runtime, no untrusted dynamic content, no XSS vectors identified. Primary gaps are missing response-level security headers on the Cloudflare zone and open development-only Dependabot alerts.

## Dependabot / Security Alerts

4 open alerts, all **development scope** (affect `http-server` local preview dependency and its transitive deps; not present in production):

- `qs` (GHSA-6rw7-vpxm-498p / CVE-2025-15284) — arrayLimit bypass (medium). Fixed in 6.14.1+.
- `qs` (GHSA-w7fw-mjwx-w883 / CVE-2026-2391) — comma parsing arrayLimit bypass (low). Fixed in 6.14.2+.
- `follow-redirects` (GHSA-r4q5-vmmm-2653 / CVE-2026-40895) — custom auth header leak on cross-domain redirect (medium). Fixed in 1.16.0+.
- `qs` (GHSA-q8mj-m7cp-5q26 / CVE-2026-8723) — stringify TypeError on null/undefined in comma + encodeValuesOnly (medium). Fixed in 6.15.2+.

Open Dependabot PR #12 only bumps `qs` to 6.14.1 and does not clear all alerts. Risk to production is **none** (static site). Recommendation: remove unused `http-server` and `@fortawesome/fontawesome-free` from `package.json` / lockfile (Font Awesome is not referenced in the site), or update the lockfile to patched versions and close the alerts.

No open code-scanning or secret-scanning alerts.

## Live Status

- https://gerdsen.ai → HTTP/2 200 (Cloudflare + GitHub Pages). Last-Modified: 2026-11-22 21:34:57 GMT.
- Response headers observed: no Content-Security-Policy, no Strict-Transport-Security, no X-Frame-Options, no X-Content-Type-Options, no Referrer-Policy, no Permissions-Policy. `access-control-allow-origin: *` is present (low risk for static content).
- https://www.gerdsen.ai → 301 to apex (correct).
- https://status.gerdsen.ai and https://keepawake.gerdsen.ai do not resolve (no DNS).

## Portal Connection Health

- `GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal` repository is empty (GitHub API returns 409 on tree).
- https://portal.gerdsen.ai → HTTP 401 with Cloudflare Access (`WWW-Authenticate: Bearer realm="OAuth" … resource_metadata=…`). Edge is reachable and protected. Additional headers present: `Referrer-Policy: same-origin`, `X-Frame-Options: SAMEORIGIN`. Connection health behind the auth challenge was not further verified.

## Keep-Awake

- `GerdsenAI/GerdsenAI_KeepAwake` contains only a LICENSE file. No implementation.
- https://keepawake.gerdsen.ai does not resolve.

## Code Review (every line reviewed)

Files examined: `index.html`, `assets/js/main.js`, `assets/css/main.css`, `package.json`, `package-lock.json`, workflow, tests.

- No `eval`, `new Function`, `document.write`, `innerHTML` / `outerHTML` with untrusted input, or dynamic script injection.
- Contact form posts JSON via `fetch` to `https://formspree.io/f/xeozyrwa` (HTTPS). Inputs are not reflected into the DOM; status messages are static strings.
- Inline bootstrap script `document.documentElement.classList.add("js");` is allowed by the meta CSP via exact SHA-256 hash. No `'unsafe-inline'` or `'unsafe-eval'`.
- All other scripts are local (`assets/js/main.js`, deferred). Styles and fonts limited to self + Google Fonts. Images self + data:.
- No secrets, API keys, or sensitive data in the public repository.
- `@fortawesome/fontawesome-free` is listed in `package.json` but unused in the site.

## Content-Security-Policy

Meta tag (defense-in-depth) is present in `index.html`:

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io;
```

Recommended **response header** (Cloudflare) — note that `frame-ancestors` is response-header-only; browsers ignore it in a meta policy:

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none';
```

Also recommended on the zone: HSTS (`max-age=63072000; includeSubDomains; preload`), `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer` or `same-origin`, `Permissions-Policy` restrictions, and `X-Frame-Options: DENY` (or rely on `frame-ancestors`).

## Recommendations

1. Configure the Cloudflare response security headers listed above for the gerdsen.ai zone (preferred over meta CSP alone).
2. Resolve or dismiss the development-only Dependabot alerts (merge a complete update or remove unused npm deps). Open PR #12 is insufficient by itself.
3. Populate or archive the empty Portal and KeepAwake repositories if they are no longer needed.
4. Keep this file updated after any material change to headers, dependencies, or architecture.

Source lines used: live header inspection 2026-12-02, GitHub Dependabot API, repository tree, and full source review of the files above.
