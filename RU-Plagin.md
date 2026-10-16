# Plagin

[Вверх](RU-Developer) | [Следующий](RU-SpeedometerIndicator) | [English](EN-Plagin)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [Plagin.java](https://github.com/velitask/plugin-example/blob/main/src/main/java/com/velitask/plugin/example/Plagin.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.example;

import com.velitask.sdk.IFileSource;
import com.velitask.sdk.IIndicator;
import com.velitask.sdk.IPlagin;
import com.velitask.sdk.db.PluginDatabase;

/* Точка входа плагина: класс указан в манифесте jar (Velitask-Plugin-Class). */
public class Plagin implements IPlagin {

    /* Стабильный идентификатор плагина. Хранится в проектах, менять нельзя. */
    public static final String UID = "com.velitask.plugin.example";

    /* Префикс ключей локализации плагина. */
    public static final String KEY = "PluginExample";

    /* Префикс ключей локализации индикаторов. */
    public static final String KEY_INDICATOR = KEY + ".Indicator";

    @Override
    public String getUID() {
        return UID;
    }

    @Override
    /* Версия плагина (строка). */
    public String getVersion() {
        return "1.0.0";
    }

    @Override
    /* Версия схемы БД плагина: create.sql описывает именно её. */
    public int getDbVersion() {
        return 1;
    }

    @Override
    /* Дополнительные локали: русские строки грузятся при любом языке интерфейса. */
    public String[] defineAdditionLocales() {
        return new String[] { "ru" };
    }

    @Override
    /* Список индикаторов плагина: здесь один. */
    public IIndicator[] defineIndicators() {
        return new IIndicator[] {
                new SpeedometerIndicator()
        };
    }

    @Override
    /* Хук после импорта источника: пишем строку в таблицу import_log. */
    public void onSourceImported(IFileSource source, PluginDatabase db) {
        if (db == null || source == null) {
            return;
        }
        /*
         * ${table:import_log} подставляется как имя таблицы с префиксом плагина.
         * INSERT OR REPLACE по source_id: повторный вызов не создаёт дубликатов.
         */
        db.execute(
                "INSERT OR REPLACE INTO ${table:import_log}"
                + " (source_id, source_path, processed_at) VALUES (?, ?, ?)",
                source.getId(),
                source.getRelativePath(),
                System.currentTimeMillis()
        );
    }
}
```

## Назначение

`Plagin` — точка входа плагина-примера. Он реализует контракт `IPlagin` из SDK: сообщает приложению идентификатор и версию плагина, версию схемы его базы данных, дополнительные языки, список индикаторов, а при импорте источника записывает строку в собственную таблицу.

При форке шаблона обязательно меняются `UID` и `KEY`, а также атрибут `Velitask-Plugin-Class` в [build.gradle](https://github.com/velitask/plugin-example/blob/main/build.gradle), если вы переименовываете пакет или класс.

## Как работает

**Регистрация и идентификация.** Приложение находит класс по атрибуту `Velitask-Plugin-Class` в манифесте jar и создаёт его экземпляр. `getUID()` возвращает `com.velitask.plugin.example`: этот идентификатор записан в сохранённых проектах и шаблонах, поэтому менять его без миграции нельзя. `getVersion()` возвращает строку `1.0.0`. `defineIndicators()` возвращает массив из одного индикатора — [SpeedometerIndicator](RU-SpeedometerIndicator).

**Локализация.** Константа `KEY` (`PluginExample`) — общий префикс ключей строк, а `KEY_INDICATOR` (`PluginExample.Indicator`) — префикс ключей индикаторов; индикатор достраивает ключи от него. `defineAdditionLocales()` возвращает `["ru"]`: русские строки загружаются вместе со строками текущего языка интерфейса. Сами файлы описаны на странице [Resources](RU-Resources).

**База данных плагина.** `getDbVersion()` возвращает `1`: у плагина есть своя база внутри проекта.

- Если у проекта нет сохранённой версии базы этого плагина, выполняется только [`create.sql`](https://github.com/velitask/plugin-example/blob/main/src/main/resources/sql/setup/create.sql) — полный слепок схемы текущей версии, после чего версия записывается равной `getDbVersion()`. Файлы `upgrade-N.sql` в этом случае не выполняются.
- Если проект хранит более старую версию, выполняется цепочка `upgrade-(old+1)` … `upgrade-getDbVersion()`: файл `upgrade-N.sql` переводит базу с версии `N-1` на `N`. Сейчас версия одна, файлов `upgrade-N.sql` в плагине нет.
- Если базу не удалось привести к нужной версии, плагин отключается от проекта, проект открывается без него, а запись попадает в журнал приложения.

Единственная таблица — `import_log` (`source_id`, `source_path`, `processed_at`). Она нужна только как пример работы с `PluginDatabase`, бизнес-логики на её данных нет. Подробнее — на странице [Resources](RU-Resources).

**Хук импорта источника.** `onSourceImported(source, db)` вызывается после импорта источника и выполняется в одном потоке с импортом, поэтому `db.execute(...)` можно вызывать без синхронизации. Хук также вызывается для уже существующих источников, когда плагин подключают к проекту или поднимают версию его базы, поэтому запись должна быть идемпотентной. В шаблоне это обеспечивает `INSERT OR REPLACE` по ключу `source_id`. Если `db` или `source` равны `null`, метод ничего не делает.

## Особенности и ограничения

- `KEY` намеренно не совпадает с `UID`: идентификатор длинный, а ключи строк лучше держать короткими. При форке меняйте оба значения.
- Версия `1.0.0` задана строкой в `getVersion()`; версия в [build.gradle](https://github.com/velitask/plugin-example/blob/main/build.gradle) (`version`) используется в имени jar и с `getVersion()` автоматически не связана.
- В SQL-запросе используется подстановка `${table:import_log}`: среда выполнения заменяет её на имя таблицы с префиксом плагина (`plugin_com_velitask_plugin_example_import_log`), чтобы таблицы разных плагинов не пересекались.
- Если собственная база плагину не нужна, верните из `getDbVersion()` значение `0`, удалите `sql/setup/` и метод `onSourceImported`.
- Вложенных классов в `Plagin` нет: это чистая реализация `IPlagin`.
