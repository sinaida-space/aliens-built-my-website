# Process — how work ships in this repo

- **`gh-workflow.md`** — issues-as-task-manager and branch hygiene for
  syncing a site's work to its own repo: an issue per
  feature/page, a branch per issue, PR back to `main`, confirm before each
  push.

- **`ci-cd.md`** — the CI workflow every built site ships with and the
  deployment rules around it (template: `templates/ci.yml`).
- **`qa-agents.md`** — the QA gate run by independent agents, one lens
  each, before every PR and release.

This folder is kept separate from `compliance/`, `design/`,
`growth/`, and `ux/` because it’s the only reference here about *how the
work gets shipped*, not about a quality bar the shipped result has to clear.
