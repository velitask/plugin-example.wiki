# SpeedometerIndicator JSON

[Вверх](RU-Developer) | [Код](RU-SpeedometerIndicator) | [English](EN-SpeedometerIndicator-JSON)

## Назначение

Страница описывает сохранённый (persisted) формат индикатора `speedometer` в проекте, Mixel и шаблонах. Сам класс индикатора JSON не пишет: он объявляет свойства в `defineProperties()`, а сохранением занимаются слой индикатора и SDK-свойства. Пользовательскую инструкцию по ручной правке шаблона см. на странице [Спидометр JSON](RU-User-JSON-SpeedometerIndicator).

Страница нужна автору плагина, который хочет понимать сохранённый проект или шаблон: где лежит размещение слоя, где лежат настройки спидометра и какие ключи нельзя переименовывать без миграции.

## Два режима сохранения

Слой индикатора сохраняется в двух режимах:

- `toJSON(false)` — реальное состояние Mixel: сенсор записывается как `sourceId` и `sensorId`, у слоя есть `size` и `positionInParent`.
- `toJSON(true)` — состояние шаблона: у сенсора ключи `sourceId` и `sensorId` не пишутся (объект пустой), вместо `size` и `positionInParent` записывается `maket`. При загрузке шаблона для свойства `Distance` автоматически подбирается подходящий сенсор проекта.

Остальные свойства (`speedScale`, `font`, `textTemplate`, цвета, толщина обводки) в обоих режимах записываются одинаково.

## Общая обёртка индикатора

Имя слоя строится из идентификатора плагина и имени индикатора:

```json
{
  "name": "com.velitask.plugin.example.speedometer",
  "data": {
    "properties": {}
  }
}
```

Стабильные части имени:

| Часть | Значение |
|---|---|
| Идентификатор плагина (`Plagin.UID`) | `com.velitask.plugin.example` |
| Имя индикатора (`SpeedometerIndicator.NAME`) | `speedometer` |

Кроме `properties` в `data` лежат общие поля слоя (видимость, прозрачность, вложенные слои и др.); они не относятся к индикатору и здесь не описываются.

## Реальное состояние микселя

В реальном Mixel у слоя есть `size` и `positionInParent`; точная форма их `State`-полей определяется текущим runtime, поэтому ниже она показана сокращённо. Сенсор хранит идентификаторы источника и сенсора проекта.

```json
{
  "name": "com.velitask.plugin.example.speedometer",
  "data": {
    "size": { "...": "layer size state" },
    "positionInParent": { "...": "layer position state" },
    "properties": {
      "Distance": {
        "sourceId": { "value": 1 },
        "sensorId": { "value": 2 }
      },
      "speedScale": { "value": 2 },
      "font": {
        "name": "Dialog",
        "style": 0,
        "size": 48,
        "color": { "r": 255, "g": 255, "b": 255, "a": 255 }
      },
      "textTemplate": {
        "template": "{curr}",
        "vars": { "curr": "%.0f" }
      },
      "bgColor": { "r": 204, "g": 204, "b": 204, "a": 51 },
      "scaleColor": { "r": 255, "g": 255, "b": 255, "a": 255 },
      "arrowFillColor": { "r": 204, "g": 88, "b": 84, "a": 255 },
      "arrowStrokeColor": { "r": 255, "g": 255, "b": 255, "a": 255 },
      "arrowStrokeWidth": {}
    }
  }
}
```

Числа `sourceId` и `sensorId` в примере условные. Точную форму `State`-полей берите из текущего runtime.

## Состояние шаблона

В шаблоне вместо `size` и `positionInParent` пишется `maket` (при записи шаблона слоя с родителем — предустановка `proportional` с долями `x`, `y`, `w`, `h`; при чтении допускаются также `auto` и `fill`). Свойство `Distance` пустое. Значения остальных свойств — начальные значения из кода.

```json
{
  "name": "com.velitask.plugin.example.speedometer",
  "data": {
    "maket": { "preset": "auto" },
    "properties": {
      "Distance": {},
      "speedScale": { "value": 2 },
      "font": {
        "name": "Dialog",
        "style": 0,
        "size": 48,
        "color": { "r": 255, "g": 255, "b": 255, "a": 255 }
      },
      "textTemplate": {
        "template": "{curr}",
        "vars": { "curr": "%.0f" }
      },
      "bgColor": { "r": 204, "g": 204, "b": 204, "a": 51 },
      "scaleColor": { "r": 255, "g": 255, "b": 255, "a": 255 },
      "arrowFillColor": { "r": 204, "g": 88, "b": 84, "a": 255 },
      "arrowStrokeColor": { "r": 255, "g": 255, "b": 255, "a": 255 },
      "arrowStrokeWidth": {}
    }
  }
}
```

