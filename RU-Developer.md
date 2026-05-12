# Velitask plugin-example — документация

[English](EN-Developer) | [Главная](Home)

Документация для [`plugin-example`](https://github.com/velitask/plugin-example) — **минимального рабочего шаблона** плагина для [Velitask](https://velitask.com). Один индикатор-пример (спидометр), точка входа, своя БД-смок-тест, локализация, SVG-ассеты — всё как у настоящего плагина, но в максимально компактном виде. Идея — форкнуть и адаптировать под свой проект.

Эта wiki — **техническое описание именно этого шаблона**: как устроена точка входа, как сделан спидометр, какие ресурсы и зачем. Это **не туториал** «как написать свой плагин с нуля» — для этого читайте [SDK Quick Start](https://github.com/velitask/velitask-sdk/wiki/Quick-Start) и [Plugin Architecture](https://github.com/velitask/velitask-sdk/wiki/Plugin-Architecture).

## Хочу свой плагин

Два пути:

- **Форк этого репо (рекомендуется)** — самый быстрый старт. Форкаете [`plugin-example`](https://github.com/velitask/plugin-example), меняете UID (`com.velitask.plugin.example` → свой), переименовываете пакет, переписываете спидометр под свой индикатор или добавляете новые рядом. Собираете `./gradlew jar` → готов к установке.
- **С нуля по SDK туториалу** — если хочется глубоко понять устройство. Прочитайте [SDK Quick Start](https://github.com/velitask/velitask-sdk/wiki/Quick-Start), потом [Plugin Architecture](https://github.com/velitask/velitask-sdk/wiki/Plugin-Architecture), потом смотрите этот шаблон как референс.

Готовый PR с улучшением шаблона — присылайте. Мы рассматриваем разумные предложения.

## Сообщество

Чаты, каналы, обсуждения — на [velitask.com](https://velitask.com), раздел community с актуальными ссылками (Telegram и др.).

Баги и фича-реквесты по этому шаблону — [GitHub Issues](https://github.com/velitask/plugin-example/issues).

## Состав плагина

В этом шаблоне намеренно один индикатор — чтобы код легко читался. Полнофункциональный пример с десятком индикаторов и аналитикой — [plugin-official](https://github.com/velitask/plugin-official).

| Класс | JSON | Что это |
|---|---|---|
| [Plagin](RU-Plagin) | - | Точка входа `IPlagin`. Регистрирует UID, версию, локали, единственный индикатор, своя SQLite-БД (smoke-test PluginDatabase API), хук `onSourceImported` пишет лог импорта. |
| [SpeedometerIndicator](RU-SpeedometerIndicator) | [JSON](RU-SpeedometerIndicator-JSON) | Круговой спидометр со стрелкой и числом. SVG-графика с настраиваемыми цветами, четыре шкалы (40/80/160/320 km/h), два скина (`night`, `racing`). Эталон «SVG-driven» индикатора. |

## Ресурсы

Описание файлов в `src/main/resources/` плагина (SQL миграция БД плагина, локализация, SVG-графика спидометра) — на странице [Resources](RU-Resources).

## Как читать код

Каждому Java-классу плагина соответствует wiki-страница рядом с остальными документами языка: [Plagin](RU-Plagin), [SpeedometerIndicator](RU-SpeedometerIndicator). На странице есть **полный исходник** и подробный разбор: что хранит каждое поле, какой контракт у каждого метода, как выглядит render-цикл, какие ловушки. У страниц индикаторов может быть парная `_json`-страница с описанием формата сохранения в проекте и шаблоне. Production-код в `src/main/java/...` намеренно **чистый** (без JavaDoc и комментариев) — всё описание живёт здесь, в wiki, как «книга о коде».

## Полезные ссылки

- [README репозитория](https://github.com/velitask/plugin-example/blob/main/README.md) — quick start, build, install
- [SDK wiki](https://github.com/velitask/velitask-sdk/wiki) — концепции и Quick Start для разработки плагинов
- [SDK JavaDoc](https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/latest/javadoc/) — точный контракт API
- [`plugin-official`](https://github.com/velitask/plugin-official) — полнофункциональный production-плагин (более крупный пример)
