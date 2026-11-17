# TEDI-Ready Components

Accessibility target: TEDI follows EN 301 549 and, for web content, **WCAG 2.2 level AA**. See [Ligipääsetavus](https://www.tedi.ee/1ee8444b7/p/33df89-sissejuhatus/b/05a2e8) on tedi.ee.

## Design
See the full [list of tasks here](https://github.com/TEDI-Design-System/design/blob/main/.github/ISSUE_TEMPLATE/new-component.md).

- [ ] Component uses **semantic TEDI variables**
- [ ] Component uses properties - adjustable visual properties can be hidden/shown
- [ ] Component name and location are synced with dev
- [ ] Component has a dark theme
- [ ] Component is responsive across device sizes
- [ ] Component has passed the **accessibility test**
- [ ] Component has passed **design review**
- [ ] Component has passed **development review**
- [ ] Component has statuses (e.g. developed, documented)
- [ ] Component structure in Figma follows the previous structure, thumbnail and link referring to the component is added to [Table of Contents page](https://www.figma.com/design/jWiRIXhHRxwVdMSimKX2FF/TEDI-READY-2.78.100?node-id=42478-115025&t=SxxJFB8u0q2RWU4k-4)
- [ ] Component is published if:
  - [ ] Comments are resolved, the underscore in front of the component name is removed
  - [ ] Component is published in Figma
  - [ ] Update the status on the [statuses page in Zeroheight](https://www.tedi.ee/1ee8444b7/p/300e17-komponentide-staatused)
  - [ ] Figma version is updated manually
  - [ ] Figma version is saved to version history
  - [ ] Dev tasks are created
  - [ ] Design task is closed

See the [monthly release checklist here](https://github.com/TEDI-Design-System/general/issues/19)

## Documentation (Zeroheight)
See the full [list of tasks here](https://github.com/TEDI-Design-System/design/blob/main/.github/ISSUE_TEMPLATE/new-documentation.md)
- [ ] **Introduction page** is created - _includes instructions and examples_
  - [ ] Links are added - _cross reference to Figma and all Storybooks_
- [ ] **Accessibility page** is created - _includes instructions to meet accessibility requirements_
- [ ] **Writing principles** is created _(optional)_ - _added only if the component includes text_
- [ ] Update the **documentation** status on the [statuses page in Zeroheight](https://www.tedi.ee/1ee8444b7/p/300e17-komponentide-staatused)

## Code & Development
- [ ] The component is developed using best practices, conventions, and modern frontend trends
- [ ] The component follows **BEM naming conventions** (if applicable)
- [ ] The component implementation **matches the Figma design**, including all defined states and interactions
- [ ] The component supports **responsiveness** and scales across breakpoints (if applicable)
- [ ] The component does not introduce **runtime errors or warnings**
- [ ] Linter passes
- [ ] The component is **exported from its tier barrel** _(`src/tedi/index.ts`; Angular components are picked up through the tier's `ng-package.json` entry point)_
- [ ] The component has **unit tests** with at least **80% code coverage** _(the coverage threshold of the library's test runner: Jest in React and Angular, Vitest in Vue)_
- [ ] CodeCov passes its threshold _(80% on the changed code, with 10% tolerance, a separate gate from the test runner one above)_
- [ ] The component has passed **code review**
- [ ] **The other TEDI libraries are checked**: when a feature is added or a bug is fixed in an existing component, the same component in every other TEDI library is checked, and if it needs the same change, an issue is created there and linked in the PR
- [ ] The component has passed **Chromatic visual review**
- [ ] The component has passed the **automated accessibility tests** _(axe checks on the Storybook stories, run in CI)_
- [ ] **Storybook stories** are created:
  - [ ] Cover all Figma variations
  - [ ] Include edge cases, empty/error states
- [ ] Component’s **API (props, slots, events)** is documented
- [ ] **Zeroheight is updated** with design/development guidelines
- [ ] **External dependencies** used in the component are documented in **Storybook and Zeroheight**, with rationale
- [ ] **Semantic commit format** is used (for `semantic-release`) - see [Commit convention](https://github.com/TEDI-Design-System/general/wiki/Commit-convention)
- [ ] External libraries **comply with [validated open source licenses](https://github.com/TEDI-Design-System/general/wiki/Definition-of-Done#validated-open-source-component-licences)**
- [ ] Component is versioned correctly and ready for release if required
- [ ] Update the **React**, **Angular** or **Vue** development status on the [statuses page in Zeroheight](https://www.tedi.ee/1ee8444b7/p/300e17-komponentide-staatused)

### Testing
- [ ] The component has been manually tested against **WCAG 2.2 AA**
- [ ] The component has been manually tested with:
  - [ ] Chrome
  - [ ] Safari
  - [ ] Firefox
  - [ ] Edge
- [ ] The component has been tested on mobile devices:
  - [ ] iPhone
  - [ ] Android
  - [ ] iPad
- [ ] The component is tested on different screen sizes
- [ ] WCAG guidelines for the component are documented in Zeroheight
- [ ] Update the **WCAG** status on the [statuses page in Zeroheight](https://www.tedi.ee/1ee8444b7/p/300e17-komponentide-staatused)

### Design review
- [ ] Check the component in the other frameworks where it has been developed (e.g. if the Angular component is in review, also check the React and Vue components)
- [ ] Check that all sizes and variants are shown in stories
- [ ] Check that stories match Figma (dev may have extra stories if needed for development; these are placed at the end)
- [ ] Check that the component is responsive
- [ ] Check dark mode
- [ ] Check that the stories are in Estonian
- [ ] Check the properties: where possible, match property names with design and update the design properties
- [ ] Check interaction states: hover, focus, active, disabled, error, loading
- [ ] Check that Storybook links to Figma and the Figma link points to the correct component
- [ ] Leave review feedback in the PR/issue and re-check after fixes

# Community Components

When developing TEDI community components, the requirements are loose. However when you would like to contribute component that is TEDI-READY compatible, following DoD will help TEDI maintenance team to quickly convert it to TEDI-READY.

## Code & Development (community)
- [ ] The component is developed using best practices, conventions, and modern frontend trends
- [ ] The component follows **BEM naming conventions** (if applicable)
- [ ] The component implementation **matches as much as possible the Figma design**, including all defined states and interactions
- [ ] The component supports **responsiveness** and scales across breakpoints (if applicable)
- [ ] The component **meets WCAG 2.2 AA** requirements
- [ ] The component does not introduce **runtime errors or warnings**
- [ ] Linter passes
- [ ] The component is **exported from its tier barrel** _(`src/community/index.ts`; Angular components are picked up through the tier's `ng-package.json` entry point)_
- [ ] The component has **unit tests** with at least **80% code coverage**
- [ ] **Storybook stories** are created:
  - [ ] Cover all Figma variations
  - [ ] Include edge cases, empty/error states
- [ ] Component’s **API (props, slots, events)** is documented
- [ ] **Semantic commit format** is used (for `semantic-release`) - see [Commit convention](https://github.com/TEDI-Design-System/general/wiki/Commit-convention)
- [ ] External libraries **comply with [validated open source licenses](https://github.com/TEDI-Design-System/general/wiki/Definition-of-Done#validated-open-source-component-licences)**

# Validated open source component licences

TEDI will use only third party libs that uses following open source licenses:

* MIT: https://opensource.org/license/mit/
* Apache 2: https://opensource.org/license/apache-2-0/
* BSD 2: https://opensource.org/license/bsd-2-clause/
* BSD 3: https://opensource.org/license/bsd-3-clause/
* EUPL 1.2: https://joinup.ec.europa.eu/collection/eupl/eupl-text-eupl-12

Open Source Initiative license list: https://opensource.org/licenses/
