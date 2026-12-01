# Build-mode interview script

Ask each of these as a **choice question**, one topic per question, always with a
recommended option marked and reasoning in the description. Adapt wording to the
specific project, but don't skip the substance. Don't proceed to content drafting
until all of these have real answers (not defaults you invented).

1. **Reason to exist** — "Why does this need to be a website, specifically?"
   Options: sell a product/service, book appointments/gigs, build a portfolio/CV
   presence, host a specific project (an art piece, an event, a product launch), other. If the honest
   answer is "no clear reason," say that back to the user before building anything.

2. **Primary outcome** — "What's the one thing success looks like for this site?"
   Options tailored to the user's context: get booked, sell a product or piece,
   get hired/contracted, grow an audience/following, other.

3. **Primary visitor & their one action** — "Who lands here, and what's the single
   thing they should do?" (e.g. "a diner, and they should book a table", "a trial user, and they
   should sign up", "a gallery curator, and they should book a call").

4. **Tech stack** — recommended: static HTML/CSS/JS (no build step, fastest, easiest
   to secure). Alternatives: Astro (component reuse across future sites), Next.js
   (only if server logic/auth/forms-with-backend are actually needed), or "you decide."

4b. **Host and domain.** Ask where the site will live and on which domain.
   The host must set custom HTTP headers and serve the site from the root of
   its own origin (domain or subdomain), or the release fails the scanner gate
   (`references/process/hosting.md`). Recommend from its host table; a host
   without headers or a path-based URL (e.g. GitHub Pages project page) is
   offered only as "draft, moves before release."

5. **Content readiness** — "Do you have copy and images ready, or should I draft
   placeholder copy for you to edit?" If drafting: never invent real facts (pricing,
   credentials, testimonials, dates) — mark unknowns as `[NEEDS CONTENT: ...]`.

6. **Priority ranking** — ask the user to rank: aesthetic/beauty, load speed, SEO,
   conversion, accessibility. Use this as the tie-breaker later (e.g. a heavy hero
   animation vs. fast load time).

7. **Bloom/glow branding** — default no. Only proceed to `references/design/glow-logo.md`
   if the user says yes here (or asked for it earlier in the conversation).

8. **Repo workflow** (only if the project lives in a git forge such as GitHub) — confirm scope for this session: new issue(s) to open, which
   branch to work from, whether this is a fresh feature or a fix to something already
   in flight. See `references/process/gh-workflow.md`.
