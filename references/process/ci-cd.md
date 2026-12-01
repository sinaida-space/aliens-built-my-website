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
- A Content Security Policy, as a header or a `<meta>` tag (hosts such as GitHub Pages cannot set headers). Missing HSTS, `X-Content-Type-Options` or `Referrer-Policy` only warns, since many static hosts do not allow them.
- The 404 page answers with status 404, not 200.

The trigger is GitHub's `deployment_status` event, which GitHub Pages, Netlify, Vercel and Cloudflare Pages emit; a host that emits none needs the job called from its deploy step. A failure here opens one issue (no duplicates while it stays open). GitHub pauses scheduled workflows after 60 days without repo activity, so a quiet site needs the weekly run re-enabled. Lighthouse runs on a local uncompressed server: its performance score is a rough floor; production is usually faster.

## Deployment

- Deploy only from `main`, only after every PR check is green.
- Turn on branch protection with the CI jobs as required status checks, so nothing reaches `main` without them, the owner included.
- Before the first release, pin third-party actions to a commit SHA and the gitleaks image to a digest: a tag can be moved, a SHA is fixed.
- Keep workflow permissions minimal: `contents: read` by default; the template grants `issues: write` only to the live job. A deploy job, if you add one, gets its own write scope.
- No secrets in the workflow file. Anything sensitive goes into repository secrets, and the static-site template needs none.

## Frameworks

For Astro, Next.js or any build step: add the build before the checks and point `SITE_DIR` at its output folder (`dist/`, `out/`). Every check above stays exactly as it is for a framework site.
