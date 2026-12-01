# Security Policy and Review Notes

## Reporting
Please report security issues privately to info@gerdsen.ai.

## Current Status (reviewed 2026-12-01)

### Live site status
- https://gerdsen.ai returns HTTP 200. Content-Security-Policy is present as a meta tag. No HSTS, CSP response header, X-Frame-Options, or Referrer-Policy observed in response headers (GitHub Pages + Cloudflare).
- https://grumman.ai returns HTTP 200 with strong response headers: Strict-Transport-Security (preload), full CSP including frame-ancestors 'none', Cross-Origin-Opener-Policy, Cross-Origin-Resource-Policy, Permissions-Policy, X-Content-Type-Options, Referrer-Policy: no-referrer.

### Security alerts / Dependabot
- Open Dependabot PR #12: Bump qs from 6.14.0 to 6.14.1 (dev dependency via http-server). Production site is pure static HTML/JS/CSS with no server-side runtime. Risk is low.
- No published repository security advisories found.

### Portal connection health
- Related portal repositories (e.g. GerdsenAI-ShepherdMCP-Cloudflare-Portal) appear empty or inactive. Formspree endpoint for contact form is reachable and allowed by CSP.

### Keep-awake
- GerdsenAI/GerdsenAI_KeepAwake contains only a LICENSE file.

### Code review (every line of public site)
- Static site only. No eval, Function, document.write, or untrusted innerHTML.
- Single inline script is the early bootstrap `document.documentElement.classList.add("js");` protected by CSP sha256 hash.
- Contact form posts to https://formspree.io/f/xeozyrwa over HTTPS; JS fetch uses Accept: application/json.
- All assets are same-origin. Google Fonts allowed only for styles/fonts.
- Particles and animations are local canvas / CSS.
- No third-party scripts.

### Recommendations
- Merge Dependabot PR #12.
- Add matching security response headers on the Cloudflare zone for gerdsen.ai (HSTS, CSP with frame-ancestors 'none', COOP, CORP, Permissions-Policy, X-Content-Type-Options, Referrer-Policy). Meta CSP is defense-in-depth only; frame-ancestors is ignored in meta tags.
- Consider removing unused http-server / fontawesome if Python http.server is preferred for local preview.

## Content-Security-Policy

The meta tag CSP (browsers ignore frame-ancestors in a meta policy; use response-header-only for framing):

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none'
```

The documented header policy above matches the meta policy plus the response-header-only framing directive. Tests validate the hash of the early bootstrap script and absence of unsafe-inline / unsafe-eval.
