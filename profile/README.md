<!-- SPDX-FileCopyrightText: 2026 Phosphor Works Team -->
<!-- SPDX-License-Identifier: CC0-1.0 -->

# Phosphor Works

Phosphor Works makes window management and desktop software for Linux on Wayland, built on Qt 6. The guides and
downloads are at [phosphor-works.org](https://phosphor-works.org/).

## Apps

| App | What it is |
| --- | --- |
| [PlasmaZones](https://github.com/phosphorworks/PlasmaZones) | Window snapping, tiling and scrolling for KDE Plasma |
| [Afterglow](https://github.com/phosphorworks/Afterglow) | A terminal for Linux and Wayland, built on Qt and Vulkan, with Luau scripting |
| [Lambent](https://github.com/phosphorworks/Lambent) | A QML desktop shell, with a bar that draws the live window layout |
| [Facet](https://github.com/phosphorworks/Facet) | One settings app for every Phosphor app |
| [Phosphor](https://github.com/phosphorworks/Phosphor) | A Wayland compositor with the PlasmaZones placement engines built in (in design) |

## Libraries

| Library | What it is |
| --- | --- |
| [phosphor-libs](https://github.com/phosphorworks/phosphor-libs) | Qt 6 and Wayland libraries for rendering, layer-shell surfaces and desktop shells |
| [phosphor-engine-libs](https://github.com/phosphorworks/phosphor-engine-libs) | The snap, tile and scroll engines for window placement |
| [phosphor-shell-libs](https://github.com/phosphorworks/phosphor-shell-libs) | Libraries for a Wayland desktop shell: theme, popouts and system services |
| [phosphor-components](https://github.com/phosphorworks/phosphor-components) | QML components that the apps share |
| [phosphor-shader-packs](https://github.com/phosphorworks/phosphor-shader-packs) | Borders, glows, shadows, blur and glass drawn around windows and panels |

The libraries are LGPL-2.1-or-later, and the apps are GPL-3.0-or-later.

## Design

| Repository | What it is |
| --- | --- |
| [design-language](https://github.com/phosphorworks/design-language) | Color, type, space and motion tokens, a Qt Quick Controls style and a storybook |
| [branding](https://github.com/phosphorworks/branding) | The icons, the palette and the matugen templates |

## Afterglow packages

| Repository | What it is |
| --- | --- |
| [afterglow-packages](https://github.com/phosphorworks/afterglow-packages) | The reviewed index of the Luau packages of Afterglow |
| [afterglow-bad-apple](https://github.com/phosphorworks/afterglow-bad-apple) | A package that plays Bad Apple in braille in a pane |

## Tools and infrastructure

| Repository | What it is |
| --- | --- |
| [workspace](https://github.com/phosphorworks/workspace) | The development workspace, which clones the repositories and builds the libraries and apps in one tree, with the shared CI and tooling |
| [packaging](https://github.com/phosphorworks/packaging) | Package recipes, release workflows and CI images for the apps |
| [doomfire](https://github.com/phosphorworks/doomfire) | The DOOM fire in a terminal, in C, for terminal benchmarks |
| [website](https://github.com/phosphorworks/website) | The source of phosphor-works.org, with its guides and API reference |
| [phosphor-bots](https://github.com/phosphorworks/phosphor-bots) | The Discord bots of the project |
| [.github](https://github.com/phosphorworks/.github) | This profile of the organization |

## Contributing

Each repository has a `CONTRIBUTING.md`. To build the libraries and apps in one tree, start with
[workspace](https://github.com/phosphorworks/workspace).
