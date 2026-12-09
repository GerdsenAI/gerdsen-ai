# Security Status — Gerdsen AI Website

Last reviewed: 2026-12-09

This is a pure static site (GitHub Pages + Cloudflare). No server-side application logic runs in production.

## Live Status

| Property | Status | Notes |
|----------|--------|-------|
| https://gerdsen.ai/ | HTTP/2 200 | Cloudflare + GitHub Pages. Last-Modified: 2026-11-22. Site up. |
| https://www.gerdsen.ai/ | HTTP/2 301 → apex | Correct redirect. |
| https://portal.gerdsen.ai/ | HTTP/2 401 | Cloudflare Access (OAuth Bearer challenge). Edge healthy and protected. |
| https://status.gerdsen.ai/ | No DNS / unreachable | No public status page configured. |
| https://keepawake.gerdsen.ai/ | No DNS / unreachable | No public keep-awake service. |
| https://grumman.ai/ | HTTP/2 200 | Strong security headers present (HSTS preload, full CSP, COOP, CORP, Permissions-Policy, Referrer-Policy, X-Content-Type-Options). |

### Missing Response Headers on gerdsen.ai

Observed response headers do **not** include:

- `Strict-Transport-Security` (HSTS)
- `Content-Security-Policy` (HTTP header; meta tag is present)
- `X-Frame-Options` or `frame-ancestors`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy`
- `Permissions-Policy`

**Recommendation**: Configure these on the Cloudflare zone for `gerdsen.ai` (preferred over meta tags for defense-in-depth and to cover all responses). Example strong policy (response-header-only directives such as `frame-ancestors` must be set as HTTP headers; browsers ignore them in a meta policy):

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

Also set:
- `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: no-referrer` (or `strict-origin-when-cross-origin`)
- `Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=()`

## Portal Connection Health

- `GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal` repository exists but is empty (size 0).
- Live edge returns 401 with valid Cloudflare Access challenge and resource metadata at `/.well-known/cloudflare-access-protected-resource/`.
- Connection health behind Access cannot be verified without credentials. Edge is reachable and protected.

## Keep-Awake

- `GerdsenAI/GerdsenAI_KeepAwake` contains only a LICENSE file (no implementation).
- No public DNS for keepawake.gerdsen.ai.

## Grumman AI

- No public surface or alerts exposed on gerdsen.ai.
- Private repositories exist under GerdsenAI org (`GrummanAI-Agent`, `GrummanAI-Orin-Camera-Lab`, `GrummanAI-Isaac-SHim`, research skills, etc.). These are unrelated to the public website and are not exposed.
- https://grumman.ai/ itself has excellent security header posture.

## Dependabot / Dependency Alerts

Open Dependabot PR #12: bumps `qs` from 6.14.0 → 6.14.1 (dev dependency via `http-server`).

Production site has zero runtime Node.js dependencies. Risk is limited to local development tooling. Recommend merging #12 and considering removal of the unused `http-server` dependency (Python `http.server` or a simple static server is sufficient).

## Code Review Summary (security-minded)

Full review of `index.html`, `assets/js/main.js`, CSS, and supporting files:

- Pure static HTML/CSS/JS. No server-side code.
- Content-Security-Policy meta tag is present and correctly hashes the single inline bootstrap script (`document.documentElement.classList.add("js");`). No `'unsafe-inline'` or `'unsafe-eval'`.
- Contact form uses `fetch` to `https://formspree.io/f/xeozyrwa` with JSON body. No user-controlled HTML injection. Status messages are set via `textContent`.
- No `eval`, `innerHTML`, `document.write`, or dynamic script insertion of untrusted data.
- Smooth-scroll and particle canvas use standard APIs. Reduced-motion and mobile-nav queries are respected.
- External resources limited to Google Fonts (preconnect + stylesheet) and Formspree (connect/form-action).
- All videos and images are local assets.
- Tests in `tests/test_csp.py` enforce CSP integrity, form destination, and no inline styles.

**No exploitable issues identified** in the public static site.

## Recommendations

1. Merge Dependabot PR #12.
2. Add the security response headers listed above on the Cloudflare zone.
3. Populate or archive the empty portal repository if it is no longer needed.
4. Implement or remove the KeepAwake placeholder if it is intended for production use.
5. Consider a public status page (e.g., status.gerdsen.ai) for operational transparency.
6. Keep the CSP meta tag as defense-in-depth even after HTTP headers are added.

## Reporting

Report security issues to the repository maintainers or via the GitHub Security tab.
