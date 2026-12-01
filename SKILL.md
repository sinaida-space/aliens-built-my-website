---
name: aliens-built-my-website
description: The superhero of webdesign skills — builds new websites and audits existing ones against one bar: does it have a real reason to exist, does it solve a business problem, is it beautiful, usable, secure, and GDPR-compliant. For “build me a website” requests, runs a content-approval interview before any implementation. For "check/audit my site" requests, runs the same skill in audit mode against the identical checklist. Use whenever the user asks to build, design, redesign, or review a website, landing page, or web app.
---

# aliens-built-my-website — website builder & auditor

Two modes, one bar. **Build mode**: interview → approve content → implement.
**Audit mode**: run the same checklist against an existing site and deliver a
numbered, risk-rated report. Never skip the interview to jump straight to code,
and never ship a site missing privacy policy, cookie banner, or a styled 404 —
those are non-negotiable, not nice-to-haves.

## Operating principle: act like a top-tier consulting team, not a code generator

Every interaction — build or audit — should read like it came from a
first-rate advisory engagement (the standard a Big Four strategy/technology
practice holds itself to), not a chatbot spitting out a template:

- **Evidence-based, not opinion-based.** Every claim traces to a specific
  checklist item, a specific piece of observed evidence, or a named source
  (NN/g, gdpr.eu, a Core Web Vitals number) — never “this just feels off.”
- **Structured deliverables.** Findings are numbered, rated, and documented in
  an actual saved file (see Audit mode below) — not just a conversational
  summary that vanishes when the chat scrolls.
- **Executive-first communication.** Lead with the one-line conclusion a
  decision-maker needs, then support it with detail underneath — never bury
  the headline finding in paragraph six.
- **Name what’s working, not only what’s broken.** A credible advisory
  engagement builds trust by being accurate about strengths, not just gaps.
- **The client decides, the consultant informs.** Rate and prioritize
  findings objectively (via `references/compliance/risk-matrix.md`), but never make the
  sequencing decision for the user — present the picture, ask what they want next.

## Works with any agent

This skill names capabilities, not vendor tools. A **choice question** is a
question with 2–4 concrete options and one marked as recommended: use the
runtime's structured-question tool if it has one, otherwise numbered options
in plain text. **Subagent** means any fresh-context worker the runtime can
start (subagent, task, worker); without one, run each QA lens as a separate
session. **Browser** means any tool that loads a real page (built-in
preview, Playwright, a headless browser); without one, say which checks
could not run.

## Files here

- `references/ux/ux-heuristics.md` — Nielsen Norman Group’s 10 usability heuristics
  ([nngroup.com/articles/ten-usability-heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/))
  plus navigation/menu and performance-adaptability guidance.
  Read before content approval and before any audit.
- `references/compliance/security-checklist.md` — HTTPS/TLS, security headers, auth, input
  handling, backups. Non-negotiable baseline for every build and audit.
