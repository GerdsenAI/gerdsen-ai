# Security Policy

## Supported Versions

The live site at https://gerdsen.ai is the supported version. It is a static site with no server-side runtime in production.

## Reporting a Vulnerability

Please email security@gerdsen.ai (or info@gerdsen.ai if that is not monitored) with details. We aim to acknowledge within 72 hours.

Do not open public issues for undisclosed vulnerabilities.

## Content Security Policy

The site ships a strict CSP. The meta policy (visible in `index.html`) is:

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none';
```

**Note on frame-ancestors:** This directive is response-header-only. Browsers ignore it in a meta policy. The live site (Cloudflare in front of GitHub Pages) should set the full policy, including `frame-ancestors 'none'`, via an HTTP response header. The meta tag provides defense-in-depth for the other directives.

The early bootstrap inline script is the only inline script and is hash-pinned. There is no `unsafe-inline` or `unsafe-eval`.

## Recommended Response Headers

In addition to the CSP above, set these at the edge (Cloudflare Transform Rules, Page Rules, or Workers):

- `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy: camera=(), microphone=(), geolocation=(), interest-cohort=()`
- `X-Frame-Options: DENY` (or rely on CSP frame-ancestors)
- `Cross-Origin-Opener-Policy: same-origin`
- `Cross-Origin-Resource-Policy: same-origin`

## Contact Form

The contact form posts JSON to the existing Formspree endpoint (`https://formspree.io/f/xeozyrwa`). No secrets are embedded in client code. Formspree handles rate limiting and spam filtering.

## Portal Connection Health, Keep-Awake, and Live Status

As of the 2026-12-07 security review:

- No portal connection health check, keep-awake indicator, or live status endpoint is implemented on the public site.
- The `GerdsenAI_KeepAwake` and `GerdsenAI-ShepherdMCP-Cloudflare-Portal` repositories are empty or contain only a license.
- Any future status indicators must fetch from authenticated or public-but-non-sensitive endpoints. Never embed API keys, tokens, or internal URLs in client-side code.
- If a public status page is added, it should be static or cached, respect the CSP `connect-src`, and fail closed (show "unknown" rather than erroring open).

## Dependency Hygiene

Dev dependencies (http-server, etc.) are not shipped. Keep Dependabot enabled and review its PRs (currently PR #12 updates `qs`).

## Review Cadence

Security review of the static site is performed on changes to `index.html`, `assets/js/main.js`, CSP, or form handling. The `tests/test_csp.py` suite enforces the bootstrap hash and policy shape.
