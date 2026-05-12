# SpeedometerIndicator JSON

[Вверх](RU-Developer) | [Код](RU-SpeedometerIndicator) | [English](EN-SpeedometerIndicator-JSON)

## Назначение

Эта страница описывает JSON, который Velitask сохраняет для индикатора `SpeedometerIndicator` из `plugin-example`. Сам класс индикатора не пишет JSON напрямую: он объявляет свойства в `defineProperties()`, а сохранение выполняют runtime-слои и SDK-свойства.

Документ нужен автору плагина, который хочет понимать сохранённый проект, шаблон Mixel'а или `.vttp`-файл: где лежит размещение слоя, где лежат настройки спидометра, какие ключи нельзя переименовывать без миграции.

## Два режима сохранения

У индикаторного слоя есть два режима сериализации:

| Режим | Как вызывается | Что сохраняется |
|---|---|---|
| Реальное состояние Mixel'а | `toJSON(false)` | Фактические `size` и `positionInParent`, текущие значения `properties`. |
| Состояние шаблона | `toJSON(true)` | `maket` для будущего размещения в другом Mixel'е, текущие значения `properties`. |

В реальном состоянии JSON должен восстановить слой так, как он стоял в проекте. В шаблоне JSON должен быть переносимым: размещение рассчитывается заново, а привязка к сенсору может быть автоматически подобрана при вставке.

## Общая обёртка индикатора

JSON конкретного индикатора обычно является payload-объектом слоя. Внешний контейнер может выглядеть так:

```json
{
  "name": "speedometer",
  "data": {
    "size": { "...": "..." },
    "positionInParent": { "...": "..." },
    "properties": {}
  }
}
```

Страница ниже описывает внутренний объект `data`. Внешнее поле `name` должно совпадать со стабильным `SpeedometerIndicator.NAME`, то есть со строкой `speedometer`.

Внутри `data` runtime использует такие ключи:

| Поле | Режим | Значение |
|---|---|---|
| `size` | Реальное состояние | Абсолютный размер слоя в текущем Mixel'е. |
| `positionInParent` | Реальное состояние | Абсолютная позиция слоя внутри родительского слоя. |
| `maket` | Шаблон | Правило размещения слоя при добавлении из шаблона. |
| `properties` | Оба режима | Настройки SDK-индикатора. Для `SpeedometerIndicator` это сенсор скорости, шкала, шрифт, цвета, шаблон текста и толщина обводки стрелки. |

## Реальное состояние микселя

Реальное состояние создаётся при `hasTemplate=false`.

Что делает runtime:

- `Unit.toJSON(false)` записывает `size` и `positionInParent`;
- `IndicatorLayer.toJSON(false)` добавляет объект `properties`;
- каждое SDK-свойство пишет свой payload через `Property.toJSON()`;
- `DistanceSensorProperty` сохраняет конкретные `sourceId` и `sensorId`;

Сокращённая форма:

```json
{
  "size": { "...": "абсолютный размер слоя" },
  "positionInParent": { "...": "абсолютная позиция слоя" },
  "properties": {
    "Distance": {
      "sourceId": { "...": "id источника" },
      "sensorId": { "...": "id сенсора" }
    },
    "speedScale": { "...": "выбранный индекс шкалы" },
    "font": {
      "...": "поля FontProperty",
      "color": {
        "r": 255,
        "g": 255,
        "b": 255,
        "a": 255
      }
    },
    "textTemplate": {
      "template": "{curr}",
      "vars": {
        "curr": "%.0f"
      }
    },
    "bgColor": {
      "r": 204,
      "g": 204,
      "b": 204,
      "a": 51
    },
    "scaleColor": {
      "r": 255,
      "g": 255,
      "b": 255,
      "a": 255
    },
    "arrowFillColor": {
      "r": 204,
      "g": 88,
      "b": 84,
      "a": 255
    },
    "arrowStrokeColor": {
      "r": 255,
      "g": 255,
      "b": 255,
      "a": 255
    },
    "arrowStrokeWidth": {
      "...": 2.5
    }
  }
}
```

