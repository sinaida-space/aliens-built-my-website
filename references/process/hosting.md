# Hosting requirements and the scanner gate

A site built by this skill must score well on two public scanners:

- [securityheaders.com](https://securityheaders.com): grades the HTTP response headers. Target **A+**, A as the floor.
- [isitagentready.com](https://isitagentready.com): checks what AI agents can discover and read. Target: every check that applies to the site passes; the ones that do not apply (commerce, OAuth, MCP when there is no API) are recorded as N/A with a reason.

Both scanners read only what the server sends. A `<meta http-equiv>` tag does not count for securityheaders.com, and a file in a subfolder does not count for isitagentready.com. That is why the host is decided in the interview, before any code.

## Two hard requirements for the host

1. **It can set custom HTTP response headers.** Without that the security grade stays at D–F whatever the HTML does.
2. **The site owns the root of its origin.** `robots.txt`, `llms.txt`, `sitemap.xml` and `/.well-known/*` are only looked up at `https://host/…`. A site published under a path (`user.github.io/project/`) is invisible to agent scanners and crawlers: they find 404 at the root.

A host that meets neither is fine for a private draft, never for a release. Say so in the interview, and again in the PR when a draft is still on such a host.

## Host options

| Host | Headers | Root of origin | How |
|---|---|---|---|
| Netlify, Cloudflare Pages | yes | yes with a custom domain or own subdomain | `templates/hosting/_headers` in the published folder |
| Vercel | yes | yes | `templates/hosting/vercel.json` at the repo root |
| Own server (nginx) | yes | yes | `templates/hosting/nginx-headers.conf` |
| GitHub Pages + custom domain behind a CDN proxy (e.g. Cloudflare) | yes, set at the proxy | yes | Response header rules at the proxy with the same values as `_headers` |
| GitHub Pages alone, project path | **no** | **no** | Drafts only |
| GitHub Pages alone, custom domain | **no** | yes | Agent checks pass, security grade stays low; drafts only |

Pick the host with the user’s constraints in mind: where the audience is, whether a given CDN is reachable for them, and cost. The agent recommends; the user decides.

## What the header set contains

`templates/hosting/_headers` is the reference set; the other two templates carry the same values.

- `Strict-Transport-Security` with `max-age` ≥ 1 year and `includeSubDomains` (add `preload` only when every subdomain is HTTPS).
- `Content-Security-Policy` with `default-src 'self'`, `object-src 'none'`, `base-uri 'self'`, `frame-ancestors 'none'`, no `'unsafe-inline'` or `'unsafe-eval'` in `script-src`. Inline scripts move to files or get a hash. Inline `style=""` attributes need `'unsafe-inline'` in `style-src`; prefer classes.
- `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy` denying every feature the site does not use.
- `Cross-Origin-Opener-Policy` and `Cross-Origin-Resource-Policy` (`same-origin`): not graded yet, cheap, and they block a class of cross-origin leaks.

Loosen the CSP only for an origin the site really loads (a consent-gated embed, a self-hosted analytics endpoint), one origin at a time, and write down why in the PR.

## What the agent-discovery set contains

See `../growth/agentic-readiness.md` for the full list. On every site:

- `robots.txt`, `sitemap.xml`, `llms.txt` at the origin root, with a `Content-Signal` line in `robots.txt`.
- A `Link` header on the home page pointing at the sitemap, `llms.txt` and the Markdown twin.
- A Markdown twin of each key page (`index.md` next to `index.html`), served as `text/markdown`, and served for `Accept: text/markdown` where the host can negotiate (nginx template, or a CDN's Markdown-for-agents feature). Where it cannot, the `Link` header and a `<link rel="alternate" type="text/markdown">` tag still point agents at it.

## The scanner gate

Before every release (and after any change to the host, the headers or the CSP):

1. CI's live job (`ci-cd.md`) must be green: it fails on any missing header or root file.
2. Run both scanners on the production URL. Paste the grade and the list of failed checks into the release PR.
3. Below A+ on securityheaders.com, or any failed agent check that applies: fix, redeploy, rescan. A lower grade ships only with the user's explicit yes and a written reason in the PR.

<!-- Je suis le spectre d'une rose que tu portais hier au bal. -->
