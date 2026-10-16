# Ресурсы плагина

[Вверх](RU-Developer) | [English](EN-Resources)

Описание файлов в [`src/main/resources/`](https://github.com/velitask/plugin-example/tree/main/src/main/resources): что лежит, зачем нужно, как добавить новое. Ресурсы упаковываются в jar плагина и доступны во время работы по плоским путям от корня jar.

## Структура

```
src/main/resources/
├── sql/setup/          → схема БД плагина
│   └── create.sql
├── localization/       → локализация
│   ├── strings.properties        (EN)
│   └── strings_ru.properties     (RU)
└── svg/                → SVG-графика индикаторов
    └── speedometer/
        ├── background.svg
        ├── delimiter.svg
        ├── arrow.svg, arrow_tail.svg
        └── numeric_40.svg, numeric_80.svg, numeric_160.svg, numeric_320.svg
```

## sql/setup/ — БД плагина

Плагин владеет собственной базой данных внутри проекта: `getDbVersion()` в [Plagin](RU-Plagin) возвращает `1`. Файл [`create.sql`](https://github.com/velitask/plugin-example/blob/main/src/main/resources/sql/setup/create.sql) — полный слепок схемы текущей версии. Правила применения:

- Новая база плагина (в проекте нет сохранённой версии) выполняет только `create.sql`; версия записывается равной `getDbVersion()`, файлы `upgrade-N.sql` не выполняются.
- Существующая база догоняется цепочкой `upgrade-(old+1)` … `upgrade-getDbVersion()`: файл `upgrade-N.sql` переводит базу с версии `N-1` на `N`, каждый шаг выполняется в своей транзакции, сохранённая версия обновляется только после успешного шага. Сейчас версия одна, файлов `upgrade-N.sql` в плагине нет.
- Если базу не удалось привести к нужной версии (шаг не выполнился или файла нет), плагин отключается от проекта, проект открывается без него, а запись попадает в журнал приложения; попытка повторяется при следующем открытии проекта.
- Метод `getMinSupportedDbVersion()` в плагине не переопределён (по умолчанию `1`): файлы `upgrade-N.sql` ниже этого значения можно удалять, когда старые версии перестанут поддерживаться.

**Текущая схема (v1).** Единственная таблица — **`import_log`** с полями `source_id` (первичный ключ), `source_path` и `processed_at`. Её заполняет [`Plagin.onSourceImported`](RU-Plagin): при импорте каждого источника записывается, какой источник и когда обработан. Бизнес-логики на этих данных нет: таблица показывает, как поднять собственную базу плагина и работать с ней.

В SQL используется подстановка `${table:import_log}`: среда выполнения заменяет её на имя таблицы с префиксом плагина (`plugin_com_velitask_plugin_example_import_log`), чтобы исключить коллизии с другими плагинами.

**Как изменить схему.** Всё в одном коммите: привести `create.sql` к новому слепку, добавить `sql/setup/upgrade-N.sql` (`ALTER TABLE`, `CREATE TABLE` и т. п., перевод с `N-1` на `N`) и поднять `getDbVersion()` до `N` (например, `1` → `2`). Выпущенный `upgrade-N.sql` не правится: любое новое изменение получает новый номер. В комментариях SQL-файлов используйте только строки `--` и не ставьте `;` внутри комментариев: разбор файла делится по `;`.

**Как убрать базу целиком.** Если форкнутому плагину своя база не нужна, верните из `getDbVersion()` значение `0`, удалите `sql/setup/` и метод `onSourceImported` в `Plagin`. Тогда база для плагина не создаётся.

## localization/ — локализация

Два файла стандартного формата Java `.properties`:

- **`strings.properties`** — английские строки (по умолчанию);
- **`strings_ru.properties`** — русские строки.

Приложение находит их по пути `localization/`; отдельный атрибут манифеста не нужен: в манифесте нужен только `Velitask-Plugin-Class`. Язык выбирается по суффиксу имени файла (`_ru`).

Ключи строятся по схеме `PluginExample.Indicator.<name>.<ключ>`. Префикс `PluginExample` задан константой `Plagin.KEY`, а `Plagin.KEY_INDICATOR` добавляет `.Indicator`. Для спидометра (`<name>` = `speedometer`) используются ключи:

| Ключ | Что задаёт |
|---|---|
| `...speedometer.title`, `.description`, `.tags` | Название, описание и теги индикатора. |
| `...speedometer.speedScale.title` | Название настройки «Шкала». |
| `...speedometer.bgColor.title`, `.scaleColor.title`, `.arrowFillColor.title`, `.arrowStrokeColor.title`, `.arrowStrokeWidth.title` | Названия цветов и толщины обводки. |
| `...speedometer.skin.night`, `.skin.racing` | Названия скинов «Ночь» и «Гонка». |
| `...speedometer.textTemplate.template.default` | Шаблон числа по умолчанию (`{curr}`). |
| `...speedometer.textTemplate.template.float` | Шаблон для варианта `skinFloat()`, который не подключён ни к одному скину. |
| `...speedometer.textTemplate.var.curr` | Название переменной `curr` («Текущая скорость»). |

Названия настроек «Дистанция», «Шрифт» и «Шаблон текста» берутся из строк SDK, в файлах плагина их нет.

Метод [`defineAdditionLocales()`](RU-Plagin) возвращает `["ru"]`, поэтому русские строки загружаются вместе со строками текущего языка интерфейса.

**Кодировка — UTF-8.** Кириллица пишется обычным текстом, без `\uXXXX`.

**Проверка согласованности.** Каждый ключ, который код запрашивает через `localized(...)`, должен быть в обоих файлах строк. Спидометр собирает ключи из констант (`localized(KEY + "." + SPEED_SCALE + ".title")`) — при переименовании константы или настройки проверьте итоговый ключ в `strings.properties` и `strings_ru.properties`; ключ, которого нет, в интерфейсе показывается как есть. Перед выпуском примера ключи проверяются автоматически.

## svg/ — графика индикаторов

Графика спидометра сделана через SVG, чтобы масштабироваться без потерь. Файл загружается через `SvgProperty`, а `.bind(селектор, атрибут, свойство)` подставляет текущие значения настроек в атрибуты SVG-элементов с указанным CSS-классом.

**Файлы в `svg/speedometer/`** (используются в [SpeedometerIndicator](RU-SpeedometerIndicator)):

| Файл | Что это | CSS-класс и привязка |
|---|---|---|
| `background.svg` | Круглый фон | `.ring` — `fill` цветом фона (`bgColor`) |
| `delimiter.svg` | Деления шкалы | `.tick-major` и `.tick-minor` — `stroke` цветом шкалы (`scaleColor`) |
| `numeric_40.svg`, `numeric_80.svg`, `numeric_160.svg`, `numeric_320.svg` | Четыре варианта цифр шкалы; индикатор выбирает один по настройке «Шкала» | `.number` — `fill` цветом шкалы (`scaleColor`) |
| `arrow.svg` | Стрелка с обводкой и центральной втулкой | `.arrow-body` — `fill` (`arrowFillColor`), `stroke` (`arrowStrokeColor`), `stroke-width` (`arrowStrokeWidth`); `.arrow-hub` — `fill` цветом обводки (`arrowStrokeColor`) |
| `arrow_tail.svg` | Линия хвоста (класс `.tail`) | В коде не используется: дугу-хвост рисует `drawArrowTailArc` средствами Java 2D |

**Имена CSS-классов** `.ring`, `.tick-major`, `.tick-minor`, `.number`, `.arrow-body`, `.arrow-hub` стабильны: на них завязаны привязки в индикаторе. При правке SVG не переименовывайте классы, иначе `.bind(...)` перестанет находить элементы.

**Как добавить новый SVG.**

1. Положите файл в `svg/` (или в подпапку).
2. Объявите в индикаторе `SvgProperty` с этим путём: `new SvgProperty("name", "svg/file.svg")`.
3. Добавьте `.bind(...)` для каждого настраиваемого цвета; селектор должен находить элемент SVG по CSS-классу.
4. Создавайте контекст свойства для кадра (`createContext(frame)`) в контексте индикатора и вызывайте `render(...)` в нужном порядке.

**Как заменить графику.** При форке вы скорее всего перерисуете `arrow.svg` или добавите новые `numeric_*.svg` для других диапазонов скорости. Соблюдайте набор CSS-классов, иначе привязки в [SpeedometerIndicator](RU-SpeedometerIndicator) перестанут работать.

## Полезные ссылки

- [`ClassLoader.getResourceAsStream`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/ClassLoader.html#getResourceAsStream%28java.lang.String%29) — основной способ доступа к ресурсам jar в Java.
- [SpeedometerIndicator](RU-SpeedometerIndicator) — пример работы с SVG-ресурсами.