Нетронутое свойство может быть записано пустым объектом: у `arrowStrokeWidth` нет сохранённого `value`, а `getDefault()` возвращает `2.5`, поэтому объект пустой; при чтении отсутствие ключа даёт то же значение `2.5`. Пустой объект у `Distance` означает «сенсор не выбран».

## Свойства

Порядок строк совпадает с `defineProperties()`.

| JSON key | Java property | SDK type | Пользовательский смысл | Default |
|---|---|---|---|---|
| `Distance` | `mDistance` | `DistanceSensorProperty` | Сенсор дистанции, из атома которого берётся скорость. | Пустой выбор: `{}` в шаблоне. |
| `speedScale` | `mSpeedScale` | `EnumArrayProperty<SpeedScale>` | Максимум шкалы. | `{"value":2}` (160 км/ч). |
| `font` | `mText` | `FontColorProperty` | Шрифт и цвет числа в центре. | Dialog, обычный, 48, белый. |
| `textTemplate` | `mTemplate` | `SpeedometerTextTemplateProperty` (`TextTemplateProperty`) | Шаблон числа в центре. | `{curr}`, формат `%.0f`. |
| `bgColor` | `mBgColor` | `ColorProperty` | Цвет круглого фона. | `204, 204, 204, 51`. |
| `scaleColor` | `mScaleColor` | `ColorProperty` | Цвет делений и чисел шкалы. | `255, 255, 255, 255`. |
| `arrowFillColor` | `mArrowFillColor` | `ColorProperty` | Заливка стрелки. | `204, 88, 84, 255`. |
| `arrowStrokeColor` | `mArrowStrokeColor` | `ColorProperty` | Обводка стрелки и центральной точки. | `255, 255, 255, 255`. |
| `arrowStrokeWidth` | `mArrowStrokeWidth` | `DoubleProperty` | Толщина обводки стрелки. | `2.5`; в шаблоне `{}`. |

Форматы значений:

- `Distance` — `sourceId` и `sensorId`, каждое вида `{"value": <long>}`; в шаблоне объект пустой.
- `speedScale` — индекс варианта `SpeedScale`.

| `value` | Шкала |
|---|---|
| `0` | 40 км/ч |
| `1` | 80 км/ч |
| `2` | 160 км/ч |
| `3` | 320 км/ч |

- `font` — плоский объект: `name` (строка), `style` (`0` обычный, `1` жирный, `2` курсив), `size` (целое 1–999) и `color` (`r`, `g`, `b`, `a` в диапазоне 0–255).
- `textTemplate` — `template` (строка) и `vars` (формат каждой переменной). Переменная одна: `curr`.
- Цветовые свойства — плоский объект `r`, `g`, `b`, `a` (0–255); у `bgColor` по умолчанию `a` = `51`.
- `arrowStrokeWidth` — объект `{"value": число}`; пустой объект означает значение по умолчанию.

Скины `night` и `racing` переписывают свойства `font` (только цвет), `bgColor`, `scaleColor`, `arrowFillColor` и `arrowStrokeColor`; шаблон текста и толщину обводки они не меняют.

## Примеры

Значения скина `night`, записанные как состояние свойств:

```json
{
  "font": { "name": "Dialog", "style": 0, "size": 48, "color": { "r": 170, "g": 170, "b": 170, "a": 255 } },
  "bgColor": { "r": 17, "g": 17, "b": 17, "a": 170 },
  "scaleColor": { "r": 136, "g": 136, "b": 136, "a": 255 },
  "arrowFillColor": { "r": 85, "g": 43, "b": 42, "a": 255 },
  "arrowStrokeColor": { "r": 170, "g": 170, "b": 170, "a": 255 }
}
```

Значения скина `racing`:

```json
{
  "font": { "name": "Dialog", "style": 0, "size": 48, "color": { "r": 255, "g": 255, "b": 0, "a": 255 } },
  "bgColor": { "r": 17, "g": 17, "b": 17, "a": 204 },
  "scaleColor": { "r": 255, "g": 255, "b": 0, "a": 255 },
  "arrowFillColor": { "r": 255, "g": 48, "b": 48, "a": 255 },
  "arrowStrokeColor": { "r": 255, "g": 255, "b": 0, "a": 255 }
}
```

## Совместимость

- `Plagin.UID` (`com.velitask.plugin.example`) нельзя менять без миграции сохранённых проектов.
- `Indicator.getName()` (`speedometer`) нельзя менять без миграции.
- Имена свойств (`Distance`, `speedScale`, `font`, `textTemplate`, `bgColor`, `scaleColor`, `arrowFillColor`, `arrowStrokeColor`, `arrowStrokeWidth`) нельзя переименовывать без миграции: загрузка идёт по именам.
- Порядок элементов `SpeedScale` задаёт значение `speedScale.value`: перестановка или вставка в середину меняет смысл уже сохранённых проектов.
- Переименование свойства опаснее смены порядка: порядок влияет в основном на интерфейс, а загрузка состояния идёт по именам.
