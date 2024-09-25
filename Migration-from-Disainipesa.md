## TEDI vs Disainipesa
Disainipesa is discontinued and it is moved completely inside TEDI community components. Basically TEDI community development will be as same as it was in Disainipesa and react-components lib.
TEDI components part is new and will follow TEDI management rules. Please see here for more information: [Architecture](https://github.com/TEHIK-EE/tedi-design-system/wiki/Architecture)

## Project migration
Project, that uses old react-components lib you need to follow these steps:
1. Remove old dependency from package.json: @tehik/react-components
2. Install TEDI component library `npm i @tehik-ee/tedi-design-system`
3. Find and replace from all files in project: `from '@tehik/react-components'` and replace `from '@tehik-ee/tedi-design-system/community'` (from is important to replace only import statements)
4. In addition you need to change style location as well: `import '@tehik/react-components/index.css'` and replace `import '@tehik-ee/tedi-design-system/index.css'`
5. Repeat the steps for every NPM project.

## How to use TEDI components
1. When adding new features to your project, first thing is to see Storybook if TEDI provides required component. If yes, then you should use it. TEDI components in storybook is located under TEDI-READY section. https://tehik-ee.github.io/tedi-design-system/main
2. If TEDI doesn't provide component, then developer should see if the community provides it. Community components are located in Storybook under COMMUNITY Section.
3. If nether sections doesn't have required component, then you can always as in Slack and probably have to create the component on your own.
4. If there is both Community and TEDI-Ready component with the same name, you should look for Deprecated badge on Community component and a reference for TEDI-Ready component.

TEDI team continuously adds new components. Majority of them will be converted from community components. You should refactor your project to reflect latest changes in the component lib.

## Migrating from Community to TEDI colors

[Figma color map](https://www.figma.com/design/jWiRIXhHRxwVdMSimKX2FF/%E2%9D%97TEDI-READY%E2%9D%97(follow-the-badges-in-header-to-see-which-components-are-ready-(designed%2Fdeveloped))?node-id=5720-128873&node-type=canvas&t=dOtBwJ8EcPKFsmZM-0)


| **Brand/Base Colors** |             | **Neutrals**       |             | **Alphas**           |             |
|-------------------|-------------|-----------------|-------------|------------------|-------------|
| TEDI              | Community   | TEDI            | Community   | TEDI             | Community   |
| primary-800 <br/> `#003662` | -           | neutral-50 <br/> `#FFF` | white <br/> `#FFF` | alpha-white-80 <br/> `rgba(255 255 255 / 0.8)` | -           |
| primary-700 <br/> `#004277` | primary-active <br/> `#004277` | neutral-100 <br/> `#F9F9F9` | gray-10 <br/> `#F9F9F9` | alpha-white-50 <br/> `rgba(255 255 255 / 0.5)` | -           |
| primary-600 <br/> `#005AA3` | primary-main <br/> `#005AA3` | neutral-150 <br/> `#F0F0F2` | gray-20 <br/> `#F0F0F2` | alpha-white-30 <br/> `rgba(255 255 255 / 0.3)` | -           |
| primary-500 <br/> `#337BB5` | -           | neutral-200 <br/> `#e1e2e5` | gray-30 <br/> `#e1e2e5` | alpha-white-10 <br/> `rgba(255 255 255 / 0.1)` | -           |
| primary-400 <br/> `#4587bc` | primary-active-subtle <br/> `#4587bc` | neutral-300 <br/> `#D2D3D8` | gray-40 <br/> `#D2D3D8` | alpha-01 <br/> `rgba(0 0 0 / 0)` | -           |
| primary-300 <br/> `#99BDDA` | -           | neutral-400 <br/> `#9293A4` | gray-50 <br/> `#9293A4` | alpha-20 <br/> `rgba(0 0 0 / 0.2)` | -           |
| primary-200 <br/> `#D0E1EE` | primary-highlight <br/> `#D0E1EE` | neutral-500 <br/> `#5D6071` | gray-60 <br/> `#5D6071` | alpha-40 <br/> `rgba(23 23 23 / 0.4)` | -           |
| primary-100 <br/> `#E7F0F6` | primary-highlight-subtle <br/> `#E7F0F6` | neutral-550 <br/> `#4B4E62` | gray-70 <br/> `#4B4E62` | alpha-80 <br/> `rgba(34 35 43 / 0.8)` | -           |
| accent-800 <br/> `#663300` | -           | neutral-600 <br/> `#34394C` | gray-80 <br/> `#34394C` | alpha-primary-20 <br/> `rgba(0 90 163 / 0.08)` | -           |
| accent-700 <br/> `#994D00` | accent-active <br/> `#994D00` | neutral-700 <br/> `#262B3B` | gray-85 <br/> `#262B3B` | alpha-primary-08 <br/> `rgba(0 90 163 / 0.2)` | -           |
| accent-600 <br/> `#FF8000` | accent-main <br/> `#FFDCB8` -> `#FF8000` | neutral-800 <br/> `#151926` | gray-90 <br/> `#151926` |                    |          |
| accent-500 <br/> `#FF9933` | -           | neutral-900 <br/> `#000` | black <br/> `#000` |                    |           |
| accent-400 <br/> `#FFB366` | -           |                  |              |                    |           |
| accent-300 <br/> `#FFCC99` | -           |                  |              |                    |           |
| accent-200 <br/> `#FFE6CC` | accent-highlight <br/> `#FFE6CC` |                  |              |                    |           |
| accent-100 <br/> `#FFF2E6` | -           |                  |              |                    |           |
| green-800 <br/> `#1D5032` | -           |                  |              |                    |           |
| green-700 <br/> `#266B42` | positive-active <br/> `#006728` -> `#266B42` |                  |              |                    |           |
| green-600 <br/> `#308653` | positive-main <br/> `#2C7A4C` -> `#308653` |                  |              |                    |           |
| green-500 <br/> `#599E75` | -           |                  |              |                    |           |
| green-400 <br/> `#83B698` | -           |                  |              |                    |           |
| green-300 <br/> `#ACCFBA` | -           |                  |              |                    |           |
| green-200 <br/> `#D6E7DD` | -           |                  |              |                    |           |
| green-100 <br/> `#EAF3EE` | positive-highlight <br/> `#ECF4EF` -> `#EAF3EE` |                  |              |                    |           |
| yellow-800 <br/> `#664807` | warning-active <br/> `#664807` |                  |              |                    |           |
| yellow-700 <br/> `#94690D` | warning-main <br/> `#8C630A` -> `#94690D` |                  |              |                    |           |
| yellow-600 <br/> `#BA830D` | -           |                  |              |                    |           |
| yellow-500 <br/> `#FFB511` | -           |                  |              |                    |           |
| yellow-400 <br/> `#FFD370` | -           |                  |              |                    |           |
| yellow-300 <br/> `#FFE1A0` | -           |                  |              |                    |           |
| yellow-200 <br/> `#FFF0CF` | warning-highlight <br/> `#FFF1D3` -> `#FFF0CF` |                  |              |                    |           |
| yellow-100 <br/> `#FFF8E7` | -           |                  |              |                    |           |
| red-800 <br/> `#812525` | -           |                  |              |                    |           |
| red-700 <br/> `#AC3232` | important-active <br/> `#B50000` -> `#AC3232` |                  |              |                    |          |
| red-600 <br/> `#D73E3E` | important-main <br/> `#C43939` -> `#D73E3E` |                  |              |                    |           |
| red-500 <br/> `#DF6565` | -           |                  |              |                    |           |
| red-400 <br/> `#E78B8B` | -           |                  |              |                    |           |
| red-300 <br/> `#EFB2B2` | -           |                  |              |                    |           |
| red-200 <br/> `#F7D8D8` | -           |                  |              |                    |           |
| red-100 <br/> `#FBECEC` | important-highlight <br/> `#FCEEEE` -> `#FBECEC` |                  |              |                    |           |