Пример выше намеренно сокращён в местах, где точная форма зависит от базовых `State`-классов (`size`, `positionInParent`, `sourceId`, `sensorId`, числовые и enum-состояния). При правке этих частей лучше получить JSON из runtime, а не переписывать форму вручную.

## Состояние шаблона

Состояние шаблона создаётся при `hasTemplate=true`.

Что делает runtime:

- если у слоя есть parent, `Unit.toJSON(true)` вместо `size` и `positionInParent` пишет `maket`;
- если у слоя уже есть выбранный `LayerMaket`, сохраняется его preset;
- если выбранного `LayerMaket` нет, runtime захватывает пропорциональный макет;
- `IndicatorLayer.toJSON(true)` всё равно сохраняет `properties`;
- при загрузке шаблона `IndicatorLayer.fromJSON(..., true)` перед чтением `properties` применяет автоматический выбор источника для всех `SensorProperty`;
- затем `properties` читаются по именам свойств.

`maket` поддерживает три preset-режима:

| `maket.preset` | JSON | Поведение |
|---|---|---|
| `auto` | `{ "preset": "auto" }` | Применяет default-параметры слоя. Для `SpeedometerIndicator` это `defineMaket()`. |
| `fill` | `{ "preset": "fill" }` | Растягивает слой на весь parent. |
| `proportional` | `{ "preset": "proportional", "x": 0.5, "y": 0.1, "w": 0.25, "h": 0.25 }` | Хранит доли от размера parent: позиция `x/y` и размер `w/h`. |

Для `SpeedometerIndicator` первичный auto-макет задаётся в `defineMaket()`:

- вертикальное выравнивание: `TOP`;
- горизонтальное выравнивание: `RIGHT`;
- отступы справа и сверху: `50`, `50`;
- размер слоя: `500 x 500`.

Если шаблон экспортирован из уже размещённого слоя, итоговый JSON может содержать не `auto`, а захваченный `proportional` с отношениями к размеру parent.

Сокращённая форма шаблона:

```json
{
  "maket": {
    "preset": "proportional",
    "x": 0.65,
    "y": 0.05,
    "w": 0.30,
    "h": 0.30
  },
  "properties": {
    "Distance": {
      "sourceId": { "...": "может быть переопределён при вставке шаблона" },
      "sensorId": { "...": "может быть переопределён при вставке шаблона" }
    },
    "speedScale": { "...": "выбранная шкала" },
    "font": { "...": "шрифт и цвет текста" },
    "textTemplate": {
      "template": "{curr}",
      "vars": {
        "curr": "%.0f"
      }
    }
  }
}
```

## Свойства

Все свойства находятся внутри `properties`. Ключ объекта равен `Property.getName()`, поэтому эти строки являются частью формата сохранения.

| JSON key | Java property | Тип | Значение и default |
|---|---|---|---|
| `Distance` | `mDistance` | [`DistanceSensorProperty`][javadoc-DistanceSensorProperty] | Источник скорости. Сохраняет `sourceId` и `sensorId`. Default-привязка появляется только после выбора источника или автоподбора в шаблоне. |
| `speedScale` | `mSpeedScale` | [`EnumArrayProperty`][javadoc-EnumArrayProperty]`<SpeedScale>` | Диапазон шкалы: 40, 80, 160 или 320 km/h. Default в коде: `SCALE_160`. |
| `font` | `mText` | [`FontColorProperty`][javadoc-FontColorProperty] | Шрифт и цвет числа в центре. Default SDK-шрифта задаётся `FontProperty`, цвет лежит во вложенном `color`. |
| `textTemplate` | `mTemplate` | [`TextTemplateProperty`][javadoc-TextTemplateProperty] | Текст в центре спидометра. Default template из локализации: `{curr}`, переменная `curr` форматируется как `%.0f`. |
| `bgColor` | `mBgColor` | [`ColorProperty`][javadoc-ColorProperty] | Цвет фонового круга. Default: `rgba(204, 204, 204, 51)`. |
| `scaleColor` | `mScaleColor` | [`ColorProperty`][javadoc-ColorProperty] | Цвет делителей и числовой шкалы. Default: белый `rgba(255, 255, 255, 255)`. |
| `arrowFillColor` | `mArrowFillColor` | [`ColorProperty`][javadoc-ColorProperty] | Цвет заливки стрелки. Default: `rgba(204, 88, 84, 255)`. |
| `arrowStrokeColor` | `mArrowStrokeColor` | [`ColorProperty`][javadoc-ColorProperty] | Цвет обводки стрелки и центральной втулки. Default: белый `rgba(255, 255, 255, 255)`. |
| `arrowStrokeWidth` | `mArrowStrokeWidth` | [`DoubleProperty`][javadoc-DoubleProperty] | Толщина SVG-обводки стрелки. Default: `2.5`. |

