# Security Review — 2026-12-07

Reviewed public site (gerdsen.ai) and cross-checked private Portal patterns in GerdsenAI-Local for the requested items: Grumman AI / Gerdsen security alerts, portal connection health, keep-awake, and live status.

## Public Site (gerdsen.ai)

### Findings

1. **SECURITY.md was a placeholder.** Replaced with a proper policy (this PR). Critical for a security-minded public presence.

2. **No live status, connection health, or security alerts surface on the marketing site.** Expected: this is a static brochure site. No authenticated endpoints, no health probes exposed publicly.

3. **No keep-awake / NoSleep / Wake Lock usage.** Not required for a marketing page. Particles animation respects `prefers-reduced-motion` and pauses on `visibilitychange` (good).

4. **CSP present and restrictive.** `default-src 'self'; script-src 'self' 'sha256-...'; style-src 'self' https://fonts.googleapis.com; ... connect-src 'self' https://formspree.io`. Inline script is hashed. Good.

5. **Contact form** posts JSON to Formspree. No CSRF token needed (cross-origin, no session). Client-side only; no server-side validation beyond Formspree. Acceptable for inquiry form.

6. **package.json** has minimal deps (`http-server` dev, Font Awesome). No known high-severity issues at review time; recommend Dependabot enablement.

### Recommendations

- Enable GitHub Dependabot / security alerts on this public repo.
- Consider adding a public status page only if operational transparency is desired (currently none).
- Keep CSP updated if new external resources are added.

## Private Portal (portal.gerdsen.ai / GerdsenAI-Local)

Live check: portal.gerdsen.ai redirects to Cloudflare Access login. Cannot inspect authenticated UI from this review.

### Code Review (security.py, main.py health, app.js keepalive, assist.js)

- **Admin health** (`/api/admin/health`): correctly `Depends(require_admin)`. Caches 20s, force=true for refresh. Includes VPN, Firecrawl, SearXNG, Postgres, Redis, Qdrant, GB10, STT. No public exposure.

- **Connection health / tests** (`/api/data/connections/{iid}/test`): ownership + rate limit + dial guard. Good.

- **Keepalive**: used correctly for fire-and-forget beacons (`/api/nav/open`, assist feedback/override). `keepalive: true` + CSRF auto-injected. Does not block navigation. No screen Wake Lock / NoSleep library present (none needed for current features).

- **Trusted proxy / CF tunnel boundary** in security.py is carefully documented and implemented (background DNS refresh, ceiling, fail-closed). Strong.

- **CSRF**: double-submit via cookie + header/form, per-route (not middleware, to protect SSE). Fetch monkey-patch in app.js attaches token. Solid.

### Open security work

Existing open issues/PRs (e.g. #434 eMudhra trust paths, PR #460 combined security candidate) remain the authoritative track. This review found no new critical defects in the examined paths.

## Grumman AI

GrummanAI-Orin-Camera-Lab is a requirements/hardware lab repo. No web surface, no security alerts or status endpoints. Follow grumman-research skill for sourced claims.

## Conclusion

Public site now has a security policy. Portal connection health and admin status are properly gated. No keep-awake feature present (or required). Live status is admin-only. No new critical findings requiring immediate code change beyond the SECURITY.md addition.

Reviewer: Grok (automated security-minded pass). Operator retains merge authority.
