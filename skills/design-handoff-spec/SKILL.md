---
name: design-handoff-spec
description: >-
  Use when handing an approved design to a developer or coding agent: writing
  the implementation spec for a page change or reusable component (anatomy,
  variants, states, tokens, behavior, accessibility, acceptance criteria).
---
# Design Handoff & Component Spec
Adapted and condensed from [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills) (MIT).

## Page/feature handoff
1. **Goal & scope:** what changes, what must not change (e.g. existing logic), rationale.
2. **Visual:** spacing, colors, type, radius, shadow as tokens (raw value as fallback); redlines for complex layouts.
3. **Responsive:** behavior at 375/768/1024/1440, what stacks, hides, becomes sticky.
4. **Interaction:** all states (default/hover/focus/active/disabled/loading/error/success), transitions, keyboard order.
5. **Content:** exact copy per language, limits, truncation, missing-data rules, empty/loading/error copy.
6. **Assets:** SVG icons, images (resolution, format, srcset), fonts.
7. **Edge cases:** long names/prices, no image, min/max content.
8. **Accessibility:** semantic element, ARIA, focus, screen-reader text, contrast verified.
9. **Implementation notes:** components to reuse, data assumptions, analytics events, no layout shift, lazy images.
10. **Acceptance criteria:** testable checklist for QA.

## Component spec
Overview (purpose, when/not to use) · Anatomy · Variants (size, style, layout) · Props (name, type, default) · States · Behavior · Accessibility (role, keyboard, focus) · Usage do/don't.

Rules: tokens not hex; annotate behavior, not just looks; every state, not only happy path; consider touch, mouse, keyboard; answer developer questions before build.
