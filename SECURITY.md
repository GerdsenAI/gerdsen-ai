# Security Policy

## Supported Versions

The production site at https://gerdsen.ai is the supported version. Local development uses the static files in this repository.

## Reporting a Vulnerability

Please report security issues privately to security@gerdsen.ai or via the contact form on the site. Do not open public issues for vulnerabilities.

## Content Security Policy

The site uses a strict CSP delivered via meta tag for the static GitHub Pages deployment. The policy is:

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none'
```

The `frame-ancestors 'none'` directive is response-header-only. browsers ignore it in a meta policy. The production deployment should set the full policy (including framing protection) as an HTTP response header via Cloudflare (or equivalent) in addition to the meta tag.

Other recommended response headers for the live site (not set by meta):

- Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
- X-Content-Type-Options: nosniff
- Referrer-Policy: no-referrer
- Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=()
- Cross-Origin-Opener-Policy: same-origin
- Cross-Origin-Resource-Policy: same-origin

These match the stronger posture observed on related properties such as grumman.ai.

## Dependency Alerts

`package-lock.json` is used only for local preview (`npm run dev` via http-server). Open Dependabot alerts (qs, follow-redirects) do not affect the production static site. Review and merge security bumps as appropriate; the production deployment has no Node runtime.

## Local Checks

Run `python3 -m unittest discover -s tests -v` to verify the CSP meta, bootstrap hash, stylesheet-based reveal, and this documented policy stay in sync.
