# Security Review — gerdsen.ai

Last reviewed: 2026-12-04 (UTC)

## Live status

- `https://gerdsen.ai/` → HTTP/2 200 via Cloudflare + GitHub Pages (Varnish).
  - Last-Modified: Sun, 22 Nov 2026 21:34:57 GMT
  - Cache-Control: max-age=600
  - No response-level CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, or Permissions-Policy observed (meta CSP is present in HTML).
- `https://www.gerdsen.ai/` redirects to apex (expected).

## Portal connection health

- `https://portal.gerdsen.ai/` → HTTP 401 Cloudflare Access.
  - `WWW-Authenticate: Bearer realm="OAuth"` with `resource_metadata`.
  - Headers include `Referrer-Policy: same-origin`, `X-Frame-Options: SAMEORIGIN`.
  - Expected healthy state for a secured portal. Authentication required.

## Keep-awake / status endpoints

- `https://status.gerdsen.ai` — no DNS / connection failed.
- `https://keepawake.gerdsen.ai` — no DNS / connection failed.
- Related repositories (`GerdsenAI_KeepAwake`, `GerdsenAI-ShepherdMCP-Cloudflare-Portal`) remain empty or license-only.

## grumman.ai (related brand site)

- `https://grumman.ai/` → HTTP/2 200.
- Strong header set:
  - `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`
  - Tight CSP including `frame-ancestors 'none'` and `require-trusted-types-for 'script'`
  - `Permissions-Policy` disabling camera/microphone/geolocation/etc.
  - `Referrer-Policy: no-referrer`, `X-Content-Type-Options: nosniff`, Cross-Origin-Opener/Resource-Policy.

## Code review (static site)

Reviewed every line of application code:

- `index.html`: Static markup + schema.org JSON-LD. Single inline bootstrap script (`document.documentElement.classList.add("js");`) covered by CSP hash. Videos/images same-origin. Contact form posts to Formspree (`https://formspree.io/f/xeozyrwa`) over HTTPS. No user-controlled HTML reflection.
- `assets/js/main.js`: Vanilla JS. No `eval`, `innerHTML` with untrusted data, or dynamic script loading. Form submission uses `fetch` + JSON. Particle canvas is local.
- CSP meta policy is strict (`default-src 'self'`; script-src limited to self + exact bootstrap hash; no unsafe-inline/unsafe-eval). Style/font allow Google Fonts. `connect-src` / `form-action` limited to self + Formspree.
- No secrets, API keys, or sensitive data in the public repository.
- `SECURITY.md` previously placeholder; this update restores documented policy matching tests.

## Documented response-header policy (preferred)

The following policy should be set as a **response header** on the Cloudflare zone (browsers ignore `frame-ancestors` in a meta policy; it is response-header-only):

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none'
```

## Dependabot / alerts

- Open Dependabot PR #12 (qs 6.14.0 → 6.14.1). Production site is pure static; the dependency is only for local `http-server`. Low risk. Recommend merge.
- Advanced Security / code scanning is not enabled on the repository (403 on alerts endpoint).

## Recommendations

1. Merge Dependabot PR #12.
2. Configure the full security headers (including HSTS, CSP as response header with `frame-ancestors 'none'`, X-Content-Type-Options, Referrer-Policy, Permissions-Policy) on the Cloudflare zone for gerdsen.ai. Mirror the strong set already present on grumman.ai.
3. Consider self-hosting fonts to further tighten CSP (remove googleapis/gstatic).
4. Add `/.well-known/security.txt` if desired.
5. Enable GitHub Advanced Security if code scanning is wanted for the static assets.

No fabrication orders, respins, or architecture changes recommended from this review.
