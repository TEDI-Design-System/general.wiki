# TEDI Design System

TEDI is an open-source design system used in TEHIK. Its goal is to provide a toolkit and building blocks for TEHIK partners, designers, developers, product owners, etc. It follows [VEERA](https://veera.eesti.ee) guidelines. TEDI includes specific components for designers and implements React and Angular components for developers. As a result, the provided solution saves development time.

TEDI contains two sets of components: **community** and **TEDI (TEDI-READY)**. The community set is driven by the community and resolves special use cases, while the TEDI set ensures stability and quality, focusing on basic components.

---

## Using TEDI Component Libraries

Both libraries publish each component set as its own entry point — `/tedi` and `/community`. See [Architecture](https://github.com/TEDI-Design-System/general/wiki/Architecture#component-tiers) for the difference.

### React installation

```sh
npm i @tedi-design-system/react
```

Include styles

```ts
import "@tedi-design-system/react/index.css";
```

Import components:

```ts
import { Button } from "@tedi-design-system/react/tedi";
```

---

### Angular installation

```sh
npm i @tedi-design-system/angular
```

Include styles to `angular.json` or `project.json`:

```json
"styles": [
  "node_modules/@tedi-design-system/angular/index.css"
]
```

Import components

```ts
import { ButtonComponent } from "@tedi-design-system/angular/tedi";
```

`@tedi-design-system/core` is a dependency of both libraries and is installed automatically — you do not need to add it yourself.

---

## References

- **Repositories:**
  - [react](https://github.com/TEDI-Design-System/react) — React component library
  - [angular](https://github.com/TEDI-Design-System/angular) — Angular component library
  - [core](https://github.com/TEDI-Design-System/core) — shared variables, tokens and styles
  - [design](https://github.com/TEDI-Design-System/design) — design related issues, wishes and topics
- **NPM:**
  - [@tedi-design-system/react](https://www.npmjs.com/package/@tedi-design-system/react)
  - [@tedi-design-system/angular](https://www.npmjs.com/package/@tedi-design-system/angular)
  - [@tedi-design-system/core](https://www.npmjs.com/package/@tedi-design-system/core)
- **Storybook:** [storybook.tedi.ee](https://storybook.tedi.ee/) — pick React or Angular, then the branch you want (branch-based test environment)
- **Figma:** [TEDI Design System](<https://www.figma.com/design/jWiRIXhHRxwVdMSimKX2FF/TEDI-Design-System-(draft)?m=auto>)
- **Zeroheight:** [https://www.tedi.ee/1ee8444b7/p/33df89-sissejuhatus](https://www.tedi.ee/1ee8444b7/p/33df89-sissejuhatus)
- **AI skills:**
  - *Using* TEDI in your own application — each library ships a consumer skill: [React](https://github.com/TEDI-Design-System/react#ai-skills), [Angular](https://github.com/TEDI-Design-System/angular#ai-skills)
  - *Contributing* to TEDI — [ai-skills](https://github.com/TEDI-Design-System/ai-skills) is a Claude Code plugin marketplace with a contributor skill per framework (work in progress)
- **Slack:** [TEHIK Style Guide](https://tehikustiilijuhis.slack.com/)

---

## Development

### Contributor Workflow

1. Open an issue in GitHub. Add information what are you planning to do, for example propose component API, libraries that are planned to use etc.
2. Fork the GitHub repository.
   - Under your forked repository, go to **Settings** → **Pages**:
     - Under "Build and deployment," set the "Source" field to **GitHub Actions**.
     - Enable **Actions** under the **Actions** tab.
     - Create a new environment named **github-pages** under **Environments**:
       - Ensure **No restriction** is selected under "Deployment branches and tags."
3. Make changes and create a pull request against the `rc` branch in the origin repository.
4. For changes to TEDI components, deploy your component in the test environment (GitHub Pages):
   - Deployment is automated via the "Continuous Deployment" GitHub Actions workflow.
   - If Actions were enabled before commits, the deployment should run automatically. Otherwise, run the workflow manually:
     - In the sidebar, select "Continuous Deployment" and click "Run workflow."
   - Monitor the progress under "Continuous Deployment" and copy the generated GitHub Pages link once the "Deploy" step completes.
   - Add the link to your pull request for review.

### Maintainer Workflow

1. Open an issue in GitHub.
2. Create a new branch for your work.
3. Make changes and create a pull request against the `rc` branch.
4. The branch is deployed to Storybook automatically, at `https://storybook.tedi.ee/<framework>/<branch>/`. Add the link to the pull request for review.
5. Another maintainer will review and merge the pull request. The feature is then ready for use in the pre-release version.

---

## TEDI-READY vs Community components

The difference between the two component sets is described in [Architecture](https://github.com/TEDI-Design-System/general/wiki/Architecture#community-components).

If you would like to contribute a component that is as TEDI-READY compatible as possible, follow the [Community Components section of the Definition of Done](https://github.com/TEDI-Design-System/general/wiki/Definition-of-Done#community-components).

There will always be an extra step — validation and documentation — that has to be done by the TEDI team, but following the DoD makes the conversion much easier.

---

## Development guidelines

| Page | What it covers |
| --- | --- |
| [Architecture](https://github.com/TEDI-Design-System/general/wiki/Architecture) | Repositories, packages, component tiers and repository structure |
| [Commit convention](https://github.com/TEDI-Design-System/general/wiki/Commit-convention) | Branch naming and commit message format |
| [Gitflow](https://github.com/TEDI-Design-System/general/wiki/Gitflow) | Branches, test environments and hotfixes |
| [Release process](https://github.com/TEDI-Design-System/general/wiki/Release-process) | Release cadence, versions and release notes |
| [Definition of Done](https://github.com/TEDI-Design-System/general/wiki/Definition-of-Done) | Quality bar for TEDI-READY and community components |
| [Supported versions](https://github.com/TEDI-Design-System/general/wiki/Supported-versions) | Which React and Angular majors are supported |