Практические правила:

- `Distance` в шаблоне не стоит считать жёсткой привязкой: при вставке шаблона runtime сначала пробует подобрать подходящий sensor автоматически.
- `speedScale` сохраняется как состояние `EnumArrayProperty`; пользовательский смысл — выбранный элемент enum, а не число шкалы само по себе.
- `font` является составным свойством: данные шрифта и цвет текста сохраняются вместе.
- `textTemplate` использует имена переменных. Для спидометра есть только переменная `curr`.
- Цвета пишутся через каналы `r`, `g`, `b`, `a`.

## Примеры

### Реальное состояние

```json
{
  "size": { "...": "реальный размер" },
  "positionInParent": { "...": "реальная позиция" },
  "properties": {
    "Distance": {
      "sourceId": { "...": "source id state" },
      "sensorId": { "...": "sensor id state" }
    },
    "speedScale": { "...": "SCALE_160 или другой выбранный индекс" },
    "textTemplate": {
      "template": "{curr}",
      "vars": {
        "curr": "%.0f"
      }
    },
    "bgColor": {
      "r": 204,
      "g": 204,
      "b": 204,
      "a": 51
    }
  }
}
```

### Шаблон

```json
{
  "maket": {
    "preset": "auto"
  },
  "properties": {
    "Distance": {
      "sourceId": { "...": "может быть заменён автоподбором" },
      "sensorId": { "...": "может быть заменён автоподбором" }
    },
    "speedScale": { "...": "SCALE_160 или другой выбранный индекс" },
    "arrowStrokeWidth": {
      "...": 2.5
    }
  }
}
```

Эти примеры показывают форму и смысл ключей. Для тестов миграций или точной документации низкоуровневых state-полей используйте JSON, полученный из текущего runtime.

## Совместимость

Стабильность JSON зависит от стабильности идентификаторов:

- `Plagin.UID` должен оставаться стабильным: сохранённые проекты ссылаются на плагин.
- `SpeedometerIndicator.NAME` и `getName()` должны оставаться `speedometer`: сохранённые indicator layers ссылаются на это имя.
- `Property.getName()` для каждого свойства должен оставаться стабильным: это ключи внутри `properties`.
- Переименование `speedScale`, `bgColor`, `textTemplate` и других property-ключей без миграции приведёт к тому, что старые настройки не будут применены.
- Удаление property безопаснее только визуально: JSON всё ещё может содержать старый ключ, но новый код его не прочитает.
- Порядок свойств в `defineProperties()` менее опасен, чем переименование. Загрузка идёт по именам и через `PropertyBindings.topoSort()`, чтобы сначала применить источники, а затем зависимые свойства.

[javadoc-DistanceSensorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/DistanceSensorProperty.html
[javadoc-EnumArrayProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/EnumArrayProperty.html
[javadoc-FontColorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/FontColorProperty.html
[javadoc-TextTemplateProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/TextTemplateProperty.html
[javadoc-ColorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/ColorProperty.html
[javadoc-DoubleProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/DoubleProperty.html
