# Security Policy and Review

## Reporting

Report security issues for the public gerdsen.ai site to info@gerdsen.ai.

## Current Review (2026-12-11)

Security-minded review of the public static site at https://gerdsen.ai (GitHub Pages + Cloudflare).

### Live status
- https://gerdsen.ai/ returns HTTP/2 200. Last-Modified ~2026-11-22. Served via Cloudflare + GitHub Pages (Fastly edge).
- No response security headers observed (no CSP header, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, or Permissions-Policy). `access-control-allow-origin: *` is present (low risk on pure static).

### Portal connection health
- https://portal.gerdsen.ai/ returns HTTP/2 401 with Cloudflare Access (Bearer realm / resource_metadata). Edge is healthy and authentication is enforced.
- Repository GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal is empty (409 on tree).

### Keep-awake
- https://status.gerdsen.ai and https://keepawake.gerdsen.ai do not resolve (no DNS / connection failed).
- Repository GerdsenAI/GerdsenAI_KeepAwake contains only a LICENSE file.

### Dependabot / security alerts
4 open alerts, all **development scope** (local `http-server` / related in package-lock.json):
- qs < 6.14.1 — arrayLimit bypass (medium)
- qs <= 6.14.1 — comma parsing arrayLimit bypass (low)
- follow-redirects <= 1.15.11 — custom auth header leak on cross-domain redirect (medium)
- qs >= 6.11.1 <= 6.15.1 — stringify TypeError DoS on null/undefined in comma + encodeValuesOnly (medium)

Production site is pure static HTML/JS/CSS with no server-side runtime. Risk is low. Open Dependabot PR #12 (Bump qs from 6.14.0 to 6.14.1) partially addresses; recommend merge or remove the unused npm dependency if Python `http.server` is preferred.

No open code-scanning or secret-scanning alerts on this repository.

### Code review (every line of application code)
- **index.html**: Static markup, schema.org JSON-LD, one tiny inline script (`document.documentElement.classList.add("js");`) covered by CSP sha256 hash. Videos and images are same-origin. Contact form posts to Formspree over HTTPS (`https://formspree.io/f/xeozyrwa`). CSP meta tag present as defense-in-depth.
- **assets/js/main.js**: Clean vanilla JS. No `eval`, `innerHTML` with untrusted data, `document.write`, or dynamic script loading. Form uses `FormData` + `fetch` to Formspree with JSON over HTTPS. Particle canvas, nav, and reveal logic are safe. Handles `prefers-reduced-motion` and accessibility attributes.
- **package.json**: Only local-dev dependency `http-server` (source of Dependabot alerts) + `@fortawesome/fontawesome-free` (not actively used in current markup). Production deploy is pure static.
- **.github/workflows/jekyll-gh-pages.yml**: Least-privilege permissions (contents: read, pages: write, id-token: write).
- **robots.txt**: Informational only; not an access control.

No exploitable issues found. Site source is security-minded.

### Grumman AI note
Grumman AI is the brand; GerdsenAI is the owning GitHub organization. Private research/lab repos (e.g. GrummanAI-Orin-Camera-Lab, grumman-research-skills, related skills) are out of scope for this public static site. No public surface or alerts exposed on gerdsen.ai.

### Recommendations
1. Merge Dependabot PR #12 or drop the npm `http-server` dependency.
2. Configure response security headers on the Cloudflare zone for gerdsen.ai (preferred over meta):
   - Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
   - Content-Security-Policy (see below; include frame-ancestors)
   - X-Content-Type-Options: nosniff
   - X-Frame-Options: DENY
   - Referrer-Policy: strict-origin-when-cross-origin
   - Permissions-Policy: camera=(), microphone=(), geolocation=()

### Documented recommended CSP (response-header-only; browsers ignore frame-ancestors in a meta policy)

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none';
```

The meta tag already present in index.html matches the above without frame-ancestors (meta cannot enforce it).
