# aliens-built-my-website: Audit Mode Playbook & SEO Source

## AUDIT MODE

Deliver a consulting-grade, risk-rated report — not a checklist dump — and
always as a real saved document. Steps:

1. **Scope.** Fetch/inspect the site (a web-fetch tool or a browser, or ask for a repo/local path if
   the tool can’t reach it). Confirm what’s in scope (whole site vs. specific
   pages/flows) if it’s ambiguous.
2. **Walk the checklist.** Use `templates/site-review-checklist.md` against
   `references/ux/ux-heuristics.md` (including its cognitive-load scan and a
   2–3 visitor perspective review on the primary conversion action),
   `references/compliance/accessibility-wcag.md` (the full
   WCAG 2.1 AA pass, not just a contrast/alt-text spot check),
   `references/compliance/security-checklist.md`, `references/compliance/gdpr-checklist.md`,
   `references/growth/seo-checklist.md`, `references/growth/agentic-readiness.md` (its
   baseline, plus protocol/commerce items; mark the ones that don’t apply as N/A rather than
   skipping silently for a non-commerce site), and run both public scanners
   from `references/process/hosting.md` on the live URL: their grades go into
   the executive summary, and a host that cannot set headers or serves the
   site under a path is its own finding,
   `references/ux/performance-adaptive.md`,
   `references/design/fonts.md` (license + readability), `references/design/typography.md`
   (heading hierarchy, type scale, micro-typography), `references/design/anti-slop.md`
   (treat repeated hits across categories, not one stray gradient, as a real
   finding), and `references/design/animation-principles.md` +
   `references/design/motion-craft.md`'s Never Ship table for any hover/
   transition/scroll motion found on the site — flag `prefers-reduced-motion`
   non-support as a Medium-to-High impact accessibility finding, not just a
   style note. On a large site, split the walk across the QA lenses in
   `references/process/qa-agents.md` and run them in parallel. A repo with
   no CI, or with CI missing the checks in `references/process/ci-cd.md`,
   is a finding too.
3. **Turn every real gap into a numbered finding.** Sequential IDs (F-001,
   F-002,…) regardless of category. Rate each independently on Impact and
   Probability, then combine via `references/compliance/risk-matrix.md` — never assign an
   overall severity by eyeballing it.
4. **Write the deliverable.** Fill out `templates/site-review-brief.md` in full —
   executive summary, methodology, sortable risk-summary table, one detailed
   write-up per finding, a “what’s already working” section, and next-steps
   framing. Save it to `docs/audits/<site-slug>-audit-<YYYY-MM-DD>.md` in the
   site’s repo/project if one exists, otherwise the current working directory.
   Tell the user the file path.
5. **Present, then hand the decision back.** Summarize the executive summary
   and risk table in chat, and ask which findings (by number) they want turned
   into fixes and in what order. The document exists as a standing artifact
   regardless of the answer — it’s the record, not a disposable checklist.
6. **If the user commissions fixes**, that becomes a build-mode pass scoped to the
   chosen findings (interview only needed for gaps that touch content/
   priorities, not for e.g. adding security headers).

## On the SEO source (claude-seo)

Only the checklist knowledge in `references/growth/seo-checklist.md` comes from
the `AgriciDaniel/claude-seo` project; no scripts, installers, hooks or MCP
integrations from it are used. Its provenance check is recorded in
`references/growth/README.md`. Re-check that repo before pulling more from it.
