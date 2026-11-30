# Security Review Findings — 2026-11-30

**Scope**: Public static site `gerdsen.ai` (GitHub Pages + Cloudflare). Related surfaces: `portal.gerdsen.ai`, `status.gerdsen.ai`, `keepawake.gerdsen.ai`, `grumman.ai`. Code review of `index.html`, `assets/js/main.js`, and related files.

## Live Status

- **https://gerdsen.ai/**: HTTP/2 200 via Cloudflare + GitHub Pages. Last-Modified ~2026-11-22. No response-level security headers (CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy). Meta CSP present as defense-in-depth.
- **https://www.gerdsen.ai/**: 301 → https://gerdsen.ai/ (correct).
- **https://portal.gerdsen.ai/**: HTTP 401. Cloudflare Access challenge (`www-authenticate: Bearer realm="OAuth"`). Edge reachable and protected. Connection health behind auth not further probed.
- **https://status.gerdsen.ai/** and **https://keepawake.gerdsen.ai/**: No DNS resolution / connection failure.
- **https://grumman.ai/**: HTTP 200 with strong header set (HSTS preload, tight CSP with `require-trusted-types-for 'script'`, Permissions-Policy disabling camera/mic/geo/etc., Referrer-Policy no-referrer, X-Content-Type-Options nosniff, Cross-Origin-Opener/Resource-Policy).

## Portal Connection Health & Keep-Awake

- **GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal**: Empty repository (GitHub API returns 409 on tree). No application code.
- **GerdsenAI/GerdsenAI_KeepAwake**: Contains only a LICENSE file. No application code.

## Alerts / Dependabot

- No published repository security advisories.
- Open Dependabot PR #12: Bump `qs` from 6.14.0 to 6.14.1 (and related). Affects local-dev `http-server` dependency only.
- Production site is pure static HTML/JS/CSS with no server-side runtime. Risk is low.
- Recommend merging PR #12 (or removing the unused `http-server` npm dependency; Python `http.server` is already documented as an alternative).

## Code Review (every line of current main-branch `index.html` + `assets/js/main.js`)

- Pure static site. No `eval`, `innerHTML` with untrusted input, `document.write`, or dynamic script injection.
- Contact form posts to Formspree (`https://formspree.io/f/xeozyrwa`) over HTTPS. Client-side fetch with JSON payload. CSP `connect-src` and `form-action` allow it.
- Meta CSP: `default-src 'self'; script-src 'self' 'sha256-...'; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io;`
- Inline script only adds `js` class (hashed in CSP). External `main.js` is deferred, self-hosted.
- No secrets, API keys, or sensitive data in the repository.
- Good ARIA usage, reduced-motion handling, skip link.
- `robots.txt` is not an access control (disallows some docs; allows assets).
- `vercel.json` disables Vercel deployment (site is GitHub Pages).

## Grumman AI

- No public surface or alerts on gerdsen.ai related to Grumman AI.
- Private repos (e.g. GrummanAI-Agent, grumman-research-skills, Orin-Camera-Lab) exist but are unrelated to this public website and not exposed.
- `grumman.ai` has a strong security header set (see above).

## Recommendations

1. Merge Dependabot PR #12 or drop the `http-server` devDependency.
2. Configure response-level security headers on the Cloudflare zone for gerdsen.ai (CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy). Meta CSP is defense-in-depth only.
3. Populate or archive the empty Portal and KeepAwake repositories if they are no longer needed.
4. Consider a public status page if desired (currently no DNS for status.gerdsen.ai).

**Date read**: 2026-11-30. Sources: live HTTP responses, GitHub repository tree/API, full source of `index.html` and `assets/js/main.js`.
