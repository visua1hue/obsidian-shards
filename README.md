![Preview](.github/preview.png)

Built with SCSS, each "shard fragment" is a modular component designed to enhance specific UI elements, optimizing the interface for productivity and visual clarity.

<br>

- [Features](#features)
  - [Split Panes](#split-panes)
  - [Command Palette](#command-palette)
  - [Settings](#settings)
  - [Vault Switcher](#vault-switcher)
  - [Plugin: Omnisearch](#plugin-omnisearch)
  - [Enhancements](#enhancements)
- [Installation](#installation)
- [Development](#development)
  - [Quick Start](#quick-start)
  - [Continuous Build](#continuous-build)
- [Credits](#credits)
- [License](#license)

<br>

## Features

Keyboard-driven, hotkey-first – Command Palette and Omnisearch, always. Each component is styled to support that flow.

### Split Panes

Sidebars and panes float as rounded panels with centered tabs. Unfocused panes dim, and hovering a divider shows its resize handle.

![](.github/preview-panes.png)

### Command Palette

Focused navigation with reduced visual noise and custom SVG icons for pinned commands.

![](.github/preview-command-palette.png)
![](.github/preview-command-palette-search.png)

### Settings

Nav groups in the sidebar expand on hover and collapse when idle. Each section heading shows a breadcrumb, such as General / Updates, and settings are grouped into cards. Disabled plugins are dimmed in the plugin list.

![](.github/preview-settings-vertical-nav.png)
![](.github/preview-settings-plugins.png)

### Vault Switcher

A compact switcher that shows only the vault name. Hover for the menu chevron and settings, click to switch vaults. Requires **Native menus** to be off in Settings → Interface → Advanced.

![](.github/preview-vault-profile.png)
![](.github/preview-vault-profile-hover.png)
![](.github/preview-vault-menu.png)

### Plugin: Omnisearch

Full-vault search with reduced visual noise and focused results.

![](.github/preview-plugin-omnisearch.png)

### Enhancements

Additional refinements applied across the interface:

- **Core UI**: hides unnecessary elements and replaces default icons with custom SVGs
- **New Tab**: redesigned empty state
- **Editor**: active line indicator and playful animated bullet/checkbox transitions
- **Links**: Unicode symbols on external links and subtle opacity on internal links

## Installation

Made for the default theme, no build needed.

1. Download [shard-fragments.css](https://github.com/visua1hue/obsidian-shards/releases/latest/download/shard-fragments.css).
2. In **Settings → Appearance → CSS snippets**, click the folder icon and drop the file in.
3. Click the reload icon and turn on **shard-fragments**.

To update, replace the file with the latest download. **Watch → Custom → Releases** on GitHub notifies you of new versions.

## Development

Built with SCSS. Modules in [src/](https://github.com/visua1hue/obsidian-shards/tree/main/src), compiled output in [dist/](https://github.com/visua1hue/obsidian-shards/tree/main/dist).

Each shard is a separate module – comment out unwanted `@use` statements in the main SCSS file to exclude specific features from compilation.

### Quick Start

- Run `npm install && npm run build` to compile.
- Copy `dist/shard-fragments.css` to `.obsidian/snippets/`.

### Continuous Build

- Use `npm run watch` for live recompilation.

## Credits

This repository includes snippets and inspirations from various sources. Arigato (ありがとう) to:

- [@chrisgrieser – Shimmering Focus](https://github.com/chrisgrieser)
- [@kepano – Minimal](https://github.com/kepano)
- [@AnubisNekhet – AnuPpuccin](https://github.com/AnubisNekhet)

## License

[MIT](LICENSE). Notices for adapted MIT-licensed code are in [NOTICE](NOTICE). Built for personal use. **Not intended for, and will not be submitted to**, the [Obsidian](https://obsidian.md/) store.
