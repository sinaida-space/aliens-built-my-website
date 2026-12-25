<div align="center">
  <img src="assets/mood-board/computas.png" alt="CRT monitors glowing red among rose bushes at night" width="100%" />
</div>

# aliens built my website

**aliens-built-my-website** is an agent skill that builds and audits websites against one bar:
does it have a real reason to exist, does it solve something, is it beautiful,
usable, secure, and GDPR-compliant. No exceptions on the last part.

---

## Who I am

I’m Sinaida Krivchenko, a new media artist working in TouchDesigner, generative
AI and code, based in Prague. Before this I spent six years on independent
cultural projects in Amsterdam, and before that I trained as a biomedical
engineer and went through the IT Leadership Program at General Electric.
I design visual worlds meant to be experienced in physical spaces, and I direct
the AI agents that build the systems behind them.

**[sinaida.eu](https://sinaida.eu/)** · **[@theswansarenotwhattheyseem](https://www.instagram.com/theswansarenotwhattheyseem/)**

---

## Why I built this

I wanted a website. What I actually wanted was a *system*: something&nbsp;that would
ask the right questions before writing a single line of code, hold the line on the boring-but-essential parts (a privacy policy that isn’t a placeholder, a cookie banner that isn’t a dark pattern, a 404 page that doesn’t break the illusion), and still leave room for something that looks like it belongs in a gallery instead of a template marketplace.

I love that a website can be both: an engineering problem with real constraints
(load time, accessibility, GDPR, security headers) and a beautiful object.
Biomedical engineering taught me that a system’s elegance shows up in how it handles its edge cases as well as its happy path. This skill is that instinct
applied to web design: interview first, approve content before building, then
build something that’s fast on a bad connection and gorgeous on a good one.

It also audits. Half the web is existing sites nobody’s checked against a real
standard since launch. This does that too, against the exact same checklist it builds against: Nielsen Norman Group’s usability heuristics, GDPR compliance,
technical SEO, adaptive performance for slow networks and weak GPUs, and fonts
that are actually free to use commercially and actually readable.

---

## What’s in here

- **`SKILL.md`, `references/`, `templates/`, `scripts/`**: the full skill for any agent that reads `SKILL.md`,
  at the root of this repository, organized into folders with their own explanations: `references/compliance`,
  `references/design`, `references/growth`, `references/ux`,
  `references/process` for the checklists it builds and audits against;
  `templates/` for the actual deliverables (privacy policy, cookie banner,
  404, audit report format); `scripts/` for the opt-in HDR glow-logo tool.
  Start at `SKILL.md`, which routes to
  everything else.
- **`assets/`** is source material, not part of the skill itself:
  `assets/mood-board/` (aliens, CRT terminals, roses, neon: the aesthetic
  this project keeps in mind even when the deliverable is a privacy policy).
  The images in `assets/` are mine, made with Midjourney.

## How it works

**Build mode**: ask why the site needs to exist at all, what business outcome
it serves, who’s visiting and what they should do, before drafting content,
and before drafting content before touching implementation. Every build ships
with a real privacy policy, a consent-respecting cookie banner, a site-styled
404, adaptive/light-mode performance, and a font stack that’s actually licensed
for commercial use.

**Audit mode**: the same checklist, run against a site that already exists.
Reports gaps by severity: a missing privacy policy outranks a suboptimal font.

<div align="center">
  <img src="assets/mood-board/stage-computers.png" alt="A stage-lit arrangement of glowing screens" width="100%" />
</div>

---

**[sinaida.eu](https://sinaida.eu/)** · **[@theswansarenotwhattheyseem](https://www.instagram.com/theswansarenotwhattheyseem/)**

<div align="center">
  <img src="assets/mood-board/dark-neon.png" alt="Alien figures beside terminal screens in red and blue neon" width="100%" />
</div>

This repo is a production mirror.

I develop in a private repo and publish releases here. Issues and ideas are welcome: I read them and carry them over. Pull requests stay open as suggestions; I carry good changes over by hand and then close the PR.
