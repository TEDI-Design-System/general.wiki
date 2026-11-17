TEDI can be used as the design system behind AI design tools, so that generated prototypes are built from real TEDI components rather than approximations that have to be rebuilt by hand.

> **React only.** The AI design tools handle React natively and do not support Angular or Vue. Everything on this page applies to `@tedi-design-system/react`.


**The source of truth is [`DESIGN.md`](https://github.com/TEDI-Design-System/react/blob/rc/DESIGN.md) in the React repository.** It is the machine-readable description of the design system, semantic tokens, TEDI-Ready component rules, guidance on where to look things up, and the detailed Figma Make setup. For Claude, [TEDI-Design-System/claude-design-system](https://github.com/TEDI-Design-System/claude-design-system) has everything needed to publish and update the design system. This page orients you; those repositories have the specifics and are kept current with the code.

## Claude

Claude can host TEDI as a **Design System artifact**, so the designs, prototypes and slide decks it makes are built from real TEDI components. Claude Design has moved into Claude: design systems now live there as artifacts, and the standalone claude.ai/design site closes on 14 December 2026.

### Using it

If your organisation already has a TEDI Design System artifact, pick it under **+ › Design system** in a Claude chat, or let Claude use it when it is your organisation's default. Claude Code reads it too.

Each artifact has a live preview of every TEDI-Ready component in light and dark, its TypeScript prop contract, usage docs with the known gotchas, and TEDI's tokens. Designs Claude makes from it map to code your engineers can ship.

### Publishing one for your organisation

**Each organisation keeps its own copy.** Artifacts are shared inside an organisation, and one shared from another organisation can't be used as yours: you can't make it your default, theme it or update it.

The ready-made files are in [TEDI-Design-System/claude-design-system](https://github.com/TEDI-Design-System/claude-design-system), built automatically from each React release. There is nothing to build:

```bash
git clone --depth 1 --branch rc https://github.com/TEDI-Design-System/claude-design-system.git
cd claude-design-system
claude
```

Then ask Claude Code to "publish this TEDI design system to Claude". It follows the repository's `AGENTS.md`, and you approve each publish.

Pick the release line your applications are on. `rc` holds the latest release candidate. `main` will hold each stable release (tagged `react-<version>`) from the first stable release after the move; until then only `rc` exists.

**Organisation themes.** If your organisation themes TEDI in Figma, export the theme with the **TEDI Variables Exporter** plugin and give the ZIP to Claude Code when it asks. The artifact is then published in your colours, dimensions and type, light and dark. One artifact carries one theme, so publish one per brand, and keep the export: every update applies it again.

### Keeping it current

A React release updates claude-design-system automatically, but your artifact only changes when you ask Claude Code to "update our TEDI design system: <artifact link>" from a fresh clone. It checks whether the artifact is already current before publishing anything.

The artifact is **read-only on its page**: every update replaces its files. Fix problems at the source instead, in the components and stories in the [React repository](https://github.com/TEDI-Design-System/react), or in the overview and per-component docs in claude-design-system's [`build/`](https://github.com/TEDI-Design-System/claude-design-system/tree/rc/build). They reach the artifact with the next release.

### Don't

- **Don't run `/design-sync`.** It uploads only to standalone Claude Design projects, the old flow.
- **Don't import the design system from the React repository's URL.** TEDI's class names are hashed CSS Modules, so an importer reading the source produces token-level styling and approximated markup rather than working components.

## Figma Make

Figma Make consumes TEDI through a **Make kit** (`@make-kits/tedi-kit`, published to TEHIK's private Figma npm registry), which installs `@tedi-design-system/react` from npm.

Make installs packages fresh from npm and does **not** read the repository. It reads the markdown guidelines bundled in the kit, so changes to `DESIGN.md` only affect generated output once they are mirrored into those guidelines.

### Styling precedence

A generating agent will silently reach for utility classes instead of a component where they are available, and the result looks plausible. The drift only surfaces when someone tries to implement the prototype. In order of preference:

1. **A TEDI-Ready component's own props**, from `@tedi-design-system/react/tedi`.
2. **A community component**, from `@tedi-design-system/react/community`, only where no TEDI-Ready equivalent exists.
3. **TEDI layout primitives**: `Row` / `Col`, `VerticalSpacing`, `ShowAt` / `HideAt`.
4. **Whatever the project already uses** for the remainder, driven by real TEDI tokens: semantic roles for colour (`var(--general-border-primary)`), the dimensions scale for spacing (`var(--tedi-dimensions-10)`).

Two rules hold whatever the stack: never rebuild something TEDI already provides, and never restyle a TEDI component from outside it. The absence of a prop is a signal that the design is off-system, not a reason to override it.


## See also

- [Building with AI](https://github.com/TEDI-Design-System/general/wiki/Building-with-AI) for the agent skills that build UIs with TEDI in your own application, React and Angular both
- [Contributor workflow](https://github.com/TEDI-Design-System/general/wiki/Contributor-workflow#ai-tooling-for-contributors) for the skills used to change TEDI itself
