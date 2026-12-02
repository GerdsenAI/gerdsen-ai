# Security Policy

## Content Security Policy

The site enforces a strict Content-Security-Policy via meta tag in `index.html` for bootstrap and script control. Response headers (where deployable) should include the full policy, including framing controls that browsers ignore in meta tags.

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none';
```

`frame-ancestors` is response-header-only; browsers ignore it in a meta policy. The meta policy matches the above except for the frame-ancestors directive.

## Additional Recommendations

- Prefer response headers (via Cloudflare Transform Rules, Pages Functions, or edge config) for HSTS, X-Content-Type-Options: nosniff, Referrer-Policy, Permissions-Policy, and the full CSP including frame-ancestors.
- The contact form posts JSON to Formspree; ensure the endpoint is rate-limited and monitored.
- Cloudflare Insights beacon is injected; confirm it does not violate CSP or add `https://static.cloudflareinsights.com` to script-src if required.
- Keep Dependabot updates reviewed (e.g., qs patch).

## Reporting

Report vulnerabilities to info@gerdsen.ai. Do not open public issues for undisclosed security findings.
