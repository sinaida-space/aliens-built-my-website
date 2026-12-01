# Security checklist (non-negotiable baseline)

## Transport
- HTTPS everywhere, no HTTP fallback; redirect `http://` → `https://`.
- Valid, auto-renewing TLS cert (Let's Encrypt via host is usually sufficient);
  TLS 1.2/1.3 only.

## HTTP security headers (minimum set, target A+ on securityheaders.com)
Sent as real HTTP response headers. A `<meta http-equiv>` tag does not count
for scanners and does not cover `frame-ancestors`, so a host that cannot set
headers fails this section (see `../process/hosting.md`). Ready values:
`templates/hosting/_headers`.
- `Strict-Transport-Security` (HSTS), `max-age` ≥ 1 year, `includeSubDomains`.
- `Content-Security-Policy`: `default-src 'self'`, `object-src 'none'`,
  `base-uri 'self'`, `frame-ancestors 'none'`; no `'unsafe-inline'` or
  `'unsafe-eval'` in `script-src` (move inline scripts to files or hash them).
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY` (kept next to `frame-ancestors` for older clients),
  unless the page must be embeddable.
- `Referrer-Policy: strict-origin-when-cross-origin`.
- `Permissions-Policy` denying every browser feature the site does not use
  (camera, microphone, geolocation, payment…).
- `Cross-Origin-Opener-Policy` / `Cross-Origin-Resource-Policy: same-origin`
  (not graded yet, cheap to add).

## Auth & access (only relevant if the site has accounts/CMS/admin)
- Strong password policy + 2FA/passkeys for any admin or user account.
- Least privilege — no default-admin roles; scope editor/author roles narrowly.
- Rate-limit and lock out repeated failed logins; consider a non-default admin path.

## Input handling & code
- Validate and sanitize all input server-side; encode all output — never trust
  client-side validation alone.
- Parameterized queries only — never string-concatenate SQL.
- Keep CMS/plugins/dependencies current; remove anything unused.
- Subresource Integrity (SRI) hashes on any third-party CDN script.
- Never hardcode secrets/API keys in client-shipped code or in the repo — use env
  vars / a secrets manager, and confirm `.gitignore` covers them before any commit.

## Backups & monitoring
- Automated, off-site backups with a tested restore process (only relevant once
  there's dynamic content/a database to lose).
- Basic uptime/error monitoring; watch for anomalous traffic or failed-login spikes.

## Static-site note
Most builds from this skill are static HTML/CSS/JS with no backend — most of
"auth," "input handling," and "backups" sections are then N/A. Say so explicitly in
the self-review rather than silently skipping; don't invent backend security theater
for a site that has no backend.
