---
name: design-qa-and-accessibility
description: >-
  Use when checking an implemented page or build against the approved design
  before sign-off or release, and when auditing a site or mockup for WCAG 2.2
  accessibility issues.
---
# Design QA & Accessibility Audit
Adapted and condensed from [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills) (MIT).

## Design QA checklist
**Visual:** token colors, exact type styles, spacing per spec, radius/shadow, icons, image ratio.
**Layout:** grid alignment; every breakpoint (375/768/1024/1440); no overflow/clipping.
**Interaction:** all states render; transitions per spec; targets ≥44px; keyboard order; visible focus.
**Content:** real content fits (longest language, long names, big prices); truncation; empty/error/loading states; no lorem ipsum.
**Accessibility:** screen reader, AA contrast, focus management, ARIA, reduced motion.
**Cross-platform:** browsers, devices, OS text scaling, densities.

Process: dev self-check → designer pass with devtools against the spec → one bug per issue with design-vs-build screenshots, steps, severity → verify fixes → log recurring issues.

## Accessibility audit (WCAG 2.2 AA)
- **Perceivable:** alt text (empty for decorative), reflow at 400%/320px, contrast 4.5:1 / 3:1, not color-only, correct `lang`.
- **Operable:** keyboard reachable, no traps, focus not obscured by sticky headers/banners, skip link, targets ≥24×24 (aim 44), no flashing.
- **Understandable:** clear labels, predictable nav, text errors with suggestions, no surprise context change.
- **Robust:** semantic HTML, ordered headings, landmarks, valid ARIA, status messages via aria-live.

Severity: 1 Critical · 2 Major · 3 Minor · 4 Enhancement. Issue format: description · URL · WCAG criterion · severity · impact · fix · code example. Test with keyboard, screen reader, zoom, color-blind simulation, axe/Lighthouse (automation catches only part). Prioritize severity × reach.
