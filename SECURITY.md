# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| Latest deployed (gerdsen.ai) | :white_check_mark: |
| Older static builds | :x:                |

## Reporting a Vulnerability

**Please do not open public GitHub issues for security vulnerabilities.**

Report privately to:

- Email: security@gerdsen.ai (preferred)
- Or use the contact form on https://gerdsen.ai with subject line starting with "[SECURITY]"

Include:

- Description of the issue
- Steps to reproduce
- Potential impact
- Any suggested mitigation

We aim to acknowledge within 48 hours and provide a timeline for remediation.

## Security Practices on This Site

- Static site with Content-Security-Policy (CSP) meta tag restricting scripts, styles, and connect-src.
- No client-side secrets or authentication.
- Contact form posts to Formspree (external); no sensitive data collected beyond inquiry details.
- Assets served over HTTPS.
- No service workers, no persistent storage of user data beyond browser defaults.

## Related Systems

The private GerdsenAI Portal (portal.gerdsen.ai) is separately hardened behind Cloudflare Access, with per-route CSRF, trusted-proxy boundaries, rate limiting, and admin-gated health endpoints. See the private GerdsenAI-Local repository for operational security notes.

This policy covers the public marketing site only.
