---
description: Extract design tokens from hard-coded styles (and optionally migrate)
argument-hint: [folder] [--format css|scss|json|tailwind|ts] [--migrate]
---

Use the `design-tokens-extractor` skill on: $ARGUMENTS

Default scope is the whole project (excluding node_modules and build output). Default format: match what the project already uses, else CSS variables + DTCG JSON. Only refactor code to use the tokens if `--migrate` is present.
