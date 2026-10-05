# Add radar background drawings

Create `misc_drawings.json` to reproduce useful non-interactive lines, filled
areas, and labels from a controller display.

Use a real reference image or source file. Decorative drawings should support
orientation without obscuring traffic.

## Prerequisites

- Know the affected airport codes.
- Define any referenced [[Runway Configs]].
- Convert drawing points to decimal latitude and longitude.

## Where the files go

Put `misc_drawings.json` in the repository **terminal folder**, not an airport folder.
Example: `E/ES/ESAA/ESOS_Y/ESOS_APP/misc_drawings.json`.
For a first test, copy it to `community\misc_drawings\local\<ICAO>.json`; see [[Test Locally#airport-drop-ins]].

## Example

A small selection of objects from one Stockholm dataset is shown. Use its complete source for testing, including its configuration filters.

[Source example](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/E/ES/ESAA/ESOS_Y/ESOS_APP/misc_drawings.json)

```json
{
  "airports": [
    "ESSA",
    "ESSB",
    "ESOW"
  ],
  "runway_config": [
    "1",
    "2",
    "3",
    "4",
    "5",
    "6",
    "7",
    "8",
    "9A",
    "9B",
    "9C",
    "10",
    "11",
    "12",
    "13",
    "14",
    "15A",
    "15B",
    "15C",
    "16"
  ],
  "line_sections": [
    {
      "color": "#868687",
      "points": [
        [58.7411, 17.4394],
        [58.9983, 16.9193]
      ]
    }
  ],
  "labels": [
    {
      "text": "RIKUM",
      "color": "#969696",
      "point": [59.973602777778, 19.445285]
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

## Test locally

Follow [[Test Locally]] for installation and cleanup. Inspect lines, filled areas and labels in every referenced runway flow and in MANUAL. Check that filters show and hide the intended objects.

## Validate

From the community clone root:

```powershell
python tools/misc_drawings_manifest.py --validate-only
```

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

A successful check reports validated content. If it fails, fix the named file/field; see [[Troubleshooting]].

## Submit

Follow [[Validate and Submit]]. Include the source evidence and what you checked in-game. Do not commit local test flags or generated manifests.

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

## Common mistakes

- Writing `line_selections` instead of `line_sections`.
- Supplying one label object instead of a `labels` array.
- Referring to a runway configuration name instead of its ID.
- Writing `"configs": "NORTH"` instead of `"configs": ["NORTH"]`.
- Expecting restricted objects to appear in MANUAL sessions.
- Drawing dense shapes that hide aircraft labels or procedures.

Return to [[Home]] or [[Test Locally]].
