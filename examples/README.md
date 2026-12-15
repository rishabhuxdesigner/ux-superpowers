# Examples

Sample code for trying UX Superpowers without pointing it at your own project.

## `messy-signup/`

A small signup page (plain HTML + CSS) with deliberate problems for every command:

| Try | What it should catch |
|---|---|
| `/polish examples/messy-signup` | Magic-number spacing, three font families, two buttons that look identical, heavy shadow, centered body text, no hover/focus states |
| `/a11y examples/messy-signup --report-only` | Placeholders used as labels, `div` buttons with no keyboard access, missing `alt`/`lang`, `outline: none`, low-contrast text, modal without focus handling, error shown only in red |
| `/tokens examples/messy-signup` | Near-duplicate blues (`#4a90e2`, `#4A90E2`, `#4a90e3`, `#4b91e2`) and greys, ad-hoc radii and font sizes |
| `/ux-review examples/messy-signup/index.html` | No clear primary action, vague password rules, empty "Your Projects" area, destructive action hidden in the footer |
| `/ux-copy examples/messy-signup --review-only` | "SUBMIT", "OK / No", "click here", "Error: Invalid input (ERR_VALIDATION_422)", "Operation completed successfully!", inconsistent capitalization |

## Tips

- Copy the folder first (`cp -r examples/messy-signup /tmp/try`) so you can run each command on a fresh copy.
- Run the commands in sequence on one copy — `/tokens` → `/polish` → `/a11y` → `/ux-copy` — to see how they build on each other.
- Want to add an example for React, Angular or Vue? See [CONTRIBUTING.md](../CONTRIBUTING.md).
