---
name: aliens-built-my-website
description: "Build or audit websites, landing pages, and web apps for purpose, UX, security, and GDPR. Runs a content-approval interview before building, or audits existing sites against the same checklist. Use to build, design, redesign, or review any site."
---

# aliens-built-my-website: Website Builder & Auditor

Two modes, one consulting-grade bar: evidence-based findings, structured saved deliverables, executive-first summaries, strengths alongside gaps, and client-owned sequencing decisions.

## Required methodology

For build, redesign and UX audit tasks, load the installed `typography` skill
(Tardis Type) and its `references/editorial-and-cognitive-methods.md`: Editing
and Screen reading and interaction. Resolve the reference within that skill's
root; obtain it if missing. Check these principles in the rendered interface
alongside the existing accessibility and UX checks.

## Gotchas (read first)
- **Never skip the interview or content-approval gate** in Build mode to jump straight to code.
- **Non-negotiables on every site:** privacy policy, dark-pattern-free cookie banner (zero tracking before consent), styled 404, WCAG 2.1 AA, security headers, and agentic-readiness baseline.
- **Anti-slop visual rules:** no `01/02/03` decorative index numbers; no tiny ALL-CAPS small-caps headings (sentence case only); never overlap elements at any viewport (test 375px and short windows); every page opens scrolled to the top.
- **WebGL & Safari perf:** never call `loseContext()` (blanks macOS Chrome white); avoid per-frame CSS filter or SVG blur; Geist Pixel stays >= 16px (12px footer only).
- **Previews:** camera/mic pages must use `localhost` or `https` (never `http` LAN IP); other visual reviews use a phone-openable LAN IP.
- **HDR glow is opt-in only:** never run `scripts/hdr_glow.py` or read `references/design/glow-logo.md` unless explicitly requested.
- **Agent-agnostic:** use structured choice questions if available (else numbered options), fresh-context QA workers (or separate sessions), and a real browser preview when available.

## Mode Detection (load ONLY the mode playbook you need)
- **Build mode** ("build / design / redesign a site, landing page, or web app"): read `references/build-mode.md` and `templates/interview-questions.md`.
- **Audit mode** ("check / audit / review my site"): read `references/site-review.md`, `templates/site-review-checklist.md`, `templates/site-review-brief.md`, and `references/compliance/risk-matrix.md`.
- **Ambiguous ("what do you think of X"):** ask with a choice question (Audit recommended when a site already exists).

## Reference Map (pull on demand per phase)
- **UX & Perf:** `references/ux/ux-heuristics.md`, `references/ux/performance-adaptive.md`
- **Compliance & Risk:** `references/compliance/{security-checklist,accessibility-wcag,gdpr-checklist,risk-matrix}.md`
- **Design & Motion:** `references/design/{anti-slop,animation-principles,motion-craft,fonts,typography,design-resources}.md` (+ opt-in `glow-logo.md`)
- **Growth:** `references/growth/{seo-checklist,agentic-readiness}.md`
- **Process & QA:** `references/process/{hosting,gh-workflow,ci-cd,qa-agents}.md`
- **Templates & Scripts:** `templates/{privacy-policy.md,cookie-banner.html,404.md,ci.yml,lighthouserc.json,htmlvalidate.json,hosting/}`, `scripts/hdr_glow.py`
