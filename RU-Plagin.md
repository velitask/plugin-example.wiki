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

/*
 * Точка входа плагина-примера. Velitask загружает класс по атрибуту
 * Velitask-Plugin-Class из манифеста собранного jar-а и через интерфейс
 * IPlagin получает все необходимые метаданные плагина.
 */
public class Plagin implements IPlagin {

    /*
     * Стабильный уникальный идентификатор плагина.
     * Velitask использует его для регистрации, конфликт-разрешения
     * и ссылок из сохранённых проектов.
     */
    public static final String UID = "com.velitask.plugin.example";

    /*
     * Базовый префикс для ключей локализации этого плагина.
     * Все строки в strings.properties начинаются с PluginExample.
     */
    public static final String KEY = "PluginExample";

    /* Префикс для ключей всех индикаторов плагина: PluginExample.Indicator. */
    public static final String KEY_INDICATOR = KEY + ".Indicator";

    /*
     * Возвращает UID плагина. Не меняется между версиями — иначе
     * сохранённые проекты потеряют ссылки на плагин и его индикаторы.
     */
    @Override
    public String getUID() {
        return UID;
    }

    /*
     * Версия плагина в формате semver. Используется для UI настроек
     * и проверки совместимости с проектами.
     */
    @Override
    public String getVersion() {
        return "1.0.0";
    }

    /*
     * Версия схемы БД плагина = 1. SDK выполняет sql/setup/create.sql
     * при первой установке и sql/setup/upgrade-N.sql при bump до N.
     * См. resources/sql/setup/create.sql.
     */
    @Override
    public int getDbVersion() {
        return 1;
    }

    /*
     * Дополнительные локали (помимо UI-локали) — гарантируют, что
     * русский bundle загружен даже если UI запущен с английской локалью.
     * Имена соответствуют суффиксам файлов strings_<locale>.properties.
     */
    @Override
    public String[] defineAdditionLocales() {
        return new String[] { "ru" };
    }

    /*
     * Возвращает список индикаторов плагина в порядке появления
     * в picker'е. В этом шаблоне один индикатор — Speedometer.
     * Для своего плагина добавляйте новые в этот массив.
     */
    @Override
    public IIndicator[] defineIndicators() {
        return new IIndicator[] {
                new SpeedometerIndicator()
        };
    }

    /*
     * Хук импорта source: вызывается SDK один раз на каждый импортируемый
     * source, single-threaded. В шаблоне — smoke-test PluginDatabase API:
     * пишем в свою таблицу import_log запись «source X обработан в момент Y».
     * INSERT OR REPLACE — идемпотентность по source_id.
     */
    @Override
    public void onSourceImported(IFileSource source, PluginDatabase db) {
        if (db == null || source == null) {
            return;
        }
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

`Plagin` — точка входа плагина-примера. Реализует контракт [`IPlagin`][javadoc-IPlagin]: фиксирует uid и версию, гарантирует загрузку русского bundle локализации, регистрирует единственный индикатор-пример (Speedometer) и при импорте каждого source пишет smoke-запись в свою БД (демонстрация PluginDatabase API).

При форке шаблона **обязательно меняются**: `UID`, `KEY` (префикс локализации), `Velitask-Plugin-Class` в `build.gradle`. Имя пакета и класса можно оставить или переименовать — на UID/KEY это не влияет.

## Как работает

**Регистрация и идентификация.** Возвращает стабильный uid `com.velitask.plugin.example` (используется во всех сохранённых проектах и DB-метаданных, менять нельзя), версию (вручную из `build.gradle`), массив с одним [`IIndicator`][javadoc-IIndicator], и `defineAdditionLocales()` со списком `"ru"` — чтобы русский bundle грузился даже при английской UI-локали.

**Своя БД плагина.** `getDbVersion()` = 1 — runtime SDK выполняет [`sql/setup/create.sql`](https://github.com/velitask/plugin-example/blob/main/src/main/resources/sql/setup/create.sql) при первой установке плагина в проект; при bump версии запускается соответствующий `upgrade-N.sql`. Единственная таблица в шаблоне — `import_log` (`source_id`, `source_path`, `processed_at`) — нужна только как smoke-test PluginDatabase API, без бизнес-логики.

**Хук импорта source.** `onSourceImported(source, db)` вызывается SDK single-threaded для каждого импортируемого source. В шаблоне — `INSERT OR REPLACE` в `import_log` (идемпотентно по `source_id`). Это **демонстрация контракта** хука; в production-плагине сюда обычно идёт реальная аналитика (см. [VelitaskPlagin.onSourceImported](https://github.com/velitask/plugin-official/wiki/VelitaskPlagin) — slope-группы).

## Особенности и ограничения

- **`Velitask-Plugin-Class` в манифесте** жёстко указан в [build.gradle](https://github.com/velitask/plugin-example/blob/main/build.gradle). При переименовании пакета или класса — обновить и манифест.
- **`KEY = "PluginExample"`** не совпадает с UID — это намеренно: UID длинный (reverse-domain), а ключи локализации лучше держать короткими и читаемыми. При форке не забыть поменять и uid, и KEY.
- **`onSourceImported` использует placeholder `${table:import_log}`** — runtime подставит имя таблицы с префиксом плагина, чтобы избежать коллизий с другими плагинами.
- **Нет inner-классов** — Plagin это чистая реализация `IPlagin`, без вспомогательных типов рядом.

[javadoc-IPlagin]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/IPlagin.html
[javadoc-IIndicator]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/IIndicator.html
