---
name: ui-visual-foundations
description: >-
  Use when designing or rebuilding any screen or mockup (product page, listing,
  form, landing) to choose hierarchy, type, spacing, color, grid and responsive
  behavior, and when turning a wireframe into a polished design matching an
  existing site.
---
# UI Visual Foundations
Adapted and condensed from [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills) (MIT).

Rule zero: on an existing product, extract its real fonts, colors, radii, spacing and components first and design with them (ideally on top of the live page). Never present a generic wireframe as final.

## Hierarchy
Tools: size (≥1.5×), weight, contrast, whitespace, position, isolation. Levels: primary (title, main CTA) → secondary → tertiary → fine print. Card = image > title > price > action; form = label > input > helper > error. One primary action per view. Squint test.

## Typography
- Scale (1.25/1.333): 12 · 14 · 16 body · 20 · 24 · 32 · 40 · 48–64. 4–5 sizes in use.
- Weights 400/500/600/700. Line-height 1.2 headings, 1.5 body, 1.75 long-form. −0.02em large headings, +0.05em uppercase labels.
- Mobile: smaller headings, body ≥16px, 45–75 char lines. Test with real and longest-language content.

## Spacing
Base 4/8px; scale 2, 4, 8, 16, 24, 32, 48, 64, never arbitrary. Related = sm/md, sections = lg/xl, fixed page margins per breakpoint.

## Color
- Brand tonal scale, neutrals, semantic (success/warning/error/info with bg/fg/border/icon).
- Contrast text 4.5:1, large text and UI 3:1. Never color alone. Brand accent for primary CTA; if brand red equals error red, differentiate errors with icon + text.

## Grid
Columns 4/8/12; gutters 16/24/32; margins 16 mobile, 24–48 desktop; breakpoints 375/768/1024/1440. Align to grid; break it only intentionally.

## Responsive
- Mobile-first, content-driven breakpoints. Patterns: column drop, reflow, off-canvas, priority+.
- 44px touch targets, hover only as enhancement, visible focus. srcset images, no layout shift; test real devices and slow networks.
- Sticky bars/banners must not eat more than a small fraction of the first viewport.

## Platform conventions
Respect OS back gesture, font scaling, native pickers. Unified visual language with platform-appropriate navigation.