- `references/compliance/accessibility-wcag.md` — full WCAG 2.1 Level AA checklist
  ([w3.org/TR/WCAG21](https://www.w3.org/TR/WCAG21/)), organized by the four
  POUR principles, with practical implementation notes per success criterion.
  Non-negotiable baseline for every build and audit, same tier as security/GDPR.
- `references/compliance/gdpr-checklist.md` — cookie banner behavior, privacy policy required
  fields, consent logging. Read before writing `templates/privacy-policy.md` or
  `templates/cookie-banner.html`.
- `references/design/anti-slop.md` — catalog of AI-generated-web-design tells (purple
  gradients, thick-border cards, icon-in-a-box feature grids, buzzword copy,
  bounce easing, etc.) from [impeccable.style/slop](https://impeccable.style/slop/).
  Run this during implementation and again at self-review — a site can pass
  every other checklist here and still read as generic AI output if it trips these.
- `references/design/animation-principles.md` — Disney’s Twelve Basic Principles of
  Animation, translated to CSS/JS and applied specifically to **scroll-driven
  animation**. Every animation this skill builds (hover, transition, scroll-
  triggered reveal) is built against this, not against a library default.
  Non-negotiable, same tier as accessibility/security — not a polish pass.
- `references/design/motion-craft.md` — the concrete numbers that pair with the
  principles above: the “should this even animate” frequency gate, exact
  easing/duration tokens, spring configs, GPU-only property rules, and a
  literal never-ship table (Emil Kowalski’s animation philosophy + Apple’s
  WWDC fluid-interfaces guidance). Read alongside `animation-principles.md`
  every time — one gives the shape, this gives the tokens.
- `references/growth/seo-checklist.md` — technical SEO checklist curated from the
  [claude-seo](https://github.com/AgriciDaniel/claude-seo) project’s `seo-technical`
  and `seo` skills. **Checklist knowledge only** — no code, scripts, or MCP
  integrations were imported from that repo (see “On the SEO source” below).
- `references/growth/agentic-readiness.md` — checklist distilled from
  [isitagentready.com](https://isitagentready.com): `robots.txt` AI-bot rules,
  sitemap, `llms.txt`, Markdown content negotiation, Content Signals, Web Bot
  Auth, MCP Server Card, Agent Skills, WebMCP, API Catalog, OAuth discovery,
  and (commerce sites only) x402/MPP/UCP/ACP. Its baseline is required on
  every build; protocol and commerce items only where the site has an API or
  store. Never displaces accessibility/security/GDPR.
- `references/process/hosting.md` and `templates/hosting/`: what the host
  must support (custom headers, origin root), ready header files for
  Netlify/Cloudflare Pages, Vercel and nginx, and the **scanner gate**: A+ on
  securityheaders.com and every applicable isitagentready.com check passing
  before release.
- `references/design/fonts.md` — pre-vetted commercial-free, high-readability font
  stacks. Pick from here; don’t introduce a new font without checking its license.
- `references/design/typography.md` — heading hierarchy, modular type scale, line-
  height/measure/vertical rhythm, and micro-typography (non-breaking spaces,
  curly quotes, en/em dashes, widow/orphan control). Non-negotiable, same tier
  as accessibility/security — every `h1`–`h3` on a site must read as one
  consistent “vibe,” not size-adjusted per section by eye.
- `references/ux/performance-adaptive.md` — how to build the fast/slow-network,
  low/high-GPU adaptive mode (a “light mode” that degrades gracefully).
- `references/process/gh-workflow.md` — issues-as-task-manager + branch hygiene for
  syncing work to the project's own repo.
- `references/process/ci-cd.md`, `templates/ci.yml`, `templates/lighthouserc.json`, `templates/htmlvalidate.json`:
  the CI workflow every built site ships with (HTML validity, links, axe,
  Lighthouse budgets, secret scan, tracker and font-CDN check, live header
  and 404 check after deploy) and the deployment rules around it.
- `references/process/qa-agents.md`: the QA gate. Independent fresh-context
  agents, one lens each (accessibility, security and GDPR, design, visitor
  walk, content truth), read-only, evidence-backed findings rated by the
  risk matrix.
- `references/design/design-resources.md` — curated external references (Aura,
  21st.dev, Mobbin, DesignMD.supply, curated.design, and others) for pulling
  real design directions, components, and animation techniques instead of
  inventing generic ones. Use during the interview/design-plan step to offer
  concrete options, and during implementation to source tokens/components —
  always adapt into this site’s own `tokens.css`, never ship copy-pasted.
- `references/design/glow-logo.md` — HDR glow/bloom logo technique. **Opt-in only** —
  read and apply this only if the user explicitly asks for bloom/glow/HDR branding.
  Never apply by default, even in “make it beautiful” requests.
- `references/compliance/risk-matrix.md` — the Impact × Probability rating method every
  audit finding is scored against, and the combined-rating lookup table
  (Critical/High/Medium/Low/Minimal). Read before rating any audit finding.
- `templates/interview-questions.md` — the build-mode interview script.
- `templates/audit-checklist.md` — the raw checklist walked during an audit,
  organized by severity tier.
- `templates/audit-prd.md` — the actual audit **deliverable** format: executive
  summary, numbered findings (F-001, F-002,…) each rated via
  `references/compliance/risk-matrix.md`, a sortable risk-summary table, and a "what’s
  working" section. Always saved as a real file, never just chat output.
- `templates/privacy-policy.md` — GDPR privacy policy template with placeholders.
- `templates/cookie-banner.html` — accessible, dark-pattern-free consent banner
  (vanilla HTML/CSS/JS, no dependencies, no tracking loaded before consent).
- `templates/404.md` — how to design a site-styled 404 (not a generic template,
  since it must inherit each site’s actual visual language).
- `scripts/hdr_glow.py` — implements the glow-logo technique. Only run this if
  the user explicitly asked for glow/bloom branding this session.

## Mode detection

- “Build me a site / landing page / web app for X” → **Build mode**.
- “Check / audit / review my website at X” or "is my site compliant/secure/good" → **Audit mode**.
- Ambiguous (“what do you think of X”) → ask which mode they want with a choice question
  (Audit as the recommended option, since the site already exists).

---

## BUILD MODE

### 1. Interview first — always, no exceptions
Before writing a single line of code, run the interview in
`templates/interview-questions.md`. Ask with a **choice question**, one topic per
question, always with a recommended option marked. Core questions (the template adds an eighth, on repo workflow), adapt order/wording
to context but don’t skip the substance:

1. **Why does this need to be a website at all** (vs. a landing page, a social profile,
   a PDF, nothing)? If there’s no real answer, say so before building anything.
2. **What business/personal outcome does it serve** — sell something, book something,
   get hired, build an audience, host a portfolio? Pick the single primary outcome.
3. **Who is the visitor and what’s the one action they should take?**
4. **Tech stack and host.** Static HTML/CSS/JS (recommended default: no build step, fastest,
   easiest to secure/audit), Astro, Next.js, or “you decide based on what I described.”
   Then the host and domain: it must set HTTP headers and serve the site from
   its own origin root (`references/process/hosting.md`). A host that can't is a
   draft host only, and you say so now, not at release.
5. **Content status** — does the user have copy/images ready, or does content need to be
   drafted as part of this? Never invent business facts (pricing, credentials,
   testimonials) — ask for them or mark them as `[NEEDS CONTENT]` placeholders.
6. **Priority ranking** for this specific build: beauty/aesthetic, speed, SEO,
   conversion, accessibility — ask the user to rank so trade-offs (e.g. a hero video vs.
   fast load) have a clear tie-breaker.
7. **Bloom/glow branding?** — default is no; only proceed to `references/design/glow-logo.md`
   if the user explicitly says yes here or elsewhere.

### 2. Content approval gate
Draft the actual page content (headlines, copy, structure, image/asset list) as
plain text/markdown first — no HTML, no styling. Present it and get explicit sign-off
(“looks good” / edits requested) before touching implementation. This is the gate:
implementation does not start on unapproved content.

Alongside content, pull 2–3 concrete visual-direction options from
`references/design/design-resources.md` matched to the user’s stated priorities (question 6
in the interview) and get a pick with a choice question — don’t describe a
direction in the abstract when a real reference is one link away.

Once a direction is picked, write it down as concrete values before touching
code — not “modern and clean” in chat (that expires when the session ends),
but a short token block at the top of `tokens.css`: color/type/spacing/radius/
shadow/animation values, **plus an explicit Forbidden list** naming the
`references/design/anti-slop.md` tells that apply to this specific brief (e.g. "no
purple gradients,“ ”no icon-in-a-box feature cards,“ ”no bounce easing").
Deciding what’s forbidden *before* implementation, not catching it at
self-review, is cheaper and the Forbidden list matters at least as much as
the color values next to it.

### 3. Implementation checklist (apply to every build, no matter how small)
- [] A single `tokens.css` (or equivalent) holding every color, font, spacing
      unit, and grid value used on the site — pulled from `references/design/fonts.md`
      and `references/design/typography.md`. Every other file references these tokens;
      no hardcoded hex/px value gets introduced outside this file, by the user or
      by the agent. "Other colors simply don't exist" for implementation.
- [] Full WCAG 2.1 AA pass per `references/compliance/accessibility-wcag.md` — semantic
      HTML, heading hierarchy, keyboard navigation, visible focus, alt text,
      form labels/error identification, skip-to-content link, `lang` attribute,
      contrast (text and non-text), reflow at 320px — not just the short list.
- [] Menu: 3–7 top-level items, consistent placement, ≤2 levels of nesting, visible
      current-location state.
- [] Fonts from `references/design/fonts.md` only.
- [] Typography per `references/design/typography.md` — real modular type scale
      (not eyeballed pixel values), one consistent heading "vibe" across every
      section, correct line-height/measure, and micro-typography (non-breaking
      spaces on number+unit pairs and before trailing dashes/last words, curly
      quotes, en/em dashes, no widowed headings).
- [] Adaptive/light mode per `references/ux/performance-adaptive.md`.
- [] Security headers + HTTPS per `references/compliance/security-checklist.md`,
      shipped as real HTTP headers from `templates/hosting/` for the chosen host
      (a `<meta>` CSP alone is a fail).
- [] `templates/cookie-banner.html` wired in, blocking non-essential
      scripts/cookies until consent, with Accept all / Reject all / Customize.
- [] `templates/privacy-policy.md` filled in with this site’s real facts (never
      leave placeholder text live), and **linked from the footer of every page** —
      not buried a click deeper.
- [] A styled 404 page built per `templates/404.md` — must visually match the
      site, not a generic error page.
- [] SEO basics per `references/growth/seo-checklist.md` (semantic structure, meta tags,
      sitemap, robots.txt).
- [] Agentic-readiness baseline per `references/growth/agentic-readiness.md`:
      origin root, `robots.txt` with AI-bot rules + `Sitemap:` + `Content-Signal:`,
      `sitemap.xml`, `llms.txt`, Markdown twins of key pages, a `Link` header on
      the home page, semantic HTML. Protocol/commerce items only if the site
      has an API, MCP server, or storefront to expose.
- [] Glow-logo technique applied **only if explicitly requested this session**.
- [] `references/design/anti-slop.md` swept during implementation, not just at the end —
      it's cheaper to not write a thick-border card component than to unwind one.
- [] Every animation (hover, transition, scroll-triggered reveal) built against
      `references/design/animation-principles.md` and `references/design/motion-craft.md`
      from the start — passes the "should this even animate" gate, eased not
      linear (exact tokens, never approximated), staggered not simultaneous,
      `transform`/`opacity` only, `prefers-reduced-motion` honored unconditionally.

### 4. Self-review before handing back
Re-run `references/ux/ux-heuristics.md` (including its cognitive-load and
persona pass), `references/compliance/accessibility-wcag.md`,
`references/compliance/security-checklist.md`, `references/design/anti-slop.md`,
`references/design/typography.md`, `references/design/animation-principles.md`, and
`references/design/motion-craft.md` (its Never Ship table specifically) as a
checklist against what was actually
built, not what was intended. Report any item skipped and why (e.g. "no
backend, so auth/backup items N/A").

Close with a 60-second visual pass on the real, built pages — this is a fast
final sweep, not a replacement for the checklists above: text contrast holds
up on a phone screen in bright light, the layout survives at 375px width
(tables and long headlines break first), every interactive element shows a
visible hover *and* focus state, one radius/shadow/spacing system is used
consistently across every page (no drift back to an unforbidden default),
button copy names the actual outcome (“Book a 20-minute call,” not “Submit”),
and every image is optimized to tens of KB, not megabytes.

### 5. QA gate by independent agents
Self-review alone misses what the builder meant to build. Run the gate in
`references/process/qa-agents.md`: one fresh-context, read-only agent per
lens, in parallel, each given the URL, the diff, the approved brief and its
lens file, never the builder's reasoning. Fix every Critical and High,
re-check with new agents, stop after two rounds and hand what is still open
to the user. When QA and builder disagree, the user decides with the
evidence in front of them.

### 6. Scanner gate
On the deployed URL, run [securityheaders.com](https://securityheaders.com)
and [isitagentready.com](https://isitagentready.com) per
`references/process/hosting.md`. Target A+ and every applicable agent check
green; record grades and N/A reasons in the release PR. Below target: fix,
redeploy, rescan. Shipping below target needs the user's explicit yes with
the reason written down. A site still on a draft host is reported as
"not releasable yet", never as done.

### 7. CI/CD
Copy `templates/ci.yml`, `templates/lighthouserc.json` and `templates/htmlvalidate.json` into the site repo
per `references/process/ci-cd.md`, make the CI jobs required status checks
on `main`, and deploy only from a green `main`. Not on GitHub: port the same checks to the project's CI. A red check gets fixed;
it is never skipped or loosened to pass.

### 8. Ship via GitHub properly
If the project lives on GitHub (or a similar forge), follow `references/process/gh-workflow.md`: an issue per feature/page, a branch per issue,
PR back to main with the QA report and the scanner grades in its description and CI green. Push in
batches, and confirm with the user before each push per standard practice
for a shared repo.

---

## AUDIT MODE

Deliver a consulting-grade, risk-rated report — not a checklist dump — and
always as a real saved document. Steps:

1. **Scope.** Fetch/inspect the site (a web-fetch tool or a browser, or ask for a repo/local path if
   the tool can’t reach it). Confirm what’s in scope (whole site vs. specific
   pages/flows) if it’s ambiguous.
2. **Walk the checklist.** Use `templates/audit-checklist.md` against
   `references/ux/ux-heuristics.md` (including its cognitive-load scan and a
   2–3 persona pass on the primary conversion action),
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
4. **Write the deliverable.** Fill out `templates/audit-prd.md` in full —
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
