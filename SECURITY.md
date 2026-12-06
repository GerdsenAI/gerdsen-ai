# Security Review — GERDSEN AI Website (gerdsen.ai)

**Last reviewed:** 2026-12-06 (independent live + full static code review)

## Live Status

- **https://gerdsen.ai**: HTTP 200. Pure static GitHub Pages site behind Cloudflare. CSP meta tag present and correctly hashed for the early bootstrap script. No security response headers (CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy) observed on the origin/Pages response.
- **portal.gerdsen.ai**: HTTP 401. Protected by Cloudflare Access (edge healthy; auth required). Expected for an internal portal.
- **status.gerdsen.ai / keepawake.gerdsen.ai / keep-awake.gerdsen.ai**: No DNS / no response. Repos remain empty or LICENSE-only.
- **Reference (grumman.ai)**: Strong header set present (HSTS preload, full CSP with `frame-ancestors 'none'`, COOP, CORP, Permissions-Policy, nosniff, no-referrer).

## Portal Connection Health

`GerdsenAI-ShepherdMCP-Cloudflare-Portal` repository is empty. `shepherdmcp-web` exists but is a private starter. No public health endpoint or connection-status surface on the marketing site. Portal itself is correctly gated by Cloudflare Access.

## Keep-Awake

`GerdsenAI/GerdsenAI_KeepAwake` contains only a LICENSE file. No application code or deployment artifacts. No corresponding DNS records found.

## Dependabot / Security Alerts

One open Dependabot PR (#12): bump `qs` 6.14.0 → 6.14.1 (DoS fix). Dependency is only used by the local `http-server` devDependency. Production site is pure static HTML/CSS/JS with no Node runtime. Risk to the public site is low; merge recommended for hygiene.

## Full Code Review (every line)

Reviewed `index.html`, `assets/js/main.js`, `assets/css/main.css`, tests, workflows, package.json, and related config.

- No `eval`, `innerHTML`, `document.write`, dynamic script injection, or untrusted content sinks.
- Contact form posts exclusively to `https://formspree.io/f/xeozyrwa` (HTTPS). Client-side handling uses `fetch` with JSON; no sensitive data stored in localStorage/sessionStorage.
- Inline bootstrap script is a single constant statement; CSP `script-src` uses the exact SHA-256 hash. No `'unsafe-inline'` or `'unsafe-eval'`.
- Stylesheet-based reveal delays; no inline styles.
- External resources limited to Google Fonts (preconnect + stylesheet) and Formspree — both allow-listed in CSP.
- JSON-LD is static and trusted.
- Videos and images are same-origin.
- Accessibility and reduced-motion paths are present and do not introduce security issues.

**Conclusion:** No XSS, injection, or client-side data-exposure issues found. The site is appropriately security-minded for a static marketing presence.

## Recommended Security Headers (Cloudflare)

Meta CSP cannot set `frame-ancestors` (browsers ignore it in a meta policy). Prefer response headers. Suggested policy matching the meta CSP plus framing control (response-header-only):

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none'
```

Also set:
- `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: no-referrer` (or `strict-origin-when-cross-origin`)
- `Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=()`
- `X-Frame-Options: DENY` (or rely on CSP frame-ancestors)

These can be configured on the Cloudflare zone for gerdsen.ai without code changes.

## Local Regression

```bash
python3 -m unittest discover -s tests -v
```

The CSP source tests validate the meta policy, bootstrap hash, Formspree destination, and the documented header policy above.
