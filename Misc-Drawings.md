# Add radar background drawings

![Level: Advanced](https://img.shields.io/badge/level-advanced-amber)

Create `misc_drawings.json` to reproduce useful non-interactive lines, filled
areas, and labels from a controller display.

Use a real reference image or source file. Decorative drawings should support
orientation without obscuring traffic.

## Prerequisites

- Know the affected airport codes.
- Define any referenced [[Runway Configs]].
- Convert drawing points to decimal latitude and longitude.

## Schema

| Key | Type | Purpose |
|---|---|---|
| `airports` | array | Affected airport ICAO codes |
| `runway_config` | string or array | Optional configuration IDs that display the whole dataset |
| `configs` | array | Optional configuration IDs that display one line, polygon, or label |
| `line_sections` | array | Polylines with at least two points |
| `filled_polygons` | array | Filled shapes with at least three points |
| `labels` | array | Text labels with positions |
| `color` | string | Hex color or a supported named color such as `STAR` |
| `dash_length`, `gap_length` | number | Optional dashed-line pattern |
| `points` | array | `[latitude, longitude]` coordinates |

### Configuration filters

Add `configs` to any object in `line_sections`, `filled_polygons`, or `labels`.
Omit it to show that object in every flow. A present value must be an array of
non-empty configuration-ID strings; `[]` intentionally shows the object
nowhere. Matching trims whitespace, ignores letter case, and requires the exact
active ID. In a MANUAL session, or when no configuration is active, only
objects without `configs` appear.

`runway_config` still limits the whole dataset. When an object also has
`configs`, both restrictions must match.

## Example

```json
{
  "airports": ["LEMD"],
  "runway_config": ["NORTH", "SOUTH"],
  "line_sections": [
    {
      "color": "STAR",
      "configs": ["NORTH"],
      "points": [
        [40.11138888888889, -3.538611111111111],
        [40.1175, -3.5458333333333334],
        [40.12416666666667, -3.551944444444444],
        [40.13111111111111, -3.557222222222222],
        [40.13861111111111, -3.5616666666666665],
        [40.146388888888886, -3.565],
        [40.154444444444444, -3.5675],
        [40.1625, -3.5688888888888886],
        [40.170833333333334, -3.5691666666666664],
        [40.178888888888885, -3.5686111111111107],
        [40.18694444444444, -3.5666666666666664],
        [40.19499999999999, -3.5638888888888887]
      ]
    },
    {
      "color": "#244985",
      "configs": ["SOUTH"],
      "dash_length": 1.0,
      "gap_length": 0.3,
      "points": [
        [40.27722222222222, -3.333055555555555],
        [40.2825, -3.3255555555555554],
        [40.28861111111111, -3.3191666666666664],
        [40.29555555555555, -3.3141666666666665],
        [40.30277777777778, -3.3105555555555553],
        [40.31055555555555, -3.308333333333333],
        [40.318333333333335, -3.3080555555555553],
        [40.32611111111112, -3.3091666666666666],
        [40.33388888888889, -3.3119444444444444],
        [40.340833333333336, -3.316111111111111],
        [40.347500000000004, -3.3216666666666663]
      ]
    }
  ],
  "filled_polygons": [
    {
      "color": "#1E1E1E",
      "configs": ["NORTH"],
      "points": [
        [25.916666666667, 55.634722222222],
        [25.466666666667, 55.75],
        [25.383333333333, 56.166666666667],
        [24.783888888889, 55.098888888889],
        [24.883888888889, 54.899444444444],
        [25.916666666667, 55.634722222222]
      ]
    }
  ],
  "labels": [
    {
      "text": "Max 2500 feet",
      "color": "#244985",
      "configs": ["NORTH", "SOUTH"],
      "point": [40.146388888888886, -3.565]
    }
  ]
}

```

## Steps

1. Add all affected airports.
2. Limit the whole dataset with `runway_config`, or individual objects with `configs`.
3. Build long lines from several short, ordered point sequences.
4. Add filled polygons sparingly.
5. Place labels at explicit coordinates.
6. Use named colors when the drawing should follow the player's color scheme.

## Validate

- Parse the file as JSON.
- Give every line at least two points and every polygon at least three.
- Keep each `configs` value as an array of non-empty strings; an empty array is valid but hides the object everywhere.
- Check coordinate order and signs.
- Select each referenced runway configuration in game.
- Confirm lines, fills, and labels appear only in the intended flow.

Validation checks the shape of configuration IDs, not whether every referenced
ID exists in that airport's runway-configuration file.

> [!WARNING]
> Older game versions ignore per-object `configs` and show those objects in
> every flow. Use the filter only when that compatibility trade-off is acceptable.

## Common mistakes

- Writing `line_selections` instead of `line_sections`.
- Supplying one label object instead of a `labels` array.
- Referring to a runway configuration name instead of its ID.
- Writing `"configs": "NORTH"` instead of `"configs": ["NORTH"]`.
- Expecting restricted objects to appear in MANUAL sessions.
- Drawing dense shapes that hide aircraft labels or procedures.

Next: [[Colours]] and [[Styles]].
