# Security Review Notes

Last updated: 2026-12-01

## Live Status

- **https://gerdsen.ai/** : HTTP/2 200. Served via Cloudflare in front of GitHub Pages / Varnish. Last-Modified: 2026-11-22. Cache-Control: max-age=600. No Content-Security-Policy, Strict-Transport-Security, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, or Permissions-Policy response headers. Meta CSP present in `index.html`. Access-Control-Allow-Origin: *.
- **https://www.gerdsen.ai/** : HTTP 301 redirect to apex (correct).
- **https://portal.gerdsen.ai/** : HTTP 401. Cloudflare Access challenge (WWW-Authenticate: Bearer realm="OAuth", error="invalid_token", resource_metadata present). Edge is reachable and protected. Some headers present (Referrer-Policy: same-origin, X-Frame-Options: SAMEORIGIN).
- **https://status.gerdsen.ai** and **https://keepawake.gerdsen.ai** : No DNS resolution.
- **https://grumman.ai/** : HTTP 200 with strong security headers (HSTS preload, tight CSP with require-trusted-types-for 'script', COOP/CORP, Permissions-Policy, nosniff, no-referrer).

## Code Review (every line of public site)

Pure static site (HTML/CSS/JS). No secrets, API keys, credentials, or sensitive data in the repository.

- `index.html`: Contains meta CSP (`default-src 'self'; script-src 'self' 'sha256-...'; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io;`). Inline script is a single classList.add (hashed). Contact form posts to Formspree (`https://formspree.io/f/xeozyrwa`). JSON-LD structured data is static.
- `assets/js/main.js`: Client-side only. Handles nav, smooth scroll, reveal animations (IntersectionObserver), service accordions, contact form (FormData → JSON fetch to Formspree), and canvas particle field. No `eval`, no `innerHTML` of untrusted data, no dynamic script injection. Respects `prefers-reduced-motion`.
- `assets/css/main.css`: Styles only. No external resources beyond fonts.
- `package.json` / `package-lock.json`: Dev dependency `http-server` (local preview only). Production is pure static. Open Dependabot PR #12 bumps `qs` from 6.14.0 to 6.14.1 (DoS in qs). Risk to production is low.
- Other files (robots.txt, sitemap.xml, CNAME, vercel.json, README): Standard. Sitemap lastmod is outdated (2026-04-23).

`tests/test_csp.py` validates the meta CSP and expects documentation of recommended response headers in this file (including frame-ancestors which is response-header-only).

## Related Repositories

- GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal: Private, empty (no commits/tree).
- GerdsenAI/GerdsenAI_KeepAwake: Private, contains only a LICENSE file.
- Grumman AI private repos (GrummanAI-Agent, grumman-research-skills, Orin-Camera-Lab, etc.): No public website or portal code exposed. Brand is Grumman AI; GitHub org is GerdsenAI.

## Recommendations

1. Merge Dependabot PR #12 for the qs bump (dev-only).
2. Configure Cloudflare (or equivalent) to add response security headers matching the strong set on grumman.ai, including HSTS, CSP (or keep meta and add header for frame-ancestors), X-Content-Type-Options: nosniff, Referrer-Policy, Permissions-Policy. Meta CSP cannot set frame-ancestors.
3. Update sitemap.xml lastmod dates.
4. If a public status page or keep-awake endpoint is desired, configure DNS and protect it appropriately.
5. Keep SECURITY.md current with each review.

No fabrication orders, respins, or architecture changes recommended from this review.
