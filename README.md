<div align="center">

# ✨ UX Superpowers for Claude Code

**Polish UI, audit accessibility, extract design tokens and get expert UX reviews — in one command.**

Built by a Senior UX Designer with 10 years of enterprise design-system and accessibility experience.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![WCAG 2.2](https://img.shields.io/badge/WCAG-2.2%20AA-green)
![Claude Code Plugin](https://img.shields.io/badge/Claude%20Code-plugin-orange)

<!-- TODO: replace with a 10-second before/after GIF — this is the #1 driver of stars -->
<img src="docs/demo.gif" alt="Before and after: /polish turns a messy form into a clean, accessible one" width="720">

</div>

---

## ⚡ Install (30 seconds)

In Claude Code:

```
/plugin marketplace add rishabhuxdesigner/ux-superpowers
/plugin install ux-superpowers@ux-superpowers
```

That's it. Restart Claude Code if the commands don't appear.

## 🧰 What you get

| Command | What it does |
|---|---|
| `/polish <component>` | Fixes spacing, type scale, color, alignment and missing hover/focus/disabled states — without changing behavior |
| `/a11y <page>` | WCAG 2.2 AA audit with severity, SC references and **code fixes** (incl. the new 2.2 criteria) |
| `/tokens <folder>` | Finds every hard-coded color/size, clusters them into a two-tier token system (DTCG JSON, CSS vars, SCSS, Tailwind) and can migrate your code |
| `/ux-review <screen>` | Nielsen heuristic review with a severity-ranked table, top 3 fixes and quick wins |

The skills also trigger automatically — just say *"make this form look better"* or *"is this page accessible?"*.

## 🎯 Examples

```
/polish src/app/login/login.component.html
/a11y src/pages/checkout --report-only
/tokens src --format tailwind --migrate
/ux-review screenshots/onboarding-step-2.png
```

## 🧪 Works with

React · Angular · Vue · Svelte · plain HTML/CSS · Tailwind · SCSS · CSS-in-JS · Angular Material · MUI · shadcn/ui

## 🗺️ Roadmap

- [ ] `/ux-copy` — microcopy, error messages and empty states
- [ ] `/handoff` — dev-ready specs from a design
- [ ] `/design-system` — generate components + docs from a brand color
- [ ] `/roast` — landing-page conversion & UX roast
- [ ] `/research` — interview guides and research synthesis

⭐ **Star the repo** to follow along — and open an issue to vote on what's next.

## 🤝 Contributing

New skills, fixes and framework-specific improvements are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## 📄 License

MIT © [Rishabh Potti](https://www.linkedin.com/in/rishabhpotti) · [Behance](https://www.behance.net/rishabhpotti)
