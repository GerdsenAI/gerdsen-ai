# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| main    | :white_check_mark: |

## Reporting a Vulnerability

Please report security issues privately to security@gerdsen.ai or via GitHub Security Advisories. We aim to acknowledge within 48 hours.

## Content Security Policy

The site enforces a strict Content-Security-Policy via meta tag (and recommended response headers):

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none';
```

Note: `frame-ancestors` is response-header-only. browsers ignore it in a meta policy. Deploy with server headers (HSTS, X-Content-Type-Options: nosniff, Referrer-Policy: strict-origin-when-cross-origin, Permissions-Policy) for full protection.

## Data Flows and Third Parties

- Contact form posts to Formspree (https://formspree.io/f/xeozyrwa). Formspree receives name, email, company, project, and message. No other third-party scripts or trackers.
- Google Fonts are loaded for typography (preconnect + stylesheet). Self-hosted assets preferred where possible.
- No analytics, no external JS CDNs, no eval or unsafe-inline.

## Live Status, Portal Health, and Keep-Awake

The public site is a static marketing site with no interactive portal. 

- **Live status**: Site is operational under static hosting (GitHub Pages / custom domain). CSP enforced. Form endpoint monitored via Formspree dashboard.
- **Portal connection health**: No public portal. Internal tools (Local-AI-Suite, Command Center, ShepherdMCP portals) must implement their own authenticated health checks, mTLS/Tailscale mesh, and connection monitoring. See GerdsenAI-Skill-Cyber-Defense for patterns.
- **Keep-awake**: Not applicable on the public static site. For any long-lived authenticated portal sessions, implement client-side keep-alive (periodic authenticated ping) and server-side idle timeouts. Prefer short-lived tokens.

## Dependency Management

Dependabot is enabled. Review and merge security bumps promptly (e.g., qs updates). Run `npm audit` and the CSP regression tests (`python -m unittest tests/test_csp.py`) before deploy.

## Additional Hardening

- Minimal attack surface: static HTML/CSS/JS, self-hosted media.
- Inline bootstrap script is hashed and minimal (`document.documentElement.classList.add("js");`).
- Prefer self-hosting fonts and form handling for higher-assurance deployments.
