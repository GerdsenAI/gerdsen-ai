# Security Review — gerdsen.ai (2026-11-29)

## Scope
Public static site in GerdsenAI/gerdsen-ai. Live status, CSP, form handling, and source review.

## Live status
- https://gerdsen.ai/ returns 200.
- Last-Modified: 2026-11-22 21:34:57 GMT.
- Served via Cloudflare + GitHub Pages (Fastly edge).
- No security response headers (CSP, X-Frame-Options, etc.) observed; CSP is meta-only.

## Code review highlights
- Strict CSP meta with hash for bootstrap script. No unsafe-inline/eval.
- Contact form uses FormData + JSON POST to Formspree; status via textContent (no XSS vector).
- Particles, nav, and reveal animations are self-contained; no external scripts except Google Fonts (allow-listed).
- `main.js` avoids innerHTML with untrusted data.
- SECURITY.md was PLACEHOLDER (tests expect documented policy).
- Open Dependabot PR #12 for qs patch.

## Portal / keep-awake / alerts
- No keep-awake, portal connection health, or live-status widget present on this public site.
- Portal work lives in GerdsenAI/GerdsenAI-Local (private). Security issue #434 (eMudhra trust paths) remains open and is the higher-priority remediation.
- No Grumman-specific public status page found in this repo.

## Findings to address
1. Restore SECURITY.md so CSP regression tests pass.
2. Consider response-header CSP + frame-ancestors via Cloudflare.
3. Merge or close Dependabot qs update after review.
4. Portal connection health / keep-awake remain private-repo concerns; coordinate with GerdsenAI-Local owners.

Review performed 2026-11-29. Source matches live content for primary pages.
