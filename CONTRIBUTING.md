# Contributing

Thanks for helping make UX Superpowers better!

## Adding a skill

1. Create `plugins/ux-superpowers/skills/<skill-name>/SKILL.md` with frontmatter:
   ```yaml
   ---
   name: skill-name
   description: What it does AND when Claude should use it (trigger phrases).
   ---
   ```
2. Add a matching slash command in `plugins/ux-superpowers/commands/<name>.md`.
3. Add a row to the README table.
4. Test it on at least two real projects (different frameworks if possible).

## Quality bar

- Every finding or change must be specific (where + what + why).
- Never change app behavior unless the skill's purpose is to.
- Accessibility guidance must cite the WCAG success criterion.
- Keep `SKILL.md` under ~300 lines; move long references into a `references/` folder next to it.

## Pull requests

- One skill or fix per PR.
- Include a before/after screenshot or sample output.
- Bump the version in `plugin.json` and `marketplace.json` for releases.
