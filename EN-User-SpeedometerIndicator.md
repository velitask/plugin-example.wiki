# Speedometer

[Back to list](EN-User) | [JSON template](EN-User-JSON-SpeedometerIndicator) | [Русский](RU-User-SpeedometerIndicator)

## What it does

Shows speed as a round dial with a needle and a number in the center. Behind the needle there is a colored arc from zero to the current value. In the indicator list it is called "Speedometer (example)".

## When to use it

- You need a large, clear speed indicator for a video with a track.
- You want a "gauge" look for speed, not just a number.
- You want to switch styles quickly: there are ready skins "Night" and "Racing".

## Settings

The "Scale" setting, the colors and "Needle stroke width" are in the "Appearance" group; the rest are in the "General" group.

| Setting | What it does |
|---|---|
| Distance | Selects the distance sensor the speed is taken from. |
| Scale | Scale maximum: 40, 80, 160 or 320 km/h. 160 by default. |
| Font | Font name, style (plain, bold, italic), size and color of the number in the center. By default size 48, white. |
| Text Template | Format of the number in the center. |
| Background color | Color of the circle under the scale together with its transparency. A semi-transparent light gray by default. |
| Scale color | Color of the scale ticks and numbers. |
| Needle color | Needle fill; the same color (semi-transparent) paints the arc behind the needle. |
| Needle stroke | Color of the needle stroke and the center dot. |
| Needle stroke width | Needle stroke width. 2.5 by default. |

## Text template variables

The number in the center is always shown in kilometers per hour: this indicator has no unit selection.

| Variable | Default format | What it shows |
|---|---|---|
| `{curr}` | `%.0f` | Current speed. |

The default template is `{curr}`. If you change the variable format to `%.1f`, the number is shown with one decimal place.

## Skins

| Skin | What it changes |
|---|---|
| Night | A dark muted look: gray number, scale and stroke, dark background, dark red needle. |
| Racing | A high-contrast look: yellow number, scale and stroke, dark background, bright red needle. |

Skins change the color of the number, background, scale, needle and stroke. They do not change the font, size, text template or stroke width.

## Tips

- If the speed is above the scale maximum, the needle stops at the end of the scale and the number shows the real value.
- If there is no speed data on a frame, the needle stays at zero and zero is shown in the center.
- Choose the scale for your type of movement: 40 for walking and running, 80 for cycling, 160 and 320 for vehicles.
- If the dial is hard to see on the video, increase the opacity in the "Background color" setting or choose the "Racing" skin.
