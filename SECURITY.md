# Security Review — Gerdsen AI Website (gerdsen.ai)

**Date:** 2026-12-09  
**Scope:** Public static site at https://gerdsen.ai/, related portal/keep-awake properties, Grumman AI surface, full code review of the repository.

## Live Status

| Endpoint | Status | Notes |
|----------|--------|-------|
| https://gerdsen.ai/ | HTTP/2 200 | Cloudflare + GitHub Pages. Last-Modified: 2026-11-22 21:34:57 GMT. `access-control-allow-origin: *`. **No response-level security headers** (CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy). Meta CSP present (see below). |
| https://portal.gerdsen.ai/ | HTTP/2 401 | Cloudflare Access (Bearer OAuth challenge). Edge healthy and protected. Headers include Referrer-Policy: same-origin, X-Frame-Options: SAMEORIGIN. |
| https://status.gerdsen.ai | No DNS | Connection failure / name not resolved. |
| https://keepawake.gerdsen.ai | No DNS | Connection failure / name not resolved. |
| https://grumman.ai/ | HTTP/2 200 | Strong header set: HSTS (max-age=63072000; includeSubDomains; preload), tight CSP (`default-src 'self'; frame-ancestors 'none'; require-trusted-types-for 'script'`), Permissions-Policy (camera/mic/geo/etc. disabled), Referrer-Policy: no-referrer, X-Content-Type-Options: nosniff, Cross-Origin-Opener/Resource-Policy. |

## Code Review (every line)

- Pure static site (GitHub Pages / Cloudflare). No server-side rendering or secrets.
- `index.html`: Contains defense-in-depth meta CSP. Single inline bootstrap script is hashed. Contact form posts to Formspree (`https://formspree.io/f/xeozyrwa`) over HTTPS. No user-controlled HTML injection. Schema.org JSON-LD is static.
- `assets/js/main.js`: Client-side only (nav, smooth scroll, IntersectionObserver reveals, FormData + fetch to Formspree, canvas particles). No `eval`, no `innerHTML` with untrusted data, no dynamic script loading. Form payload is plain JSON.
- `package.json`: Local `http-server` (devDependency only) + Font Awesome. Production deploy does not depend on npm.
- Dependabot: Open PR #12 bumps `qs` (transitive via http-server). Production risk is low (dev-only). Recommend merge.
- No API keys, tokens, or sensitive data in the public repository.
- `SECURITY.md` previously restored content; tests in `tests/test_csp.py` expect the recommended header policy documented here.

## Meta CSP (present)

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io;
```

## Recommended response headers (Cloudflare)

Apply these on the gerdsen.ai zone (mirroring the strong posture already on grumman.ai). Note: `frame-ancestors` is response-header-only; browsers ignore it in a meta policy.

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none';
```

Also set:
- Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
- X-Content-Type-Options: nosniff
- Referrer-Policy: no-referrer (or strict-origin-when-cross-origin)
- Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=()
- Cross-Origin-Opener-Policy: same-origin
- Cross-Origin-Resource-Policy: same-origin

## Portal / Keep-Awake / Grumman AI

- Portal connection health: `GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal` repository is empty (GitHub API returns 409 on tree). Endpoint itself is protected and reachable.
- Keep-awake: `GerdsenAI/GerdsenAI_KeepAwake` contains only a LICENSE file (no application code).
- Grumman AI: No public surface or alerts exposed on gerdsen.ai. Private repos exist (e.g. GrummanAI-Agent, research skills) but are unrelated to this website and not exposed. grumman.ai itself demonstrates a strong security header configuration.

## Recommendations

1. Configure the response security headers above on Cloudflare for gerdsen.ai.
2. Merge Dependabot PR #12.
3. Keep the meta CSP in sync if the inline script or allowed origins change (update hash and tests).
4. Consider removing the unused `http-server` dependency if a simple Python `http.server` is preferred for local preview.

**Production risk remains low.** The site is static; the primary improvement is adding response headers to match the posture already used on grumman.ai.
