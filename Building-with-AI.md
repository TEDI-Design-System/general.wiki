Both TEDI libraries ship an agent skill that teaches an AI coding agent how to build UIs with TEDI in your own application, so generated code uses real TEDI components and tokens instead of approximations that have to be rewritten by hand.

This page is about writing application code. For prototyping screens, see [Designing with AI](https://github.com/TEDI-Design-System/general/wiki/Designing-with-AI).

## The skills

| Skill | Library | Covers |
| --- | --- | --- |
| [`tedi-react`](https://github.com/TEDI-Design-System/react/tree/rc/skills/tedi-react) | `@tedi-design-system/react` | Component usage, forms integration, theming |
| [`tedi-angular`](https://github.com/TEDI-Design-System/angular/tree/rc/skills/tedi-angular) | `@tedi-design-system/angular` | Component usage, forms integration, theming, translation setup |

Unlike the AI design tools, the skills cover **both frameworks**.

Each skill carries reference material the agent reads on demand, covering components, forms and theming, so it grounds its answers in the real component API rather than guessing.

## Installing

Install with the [`skills`](https://www.skills.sh) CLI, into Claude Code, Cursor, Codex or another agent that supports skills:

```bash
npx skills add https://github.com/tedi-design-system/react --skill tedi-react
```

```bash
npx skills add https://github.com/tedi-design-system/angular --skill tedi-angular
```

Install only the skill for the framework you are using. Both are published: [tedi-react](https://www.skills.sh/tedi-design-system/react/tedi-react) and [tedi-angular](https://www.skills.sh/tedi-design-system/angular/tedi-angular).

## Grounding generated React UI

For React there is a further reference the agent can use: [`DESIGN.md`](https://github.com/TEDI-Design-System/react/blob/rc/DESIGN.md), the machine-readable description of the design system. It carries the semantic token table, the TEDI-Ready component rules and guidance on where to look things up, which is what keeps generated markup on-system.

Two rules from it are worth knowing whatever tooling you use: never rebuild something TEDI already provides, and never restyle a TEDI component from outside it. If a component has no prop for what you want, that is a signal the design is off-system rather than a reason to override it.

## See also

- [Designing with AI](https://github.com/TEDI-Design-System/general/wiki/Designing-with-AI) for prototyping with Claude Design and Figma Make
- [Contributor workflow](https://github.com/TEDI-Design-System/general/wiki/Contributor-workflow#ai-tooling-for-contributors) for the skills used to change TEDI itself
