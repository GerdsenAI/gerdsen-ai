# Security Policy and Status

## Current Live Status (2026-11-29)

- **https://gerdsen.ai/**: Live (HTTP 200). Static GitHub Pages site. Meta CSP present in `index.html`. No response-level security headers (HSTS, X-Frame-Options, etc.) observed at the edge.
- **https://www.gerdsen.ai/**: Redirects to apex.
- **https://portal.gerdsen.ai/**: Cloudflare Access protected (401 / login challenge). Edge reachable and healthy. Origin connection health behind Access not verified from external review.
- **https://status.gerdsen.ai** and **https://keepawake.gerdsen.ai**: No DNS resolution (connection failed).
- **https://grumman.ai/**: Live. Research/experiments site. Strong security headers observed in prior checks (HSTS, tight CSP, Permissions-Policy, etc.).

## Related Repositories

- **GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal**: Empty repository (no tree/commits).
- **GerdsenAI/GerdsenAI_KeepAwake**: Contains only LICENSE file. No application code.
- **GerdsenAI/GrummanAI-Agent**: Private stub with README only.
- Local Portal: `GerdsenAI/GerdsenAI-Local` (private, hard-isolated from Grumman, LAN-only). Status as of latest README notes some gaps (e.g., Redis ACL, image models). Live status requires on-LAN access.

## Code Review Findings (public site)

Reviewed `index.html`, `assets/js/main.js`, CSP meta, and related files.

- No obvious XSS vectors: JS uses `textContent`, no `innerHTML` with untrusted input, no `eval`.
- Contact form posts to Formspree (`https://formspree.io/f/xeozyrwa`) over HTTPS; CSP `connect-src` and `form-action` allow it.
- Inline bootstrap script hashed and allowed in CSP (`sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk=`). No `'unsafe-inline'` or `'unsafe-eval'`.
- Fonts from Google Fonts allowed; all other assets self-hosted.
- Dependabot: Open PR #12 for `qs` (DoS-related). Transitive from local-dev `http-server`. Production is pure static HTML/JS with no Node runtime. Low risk. Recommend merge or close if unused.
- `SECURITY.md` was previously a placeholder; this update documents current status.
- Tests in `tests/test_csp.py` exist for CSP regressions.

## Recommendations

1. Configure response security headers on Cloudflare for gerdsen.ai (HSTS, X-Frame-Options: DENY or SAMEORIGIN, X-Content-Type-Options: nosniff, Referrer-Policy, Permissions-Policy). Meta CSP is defense-in-depth only.
2. Merge or resolve Dependabot PR #12.
3. Fill out a full security policy (reporting process, supported versions, etc.).
4. For portal/keep-awake: Implement or document the intended services; currently stubs.
5. Continue periodic external reviews of live endpoints.

## Reporting Vulnerabilities

Please report security issues privately to info@gerdsen.ai. Do not open public issues for undisclosed vulnerabilities.
