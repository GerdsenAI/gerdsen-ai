# Security Review — gerdsen.ai

Last reviewed: 2026-11-30

## Live status

- **https://gerdsen.ai/** → HTTP/2 200 via Cloudflare + GitHub Pages. Site is up. Last-Modified: 2026-11-22.
- Missing response security headers (HSTS, CSP as response header, X-Frame-Options / frame-ancestors, X-Content-Type-Options, Referrer-Policy, Permissions-Policy). securityheaders.com grade remains low. Meta CSP is present (defense-in-depth).
- **https://portal.gerdsen.ai/** → HTTP 401 Cloudflare Access challenge (`www-authenticate: Bearer realm="OAuth"`). Edge is reachable and protected. Connection health behind auth not further probed.
- **https://status.gerdsen.ai/** and **https://keepawake.gerdsen.ai/** → no DNS resolution / connection failure.
- **https://grumman.ai/** → HTTP 200 with strong header set (HSTS preload, full CSP including `frame-ancestors 'none'`, COOP, CORP, Permissions-Policy, X-Content-Type-Options, Referrer-Policy: no-referrer).

## Portal / Keep-Awake repositories

- `GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal`: empty repository (409 on tree).
- `GerdsenAI/GerdsenAI_KeepAwake`: contains only a LICENSE file.

## Alerts / Dependabot

- No published repository security advisories.
- Open Dependabot PR: [#12 Bump qs from 6.14.0 to 6.14.1](https://github.com/GerdsenAI/gerdsen-ai/pull/12) (local-dev `http-server` / `qs` DoS issues). Production site is pure static HTML/JS/CSS with no server-side runtime; risk is low.
- No open code-scanning or secret-scanning alerts observed in this pass.

## Code review summary

Full review of `index.html`, `assets/js/main.js`, `assets/css/main.css`, and related files:

- Pure static site. No server-side code.
- Contact form posts to Formspree (`https://formspree.io/f/xeozyrwa`) over HTTPS with JSON payload. No sensitive data stored.
- No `eval`, `innerHTML` with untrusted input, `document.write`, or other dangerous sinks.
- Inline bootstrap script is hashed in CSP (`sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk=`). No `'unsafe-inline'` or `'unsafe-eval'`.
- Good ARIA, reduced-motion handling, deferred local JS.
- No secrets or sensitive data in the repository.
- `robots.txt` is not an access control.

### Content-Security-Policy (meta + recommended response header)

The meta policy is:

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io;
```

Recommended response-header CSP (adds framing control; `frame-ancestors` is response-header-only — browsers ignore it in a meta policy):

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none';
```

## Grumman AI

No public surface or security alerts exposed on gerdsen.ai. Private repos (e.g. GrummanAI-Agent, research skills) are out of scope for this public static site.

## Recommendations

1. Merge Dependabot PR #12.
2. Configure proper security response headers on the Cloudflare zone for gerdsen.ai (HSTS, CSP header with `frame-ancestors 'none'`, X-Content-Type-Options, Referrer-Policy, Permissions-Policy).
3. Consider removing the unused `http-server` npm dependency if local preview uses Python `http.server`.
4. Populate or remove the empty portal and keep-awake repositories if they are no longer needed.

No new high-severity issues found in this review pass.
