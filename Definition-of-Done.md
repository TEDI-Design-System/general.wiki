# TEDI-Ready Components

## Design
- [ ] Component is designed using best practices:
  - [ ] Relies on **TEDI variables** _(spacing, padding, colors, sizes etc)_ and styles _(shadows, typography)_
    - [ ] Create semantic variables if needed
  - [ ] **Different variants** are created according to the needs
  - [ ] Has **dark theme**
  - [ ] Has **passed WCAG AA** test in Figma
  - [ ] Is tested by another designer - _**design review**: short texts, long texts, property naming etc - usability of the component for designers_
  - [ ] Is **responsive or adaptive**, is tested on small and large device - _if needed mobile version is created_
  - [ ] Is technically up to date according to new Figma features
- [ ] Component has following statuses:
  - [ ] **Status badges** if its design, React component or/and Angular component is ready - _on top of the frame: ✓ Figma, ✓ React, ✓ Angular_
  - [ ] **Informative badges** _(frame header)_:
    - [ ] If it's detachable _(optional)_ - _meaning you can detach the component and adjust it using variables_
    - [ ] If it's tested against WCAG AA level
    - [ ] If it's documented
  - [ ] **Ready for dev** _(built in Figma status)_ - _if it's not yet developed in both React and Angular_
  - [ ] **Variant level status properties** ("//Angular dev: done/not done" and "//React dev: done/not done") - _statuses are removed after the component variant is developed in both_
- [ ] Component has a **Documentation section** - _includes links to Storybook (React and/or Angular) and Zeroheight_
- [ ] Component has a **Tips and Tricks section** - _instruction section which includes extra notes if there's something design specific other designers should know_
- [ ] Component is published:
  - [ ] **In Figma file** - _library publish for the TEDI-Ready Figma file, add correct notes what was changed_
  - [ ] **Figma version nr is updated** - _Figma version update [according to the rules](https://www.figma.com/design/jWiRIXhHRxwVdMSimKX2FF/TEDI-READY-2.15.25?node-id=14930-122933&t=tV6tckof7HQ6o9Cq-4)_
  - [ ] Figma version is **saved manually to file history** - _Add version and notes what changed_
  - [ ] Figma version is **published to the Figma community** - _Change version number manually, it does not change automatically_
  - [ ] **Close design task** in Github
  - [ ] **Create dev tasks** about the component to Github kanban board (both React and Angular)
  - [ ] **Add changes to release notes draft** in Zeroheight _- release notes is published once a month_
  - [ ] Clean component from comments _(optional)_
  - [ ] Add component specific **release notes** time and notes to the footer of the frame in Figma
- [ ] Update the **design** status on the [statuses page in Zeroheight](https://www.tedi.ee/1ee8444b7/p/300e17-komponentide-staatused)

## Documentation (Zeroheight)
- [ ] **Introduction page** is created - _includes instructions and examples_
  - [ ] **Links are added** - _cross reference to Figma and both Storybooks_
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
- [ ] The component has **unit tests** with at least **80% code coverage** _(the Jest `coverageThreshold` gate)_
- [ ] CodeCov passes its threshold _(80% on the changed code, with 10% tolerance — a separate gate from the Jest one above)_
- [ ] The component has passed **code review**
- [ ] The component has passed **Chromatic visual review**
- [ ] **Storybook stories** are created:
  - [ ] Cover all Figma variations
  - [ ] Include edge cases, empty/error states
- [ ] Component’s **API (props, slots, events)** is documented
- [ ] **ZeroHeight is updated** with design/development guidelines
- [ ] **External dependencies** used in the component are documented in **Storybook and Zeroheight**, with rationale
- [ ] **Semantic commit format** is used (for `semantic-release`) - see [Commit convention](https://github.com/TEDI-Design-System/general/wiki/Commit-convention)
- [ ] External libraries **comply with [validated open source licenses](https://github.com/TEDI-Design-System/general/wiki/Definition-of-Done#validated-open-source-component-licences)**
- [ ] Component is versioned correctly and ready for release if required
- [ ] Update the **React** or **Angular** development status on the [statuses page in Zeroheight](https://www.tedi.ee/1ee8444b7/p/300e17-komponentide-staatused)

## Testing
- [ ] The component has been manually WCAG tested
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
- [ ] WCAG guidelines for the component are documented in ZeroHeight
- [ ] Update the **WCAG** status on the [statuses page in Zeroheight](https://www.tedi.ee/1ee8444b7/p/300e17-komponentide-staatused)

# Community Components

When developing TEDI community components, the requirements are loose. However when you would like to contribute component that is TEDI-READY compatible, following DoD will help TEDI maintenance team to quickly convert it to TEDI-READY.

## Code & Development (community)
- [ ] The component is developed using best practices, conventions, and modern frontend trends
- [ ] The component follows **BEM naming conventions** (if applicable)
- [ ] The component implementation **matches as much as possible the Figma design**, including all defined states and interactions
- [ ] The component supports **responsiveness** and scales across breakpoints (if applicable)
- [ ] The component **meets WCAG AA** requirements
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
