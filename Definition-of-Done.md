# TEDI Components
[DRAFT]

## Design
1. Component is designed using best practices
   - Component relies on TEDI variables _(spacing, padding, colors, sizes etc)_ and styles _(shadows, typography)_
   - Semantic variables are created and used _(new semantic variables are using base-variables)_
   - Different component variants are created according to the needs
   - Component is tested with short and long texts 
   - Component is tested in small and large device
   - Component is technically up to date according to new Figma features
   - Component has an informative badge if it's based on Veera
   - Component has an informative badge if it's variables are allowed to be changed manually
   - Component has an instruction section if there's something design specific other designers should know
2. Component has dark theme (TBD)
3. Component has passed initial WCAG test in Figma
4. Component is responsive or adaptive
5. Pre-analysis of the component is documented in Confluence
6. The component is tested on designer(s) _(Design review to design)_
7. The design part of the component is documented in ZeroHeight with examples from Figma
8. Component is cross-linked
   - Figma link is added to Zeroheight
   - Zeroheight link is added to Figma
   - Storybook link is added to Figma
9. Component update is published to Figma libraries
10. The design is aligned with the developed component _(Design Review to developed component)_
    - If so then mark Figma component parameter `Developed: No` to `Developed: Yes`
    - Publish component update to Figma libraries
11. If the component replaces the Community component then add 'Deprecated' badge to the Community component _(TBD if Community component will be removed from Figma after x time if there's no big visual differences)_

Figma: https://www.figma.com/design/jWiRIXhHRxwVdMSimKX2FF/TEDI-Design-System-(draft)?m=auto

## Development
1. The component is developed using best practices and conventions
2. Storybook definitions are created for the component
3. The component's API is documented for the developer
4. The component has unit-tests
5. Linter passes for component
6. SonarQube tests pass (TBD if it will be SQ)
7. The component is initially cross-browser tested in BrowserStack using the following browsers:
   - Chrome
   - Safari
   - Firefox
   - Edge
8. The component has passed Chromatic
9. The component has passed design review
10. The component has passed code review
11. Development guidelines for the component are documented in ZeroHeight
12. The component is documented in Confluence
13. External dependencies of the component are documented in Confluence
14. Semantic format is used for committing the component (semantic-release)
15. When using external libraries, they must comply with the [validated open source licenses](https://github.com/TEHIK-EE/tedi-design-system/wiki/Definition-of-Done#validated-open-source-component-licences)

## Testing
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

## Misc
1. Components Storybook has been linked to Figma component


# Community Components

TBD


# Validated open source component licences

TEDI will use only third party libs that uses following open source licenses:

* MIT: https://opensource.org/license/mit/
* Apache 2: https://opensource.org/license/apache-2-0/
* BSD 2: https://opensource.org/license/bsd-2-clause/
* BSD 3: https://opensource.org/license/bsd-3-clause/
* EUPL 1.2: https://joinup.ec.europa.eu/collection/eupl/eupl-text-eupl-12

Open Source Initiative license list: https://opensource.org/licenses/