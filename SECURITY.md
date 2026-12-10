# Security Policy

## Supported Versions

The live site at https://gerdsen.ai is the supported version. All changes land on the `main` branch and are deployed via GitHub Pages.

## Reporting a Vulnerability

Please email security@gerdsen.ai or open a private security advisory on GitHub. We aim to acknowledge reports within 48 hours.

## Content Security Policy

The site enforces a strict Content-Security-Policy via meta tag (and should be mirrored as a response header where the hosting platform allows it).

```
default-src 'self';
script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk=';
style-src 'self' https://fonts.googleapis.com;
font-src 'self' https://fonts.gstatic.com;
img-src 'self' data:;
connect-src 'self' https://formspree.io;
base-uri 'self';
form-action 'self' https://formspree.io;
frame-ancestors 'none';
```

`frame-ancestors` is response-header-only; browsers ignore it in a meta policy.

## Recommended Additional Headers

Where platform support exists (e.g., Cloudflare, Vercel, or custom edge):

- `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy: camera=(), microphone=(), geolocation=()`
- `Cross-Origin-Opener-Policy: same-origin`
- `Cross-Origin-Resource-Policy: same-origin`

## Notes

- No third-party scripts beyond the hashed inline bootstrap and self-hosted assets.
- Contact form posts to Formspree (allowed by CSP connect-src and form-action).
- All user input is handled server-side by Formspree; the client does not render unsanitized user content.
- Prefer response headers over meta tags for policies that cannot be enforced via meta (e.g., frame-ancestors).

## Dependency Updates

Dependabot is enabled. Review and merge security-related updates promptly.
