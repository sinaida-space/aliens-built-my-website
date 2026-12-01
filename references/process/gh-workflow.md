# GitHub hygiene for site work synced to the project's own repo

Issues are the task manager; branches map to issues; PRs merge to main. Push in
batches, and confirm with the user before every push to the shared repo — standard
practice, not specific distrust of this workflow.

## Issues as task list
- One issue per meaningful unit of work: a page, a feature (cookie banner, 404,
  audit-fix batch), or a bug. Title imperative ("Add cookie consent banner", not
  "Cookie banner").
- Label by category where useful: `content`, `design`, `security`, `gdpr`, `seo`,
  `bug`.
- Close an issue via its merging PR (`Closes #12` in the PR body) rather than
  closing manually — keeps the audit trail intact.

## Branches
- One branch per issue: `feature/<short-slug>` or `fix/<short-slug>`, e.g.
  `feature/cookie-consent-banner`, `fix/404-page-styling`.
- Never commit directly to `main` for anything beyond a trivial one-line fix — even
  solo, a PR gives a reviewable diff and a clean history.
- Rebase or merge `main` into the feature branch before opening the PR if it's gone
  stale, rather than letting conflicts pile up.

## PRs
- PR description: what changed, why, and the QA report from
  `qa-agents.md` (lenses run, findings, what is fixed, what is open). CI from
  `ci-cd.md` must be green before merge.
- Reference the issue it closes.
- Squash-merge by default to keep `main` history readable, unless the user wants full
  history preserved for a specific PR.

## Large refactors: one block at a time
For any change that touches more than a handful of files or rewrites a whole
page/component, don't let the agent take the whole thing in one pass. Split it
into blocks (e.g. one section, one component, one page at a time), verify each
block before moving to the next. A confident-sounding agent is not a correct
one — catching a bad block early is cheap; unwinding a full-site rewrite isn't.

## Push discipline
- Batch related commits into one push rather than pushing after every file edit.
- Before any push: `git status`, review the diff, confirm nothing sensitive
  (API keys, `.env`, credentials) is staged, then ask the user to confirm the push.
- Never force-push to `main`; only force-push a feature branch, and only after
  confirming the user is not mid-review on it.
