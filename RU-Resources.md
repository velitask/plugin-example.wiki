# Ресурсы плагина

[English](EN-Resources)

Описание всех файлов в [`src/main/resources/`](https://github.com/velitask/plugin-example/tree/main/src/main/resources): что лежит, зачем нужно, как добавить новое. Эти ресурсы упаковываются в плагин-jar и доступны runtime через `ClassLoader.getResourceAsStream(...)` (плоские пути от корня jar).

## Структура

```
src/main/resources/
├── sql/setup/          → миграции БД плагина
│   └── create.sql
├── strings/            → локализация
│   ├── strings.properties        (EN)
│   └── strings_ru.properties     (RU)
└── svg/                → SVG-графика индикаторов
    └── speedometer/
        ├── background.svg
        ├── delimiter.svg
        ├── arrow.svg
        └── numeric_40.svg, numeric_80.svg, numeric_160.svg, numeric_320.svg
```

## sql/setup/ — БД плагина

Плагин владеет собственной SQLite-БД (см. `getDbVersion() = 1` в [Plagin](RU-Plagin)). При первой установке плагина в проект SDK выполняет [`create.sql`](https://github.com/velitask/plugin-example/blob/main/src/main/resources/sql/setup/create.sql); при последующих bump версии — `upgrade-N.sql` (от текущей до новой).

**Текущая схема (v1) — smoke-test PluginDatabase API:**
- **`import_log`** — единственная таблица. Поля: `source_id` (PK), `source_path`, `processed_at`. Заполняется в [`Plagin.onSourceImported`](RU-Plagin) — пишет «source X обработан в момент Y» при импорте каждого source. Бизнес-логики на этих данных нет, цель — продемонстрировать как в плагине поднять свою БД и работать с ней.

В SQL используется плейсхолдер `${table:import_log}` — runtime подставляет имя таблицы с префиксом плагина (`plugin_com_velitask_plugin_example_import_log`), чтобы избежать коллизий с другими плагинами.

**Как добавить миграцию:** при изменении схемы — bump `getDbVersion()` (например 1 → 2), создать `sql/setup/upgrade-2.sql` со SQL `ALTER TABLE` / `CREATE TABLE`. SDK прогонит upgrade автоматически на проектах со старой версией.

**Как убрать БД целиком:** если форкнутый плагин не нуждается в собственной БД — верните `getDbVersion() = 0` в Plagin, удалите `sql/setup/`, удалите `onSourceImported` (или оставьте пустой). Тогда SDK не будет создавать БД-файл.

## strings/ — локализация

Два файла, формат стандартный Java `.properties`:
- **`strings.properties`** — английская локализация (default).
- **`strings_ru.properties`** — русская локализация.

Ключи строятся по schema `PluginExample.Indicator.<name>.<property>` — например `PluginExample.Indicator.speedometer.title`, `PluginExample.Indicator.speedometer.tags`. Префикс `PluginExample` задан как `Plagin.KEY`; константа `Plagin.KEY_INDICATOR` добавляет `.Indicator`.

Плагин загружает обе локали (см. [`defineAdditionLocales()`](RU-Plagin) — возвращает `["ru"]` помимо UI-локали). Это гарантирует, что русские строки доступны даже когда UI запущен с английской локалью.

**Bundle регистрируется через manifest** — в [build.gradle](https://github.com/velitask/plugin-example/blob/main/build.gradle) указан атрибут `Velitask-Plugin-Localization: strings/strings`. SDK автоматически загружает оба файла bundle при инициализации плагина.

**Кодировка — UTF-8 напрямую.** Кириллица пишется обычным текстом, без `\uXXXX`-escape (см. [DOCS_GUIDE.md](https://github.com/velitask/plugin-example/blob/main/DOCS_GUIDE.md) и общее правило проекта).

**Проверка консистентности:** при сборке gradle-задача `checkLocalization` (см. [build.gradle](https://github.com/velitask/plugin-example/blob/main/build.gradle)) сверяет ключи, использованные в коде через `localized(...)`, с обоими файлами. Любой пропущенный ключ — блокер релиза (см. [RELEASING.md](https://github.com/velitask/plugin-example/blob/main/RELEASING.md), Шаг 1).

## svg/ — графика индикаторов

Графика спидометра в этом шаблоне сделана через SVG для масштабируемости. SVG загружается через [`SvgProperty`][javadoc-SvgProperty] с `.bind(selector, attr, ColorProperty)` — runtime подставляет текущие цвета пользователя в атрибуты SVG-элементов.

**Файлы (используются [SpeedometerIndicator](RU-SpeedometerIndicator)):**

- **`background.svg`** — круглый фон спидометра (bind `.ring` → `mBgColor`).
- **`delimiter.svg`** — деления шкалы (bind `.tick-major` и `.tick-minor` → `mScaleColor`).
- **`numeric_40.svg`**, **`numeric_80.svg`**, **`numeric_160.svg`**, **`numeric_320.svg`** — четыре варианта цифр шкалы (bind `.number` → `mScaleColor`); индикатор выбирает один из четырёх по `mSpeedScale`.
- **`arrow.svg`** — стрелка с обводкой и центральной втулкой (binds `.arrow-body` → `mArrowFillColor` (fill), `mArrowStrokeColor` (stroke), `mArrowStrokeWidth` (stroke-width); `.arrow-hub` → `mArrowStrokeColor`).

**Соглашение об именах CSS-классов:** селекторы `.ring`, `.tick-major`, `.tick-minor`, `.number`, `.arrow-body`, `.arrow-hub` — стабильные, на них завязаны бинды в индикаторе. При правке SVG не переименовывайте классы — иначе `.bind(...)` перестанет находить элементы.

**Как добавить новый SVG:**

1. Положить файл в `svg/` (или подпапку, если ресурсов несколько).
2. Объявить `SvgProperty` в индикаторе с этим путём: `new SvgProperty("name", "svg/file.svg")`.
3. Прописать `.bind(...)` для каждого настраиваемого цвета — selector в SVG должен быть стилизован через `<style>` или быть атрибутом `fill`/`stroke` элемента.

**Как заменить графику в шаблоне:** при форке скорее всего захотите переписать `arrow.svg` под свой стиль или нарисовать новые `numeric_*.svg` для других диапазонов скорости. Соблюдайте структуру CSS-селекторов — иначе биндинги в [SpeedometerIndicator](RU-SpeedometerIndicator) перестанут работать.

## Полезные ссылки

- [Java ClassLoader.getResourceAsStream](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/ClassLoader.html#getResourceAsStream(java.lang.String)) — основной способ доступа к этим ресурсам в runtime.
- Эталонная реализация работы с SVG-ресурсами — [SpeedometerIndicator](RU-SpeedometerIndicator).

[javadoc-SvgProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/SvgProperty.html


