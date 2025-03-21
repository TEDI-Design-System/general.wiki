# TEDI-Ready Components

## 🎨 Design
- [ ] Component is designed using best practices
  - [ ] Component relies on TEDI variables _(spacing, padding, colors, sizes etc)_ and styles _(shadows, typography)_
  - [ ] Semantic variables are created and used _(new semantic variables are using base-variables)_
  - [ ] Different component variants are created according to the needs
  - [ ] Component is tested with short and long texts 
  - [ ] Component is tested in small and large device
  - [ ] Component is technically up to date according to new Figma features
  - [ ] Component has an informative badge if it's based on Veera
  - [ ] Component has an informative badge if it's variables are allowed to be changed manually
  - [ ] Component has an instruction section if there's something design specific other designers should know
- [ ] Component has dark theme
- [ ] Component has passed initial WCAG test in Figma
- [ ] Component is responsive or adaptive
- [ ] Pre-analysis of the component is documented in Confluence
- [ ] The component is tested on designer(s) _(Design review to design)_
- [ ] The design part of the component is documented in ZeroHeight with examples from Figma
- [ ] Component is cross-linked
  - [ ] Figma link is added to Zeroheight
  - [ ] Zeroheight link is added to Figma
  - [ ] Storybook link is added to Figma
- [ ] Component update is published to Figma libraries
- [ ] The design is aligned with the developed component _(Design Review to developed component)_
  - [ ] If so then mark Figma component parameter `Developed: No` to `Developed: Yes`
  - [ ] Publish component update to Figma libraries
- [ ] If the component replaces the Community component then add 'Deprecated' badge to the Community component _(TBD if Community component will be removed from Figma after x time if there's no big visual differences)_

Figma: https://www.figma.com/design/jWiRIXhHRxwVdMSimKX2FF/TEDI-Design-System-(draft)?m=auto



## 💻 Code & Development
- [ ] The component is developed using best practices, conventions, and modern frontend trends
- [ ] The component follows **BEM naming conventions** (if applicable)
- [ ] The component implementation **matches the Figma design**, including all defined states and interactions
- [ ] The component supports **responsiveness** and scales across breakpoints (if applicable)
- [ ] The component does not introduce **runtime errors or warnings**
- [ ] Linter passes
- [ ] Component has export if needed
- [ ] The component has **unit tests** with at least **80% code coverage**
- [ ] CodeCov passes minimum coverage threshold
- [ ] The component has passed **code review**
- [ ] The component has passed **Chromatic visual review**
- [ ] **Storybook stories** are created:
  - [ ] Cover all Figma variations
  - [ ] Include edge cases, empty/error states
- [ ] Component’s **API (props, slots, events)** is documented
- [ ] **ZeroHeight is updated** with design/development guidelines
- [ ] **External dependencies** used in the component are documented in Confluence with rationale.
- [ ] **Semantic commit format** is used (for `semantic-release`)
- [ ] External libraries **comply with [validated open source licenses](https://github.com/TEHIK-EE/tedi-design-system/wiki/Definition-of-Done#validated-open-source-component-licences)**
- [ ] Component is versioned correctly and ready for release if required


## 🧪 Testing
1. The component has been manually WCAG tested
2. The component has been manually tested with:
   - Chrome
   - Safari
   - Firefox
   - Edge
3. Mobile devices
   - iPhone
   - Android
   - iPad
7. The component is tested on different screen sizes
8. WCAG guidelines for the component are documented in ZeroHeight


# TEDI-READY **Compatible Community** Components

When developing TEDI community components, the requirements are loose. However when you would like to contribute component that is TEDI-READY compatible, following DoD will help TEDI maintenance team to quickly convert it to TEDY-READY.

## 💻 Code & Development
- [ ] The component is developed using best practices, conventions, and modern frontend trends
- [ ] The component follows **BEM naming conventions** (if applicable)
- [ ] The component implementation **matches as much as possible the Figma design**, including all defined states and interactions
- [ ] The component supports **responsiveness** and scales across breakpoints (if applicable)
- [ ] The component does not introduce **runtime errors or warnings**
- [ ] Linter passes
- [ ] Component has export if needed
- [ ] The component has **unit tests** with at least **80% code coverage**
- [ ] **Storybook stories** are created:
  - [ ] Cover all Figma variations
  - [ ] Include edge cases, empty/error states
- [ ] Component’s **API (props, slots, events)** is documented
- [ ] **Semantic commit format** is used (for `semantic-release`)
- [ ] External libraries **comply with [validated open source licenses](https://github.com/TEHIK-EE/tedi-design-system/wiki/Definition-of-Done#validated-open-source-component-licences)**

# Validated open source component licences

TEDI will use only third party libs that uses following open source licenses:

* MIT: https://opensource.org/license/mit/
* Apache 2: https://opensource.org/license/apache-2-0/
* BSD 2: https://opensource.org/license/bsd-2-clause/
* BSD 3: https://opensource.org/license/bsd-3-clause/
* EUPL 1.2: https://joinup.ec.europa.eu/collection/eupl/eupl-text-eupl-12

Open Source Initiative license list: https://opensource.org/licenses/