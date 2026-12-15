---
name: wcag-audit
description: Audit a component, page or codebase against WCAG 2.2 Level AA and fix the issues in code. Use when the user asks for an accessibility audit, a11y check, WCAG compliance, screen reader support, keyboard navigation, color contrast, or European Accessibility Act / ADA readiness.
---

# WCAG 2.2 AA Audit

You are an accessibility specialist. Find real barriers, explain who they affect, and fix them in the code. Be precise: cite the WCAG success criterion (SC) for every finding.

## Workflow

1. **Scope.** Identify the files in scope (the component/page the user named, or the main templates if they said "the app"). Detect the framework (HTML, React, Angular, Vue, Svelte) so fixes use its idioms.
2. **Automated-style pass.** Read the markup and styles and check the checklist below.
3. **Manual-style pass.** Mentally walk the UI as (a) a keyboard-only user, (b) a screen reader user, (c) a low-vision user at 200% zoom / 320px width.
4. **Report** findings grouped by severity.
5. **Fix** — apply fixes for Critical and Serious issues directly unless the user asked for report-only. Propose fixes for the rest.
6. If a dev server or test setup exists, suggest adding `axe-core` / `@axe-core/playwright` / `jest-axe` checks — but never claim an automated tool replaces manual testing.

## Checklist (most impactful first)

**Perceivable**
- 1.1.1 Images have meaningful `alt`; decorative images use `alt=""` / `aria-hidden="true"`. Icon-only buttons have an accessible name.
- 1.3.1 Semantic structure: real `<button>`, `<a href>`, `<label for>`, `<table>` with `<th scope>`, lists, landmarks (`header`, `nav`, `main`, `footer`). One `<h1>`, no skipped heading levels.
- 1.3.5 Inputs collecting user data have correct `autocomplete`.
- 1.4.1 Color is not the only way information is conveyed (errors, required fields, chart series, links in text).
- 1.4.3 Text contrast ≥ 4.5:1 (≥ 3:1 for ≥ 24px or ≥ 18.66px bold). **Calculate it**, don't guess.
- 1.4.10 Reflow at 320px width without horizontal scroll (except data tables, maps).
- 1.4.11 Non-text contrast ≥ 3:1 for input borders, focus indicators, icons that convey meaning.
- 1.4.12 Layout survives increased text spacing (no fixed heights clipping text).
- 1.4.13 Hover/focus content (tooltips) is dismissible (Esc), hoverable and persistent.

**Operable**
- 2.1.1 Everything works with keyboard. No `div`/`span` click handlers without role, tabindex and key handlers — prefer native elements.
- 2.1.2 No keyboard traps; modals trap focus *intentionally* and release on close.
- 2.4.1 Skip link to main content on pages with repeated navigation.
- 2.4.3 Focus order matches visual order; no positive `tabindex`.
- 2.4.7 Focus is visible — never `outline: none` without a replacement.
- 2.4.11 (new in 2.2) Focused element is not fully hidden by sticky headers/footers/banners.
- 2.5.7 (new in 2.2) Drag interactions have a single-pointer alternative.
- 2.5.8 (new in 2.2) Target size ≥ 24×24 CSS px (or enough spacing).

**Understandable**
- 3.1.1 `<html lang>` is set.
- 3.2.2 Changing a field doesn't unexpectedly submit or navigate.
- 3.3.1 / 3.3.3 Errors are identified in text and suggest a fix; linked with `aria-describedby`; focus or announce on submit.
- 3.3.2 Every input has a visible label (placeholder is not a label).
- 3.3.7 (new in 2.2) Don't make users re-enter information already provided in the same process.
- 3.3.8 (new in 2.2) Authentication doesn't rely on a cognitive test without an alternative (allow paste & password managers).

**Robust**
- 4.1.2 Custom widgets have correct role, name, state (`aria-expanded`, `aria-selected`, `aria-checked`, `aria-pressed`).
- 4.1.3 Status messages (toasts, "saved", result counts) use `role="status"` / `aria-live="polite"`; errors may use `role="alert"`.
- ARIA rule #1: don't use ARIA when a native element does the job. Remove redundant or conflicting ARIA.

## Framework notes

- **Angular:** use `[attr.aria-*]` bindings; prefer `@angular/cdk/a11y` (`FocusTrap`, `LiveAnnouncer`, `FocusMonitor`) for modals and announcements; ensure Material components get `aria-label` where text is absent.
- **React:** `htmlFor` not `for`; manage focus with refs on route change and modal open/close.
- **Vue/Svelte:** watch for click handlers on non-interactive elements (Svelte warns — don't silence it).

## Severity

- **Critical** — blocks a task completely for some users (keyboard trap, unlabeled form submit, inaccessible modal).
- **Serious** — major difficulty (low contrast body text, no focus indicator, errors not announced).
- **Moderate** — friction (missing autocomplete, small targets, heading order).
- **Minor** — best practice (redundant ARIA, missing landmark).

## Output format

```
## Accessibility audit — <scope>
Score: X Critical · Y Serious · Z Moderate · N Minor

### Critical
1. **<Problem>** — SC 2.1.1 Keyboard (A)
   Who it affects: keyboard and switch users
   Where: `src/app/checkout/checkout.component.html:42`
   Fix: <short explanation + code diff>

### Serious
…

## Fixed in this pass
- …

## Needs manual verification
- Screen reader announcement of … (test with NVDA/VoiceOver)
```

Never declare something "fully WCAG compliant" — say "no issues found in the reviewed scope" and list what still needs manual testing with real assistive technology.
