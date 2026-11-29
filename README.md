# design-workflow-skills

Six compact Claude Code skills for the parts of design work that happen after "make it look good": choosing foundations, critiquing, designing forms and states, writing interface copy, handing off to developers, and checking the build.

Each skill is short (25–50 lines) so it costs little context when it loads. They are adapted and condensed from [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills) (MIT), tuned for storefronts and service sites, and given triggers that don't overlap.

## Install

```
/plugin marketplace add samigiman/samig-skills
/plugin install design-workflow-skills@samig-skills
```

Or copy a folder from `skills/` into `~/.claude/skills/`.

## Skills

| Skill | Use it when |
|---|---|
| [`ui-visual-foundations`](skills/ui-visual-foundations/SKILL.md) | You are designing or rebuilding a screen and need hierarchy, a type scale, spacing, color, grid and responsive rules. It starts from the existing product's real fonts and tokens. |
| [`visual-design-critique`](skills/visual-design-critique/SKILL.md) | You want a mockup, screenshot or live page reviewed through 7 lenses, each rated pass, minor or major, ending with the top 3 fixes. |
| [`interaction-and-forms-ux`](skills/interaction-and-forms-ux/SKILL.md) | You are working on forms, search and zero-result pages, error, empty and loading states, feedback, or target sizes (Fitts's and Hick's laws). |
| [`ux-writing-and-rationale`](skills/ux-writing-and-rationale/SKILL.md) | You are writing buttons, errors, empty states and confirmations, or explaining a design decision to stakeholders. |
| [`design-handoff-spec`](skills/design-handoff-spec/SKILL.md) | An approved design needs an implementation spec covering anatomy, states, tokens, responsive behavior, accessibility and acceptance criteria. |
| [`design-qa-and-accessibility`](skills/design-qa-and-accessibility/SKILL.md) | You are checking a build against the design before release, or running a WCAG 2.2 AA audit with severity ratings. |

They chain in this order: foundations, then critique, then forms and copy, then handoff, then QA.

## Related

- [anti-slop-skills](https://github.com/samigiman/anti-slop-skills): avoid and remove the generic AI-generated look.
- [ui-craft-skills](https://github.com/samigiman/ui-craft-skills): product direction, commerce flows, dashboards and responsive verification.

## Contributing

Real misses are the most useful contribution: a prompt where a skill gave weak or wrong advice, with what you expected instead. Open an issue or a PR against the `SKILL.md`. Keep each skill under about 60 lines.

## License

MIT. See [LICENSE](LICENSE). Based on Owl-Listener/designer-skills, © MC Dean, MIT.
