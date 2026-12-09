# Security Policy

## Supported Versions

This is a static marketing website. Security updates are applied via dependency updates and header configuration.

## Reporting a Vulnerability

Please report security issues to info@gerdsen.ai. We will respond within 48 hours.

## Content Security Policy

The site uses a strict Content-Security-Policy.

The following policy is enforced via the meta tag in `index.html` (except `frame-ancestors`, which is response-header-only because browsers ignore it in a meta policy):

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none'
```

Additional recommended response headers (configured in `vercel.json` for Vercel deployments):

- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy: geolocation=(), microphone=(), camera=()`

`frame-ancestors 'none'` is response-header-only.

## Dependency Management

Dependabot is enabled for security updates. Review and merge open Dependabot PRs promptly.

## Live Service Status

Portal connection health, Keep-Awake, and other internal service live status are not currently integrated into this public marketing site. Related repositories (GerdsenAI_KeepAwake, GerdsenAI-ShepherdMCP-Cloudflare-Portal) contain minimal or no code at the time of review. A status endpoint or dashboard can be added once those services expose health checks.

Last reviewed: 2026-12-09
