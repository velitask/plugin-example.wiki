# Speedometer

[Back to list](README) | [JSON template](../en_user_json/SpeedometerIndicator)

## What it does

The speedometer shows speed from the selected data source. Speed is displayed as a needle on a circular scale and as a number in the center.

## When to use it

- You need a large visual speed indicator.
- You need to quickly see current speed in a recording or preview.
- You want speed to look like a dashboard gauge.

## Settings

| Setting | What it does |
|---|---|
| Speed source | Selects the data source used for speed. |
| Scale | Selects the maximum circular scale value: `40`, `80`, `160`, or `320` km/h. |
| Font | Changes the font, size, and style of the center number. |
| Text color | Changes the color of the center number. |
| Text template | Changes the format of the center number. For example, it can show an integer or one decimal place. |
| Background color | Changes the color of the circular background under the scale. |
| Scale color | Changes the color of scale ticks and numbers. |
| Needle color | Changes the main needle color. |
| Needle stroke | Changes the color of the needle outline and center point. |
| Stroke width | Changes the needle outline width. Default value: `2.5`. |

## Scale

| Value | Good for |
|---|---|
| `40` km/h | Slow movement, running, cycling, low speeds. |
| `80` km/h | City driving and medium speeds. |
| `160` km/h | A regular car speedometer scale. Used by default. |
| `320` km/h | High speeds and racing scenarios. |

If speed is higher than the selected scale, the needle stops at the scale maximum.

## Text Template

The center text uses the current speed variable:

| Variable | Meaning |
|---|---|
| `{curr}` | Current speed in km/h. |

Examples:

| Template | `{curr}` format | What is shown |
|---|---|---|
| `{curr}` | `%.0f` | Speed as an integer: `82`. |
| `{curr}` | `%.1f` | Speed with one decimal place: `82.4`. |
| `{curr} km/h` | `%.0f` | Speed with a label: `82 km/h`. |

## Built-In Styles

| Style | What it changes |
|---|---|
| `night` | Makes the speedometer dark and muted. |
| `racing` | Makes the speedometer high-contrast: yellow scale and bright red needle. |

## Tips

- For a regular car recording, start with the `160` scale.
- If the center number is too large or too small, change the font size.
- If the speedometer is hard to see over video, increase background opacity or choose more contrasting colors.
