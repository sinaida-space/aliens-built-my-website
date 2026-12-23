# aliens-built-my-website: Build Mode Playbook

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
visitor perspective review), `references/compliance/accessibility-wcag.md`,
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
