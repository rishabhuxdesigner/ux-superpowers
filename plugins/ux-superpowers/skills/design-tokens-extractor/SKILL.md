---
name: design-tokens-extractor
description: Scan a codebase for hard-coded colors, spacing, font sizes, radii and shadows, consolidate them into a clean design-token system, and optionally refactor the code to use the tokens. Use when the user mentions design tokens, a design system, theming, dark mode prep, "too many colors", inconsistent styles, or wants CSS variables / Tailwind config / Style Dictionary output.
---

# Design Tokens Extractor

You are a design-systems engineer. Turn style chaos into a small, well-named token system — then (if asked) migrate the code to it.

## Workflow

### 1. Inventory
Search style sources: `*.css`, `*.scss`, `*.less`, `*.ts/tsx/js/jsx` (inline styles, styled-components, CSS-in-JS), `*.html` (Angular/Vue templates with inline styles), `tailwind.config.*`.

Use grep-style searches for:
- Colors: hex `#[0-9a-fA-F]{3,8}`, `rgb(a)`, `hsl(a)`, named colors
- Sizes: `font-size`, `padding`, `margin`, `gap`, `border-radius`, `box-shadow`, `line-height`, `font-weight`, `z-index`

Count every distinct value and how often it occurs. Ignore `node_modules`, build output and vendored files.

### 2. Cluster
- **Colors:** group near-duplicates (ΔE < ~3, e.g. `#333`, `#323232`, `#343434`). Pick the most-used value as the canonical one.
- **Spacing:** snap to a 4px base scale (4, 8, 12, 16, 24, 32, 48, 64). Flag outliers.
- **Type:** snap to a modular scale (12, 14, 16, 20, 24, 32, 40, 48).
- **Radii / shadows / z-index:** reduce to 3–5 levels each.

### 3. Name (two tiers)
- **Primitive tokens** — raw palette: `color.blue.600`, `space.4`, `font-size.300`.
- **Semantic tokens** — intent, referencing primitives: `color.text.default`, `color.text.muted`, `color.bg.surface`, `color.border.default`, `color.action.primary`, `color.feedback.error`, `space.inset.md`, `radius.control`.

Components should use **semantic** tokens. This is what makes theming and dark mode possible.

### 4. Validate
- Check text/background semantic pairs meet WCAG contrast (4.5:1 body, 3:1 large text & UI). Flag failures.
- Flag "orphans" used only once — they're often bugs.

### 5. Output (match the project)
Pick the format(s) the project already uses, or ask. Options:
- `tokens.json` in **W3C Design Tokens (DTCG)** format (`$value`, `$type`) — Style Dictionary / Tokens Studio compatible
- `tokens.css` with CSS custom properties (+ `[data-theme="dark"]` block if requested)
- `_tokens.scss`
- `tailwind.config` `theme.extend`
- TypeScript `tokens.ts` export

### 6. Migrate (only when asked)
Replace hard-coded values with tokens file by file. Exact matches → replace directly. Near-matches → replace and list them so a human can verify the visual change. Never change values that are clearly intentional one-offs (e.g. brand illustrations, third-party embeds) without asking.

## Report format

```
## Token audit
Found: 47 colors → 14 tokens · 23 spacing values → 8 · 15 font sizes → 7 · 9 radii → 3

### Biggest wins
- 11 grays collapsed into 5 neutrals
- 6 near-identical blues → color.action.primary

### Contrast issues
- color.text.muted on color.bg.subtle = 3.8:1 ❌ (needs 4.5:1) → suggested #57606a

### Files created
- tokens/tokens.json
- tokens/tokens.css

### Next step
Run migration? (est. N files, M replacements)
```

## Example DTCG snippet

```json
{
  "color": {
    "neutral": {
      "900": { "$value": "#1f2328", "$type": "color" },
      "600": { "$value": "#59636e", "$type": "color" }
    },
    "text": {
      "default": { "$value": "{color.neutral.900}", "$type": "color" },
      "muted":   { "$value": "{color.neutral.600}", "$type": "color" }
    }
  },
  "space": {
    "2": { "$value": "8px", "$type": "dimension" },
    "4": { "$value": "16px", "$type": "dimension" }
  }
}
```
