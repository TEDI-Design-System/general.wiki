# TEDI (**TE**HIK **D**es**i**gn System)

TEDI is an open-source design system used in TEHIK. Its goal is to provide a toolkit and building blocks for TEHIK partners, designers, developers, product owners, etc. It follows [VEERA](https://veera.eesti.ee) guidelines. TEDI includes specific components for designers and implements React and Angular components for developers. As a result, the provided solution saves development time.

TEDI contains two sets of components: **community** and **TEDI (TEDI-READY)**. The community set is driven by the community and resolves special use cases, while the TEDI set ensures stability and quality, focusing on basic components.

---

## Installation

### React

```
npm i @tehik-ee/tedi-react
```

### Angular

```
npm i @tehik-ee/tedi-angular
```

---

## Migration from Old Disainipesa Component Library to TEDI

1. Remove the old dependency from `package.json`:  
   **`@tehik-ee/tedi-design-system`**

2. Install the appropriate TEDI component library:

   React:

   ```
   npm i @tehik-ee/tedi-react
   ```

   Angular:

   ```
   npm i @tehik-ee/tedi-angular
   ```

3. Update imports in your project:

   Replace:

   ```
   from '@tehik-ee/tedi-design-system'
   ```

   With:

   ```
   from '@tehik-ee/tedi-react' // For React
   from '@tehik-ee/tedi-angular' // For Angular
   ```

   Update style imports:

   Replace:

   ```
   import '@tehik-ee/tedi-design-system/index.css'
   ```

   With:

   ```
   from '@tehik-ee/tedi-react/index.css' // For React
   from '@tehik-ee/tedi-angular/index' // For Angular
   ```

4. Repeat the steps for every NPM project.

For detailed instructions, visit:  
[Migration Guide](https://github.com/TEHIK-EE/tedi-design-system/wiki/Migration-from-Disainipesa)

---

## References

- **Repository:** [https://github.com/TEHIK-EE/tedi-design-system](https://github.com/TEHIK-EE/tedi-design-system)
- **NPM:**
  - **React:** [@tehik-ee/tedi-react](https://www.npmjs.com/package/@tehik-ee/tedi-react)
  - **Angular:** [@tehik-ee/tedi-angular](https://www.npmjs.com/package/@tehik-ee/tedi-angular)
  - **Core:** [@tehik-ee/tedi-core](https://www.npmjs.com/package/@tehik-ee/tedi-core)
- **Storybook:** [https://github.tehik.ee/tedi-design-system/](https://github.tehik.ee/tedi-design-system/) (branch-based test environment)
- **Figma:** [TEDI Design System (draft)](https://www.figma.com/design/jWiRIXhHRxwVdMSimKX2FF/TEDI-Design-System-(draft)?m=auto)
- **Documentation:** [https://tedi.tehik.ee/1ee8444b7/p/33df89-sissejuhatus](https://tedi.tehik.ee/1ee8444b7/p/33df89-sissejuhatus)
- **Slack:** [TEHIK Style Guide](https://tehikustiilijuhis.slack.com/)

---

## Development

### Contributor Workflow

1. Open an issue in GitHub.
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
4. Another maintainer will review and merge the pull request. The feature is then ready for use in the pre-release version.

---

## Directory Structure for Development

For developing React or Angular components, navigate to the respective directories:

- React components: `libs/react-components`
- Angular components: `libs/angular-components`
- Core styles (variables, helper classes, etc.): `libs/tedi-core`

---

## Branches and Versioning

Refer to the [Gitflow Guide](https://github.com/TEHIK-EE/tedi-design-system/wiki/Gitflow) for details on branch and version management.
