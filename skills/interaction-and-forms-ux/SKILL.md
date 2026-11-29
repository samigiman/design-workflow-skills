---
name: interaction-and-forms-ux
description: >-
  Use when designing or reviewing forms, search (autocomplete, results, filters,
  zero results), error/empty/loading states, success feedback, CTA placement and
  menus — anywhere users act, wait or decide.
---
# Interaction & Forms UX
Adapted and condensed from [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills) (MIT).

## Forms
- Single column; width ≈ input length; persistent top labels (placeholder never the only label).
- Helper text under label. Mark optional fields, not required. ≤5 options radios, 6+ select; masked phone; textarea for long text.
- Validate on blur. Error below field saying what's wrong + how to fix, never just "Invalid". Keep input on error; summary at top if several.
- Prominent submit; disable + spinner while sending; clear success message after.
- A11y: `<label for>`, errors via `aria-describedby`, focus order = visual order, not color-only. Fewer fields = higher completion.

## Search
- Placeholder names what's searchable; Enter submits; visible button on touch; clear (×); keep query.
- Autocomplete after 2–3 chars, 5–8 items, bold match, keyboard navigable, include categories.
- Results: product grid, result count, price/availability shown. Filters with counts, removable chips, Clear all.
- Zero results never blank: echo query, typo suggestion, related terms, categories/popular items, contact option. Tolerate typos, synonyms, transliteration.

## Errors
Prevent → detect → communicate (what happened / why / what to do, near source) → recover (keep input, retry, alternative, undo). Useful 404 with search + categories. Never blame, never just "Something went wrong".

## Loading
<100ms nothing; 100ms–1s subtle/skeleton; 1–10s clear indicator; >10s progress + estimate + cancel. Skeletons match layout, no layout shift, respect reduced motion.

## Feedback
Acknowledge every action; inline > component > toast > system. Toasts 3–5s; errors persist until fixed; prefer undo over "Are you sure?".

## Fitts's Law
Touch ≥44×44pt / 48dp; pointer ≥24px; hit area via padding. Actions next to their content; mobile primary CTA in thumb zone (bottom sticky bar). Destructive actions smaller/farther.

## Hick's Law
Fewer simultaneous choices: group then reduce, one decision per step, smart defaults; distinct options beat fewer vague ones; don't hide frequent options.
