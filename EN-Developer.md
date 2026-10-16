# Velitask plugin-example — documentation

[Русский](RU-Developer) | [Home](Home)

Documentation for [`plugin-example`](https://github.com/velitask/plugin-example) — the **minimal working template** of a plugin for [Velitask](https://velitask.com). It contains one example indicator (a speedometer), an entry point, the plugin's own database, localization and SVG graphics: everything a real plugin has, but in the most compact form. The idea is to fork the template and adapt it to your project.

This wiki is a **technical description of this particular template**: how the entry point is built, how the speedometer is made, which resources are needed and why. It is **not a tutorial** on "how to write a plugin from scratch": for that, read the SDK wiki — [Introduction](https://github.com/velitask/velitask-sdk/wiki/EN-01-introduction) and [Build and connect](https://github.com/velitask/velitask-sdk/wiki/EN-03-build-and-connect).

## I want my own plugin

Two ways:

- **Fork this repository (recommended).** Fork [`plugin-example`](https://github.com/velitask/plugin-example), change the `UID` (`com.velitask.plugin.example`) and the key prefix `KEY` in [Plagin](EN-Plagin), rename the package if needed (and update `Velitask-Plugin-Class` in `build.gradle`), rewrite the speedometer into your own indicator or add new ones next to it. The `./gradlew jar` command builds the plugin jar.
- **From scratch following the SDK guide.** Read the [Introduction](https://github.com/velitask/velitask-sdk/wiki/EN-01-introduction) and [Build and connect](https://github.com/velitask/velitask-sdk/wiki/EN-03-build-and-connect), and use this template as a reference.

Feel free to send a ready pull request that improves the template: we consider reasonable proposals.

## Community

Chats, channels and discussions are on [velitask.com](https://velitask.com), in the community section with up-to-date links. Bugs and wishes for the template go to [GitHub Issues](https://github.com/velitask/plugin-example/issues).

## Plugin contents

The template deliberately has one indicator, so the code is easy to read. A full-featured example with many indicators is [plugin-official](https://github.com/velitask/plugin-official).

| Class | JSON | What it is |
|---|---|---|
| [Plagin](EN-Plagin) | — | The plugin entry point: identifier, version, database version, additional languages, the list of indicators and the `onSourceImported` hook, which writes an import record to the plugin's table. |
| [SpeedometerIndicator](EN-SpeedometerIndicator) | [JSON](EN-SpeedometerIndicator-JSON) | A circular speedometer with a needle and a number. SVG graphics with configurable colors, four scales (40, 80, 160, 320 km/h), two skins: `night` and `racing`. |

## Resources

The files from `src/main/resources/` — the plugin's database schema, localization and the speedometer SVG graphics — are described on the [Resources](EN-Resources) page.

## How to read the code pages

Each Java class of the plugin has a page with the **full source** and a walkthrough: what a field stores, what a method does, the rendering order, the limitations. The production code in `src/main/java/...` is intentionally **clean** — no JavaDoc and no comments; the explanations live in the wiki, as short comments inside the code block and in the text below it. Reading order: [Plagin](EN-Plagin), then [SpeedometerIndicator](EN-SpeedometerIndicator).

The format in which an indicator is saved in a project and in a template is described on the [SpeedometerIndicator JSON](EN-SpeedometerIndicator-JSON) page.

## Documentation for users

- [plugin-example indicators](EN-User) — what an indicator shows and which settings are available in the interface.
- [Indicator JSON templates](EN-User-JSON) — how to assemble a JSON template by hand.

## Useful links

- [README](https://github.com/velitask/plugin-example/blob/main/README.md) — quick start, build and installation.
- [SDK wiki](https://github.com/velitask/velitask-sdk/wiki) — concepts and the plugin development guide.
- [`plugin-official`](https://github.com/velitask/plugin-official) — a full-featured plugin, a larger example.
