TEDI (the design system developed by TEHIK) is built on modern front-end frameworks: React, Angular and Vue. Not all systems integrating TEDI can always upgrade to the latest major versions immediately due to technical debt, dependencies, or other constraints.

The version support policy is decided in the architecture decision records:

- [ADR-001: React and Angular version support policy](https://github.com/TEDI-Design-System/general/blob/main/ADR/Development/ADR-001-version-support.md): the original policy (in Estonian)
- [ADR-002: Updated Angular version support policy](https://github.com/TEDI-Design-System/general/blob/main/ADR/Development/ADR-002-angular-version-support.md): supersedes ADR-001 for Angular (in Estonian)

## Summary

TEDI supports different numbers of major versions per framework, because the frameworks release at very different rates:

| Framework | Supported majors | Policy |
| --- | --- | --- |
| React | the latest and one major older | [ADR-001](https://github.com/TEDI-Design-System/general/blob/main/ADR/Development/ADR-001-version-support.md) |
| Angular | the three latest majors | [ADR-002](https://github.com/TEDI-Design-System/general/blob/main/ADR/Development/ADR-002-angular-version-support.md) |
| Vue | Vue 3.5 and newer | to be recorded in an ADR |

### Angular

Angular support follows [Angular's own release model](https://angular.dev/reference/releases), which maintains the three latest major versions. On that schedule:

- support for a new Angular major is added **within two months** of its official release
- support for the oldest version is dropped at the same time as the new one is added

For example, when Angular 22 was released, Angular 22 support was added and Angular 19 support removed, leaving v20, v21 and v22 supported.

### React

React support follows ADR-001: the latest stable major and one major older, maintained in parallel. React majors appear far less often than Angular's, so a two-version window gives consumers a comparable amount of migration time.

### Vue

`@tedi-design-system/vue` supports Vue 3.5 and newer, the current Vue 3 line. The library relies on Vue 3.5 features such as `useId()` and reactive props destructuring, so older Vue 3 minors are not supported. The support policy for future Vue majors will be recorded in an ADR.

### Support policy for older versions

- Only critical fixes (bugs, hotfixes, accessibility improvements) are backported.
- No new features or components are introduced in the older versions.
- Documentation clearly distinguishes which updates apply only to the latest version.

## Currently supported versions

The authoritative list is the `peerDependencies` of each library, and the Angular library's [README](https://github.com/TEDI-Design-System/angular#angular-version-support) documents the currently supported majors and the steps for adding or dropping one. As of August 2026:

| Library | Supported framework versions |
| --- | --- |
| `@tedi-design-system/react` | React 18.3.1, React 19 |
| `@tedi-design-system/angular` | Angular 20, 21, 22 |
| `@tedi-design-system/vue` | Vue 3.5 and newer |

Angular support is verified in CI: a `compatibility` job installs the built package into a fresh application for every supported Angular major.

## Impact on users

- Clear versioning and changelogs help teams plan upgrades.
- Product owners and developers should budget for regular dependency updates to stay aligned with TEDI's support model.
- Consumers on an Angular version that Angular itself still supports are within TEDI's support window too, which was the main motivation for ADR-002.
