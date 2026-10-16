# SpeedometerIndicator

[Вверх](RU-Developer) | [Предыдущий](RU-Plagin) | [English](EN-SpeedometerIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SpeedometerIndicator.java](https://github.com/velitask/plugin-example/blob/main/src/main/java/com/velitask/plugin/example/SpeedometerIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki. Формат сохранения индикатора описан на странице [SpeedometerIndicator JSON](RU-SpeedometerIndicator-JSON).

```java
package com.velitask.plugin.example;

import com.velitask.sdk.FrameContext;
import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.IndicatorSkin;
import com.velitask.sdk.IndicatorSkinTransfer;
import com.velitask.sdk.data.DistanceSensorAtom;
import com.velitask.sdk.properties.ColorProperty;
import com.velitask.sdk.properties.DisplayConfig;
import com.velitask.sdk.properties.DistanceSensorProperty;
import com.velitask.sdk.properties.DoubleProperty;
import com.velitask.sdk.properties.EnumArrayProperty;
import com.velitask.sdk.properties.FontColorProperty;
import com.velitask.sdk.properties.IProperty;
import com.velitask.sdk.properties.PropertyGroup;
import com.velitask.sdk.properties.SvgProperty;
import com.velitask.sdk.properties.TextTemplateProperty;
import java.awt.BasicStroke;
import java.awt.Color;
import java.awt.Font;
import java.awt.FontMetrics;
import java.awt.Graphics2D;
import java.awt.RenderingHints;
import java.awt.geom.Arc2D;
import java.awt.geom.Rectangle2D;
import org.abricos.core.state.maket.HorizontalAlign;
import org.abricos.core.state.maket.Maket;
import org.abricos.core.state.maket.VerticalAlign;

/* Круговой спидометр: стрелка, шкала и число скорости в центре. */
public class SpeedometerIndicator extends Indicator {

    /* Имя индикатора в JSON слоя. Менять без миграции нельзя. */
    public static final String NAME = "speedometer";

    /* Префикс ключей локализации: PluginExample.Indicator.speedometer. */
    private static final String KEY = Plagin.KEY_INDICATOR + "." + NAME;

    /* Сенсор дистанции (JSON-ключ Distance): из его атома берётся скорость. */
    private final DistanceSensorProperty mDistance = new DistanceSensorProperty();

    /* Варианты максимума шкалы; порядок задаёт сохранённый индекс speedScale. */
    public static enum SpeedScale {
        SCALE_40(40),
        SCALE_80(80),
        SCALE_160(160),
        SCALE_320(320);

        public final int value;

        SpeedScale(int value) {
            this.value = value;
        }
    }

    private static final String SPEED_SCALE = "speedScale";
    /* Выбор шкалы, по умолчанию 160 (индекс 2). Подписи вариантов: 40, 80, 160, 320. */
    private final EnumArrayProperty<SpeedScale> mSpeedScale = new EnumArrayProperty<>(SpeedScale.class) {
        {
            set(SpeedScale.SCALE_160);
        }

        @Override
        public String getName() {
            return SPEED_SCALE;
        }

        @Override
        public String getTitle() {
            return localized(KEY + "." + SPEED_SCALE + ".title");
        }

        @Override
        protected String[] defineTitles() {
            SpeedScale[] vs = SpeedScale.values();
            String[] t = new String[vs.length];
            for (int i = 0; i < vs.length; i++) {
                t[i] = String.valueOf(vs[i].value);
            }
            return t;
        }
    };

    /* Шрифт и цвет числа в центре (JSON-ключ font). */
    private final FontColorProperty mText = new FontColorProperty();

    private static final String BG_COLOR = "bgColor";
    /* Цвет фона: серый, прозрачность 51 из 255. */
    private final ColorProperty mBgColor = new ColorProperty(
            new Color(204, 204, 204, 51),
            BG_COLOR,
            localized(KEY + "." + BG_COLOR + ".title"));

    private static final String SCALE_COLOR = "scaleColor";
    /* Цвет делений и чисел шкалы. */
    private final ColorProperty mScaleColor = new ColorProperty(
            Color.WHITE,
            SCALE_COLOR,
            localized(KEY + "." + SCALE_COLOR + ".title"));

    private static final String ARROW_FILL_COLOR = "arrowFillColor";
    /* Заливка стрелки; она же с прозрачностью 112 из 255 красит дугу-хвост. */
    private final ColorProperty mArrowFillColor = new ColorProperty(
            new Color(0xcc, 0x58, 0x54),
            ARROW_FILL_COLOR,
            localized(KEY + "." + ARROW_FILL_COLOR + ".title"));

    private static final String ARROW_STROKE_COLOR = "arrowStrokeColor";
    /* Обводка стрелки и цвет центральной точки. */
    private final ColorProperty mArrowStrokeColor = new ColorProperty(
            Color.WHITE,
            ARROW_STROKE_COLOR,
            localized(KEY + "." + ARROW_STROKE_COLOR + ".title"));

    /* Толщина обводки стрелки; значение по умолчанию 2.5. */
    private final DoubleProperty mArrowStrokeWidth = new DoubleProperty() {
        @Override
        public String getName() {
            return "arrowStrokeWidth";
        }

        @Override
        public String getTitle() {
            return localized(KEY + ".arrowStrokeWidth.title");
        }

        @Override
        public Double getDefault() {
            return 2.5;
        }
    };

    /* Шаблон числа в центре (JSON-ключ textTemplate). */
    private final SpeedometerTextTemplateProperty mTemplate = new SpeedometerTextTemplateProperty();

    private TextTemplateProperty getTemplate() {
        return mTemplate;
    }

    /*
     * SVG-части циферблата. Они не входят в defineProperties() и в JSON не сохраняются;
     * bind подставляет значение свойства в атрибут SVG-элемента с данным CSS-классом.
     */
    private static final String SVG_PATH = "svg/speedometer/";

    private final SvgProperty mBgSvg = new SvgProperty("BgSvg", SVG_PATH + "background.svg")
            .bind(".ring", "fill", mBgColor);

    private final SvgProperty mDelimiterSvg = new SvgProperty("delimiterSvg", SVG_PATH + "delimiter.svg")
            .bind(".tick-major", "stroke", mScaleColor)
            .bind(".tick-minor", "stroke", mScaleColor);

    /* Четыре варианта цифр шкалы; индекс совпадает с порядком SpeedScale. */
    private final SvgProperty[] mScaleSvgs = new SvgProperty[] {
            new SvgProperty("scale40", SVG_PATH + "numeric_40.svg")
                    .bind(".number", "fill", mScaleColor),
            new SvgProperty("scale80", SVG_PATH + "numeric_80.svg")
                    .bind(".number", "fill", mScaleColor),
            new SvgProperty("scale160", SVG_PATH + "numeric_160.svg")
                    .bind(".number", "fill", mScaleColor),
            new SvgProperty("scale320", SVG_PATH + "numeric_320.svg")
                    .bind(".number", "fill", mScaleColor), };

    private final SvgProperty mArrowSvg = new SvgProperty("ArrowSvg", SVG_PATH + "arrow.svg")
            .bind(".arrow-body", "fill", mArrowFillColor)
            .bind(".arrow-body", "stroke", mArrowStrokeColor)
            .bind(".arrow-body", "stroke-width", mArrowStrokeWidth)
            .bind(".arrow-hub", "fill", mArrowStrokeColor);

    @Override
    public String getName() {
        return NAME;
    }

    @Override
    public String getTitle() {
        return localized(KEY + ".title");
    }

    @Override
    public String getDescription() {
        return localized(KEY + ".description");
    }

    @Override
    public String getTags() {
        return localized(KEY + ".tags");
    }

    @Override
    /* Размещение по умолчанию: правый верхний угол, 500x500, отступы справа и снизу по 50. */
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.TOP);
        maket.setHorizontal(HorizontalAlign.RIGHT);
        maket.setLayerMargin(null, null, 50d, 50d);
        maket.setLayerSize(500d, 500d);
    }

    @Override
    /* Свойства в порядке интерфейса и JSON. */
    public IProperty[] defineProperties() {
        return new IProperty[] {
                mDistance, mSpeedScale,
                mText, getTemplate(),
                mBgColor, mScaleColor,
                mArrowFillColor, mArrowStrokeColor, mArrowStrokeWidth
        };
    }

    @Override
    /* Шкала, цвета и толщина обводки выносятся в группу «Внешний вид». */
    public void configureDisplay(DisplayConfig config) {
        config.set(mSpeedScale, PropertyGroup.APPEARANCE);
        config.set(mBgColor, PropertyGroup.APPEARANCE);
        config.set(mScaleColor, PropertyGroup.APPEARANCE);
        config.set(mArrowFillColor, PropertyGroup.APPEARANCE);
        config.set(mArrowStrokeColor, PropertyGroup.APPEARANCE);
        config.set(mArrowStrokeWidth, PropertyGroup.APPEARANCE);
    }

    @Override
    /* Два скина: night и racing. Шаблон текста и толщину обводки они не меняют. */
    public IndicatorSkin[] defineSkins() {
        return new IndicatorSkin[] {
                IndicatorSkin.builder("night", localized(KEY + ".skin.night"))
                        .set(mText.getColor().skin(0xaa, 0xaa, 0xaa))
                        .set(mBgColor.skin(0x11, 0x11, 0x11, 0xaa))
                        .set(mScaleColor.skin(0x88, 0x88, 0x88))
                        .set(mArrowFillColor.skin(0x55, 0x2b, 0x2a))
                        .set(mArrowStrokeColor.skin(0xaa, 0xaa, 0xaa))
                        .build(),
                IndicatorSkin.builder("racing", localized(KEY + ".skin.racing"))
                        .set(mText.getColor().skin(0xff, 0xff, 0x00))
                        .set(mBgColor.skin(0x11, 0x11, 0x11, 0xcc))
                        .set(mScaleColor.skin(0xff, 0xff, 0x00))
                        .set(mArrowFillColor.skin(0xff, 0x30, 0x30))
                        .set(mArrowStrokeColor.skin(0xff, 0xff, 0x00))
                        .build()
        };
    }

    @Override
    /* Рисование кадра: циферблат — квадрат по центру слоя. */
    public void render(IndicatorContext indicatorContext) {
        SpeedometerContext ctx = (SpeedometerContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        int size = Math.min(ctx.width, ctx.height);
        int x = (ctx.width - size) / 2;
        int y = (ctx.height - size) / 2;

        ctx.bgSvg.render(g, x, y, size, size);

        /* Скорость из атома на время кадра; без атома остаётся 0. */
        double speedKmh = 0;
        DistanceSensorAtom atom = ctx.distance.queryAtom();
        if (atom != null) {
            speedKmh = atom.speed / 1000.0;
        }
        /* Полный оборот стрелки равен максимуму шкалы; выше максимума угол не растёт. */
        int scale = Math.max(1, ctx.speedScale.value);
        double angleDeg = Math.min(speedKmh, scale) * 360.0 / scale;

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        /* Дуга-хвост под стрелкой (цвет заливки стрелки, прозрачность 112). */
        drawArrowTailArc(g, x, y, size, angleDeg, withAlpha(ctx.arrowFill.value, 112));

        ctx.delimiterSvg.render(g, x, y, size, size);
        ctx.scaleSvg.render(g, x, y, size, size);

        /* Стрелка, повёрнутая на угол. */
        ctx.arrowSvg.render(g, x, y, size, size, angleDeg);

        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        /* Число в центре: шрифт с учётом масштаба кадра, центрирование по FontMetrics. */
        Font font = ctx.text.toFont(ctx.scale);
        g.setFont(font);
        g.setColor(ctx.text.color.value);
        String text = ctx.template.makeText(speedKmh);
        FontMetrics fm = g.getFontMetrics(font);
        Rectangle2D r = fm.getStringBounds(text, g);
        int tx = (ctx.width - (int) r.getWidth()) / 2;
        int ty = (ctx.height - (int) r.getHeight()) / 2 + fm.getAscent();
        g.drawString(text, tx, ty);
    }

    /* Дуга от 12 часов по часовой стрелке на угол стрелки. */
    private static void drawArrowTailArc(Graphics2D g, int x, int y, int size,
            double angleDeg, Color color) {
        if (angleDeg <= 0) {
            return;
        }
        float thickness = size * 5f / 200f;
        float arcRadius = size * 82.5f / 200f;
        float inset = size / 2f - arcRadius;
        Arc2D arc = new Arc2D.Float(
                x + inset, y + inset,
                size - 2 * inset, size - 2 * inset,
                90f, (float) -angleDeg, Arc2D.OPEN);
        Graphics2D g2 = (Graphics2D) g.create();
        try {
            g2.setStroke(new BasicStroke(thickness, BasicStroke.CAP_BUTT, BasicStroke.JOIN_ROUND));
            g2.setColor(color);
            g2.draw(arc);
        } finally {
            g2.dispose();
        }
    }

    /* Копия цвета с другой прозрачностью (0..255). */
    private static Color withAlpha(Color c, int alpha) {
        return new Color(c.getRed(), c.getGreen(), c.getBlue(), Math.max(0, Math.min(255, alpha)));
    }

    /* Шаблон числа: одна переменная curr, формат %.0f. */
    static class SpeedometerTextTemplateProperty extends TextTemplateProperty {

        private static final String KEY_PROPERTY = KEY + "." + NAME;
        private static final String KEY_PROPERTY_TEMPLATE = KEY_PROPERTY + ".template";
        private static final String KEY_PROPERTY_VAR = KEY_PROPERTY + ".var";
        private static final String KEY_PROPERTY_VAR_CURR = KEY_PROPERTY_VAR + ".curr";

        @Override
        protected String defineTemplate() {
            return localized(KEY_PROPERTY_TEMPLATE + ".default");
        }

        @Override
        protected Var[] defineVars() {
            return new Var[] {
                    new Var("curr", "%.0f", localized(KEY_PROPERTY_VAR_CURR))
            };
        }

        /* Вариант с одним знаком (%.1f) объявлен, но ни один скин его не использует. */
        public IndicatorSkinTransfer skinFloat() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".float"),
                    new Var[] { new Var("curr", "%.1f", localized(KEY_PROPERTY_VAR_CURR)) });
        }
    }

    /* Контекст кадра: снимки свойств и готовые SVG для рисования. */
    public class SpeedometerContext extends IndicatorContext {

        public final DistanceSensorProperty.SensorContext distance;
        public final SpeedScale speedScale;
        public final FontColorProperty.FontColorContext text;
        public final ColorProperty.ColorContext arrowFill;
        public final TextTemplateProperty.TextTemplateContext template;

        public final SvgProperty.SvgContext bgSvg;
        public final SvgProperty.SvgContext delimiterSvg;
        public final SvgProperty.SvgContext scaleSvg;
        public final SvgProperty.SvgContext arrowSvg;

        public SpeedometerContext(FrameContext frame) {
            super(frame);
            distance = mDistance.createContext(frame);
            speedScale = mSpeedScale.get(frame);
            text = mText.createContext(frame);
            arrowFill = mArrowFillColor.createContext(frame);
            template = getTemplate().createContext(frame);

            bgSvg = mBgSvg.createContext(frame);
            delimiterSvg = mDelimiterSvg.createContext(frame);
            /* Цифры шкалы выбираются по текущему SpeedScale. */
            scaleSvg = scaleSvgFor(speedScale).createContext(frame);
            arrowSvg = mArrowSvg.createContext(frame);
        }

        private SvgProperty scaleSvgFor(SpeedScale scale) {
            return mScaleSvgs[scale.ordinal()];
        }
    }

    @Override
    /* Фабрика контекста кадра. */
    public IndicatorContext createContext(FrameContext frame) {
        return new SpeedometerContext(frame);
    }
}
```

## Назначение

`SpeedometerIndicator` рисует круговой спидометр: циферблат со шкалой, стрелку, дугу-«хвост» от нуля до стрелки и число скорости в центре. Скорость берётся из сенсора дистанции. Максимум шкалы выбирается из четырёх вариантов: 40, 80, 160 или 320 км/ч. Есть два скина: `night` («Ночь») и `racing` («Гонка»).

Это пример индикатора, графика которого собрана из SVG-файлов: цвета пользователя подставляются в SVG через `bind(...)`, а Java-код отвечает за порядок рисования, угол стрелки и число в центре. SVG-файлы описаны на странице [Resources](RU-Resources).

## Как работает

**Данные.** `DistanceSensorProperty` (JSON-ключ `Distance`) даёт в контексте кадра объект `ctx.distance`. В `render` вызывается `ctx.distance.queryAtom()` — атом `DistanceSensorAtom` на время текущего кадра. Поле `atom.speed` делится на `1000.0` и считается скоростью в км/ч. Если атома нет, скорость равна нулю, но циферблат всё равно рисуется. Угол стрелки равен `min(speedKmh, scale) * 360 / scale`: полный оборот соответствует максимуму шкалы.

**Настройки.** В `defineProperties()` девять свойств в порядке `Distance`, `speedScale`, `font`, `textTemplate`, `bgColor`, `scaleColor`, `arrowFillColor`, `arrowStrokeColor`, `arrowStrokeWidth`.

- `speedScale` — анонимный `EnumArrayProperty<SpeedScale>`; начальное значение `SCALE_160` (индекс 2), подписи вариантов — числа `40`, `80`, `160`, `320`.
- `font` — `FontColorProperty` с настройками по умолчанию (Dialog, обычный, размер 48, белый цвет); цвет шрифта — вложенный `ColorProperty`.
- `textTemplate` — вложенный `SpeedometerTextTemplateProperty` (`TextTemplateProperty`) с одной переменной `curr`, формат `%.0f`, шаблон `{curr}`.
- `bgColor`, `scaleColor`, `arrowFillColor`, `arrowStrokeColor` — четыре `ColorProperty`. Начальные значения: фон `204, 204, 204` с альфа-каналом `51`, шкала белая, заливка стрелки `204, 88, 84`, обводка белая.
- `arrowStrokeWidth` — анонимный `DoubleProperty` с начальным значением `2.5`.

`SvgProperty` (`mBgSvg`, `mDelimiterSvg`, четыре `mScaleSvgs`, `mArrowSvg`) не входят в `defineProperties()` и в JSON не сохраняются. Привязки `bind(селектор, атрибут, свойство)`: фон — `.ring` (`fill`), деления — `.tick-major` и `.tick-minor` (`stroke`), числа шкалы — `.number` (`fill`), стрелка — `.arrow-body` (`fill`, `stroke` и `stroke-width`) и `.arrow-hub` (`fill` цветом обводки).

В `configureDisplay()` шкала, четыре цвета и толщина обводки вынесены в группу «Внешний вид»; сенсор, шрифт и шаблон остаются в основной группе. `defineMaket()` задаёт размещение по умолчанию: правый верхний угол, размер 500 × 500, отступы справа и снизу по 50.

**Скины.** `defineSkins()` возвращает два скина, оба меняют цвет шрифта, цвет фона, цвет шкалы, заливку и обводку стрелки; шаблон текста и толщину обводки скины не меняют.

| Скин | Цвет шрифта | Фон | Шкала | Заливка стрелки | Обводка стрелки |
|---|---|---|---|---|---|
| `night` («Ночь») | `170, 170, 170` | `17, 17, 17`, альфа `170` | `136, 136, 136` | `85, 43, 42` | `170, 170, 170` |
| `racing` («Гонка») | `255, 255, 0` | `17, 17, 17`, альфа `204` | `255, 255, 0` | `255, 48, 48` | `255, 255, 0` |

**Контекст кадра.** `createContext(FrameContext frame)` создаёт `SpeedometerContext`. В конструкторе вызывается `super(frame)`, сенсор и свойства создают контекст через `createContext(frame)`, а шкала читается через `mSpeedScale.get(frame)`. Нужный SVG цифр шкалы выбирается по `speedScale.ordinal()`, поэтому порядок `SpeedScale` и порядок `mScaleSvgs` должны совпадать.

**Рисование.** Циферблат — квадрат со стороной `min(width, height)`, по центру слоя. Порядок:

1. фон (`bgSvg`);
2. дуга-хвост: `drawArrowTailArc` рисует `Arc2D` от 12 часов по часовой стрелке на угол стрелки цветом заливки стрелки с альфа-каналом `112`; толщина дуги и радиус пропорциональны размеру циферблата;
3. деления (`delimiterSvg`);
4. числа шкалы (`scaleSvg`);
5. стрелка (`arrowSvg`), повёрнутая на угол;
6. число: текст из шаблона `makeText(speedKmh)`, шрифт с учётом `ctx.scale`, центрирование по `FontMetrics`.

## Особенности и ограничения

- Скорость выше максимума шкалы ограничивает только угол: стрелка стоит на максимуме, а число в центре остаётся реальным.
- Без атома индикатор показывает ноль (число по шаблону для `0`), а не пропускает рисование.
- Число в центре всегда в км/ч: выбора единиц измерения у индикатора нет.
- Метод `skinFloat()` в `SpeedometerTextTemplateProperty` объявлен (формат `%.1f`), но ни один скин его не подключает, поэтому пользователю он недоступен.
- Толщина обводки `arrowStrokeWidth` влияет на обводку стрелки в SVG, но не на дугу-хвост: её толщина считается от размера циферблата.
- Дуга-хвост красится цветом заливки стрелки с фиксированной прозрачностью, отдельной настройки цвета хвоста нет. Файл `arrow_tail.svg` лежит в ресурсах, но кодом не используется.
- Свойства `SvgProperty` не сохраняются: внешний вид циферблата меняется только цветами, шкалой и толщиной обводки.
- Добавление новой шкалы требует трёх согласованных правок: элемента `SpeedScale`, нового SVG с цифрами и элемента массива `mScaleSvgs` на той же позиции.
- Переименование свойств (`speedScale`, `bgColor` и др.) ломает загрузку сохранённых проектов: загрузка идёт по именам.
