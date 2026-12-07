# Security Review — 2026-12-07

**Scope:** `GerdsenAI/gerdsen-ai` (public site at https://gerdsen.ai), related empty repos (`GerdsenAI_KeepAwake`, `GerdsenAI-ShepherdMCP-Cloudflare-Portal`), and checks for Grumman AI / Gerdsen security alerts, portal connection health, keep-awake, and live status.

**Reviewer:** Automated agent review (line-by-line of `index.html`, `assets/js/main.js`, CSP tests, config, and live headers).

## Summary

The public site is a clean static site with a strong meta CSP, hash-pinned bootstrap script, and a Formspree-backed contact form that avoids embedding secrets. No XSS sinks, `eval`, or unsafe inline styles were found in the reviewed code.

**Missing items requested in the task:**

- No portal connection health check exists on the site or in the (empty) portal repo.
- No keep-awake implementation or status exists (the dedicated repo contains only a LICENSE).
- No live status indicator or public status endpoint is present.
- GitHub security alerts / notifications could not be fully enumerated due to integration permissions; the only open PR is Dependabot #12 (qs 6.14.0 → 6.14.1).

## Findings

### 1. SECURITY.md was a placeholder (fixed in this branch)

Previous content was the single word `PLACEHOLDER`. The CSP regression test expects a documented policy (including the response-header-only `frame-ancestors`) plus explanatory text. Updated to match.

### 2. Security headers are incomplete on the live site

`curl -I https://gerdsen.ai` shows Cloudflare + GitHub Pages caching headers but no:

- `Content-Security-Policy` (only the meta tag is present)
- `Strict-Transport-Security`
- `X-Content-Type-Options`
- `Referrer-Policy`
- `Permissions-Policy`
- `X-Frame-Options` / effective `frame-ancestors`

**Recommendation:** Configure these as response headers at the Cloudflare edge. Meta CSP is good defense-in-depth but does not cover `frame-ancestors` and is slightly weaker than a header.

### 3. Portal connection health, keep-awake, and live status are not implemented

- `GerdsenAI-ShepherdMCP-Cloudflare-Portal` repository is empty.
- `GerdsenAI_KeepAwake` contains only a LICENSE.
- No references to keep-awake, powerSaveBlocker, portal health, or live status appear in the site code or org-wide code search.

**Recommendation:** If these are required for Grumman AI / Gerdsen operations visibility:

- Add them only via non-sensitive, rate-limited, or authenticated endpoints.
- Prefer a static or cached status badge that respects the existing CSP `connect-src`.
- Fail closed (display "status unavailable" rather than leaking internal details or erroring open).
- Never place API keys, Tailscale keys, or internal hostnames in client-side JavaScript.

### 4. Dependabot PR #12 is open

Bumps `qs` 6.14.0 → 6.14.1 in the npm group (dev dependency via http-server). Review and merge if CI passes. Dev dependencies are not shipped to production.

### 5. Minor notes

- `@fortawesome/fontawesome-free` is listed in `package.json` but not referenced in the reviewed HTML/JS. Consider removing if unused to reduce supply-chain surface.
- The GitHub Actions workflow builds with Jekyll even though the canonical entry point is the static `index.html`. This is harmless for GitHub Pages but adds an unnecessary build step.
- Contact form uses `textContent` for status messages and posts JSON; no DOM XSS observed.
- Large video assets exist; not a security issue but affect performance.

## Positive Controls

- Strict CSP with no `unsafe-inline` / `unsafe-eval`.
- Bootstrap script hash-pinned and tested (`tests/test_csp.py`).
- Form action and connect-src limited to Formspree.
- No secrets or credentials in the repository.
- `robots.txt` disallows test/dev files.

## Next Steps

1. Merge this branch after review.
2. Configure the recommended response headers at Cloudflare.
3. Decide whether a public (or authenticated) status surface for portal / keep-awake / live systems is desired; if yes, implement it under the constraints above and open a follow-up PR.
4. Review/merge Dependabot PR #12.
