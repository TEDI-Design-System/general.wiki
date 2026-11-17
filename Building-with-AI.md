Every TEDI component library ships an agent skill that teaches an AI coding agent how to build UIs with TEDI in your own application, so generated code uses real TEDI components and tokens instead of approximations that have to be rewritten by hand.

This page is about writing application code. For prototyping screens, see [Designing with AI](https://github.com/TEDI-Design-System/general/wiki/Designing-with-AI).

## The skills

| Skill | Library | Covers |
| --- | --- | --- |
| [`tedi-react`](https://github.com/TEDI-Design-System/react/tree/rc/skills/tedi-react) | `@tedi-design-system/react` | Component usage, forms integration, theming |
| [`tedi-angular`](https://github.com/TEDI-Design-System/angular/tree/rc/skills/tedi-angular) | `@tedi-design-system/angular` | Component usage, forms integration, theming, translation setup |
| [`tedi-vue`](https://github.com/TEDI-Design-System/vue/tree/rc/skills/tedi-vue) | `@tedi-design-system/vue` | Component usage, slots and `v-model`, theming, Nuxt setup |

Unlike the AI design tools, the skills cover **all frameworks**.

Each skill carries reference material the agent reads on demand, covering components, forms and theming, so it grounds its answers in the real component API rather than guessing.

## Installing

Install with the [`skills`](https://www.skills.sh) CLI, into Claude Code, Cursor, Codex or another agent that supports skills:

```bash
npx skills add https://github.com/tedi-design-system/react --skill tedi-react
```

```bash
npx skills add https://github.com/tedi-design-system/angular --skill tedi-angular
```

```bash
npx skills add https://github.com/tedi-design-system/vue --skill tedi-vue
```

Install only the skill for the framework you are using. All are published: [tedi-react](https://www.skills.sh/tedi-design-system/react/tedi-react), [tedi-angular](https://www.skills.sh/tedi-design-system/angular/tedi-angular) and [tedi-vue](https://www.skills.sh/tedi-design-system/vue/tedi-vue).

## See also

- [Designing with AI](https://github.com/TEDI-Design-System/general/wiki/Designing-with-AI) for prototyping with TEDI as a Claude design system and in Figma Make
- [Contributor workflow](https://github.com/TEDI-Design-System/general/wiki/Contributor-workflow#ai-tooling-for-contributors) for the skills used to change TEDI itself
