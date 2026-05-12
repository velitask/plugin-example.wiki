# Velitask plugin-example - documentation

[Русский](RU-Developer) | [Home](Home)

Documentation for [`plugin-example`](https://github.com/velitask/plugin-example), a **minimal working template** of a plugin for [Velitask](https://velitask.com). One example indicator (a speedometer), an entry point, its own DB smoke test, localization, SVG assets: everything a real plugin has, but in the most compact form. The idea is to fork it and adapt it for your project.

This wiki is a **technical description of this exact template**: how the entry point is organized, how the speedometer is implemented, which resources exist and why. It is **not a tutorial** on "how to write your own plugin from scratch"; for that, read [SDK Quick Start](https://github.com/velitask/velitask-sdk/wiki/Quick-Start) and [Plugin Architecture](https://github.com/velitask/velitask-sdk/wiki/Plugin-Architecture).

## I want my own plugin

Two paths:

- **Fork this repo (recommended)** - the fastest start. Fork [`plugin-example`](https://github.com/velitask/plugin-example), change the UID (`com.velitask.plugin.example` -> yours), rename the package, rewrite the speedometer for your own indicator or add new ones next to it. Build `./gradlew jar` -> ready to install.
- **From scratch using the SDK tutorial** - if you want to understand the structure deeply. Read [SDK Quick Start](https://github.com/velitask/velitask-sdk/wiki/Quick-Start), then [Plugin Architecture](https://github.com/velitask/velitask-sdk/wiki/Plugin-Architecture), then use this template as a reference.

Send a ready PR with a template improvement. We review reasonable proposals.

## Community

Chats, channels, discussions are on [velitask.com](https://velitask.com), in the community section with current links (Telegram and others).

Bugs and feature requests for this template: [GitHub Issues](https://github.com/velitask/plugin-example/issues).

## Plugin contents

This template intentionally has one indicator so the code is easy to read. A full-featured example with a dozen indicators and analytics is [plugin-official](https://github.com/velitask/plugin-official).

| Class | JSON | What it is |
|---|---|---|
| [Plagin](EN-Plagin) | - | `IPlagin` entry point. Registers the UID, version, locales, the single indicator, its own SQLite DB (PluginDatabase API smoke test); the `onSourceImported` hook writes the import log. |
| [SpeedometerIndicator](EN-SpeedometerIndicator) | [JSON](EN-SpeedometerIndicator-JSON) | Circular speedometer with an arrow and a number. SVG graphics with configurable colors, four scales (40/80/160/320 km/h), two skins (`night`, `racing`). The reference "SVG-driven" indicator. |

## Resources

The files in the plugin's `src/main/resources/` (SQL migration for the plugin DB, localization, speedometer SVG graphics) are described on the [Resources](EN-Resources) page.

## How to read code

Each Java class of the plugin has a flat wiki page next to the other documents: [Plagin](EN-Plagin), [SpeedometerIndicator](EN-SpeedometerIndicator). The page contains the **full source** and a detailed breakdown: what each field stores, what contract each method has, what the render cycle looks like, and what the pitfalls are. Indicator pages may also have a paired `_json` page describing the saved project/template format. The production code in `src/main/java/...` is intentionally **clean** (without JavaDoc and comments); the whole description lives here in the wiki as a "book about the code".

## Useful links

- [Repository README](https://github.com/velitask/plugin-example/blob/main/README.md) - quick start, build, install
- [SDK wiki](https://github.com/velitask/velitask-sdk/wiki) - concepts and Quick Start for plugin development
- [SDK JavaDoc](https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/latest/javadoc/) - exact API contract
- [`plugin-official`](https://github.com/velitask/plugin-official) - full-featured production plugin (a larger example)
