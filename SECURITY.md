# Security Review — gerdsen.ai (2026-12-09)

## Summary
Security-minded review of the public static site at https://gerdsen.ai/, related portal/keep-awake status, Dependabot alerts, and full source review of index.html + assets/js/main.js.

### Live status
- **https://gerdsen.ai/** → HTTP/2 200 via Cloudflare + GitHub Pages.
  - Last-Modified: Sun, 22 Nov 2026 21:34:57 GMT.
  - Cache-Control: max-age=600.
  - access-control-allow-origin: * (GitHub Pages default).
  - **No response-level security headers** observed: missing Content-Security-Policy (response), Strict-Transport-Security, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy.
  - CSP is present only as a meta tag in index.html (defense-in-depth; Cloudflare response headers preferred).
- **www.gerdsen.ai** → 301 to https://gerdsen.ai/.
- **https://portal.gerdsen.ai/** → 401 with Cloudflare Access (Bearer challenge). Correctly protected; no content without auth.
- **https://status.gerdsen.ai** and **https://keepawake.gerdsen.ai** → no DNS resolution / connection failure.

### Portal connection health
- GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal: **empty repository** (GitHub API returns 409 on tree). No commits or content.

### Keep-awake
- GerdsenAI/GerdsenAI_KeepAwake: contains **only LICENSE** (no application code).

### Dependabot / security alerts
- Open PR #12: Bump qs from 6.14.0 to 6.14.1 (dev dependency via http-server). Low risk for pure static production site; recommend merge.
- Production site is pure static HTML/JS/CSS with no server-side runtime. Risk from local-dev tooling is low.
- No open code scanning or secret scanning alerts observed in review.

### Code review (every line of current main-branch index.html + assets/js/main.js)
Pure static site. Findings:
- No XSS vectors: no eval, no Function constructor, no innerHTML/outerHTML with user-controlled data, no dynamic script injection.
- DOM updates use textContent or classList only.
- Contact form posts to Formspree HTTPS endpoint (https://formspree.io/f/xeozyrwa) via fetch; payload is plain JSON of form fields; status messages are static.
- Inline bootstrap script is hashed in CSP: `document.documentElement.classList.add("js");`.
- JSON-LD is static and well-formed.
- Videos, images, CSS, and JS are self-hosted under /assets/.
- Google Fonts allowed via CSP (preconnect + stylesheet).
- Accessibility: skip link, ARIA on nav/form/toggles, reduced-motion respected.
- Particle canvas and animations are self-contained; no external trackers beyond Cloudflare.

### Recommendations
1. Merge Dependabot PR #12.
2. Configure response security headers on the Cloudflare zone for gerdsen.ai (CSP matching the meta, HSTS, X-Frame-Options: DENY or SAMEORIGIN, X-Content-Type-Options: nosniff, Referrer-Policy: strict-origin-when-cross-origin or no-referrer, Permissions-Policy).
3. Consider removing unused http-server npm dependency if Python http.server or another static server is preferred for local preview.
4. Portal and Keep-Awake remain empty/stub; no live endpoints to monitor beyond the 401 on portal.gerdsen.ai.

Site remains low-risk static marketing site. Primary gap is response headers on Cloudflare.

---

**Review date:** 2026-12-09 (UTC).
**Scope:** public gerdsen-ai repo + live gerdsen.ai + related private repos (portal, keepawake) + open PRs.
