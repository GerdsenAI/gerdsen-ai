# Security Review — Gerdsen AI Website (2026-12-04)

Security-minded review of the public static site at https://gerdsen.ai/, related portal/keep-awake status, Dependabot alerts, and full source review of `index.html` + `assets/js/main.js`.

## Live Status

- **https://gerdsen.ai/** → HTTP/2 200 via Cloudflare + GitHub Pages. Last-Modified: Sun, 22 Nov 2026 21:34:57 GMT.
- **https://www.gerdsen.ai/** → HTTP 301 to apex (correct).
- **https://portal.gerdsen.ai/** → HTTP 401 Cloudflare Access (`www-authenticate: Bearer realm="OAuth"`, resource_metadata present). Edge healthy and protected.
- **https://status.gerdsen.ai/** and **https://keepawake.gerdsen.ai/** → no response / no DNS resolution.

## Response Security Headers (gerdsen.ai)

No response-level security headers observed:
- Missing: Content-Security-Policy (header), Strict-Transport-Security, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy.

Meta CSP is present in `index.html` (defense-in-depth). The preferred response-header policy (including frame-ancestors, which browsers ignore in a meta policy and is response-header-only) is:

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none';
```

**Recommendation**: Configure the same (or stronger) headers at the Cloudflare zone for gerdsen.ai. Prefer HSTS with preload once stable. The meta tag is useful defense-in-depth but frame-ancestors requires a response header.

## Dependabot / Security Alerts (GerdsenAI/gerdsen-ai)

4 open alerts, all **development scope** (local `http-server` tooling; production is pure static HTML/JS/CSS with no server-side runtime):

1. **qs < 6.14.1** — arrayLimit bypass (medium, GHSA-6rw7-vpxm-498p / CVE-2025-15284). Fixed in 6.14.1.
2. **qs <= 6.14.1** — comma parsing arrayLimit bypass (low, GHSA-w7fw-mjwx-w883 / CVE-2026-2391). Fixed in 6.14.2.
3. **follow-redirects <= 1.15.11** — custom auth header leak on cross-domain redirect (medium, GHSA-r4q5-vmmm-2653 / CVE-2026-40895). Fixed in 1.16.0.
4. **qs >= 6.11.1 <= 6.15.1** — stringify TypeError DoS on null/undefined in comma + encodeValuesOnly (medium, GHSA-q8mj-m7cp-5q26 / CVE-2026-8723). Fixed in 6.15.2.

Current lockfile has `qs@6.14.0` and `follow-redirects@1.15.11`. Existing Dependabot PR #12 only bumps qs to 6.14.1 (insufficient for all qs alerts). Risk remains low because these packages are not used in production.

**Recommendation**: Merge or replace PR #12 with an update that reaches qs >= 6.15.2 and follow-redirects >= 1.16.0, or remove the unused `http-server` devDependency if Python `http.server` is preferred for local preview.

No open code scanning alerts. No open secret scanning alerts.

## Portal Connection Health

- `GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal` remains an **empty** private repository (GitHub API returns 409 on tree).
- Related private repos (`shepherdmcp-web`, etc.) exist but are not connected to this public site.
- Live portal endpoint is reachable and correctly protected by Cloudflare Access.

## Keep-awake

- `GerdsenAI/GerdsenAI_KeepAwake` still contains **only a LICENSE** file (no application code).

## Code Review (every line of main.js + index.html form path)

- No `eval`, `innerHTML` with untrusted input, `document.write`, dynamic script injection, or `postMessage` handlers.
- Contact form posts to `https://formspree.io/f/xeozyrwa` (HTTPS). Client-side `fetch` uses the same endpoint; CSP `connect-src` and `form-action` allow it.
- Inline script that adds the `js` class is covered by the CSP sha256 hash.
- No untrusted dynamic content. Static assets only.
- JSON-LD and meta tags are static.

## Recommendations

1. Add response security headers (CSP matching or stronger than the meta + frame-ancestors 'none', HSTS, X-Content-Type-Options, Referrer-Policy, X-Frame-Options / frame-ancestors) on the Cloudflare zone for gerdsen.ai.
2. Update or close Dependabot PR #12 in favor of a bump that resolves all four alerts (qs >= 6.15.2, follow-redirects >= 1.16.0), or drop the http-server dependency.
3. Populate or archive the empty portal repository and the LICENSE-only KeepAwake repository if they are no longer needed.
4. Consider a public status page if operational transparency is desired.

Review date: 2026-12-04. Source: live curl checks + full repository contents of GerdsenAI/gerdsen-ai.
