---
name: visual-design-critique
description: >-
  Use when reviewing a mockup, screenshot or live page before showing it to
  stakeholders or handing it off, or when asked whether a design is good or
  what's wrong with it. Scores 7 lenses and runs a structured critique.
---
# Visual Design Critique
Adapted and condensed from [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills) (MIT).

## Method
For every lens: **Observation** (neutral) → **Problem** (why it matters) → **Fix** (specific: value, token, wording). Rate each `pass` / `minor` / `major`. End with a scorecard table + top 3 fixes by impact. Never ship work with an unflagged `major`. Squint test first: blurred, hierarchy must still read.

## 1. Visual hierarchy
- One dominant entry point matching the primary user goal.
- Eye flow (F for lists/text, Z for hero+CTA) leads to the primary CTA; no dead ends.
- Size steps ≥1.5× between levels; bold sparingly. Exactly one primary emphasis zone.
Fails: competing primaries, flattened levels, decoration outweighing function, buried CTA.

## 2. Typography
- Only scale steps; ≥1.25× per step; no 1–2px nudges.
- Body ≥16px (mobile absolute min 14); line-height 1.1–1.3 headings, 1.4–1.6 body; measure 45–75 chars.
- Same role = same style; ≤2 weights per screen; intentional alignment. Map hardcoded values to tokens.

## 3. Color
- Contrast: body 4.5:1, large text (18px+ / 14px+ bold) 3:1, UI & focus rings 3:1. Report measured vs required.
- Token palette, roles respected, no vibrating adjacent colors. Never color-only for state. Interactive color distinct from decorative.
- Check deuteranopia/protanopia, forced colors; placeholder/disabled legible.

## 4. Composition
- Balanced centre of gravity; macro whitespace between sections, consistent micro; no cramped zone beside an empty one.
- Rhythm from the spacing scale; uniform repeated cards. Gestalt: proximity, similarity, figure/ground, continuity, closure. No orphans or stacked dividers.

## 5. Information density
- Count decisions for the primary task; remove what doesn't serve it.
- Primary info above the fold; nothing critical in tooltips/low-contrast text.
- Scannable chunks; prices/dates aligned and formatted consistently. Progressive disclosure for secondary detail only.

## 6. Affordance
- Interactive looks interactive; no false/missing affordances. Targets ≥44×44px.
- Distinct default/hover/active/focus/disabled/selected; visible focus; disabled not color-only.
- One filled primary CTA; secondaries ghost/text; verb labels. No hover-only actions on touch; destructive actions distinct.

## 7. Brand consistency
- Compare to brand mood, voice, tokens; if missing, say so, don't invent rules. List every off-token color/spacing/radius/shadow.

## Giving critique
- Start with goal, audience, constraints, stage. Phrase: "I notice… / I wonder… / What if… / I think… because…". Tie to user needs, not taste. Close with action items and owners.
