## Conception

<img width="1000" alt="tedi_arhitektuur" src="https://github.com/user-attachments/assets/cb016f64-d59a-4a32-8678-088bb478309b" />

TEDI Figma is the source of truth for design. It is implemented as component libraries, which are documented in Storybook, one per framework. Consuming projects use TEDI in one of two ways: either they build their own internal design system and component library on top of TEDI and feed their micro frontends from it, or they consume TEDI directly in their frontend alongside a project-level Figma prototype.

## Libraries and repositories

TEDI is split across four repositories, each publishing its own npm package.

| Repository | Package | Contains | Storybook |
| --- | --- | --- | --- |
| [core](https://github.com/TEDI-Design-System/core) | `@tedi-design-system/core` | SCSS variables, design tokens, mixins, typography, fonts, icons and utility classes shared by all frameworks | none |
| [react](https://github.com/TEDI-Design-System/react) | `@tedi-design-system/react` | React implementation of the design system | [React Storybook](https://storybook.tedi.ee/react) |
| [angular](https://github.com/TEDI-Design-System/angular) | `@tedi-design-system/angular` | Angular implementation of the design system | [Angular Storybook](https://storybook.tedi.ee/angular) |
| [vue](https://github.com/TEDI-Design-System/vue) | `@tedi-design-system/vue` | Vue implementation of the design system | [Vue Storybook](https://storybook.tedi.ee/vue) |

`core` is a dependency of every component library, so consumers install only the library for their framework and `core` comes with it. Contributors work in `core` when changing variables, tokens or shared styles, a change there affects all frameworks.

## Component tiers

Every component library contains two tiers of components: **TEDI-READY** and **Community**. The tier determines who maintains the component and which quality bar it has to meet. It is independent of the framework, each library has both tiers.

| Tier | Source | React entry point | Angular entry point | Vue entry point |
| --- | --- | --- | --- | --- |
| **TEDI-READY** | `src/tedi/` | `@tedi-design-system/react/tedi` | `@tedi-design-system/angular/tedi` | `@tedi-design-system/vue/tedi` |
| **Community** | `src/community/` | `@tedi-design-system/react/community` | `@tedi-design-system/angular/community` | `@tedi-design-system/vue/community` |

Each tier is published as its own entry point, so an application can import from one tier or both:

```ts
import { Button } from "@tedi-design-system/react/tedi";
import { Card } from "@tedi-design-system/react/community";
```

## Repository structure

All component libraries follow the same layout: the two tiers live side by side under `src/`,
each with its own barrel file that becomes the published entry point.

```
<library>/                         react/, angular/ or vue/
 ├── src/
 │   ├── tedi/                     → @tedi-design-system/<library>/tedi
 │   │   ├── components/
 │   │   │   ├── button/
 │   │   │   └── ...
 │   │   ├── helpers/
 │   │   ├── providers/
 │   │   ├── types/
 │   │   └── index.ts
 │   └── community/                → @tedi-design-system/<library>/community
 │       ├── components/
 │       │   ├── card/
 │       │   └── ...
 │       ├── helpers/
 │       └── index.ts
 ├── skills/                       (AI agent skill for consumers of the library)
 └── package.json
```

On top of that shared shape, each framework adds what it needs:

- **React** keeps `styles/` and `docs/` inside each tier, and declares both entry points as
  subpath `exports` in `package.json`.
- **Angular** adds `directives/`, `services/`, `tokens/` and `utils/` to the `tedi` tier, and
  an `ng-package.json` in each tier. These are ng-packagr secondary entry points, which is how
  the two subpaths are produced. Storybook documentation, global styles and dev tooling are
  shared across tiers in `src/docs/`, `src/styles/` and `src/dev-tools/`.
- **Vue** writes components as single-file components (`TediName.vue`) with their global BEM
  stylesheet (`name.scss`) next to them, imported by the component. The global stylesheet lives in
  `src/tedi/styles/`, Storybook documentation in `src/docs/`, and both entry points are declared as
  subpath `exports` in `package.json`, produced by a Vite library build.

`core` has no tier split, since everything in it is shared by all frameworks:

```
core/
 ├── src/
 │   ├── index.scss                (package entry point)
 │   ├── tokens.json               (design tokens generated from Figma)
 │   ├── variables/
 │   │   └── themes/
 │   ├── bootstrap-utility/
 │   ├── _mixins.scss
 │   ├── _typography.scss
 │   ├── _icons.scss
 │   ├── _fonts.scss
 │   └── ...
 ├── docs/
 │   └── css-utilities.md          (utility classes and SCSS mixins reference)
 └── package.json
```

## Community components

In Storybook, under Community section are located community components. This means that responsibility for development, quality direction, etc., lies with the contributor. The goal of community components is to serve as a central repository for sharing reusable components.

### Scope

The TEDI team (maintainer) does not control the content of community components or intervene in their design, except in the ways described below. Requirements are deliberately loose, see the [Community Components section of the DoD](https://github.com/TEDI-Design-System/general/wiki/Definition-of-Done#community-components) for the bar that makes a community component easy to convert to TEDI-READY later.

### Review

One of the code reviewers by default is also a developer from the TEDI team. However, only one developer is still mandatory as the reviewer for PRs, and waiting for acceptance from a TEDI team developer is not obligatory. The aim as a maintainer is to stay informed about what's happening with community components so that in the future, they can be converted into TEDI components or provide guidance to ensure that the design system doesn't deviate too far.

Merging is restricted to team members. Repository permissions are managed through GitHub teams, so while anyone can contribute and review, only a team member can merge the pull request.

### Release responsibility

The maintainer is responsible for the release process. Meaning, the TEDI team ensures that during the development of community components, TEDI components are not (accidentally) altered. This applies within each library: both tiers live in the same repository and ship in the same npm package, so a change under `community/` sits next to (and releases together with) the TEDI-READY components.

## TEDI-READY components

TEDI-READY components are maintained by the TEDI team. They form the stable, quality-assured core of the design system and are the components that projects are expected to build on.

To become a TEDI-READY component, a component must meet the [Definition of Done](https://github.com/TEDI-Design-System/general/wiki/Definition-of-Done). Some of those steps (design validation and Zeroheight documentation among them) can only be carried out by the TEDI team. A contributor therefore cannot create a TEDI-READY component directly, only a TEDI-READY compatible community component, which the maintainer can then convert. This is explained in the DoD: https://github.com/TEDI-Design-System/general/wiki/Definition-of-Done#code--development-community
