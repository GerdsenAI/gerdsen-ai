# Security Review — Gerdsen AI Public Site

**Date**: 2026-12-07  
**Scope**: Public static site at https://gerdsen.ai/, related surfaces (portal, keep-awake, grumman.ai), Dependabot/security alerts, and full source review of `GerdsenAI/gerdsen-ai`.

This is a security-minded review of a pure static GitHub Pages + Cloudflare site. No server-side application logic exists in production.

## Live Status

- **https://gerdsen.ai/** → HTTP/2 200 via Cloudflare + GitHub Pages. Site is up. Last-Modified: Sun, 22 Nov 2026 21:34:57 GMT.
- Response security headers are **absent**: no `Strict-Transport-Security`, no `Content-Security-Policy` (response header), no `X-Frame-Options`, no `X-Content-Type-Options`, no `Referrer-Policy`, no `Permissions-Policy`, no `Cross-Origin-Opener-Policy` / `Cross-Origin-Resource-Policy`.
- A meta `Content-Security-Policy` is present in `index.html` (defense-in-depth). Browsers honor it for most directives; some (notably `frame-ancestors`) are response-header-only and are ignored in meta policies.
- `Access-Control-Allow-Origin: *` is present (GitHub Pages default).

## Portal Connection Health

- **https://portal.gerdsen.ai/** → HTTP/2 401 with Cloudflare Access (`www-authenticate: Bearer ...`). Edge is healthy and protected. No public content exposed.

## Keep-Awake

- **https://status.gerdsen.ai** and **https://keepawake.gerdsen.ai** → no DNS / connection failed.
- Related repository `GerdsenAI_KeepAwake` (if present) previously contained only a LICENSE; no live implementation observed.

## Grumman AI

- No public surface or alerts exposed on gerdsen.ai related to Grumman AI research/hardware work.
- **https://grumman.ai/** returns 200 with a strong header set:
  - `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`
  - Tight CSP including `frame-ancestors 'none'`, `require-trusted-types-for 'script'`
  - `Permissions-Policy` disabling camera/microphone/geolocation/etc.
  - `Referrer-Policy: no-referrer`
  - `X-Content-Type-Options: nosniff`
  - `Cross-Origin-Opener-Policy: same-origin`
  - `Cross-Origin-Resource-Policy: same-origin`
- Private repositories (e.g. GrummanAI-Orin-Camera-Lab, agent skills) are out of scope for this public site review.

## Dependabot / Security Alerts

- Open Dependabot PR: [#12](https://github.com/GerdsenAI/gerdsen-ai/pull/12) — bumps `qs` from 6.14.0 to 6.14.1 (local-dev `http-server` dependency only).
- Production site has **no Node runtime**. Risk of the `qs` issues is limited to local development tooling.
- Recommendation: merge #12 or remove the unused `http-server` / npm tooling if Python `http.server` is preferred for local preview.

## Code Review (every line of public source)

Files reviewed: `index.html`, `assets/js/main.js`, `assets/css/main.css`, `package.json`, `package-lock.json`, `robots.txt`, `sitemap.xml`, `_config.yml`, `CNAME`, workflow, tests.

### Findings (positive)
- Pure static HTML/CSS/JS. No server-side code, no dynamic rendering of untrusted input.
- Meta CSP is restrictive: `default-src 'self'`; `script-src 'self'` + exact SHA-256 hash of the tiny early bootstrap script (`document.documentElement.classList.add("js");`); no `'unsafe-inline'` or `'unsafe-eval'`.
- Contact form posts to `https://formspree.io/f/xeozyrwa` (HTTPS). Client-side handler uses `fetch` with JSON; CSP `connect-src` and `form-action` allow only that endpoint.
- No `eval`, `new Function`, `innerHTML` with user data, `document.write`, or other dangerous sinks.
- Particle canvas and UI interactions are local and self-contained.
- No secrets, API keys, or sensitive data in the repository.
- Inline script is hashed and appears before any other scripts; external JS is deferred.

### Observations / Minor
- `@fortawesome/fontawesome-free` is listed in `package.json` but does not appear to be referenced in the HTML/CSS. Unused dependency.
- `SECURITY.md` had been reduced to a placeholder; this update restores the review record.
- Tests in `tests/test_csp.py` expect a documented CSP header example in `SECURITY.md` that includes `frame-ancestors 'none'` (response-header-only). Current meta policy matches the rest of the documented policy.

### Recommended Response Headers (Cloudflare)

Configure these on the Cloudflare zone for `gerdsen.ai` (preferred over meta for full coverage):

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
object-src 'none';
```

Plus:

- `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: no-referrer` or `strict-origin-when-cross-origin`
- `Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=()`
- `Cross-Origin-Opener-Policy: same-origin`
- `Cross-Origin-Resource-Policy: same-origin`
- Consider removing or tightening `Access-Control-Allow-Origin: *` if not required.

Note: `frame-ancestors` is response-header-only; browsers ignore it in a meta policy.

## Recommendations

1. Merge or close Dependabot PR #12.
2. Add the response security headers above via Cloudflare (highest impact).
3. Keep the meta CSP as defense-in-depth.
4. Optionally remove unused npm dependencies if local preview is handled another way.
5. Continue periodic reviews of related private/Grumman surfaces separately.

## Local Regression

```bash
python -m unittest discover -s tests -v
```

The CSP tests validate the meta policy, script hash, form destination, and absence of unsafe-inline/eval.
