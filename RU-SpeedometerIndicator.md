# SpeedometerIndicator

[Вверх](RU-Developer) | [Предыдущий](RU-Plagin) | [JSON](RU-SpeedometerIndicator-JSON) | [English](EN-SpeedometerIndicator)

## Полный исходник с краткими пояснениями

Ниже приведён полный исходник класса в документационном виде. Комментарии внутри блока объясняют назначение частей класса, но в рабочем файле [SpeedometerIndicator.java](https://github.com/velitask/plugin-example/blob/main/src/main/java/com/velitask/plugin/example/SpeedometerIndicator.java) они не хранятся: production-код остаётся чистым, а пояснения живут в wiki.

```java
package com.velitask.plugin.example;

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

/*
 * Круговой спидометр с SVG-рендерингом, привязкой к сенсору скорости,
 * настраиваемыми цветами фона / шкалы / стрелки, выбором диапазона
 * (40 / 80 / 160 / 320 km/h) и текстовым шаблоном с скин-пресетами.
 */
public class SpeedometerIndicator extends Indicator {

    /* Стабильное техническое имя индикатора. SDK использует его как идентификатор типа. */
    public static final String NAME = "speedometer";

    /* Базовый ключ локализации. Plagin.KEY_INDICATOR + ".speedometer". */
    private static final String KEY = Plagin.KEY_INDICATOR + "." + NAME;

    /* Источник данных скорости. atom.speed (мм/час) переводится в км/ч в render(). */
    private final DistanceSensorProperty mDistance = new DistanceSensorProperty();

    /*
     * Доступные диапазоны спидометра. Значение enum = максимум km/h
     * при котором стрелка делает полный оборот.
     */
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

    /*
     * Anonymous EnumArrayProperty с дефолтом SCALE_160 и числовыми
     * подписями (40, 80, 160, 320) — без локализации, числа сами по себе.
     */
    private static final String SPEED_SCALE = "speedScale";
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

    /* Шрифт + цвет числового значения скорости в центре спидометра. */
    private final FontColorProperty mText = new FontColorProperty();

    /* Цвет фонового круга. Полупрозрачный серый по умолчанию. */
    private static final String BG_COLOR = "bgColor";
    private final ColorProperty mBgColor = new ColorProperty(
            new Color(204, 204, 204, 51),
            BG_COLOR,
            localized(KEY + "." + BG_COLOR + ".title"));

    /* Цвет делителей и числовой шкалы. Белый по умолчанию. */
    private static final String SCALE_COLOR = "scaleColor";
    private final ColorProperty mScaleColor = new ColorProperty(
            Color.WHITE,
            SCALE_COLOR,
            localized(KEY + "." + SCALE_COLOR + ".title"));

    /* Цвет заливки стрелки. Тёплый красный по умолчанию. */
    private static final String ARROW_FILL_COLOR = "arrowFillColor";
    private final ColorProperty mArrowFillColor = new ColorProperty(
            new Color(0xcc, 0x58, 0x54),
            ARROW_FILL_COLOR,
            localized(KEY + "." + ARROW_FILL_COLOR + ".title"));

    /* Цвет обводки стрелки и центральной втулки. Белый по умолчанию. */
    private static final String ARROW_STROKE_COLOR = "arrowStrokeColor";
    private final ColorProperty mArrowStrokeColor = new ColorProperty(
            Color.WHITE,
            ARROW_STROKE_COLOR,
            localized(KEY + "." + ARROW_STROKE_COLOR + ".title"));

    /* Толщина обводки стрелки в SVG. По умолчанию 2.5 px. */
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

    /* Шаблон текста значения скорости. Default = "%.0f", скин float = "%.1f". */
    private final SpeedometerTextTemplateProperty mTemplate = new SpeedometerTextTemplateProperty();

    private TextTemplateProperty getTemplate() {
        return mTemplate;
    }

    /* Базовая папка SVG-ассетов в classpath ресурсов. */
    private static final String SVG_PATH = "svg/speedometer/";

    /*
     * SVG-ассеты с биндингом свойств к селекторам внутри SVG.
     * .bind(selector, attr, property) — runtime подменяет атрибут DOM-узла
     * текущим значением property при каждом рендере.
     */
    private final SvgProperty mBgSvg = new SvgProperty("BgSvg", SVG_PATH + "background.svg")
            .bind(".ring", "fill", mBgColor);

    private final SvgProperty mDelimiterSvg = new SvgProperty("delimiterSvg", SVG_PATH + "delimiter.svg")
            .bind(".tick-major", "stroke", mScaleColor)
            .bind(".tick-minor", "stroke", mScaleColor);

    /*
     * Четыре варианта числовой шкалы — по одному на SpeedScale.
     * Render выбирает нужный SVG по ordinal текущей scale.
     */
    private final SvgProperty[] mScaleSvgs = new SvgProperty[] {
            new SvgProperty("scale40", SVG_PATH + "numeric_40.svg")
                    .bind(".number", "fill", mScaleColor),
            new SvgProperty("scale80", SVG_PATH + "numeric_80.svg")
                    .bind(".number", "fill", mScaleColor),
            new SvgProperty("scale160", SVG_PATH + "numeric_160.svg")
                    .bind(".number", "fill", mScaleColor),
            new SvgProperty("scale320", SVG_PATH + "numeric_320.svg")
                    .bind(".number", "fill", mScaleColor), };

    /* Стрелка с биндом fill/stroke/stroke-width на пользовательские свойства. */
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

    /* Стартовый макет: верх-справа, отступы 50/50, размер 500x500 (квадрат). */
    @Override
    public void defineMaket(Maket maket) {
        maket.setVertical(VerticalAlign.TOP);
        maket.setHorizontal(HorizontalAlign.RIGHT);
        maket.setLayerMargin(null, null, 50d, 50d);
        maket.setLayerSize(500d, 500d);
    }

    @Override
    public IProperty[] defineProperties() {
        return new IProperty[] {
                mDistance, mSpeedScale,
                mText, getTemplate(),
                mBgColor, mScaleColor,
                mArrowFillColor, mArrowStrokeColor, mArrowStrokeWidth
        };
    }

    @Override
    public void configureDisplay(DisplayConfig config) {
        config.set(mSpeedScale, PropertyGroup.APPEARANCE);
        config.set(mBgColor, PropertyGroup.APPEARANCE);
        config.set(mScaleColor, PropertyGroup.APPEARANCE);
        config.set(mArrowFillColor, PropertyGroup.APPEARANCE);
        config.set(mArrowStrokeColor, PropertyGroup.APPEARANCE);
        config.set(mArrowStrokeWidth, PropertyGroup.APPEARANCE);
    }

    /*
     * Два встроенных скина: night (тёмный) и racing (жёлто-красный).
     * Каждый skin переопределяет цвета через .skin(...).
     */
    @Override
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

    /*
     * Render: вычисляет угол стрелки = speed/scale × 360°, рисует слои
     * background → tail-arc → ticks → numeric scale → arrow → text.
     */
    @Override
    public void render(IndicatorContext indicatorContext) {
        SpeedometerContext ctx = (SpeedometerContext) indicatorContext;
        Graphics2D g = ctx.graphics;

        /* Спидометр квадратный — берём min(width,height) и центрируем в слое. */
        int size = Math.min(ctx.width, ctx.height);
        int x = (ctx.width - size) / 2;
        int y = (ctx.height - size) / 2;

        /* 1. Фон спидометра. */
        ctx.bgSvg.render(g, x, y, size, size);

        /*
         * 2. Скорость: UTC → raw-time с preview-clamp, atom.speed (мм/час) → km/h.
         * Если атома нет — speed = 0, спидометр всё равно рисуется (стрелка на нуле).
         */
        double speedKmh = 0;
        long rawTime = mDistance.convertToRawTime(ctx.player.time);
        if (ctx.player.isPreview) {
            rawTime = mDistance.clampToSensorRange(rawTime);
        }
        DistanceSensorAtom atom = mDistance.queryAtom(rawTime);
        if (atom != null) {
            speedKmh = atom.speed / 1000.0;
        }
        /* Угол стрелки: 0..scale → 0..360°. Выше scale — зажим до 360 (стрелка на максимуме). */
        int scale = Math.max(1, ctx.speedScale.value);
        double angleDeg = Math.min(speedKmh, scale) * 360.0 / scale;

        /* 3. Сектор-хвост стрелки (полупрозрачная заливка от 12 часов до текущего угла). */
        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        drawArrowTailArc(g, x, y, size, angleDeg, withAlpha(ctx.arrowFill.value, 112));

        /* 4. Делители + числовая шкала (выбранный SVG для текущего scale). */
        ctx.delimiterSvg.render(g, x, y, size, size);
        ctx.scaleSvg.render(g, x, y, size, size);

        /* 5. Стрелка с rotation = angleDeg. */
        ctx.arrowSvg.render(g, x, y, size, size, angleDeg);

        /* 6. Числовое значение скорости в центре, по template. */
        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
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

    /*
     * Сектор-хвост: дуга от 12 часов (90°) по часовой стрелке.
     * Толщина и радиус пропорциональны размеру слоя (база 200, как в SVG-ассетах).
     */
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

    /* Утилита: копия Color с новой прозрачностью (0..255). */
    private static Color withAlpha(Color c, int alpha) {
        return new Color(c.getRed(), c.getGreen(), c.getBlue(), Math.max(0, Math.min(255, alpha)));
    }

    /*
     * Шаблон числовой подписи: только переменная "curr".
     * Default = "%.0f" (целое), скин float = "%.1f" (с одним знаком).
     */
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

        public IndicatorSkinTransfer skinFloat() {
            return skin(localized(KEY_PROPERTY_TEMPLATE + ".float"),
                    new Var[] { new Var("curr", "%.1f", localized(KEY_PROPERTY_VAR_CURR)) });
        }
    }

    /* Контекст с снимками всех свойств + готовыми SVG-context для рендера. */
    public class SpeedometerContext extends IndicatorContext {

        public final SpeedScale speedScale;
        public final FontColorProperty.FontColorContext text;
        public final ColorProperty.ColorContext arrowFill;
        public final TextTemplateProperty.TextTemplateContext template;

        public final SvgProperty.SvgContext bgSvg;
        public final SvgProperty.SvgContext delimiterSvg;
        public final SvgProperty.SvgContext scaleSvg;
        public final SvgProperty.SvgContext arrowSvg;

        public SpeedometerContext(Player player, Canvas canvas) {
            super(player, canvas);
            speedScale = mSpeedScale.get();
            text = mText.createContext();
            arrowFill = mArrowFillColor.createContext();
            template = getTemplate().createContext();

            bgSvg = mBgSvg.createContext();
            delimiterSvg = mDelimiterSvg.createContext();
            /* Числовая шкала зависит от выбранного диапазона — берём подходящий SVG. */
            scaleSvg = scaleSvgFor(speedScale).createContext();
            arrowSvg = mArrowSvg.createContext();
        }

        private SvgProperty scaleSvgFor(SpeedScale scale) {
            return mScaleSvgs[scale.ordinal()];
        }
    }

    @Override
    public IndicatorContext createContext(IndicatorContext.Player player, IndicatorContext.Canvas canvas) {
        return new SpeedometerContext(player, canvas);
    }
}
```

## Назначение

`SpeedometerIndicator` — классический круговой спидометр со стрелкой и числовым значением в центре. Скорость берётся из distance-сенсора (поле `speed`, переводится из мм/час в км/ч). Шкала выбирается из четырёх готовых: 40 / 80 / 160 / 320 km/h. Графика собирается из SVG-частей с настраиваемыми цветами; есть два встроенных скина — `night` (тёмный) и `racing` (жёлто-красный гоночный).

Это эталон «SVG-driven» индикатора Velitask: бо́льшая часть визуала — внешние SVG-ассеты с динамическими bind-привязками, а Java-код отвечает за порядок отрисовки, расчёт угла стрелки и наложение текста.

## Как работает

**Данные.** Через [`DistanceSensorProperty`][javadoc-DistanceSensorProperty] берётся [`DistanceSensorAtom`][javadoc-DistanceSensorAtom] на текущий момент (UTC → raw-time через `convertToRawTime`, в preview-режиме редактора дополнительно `clampToSensorRange` прижимает время к диапазону сенсора). Поле `atom.speed` хранится в «мм/час» — делим на `1000.0` чтобы получить km/h. Угол стрелки = `min(speed, scale) / scale × 360°`; выше шкалы стрелка зафиксирована на максимуме.

**Настройки.** Девять свойств: источник скорости, выбор шкалы (anonymous [`EnumArrayProperty`][javadoc-EnumArrayProperty] с четырьмя дефолтными значениями), [`FontColorProperty`][javadoc-FontColorProperty] для числа в центре, четыре [`ColorProperty`][javadoc-ColorProperty] (фон, шкала, заливка стрелки, обводка стрелки), [`DoubleProperty`][javadoc-DoubleProperty] толщины обводки, [`TextTemplateProperty`][javadoc-TextTemplateProperty] для числовой подписи. Формат сохранения этих настроек описан в [SpeedometerIndicator JSON](RU-SpeedometerIndicator-JSON). Графика — пять [`SvgProperty`][javadoc-SvgProperty] (`background`, `delimiter`, четыре варианта `scale`, `arrow`); цвета биндятся через `.bind(selector, attr, property)` — runtime подставляет текущее значение property в атрибут SVG-узла при рендере.

**Рисование.** Слои строго в порядке: background → tail-arc → delimiter → scale numbers → arrow → text. Tail-arc — `Arc2D.Float` от 12 часов на угол `angleDeg`, толщина пропорциональна размеру слоя. Стрелка `arrow.svg` рендерится с rotation = `angleDeg`. Числовое значение центрируется через `FontMetrics`.

## Особенности и ограничения

- **Скорость > выбранной шкалы** — стрелка стоит на максимуме (360°), число в центре остаётся реальным. Это намеренно: пользователь видит «зашкалило, реальное значение N».
- **Без атома (`null`)** спидометр всё равно рисует пустой циферблат (стрелка на нуле, число «0»). Не пропускает рендер, в отличие от текстовых индикаторов.
- **`atom.speed` в формате «мм/час»** — нужен `/ 1000.0` для km/h. Это специфика sensor-формата, не SDK.
- **`mArrowStrokeWidth`** влияет на толщину обводки стрелки в SVG, но **не на толщину дуги-хвоста** (она вычисляется из размера слоя).
- **`mScaleSvgs[]` не реактивный** — добавление новой шкалы требует и нового SVG, и нового элемента enum, и нового элемента в массиве.
- **Скин `racing` использует яркий жёлтый текст** на тёмном фоне — может быть менее читаемо чем `night`. Если нужна читаемость → `night`.

[javadoc-DistanceSensorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/DistanceSensorProperty.html
[javadoc-DistanceSensorAtom]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/data/DistanceSensorAtom.html
[javadoc-EnumArrayProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/EnumArrayProperty.html
[javadoc-FontColorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/FontColorProperty.html
[javadoc-ColorProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/ColorProperty.html
[javadoc-DoubleProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/DoubleProperty.html
[javadoc-TextTemplateProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/TextTemplateProperty.html
[javadoc-SvgProperty]: https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/1.0.70-beta/javadoc/com/velitask/sdk/properties/SvgProperty.html

