# CI/CD checks

The template targets GitHub Actions. On GitLab, Bitbucket, Forgejo or any other CI, port the same checks one to one: every tool here is a plain CLI.

Every site this skill builds ships with a CI workflow that runs on every pull request and blocks the merge when a check fails. The template is `../../templates/ci.yml` (GitHub Actions, static site). Copy it to `.github/workflows/ci.yml`, copy `../../templates/lighthouserc.json` to the repo root and `../../templates/htmlvalidate.json` to `.htmlvalidate.json`, set `SITE_DIR` and `SITE_URL`, and list the key pages in `lighthouserc.json` (the home page is the default; its URLs must use the same `PORT` as `ci.yml`).

## What runs on every pull request

| Check | Tool | Fails the build when |
|---|---|---|
| HTML validity | `html-validate` | Invalid or non-semantic markup |
| Links | `lychee` | Any broken internal or external link, missing anchor |
| Accessibility | `pa11y-ci` (axe runner) on every `.html` file in `SITE_DIR` | Any WCAG 2.1 AA violation axe can detect |
| Lighthouse | Lighthouse CI with `lighthouserc.json` budgets, median of 3 runs | Accessibility < 95, Best Practices < 90; Performance and SEO warn below 90 |
| Secrets | `gitleaks` | A known key or token pattern in the repo or its history |
| GDPR basics | `grep` on built HTML | Google Fonts, public CDNs, video embeds, analytics or tracker hosts referenced from HTML, CSS or JS (consent-gated loaders go in a `*consent*.js` file, which is skipped) |
| Required pages | file check | `404.html` or the privacy policy missing |

A gitleaks false positive (a variable name that looks like a key) goes into `.gitleaksignore` by its fingerprint, never by loosening the scan.

Automated accessibility tools catch roughly a third of WCAG issues. A green CI never replaces the accessibility QA agent (`qa-agents.md`).

## What runs after deploy

A second job runs these checks on the live site after each successful deployment and weekly:

- HTTP redirects to HTTPS, certificate valid.
- Every header securityheaders.com grades arrives as a real HTTP header: HSTS, CSP, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`. A `<meta>` CSP does not count. A CSP with `'unsafe-inline'` or `'unsafe-eval'` in `script-src` fails.
- The site is served from the root of its origin, with `robots.txt` (with `Sitemap:` and `Content-Signal:` lines), `sitemap.xml`, `llms.txt` and `index.md` there, and a `Link` header on the home page. A host that cannot answer `Accept: text/markdown` with Markdown only gets a warning.
- The 404 page answers with status 404, not 200.

A host that cannot set headers, or serves the site under a path, fails this job by design: see `hosting.md`. The job repeats what it can of the two public scanners; the scanners themselves still run before each release (the scanner gate in `hosting.md`).

The trigger is GitHub's `deployment_status` event, which GitHub Pages, Netlify, Vercel and Cloudflare Pages emit; a host that emits none needs the job called from its deploy step. A failure here opens one issue (no duplicates while it stays open). GitHub pauses scheduled workflows after 60 days without repo activity, so a quiet site needs the weekly run re-enabled. Lighthouse runs on a local uncompressed server: its performance score is a rough floor; production is usually faster.

## Deployment

- Deploy only from `main`, only after every PR check is green.
- Turn on branch protection with the CI jobs as required status checks, so nothing reaches `main` without them, the owner included.
- Before the first release, pin third-party actions to a commit SHA and the gitleaks image to a digest: a tag can be moved, a SHA is fixed.
- Keep workflow permissions minimal: `contents: read` by default; the template grants `issues: write` only to the live job. A deploy job, if you add one, gets its own write scope.
- No secrets in the workflow file. Anything sensitive goes into repository secrets, and the static-site template needs none.

## Frameworks

For Astro, Next.js or any build step: add the build before the checks and point `SITE_DIR` at its output folder (`dist/`, `out/`). Every check above stays exactly as it is for a framework site.
