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

Helsinki's dataset, in full. It draws nothing itself and appears only under the two runway configurations it names:

[Source example](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/E/EF/EFIN/EFIN_S/HELSINKI_TMA/misc_drawings.json)

```json
{
  "airports": ["EFHK"],
  "runway_config": ["22 PARA", "04 PARA"],
  "line_sections": [],
  "filled_polygons": [],
  "labels": []
}
```

Stockholm's `E/ES/ESAA/ESOS_Y/ESOS_APP/misc_drawings.json` is a fuller dataset with 20 configurations, one long
line and a label.

## Steps

1. List all affected airports in `airports`. A file with a scalar `airport` is refused.
2. Limit the whole dataset with `runway_config`, a list of configuration ids.
3. Build long lines from several short, ordered point sequences.
4. Add filled polygons sparingly.
5. Place labels at explicit coordinates.
6. Add `runway_configs` to one line, polygon or label only when that one object belongs to some flows.
7. Use named colors when the drawing should follow the player's color scheme.

## Test locally

Follow [[Test Locally]] for installation and cleanup. Inspect lines, filled areas and labels in every referenced runway flow and in MANUAL. Check that filters show and hide the intended objects.

## Validate

From the community clone root:

```powershell
python tools/misc_drawings_manifest.py --validate-only
```

- Parse the file as JSON.
- Give every line at least two points and every polygon at least three.
- Keep `runway_config` and each `runway_configs` value a list of non-empty strings; an empty list is valid but hides the object everywhere.
- Check coordinate order and signs.
- Select each referenced runway configuration in game.
- Confirm lines, fills, and labels appear only in the intended flow.

Validation checks the shape of configuration IDs, not whether every referenced
ID exists in that airport's runway-configuration file.

## Schema

<!-- modding-schema-fields:start:misc_drawings -->
<!-- Generated from config/modding_schemas/misc_drawings.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `airports` | list of string | Yes | tma_or_airport | ICAO airport codes where these supplementary radar drawings apply. |
| `runway_config` | list of string | No | tma_or_airport | Runway configuration preset IDs that select a single-dataset misc drawings file. |
| `drawings` | list of object | No | tma_or_airport | Optional list of per-dataset drawing blocks when multiple datasets share one file. |
| `drawings[].runway_config` | list of string | No | tma_or_airport | Runway configuration preset IDs that select this drawing dataset. |
| `drawings[].line_sections` | list of object | No | tma_or_airport | Polyline strokes inside a dataset block. |
| `drawings[].filled_polygons` | list of object | No | tma_or_airport | Filled polygons inside a dataset block. |
| `drawings[].labels` | list of object | No | tma_or_airport | Map text labels inside a dataset block. |
| `line_sections` | list of object | No | tma_or_airport | Polyline strokes drawn on the radar MISC layer. |
| `line_sections[].points` | list of point | Yes | tma_or_airport | Ordered [lat, lon] coordinate pairs forming the polyline. |
| `line_sections[].color` | string | No | tma_or_airport | Color role key or #RRGGBB hex string for this polyline. |
| `line_sections[].dash_length` | number (0..) | No | tma_or_airport | Dash segment length in world units (0 or gap_length 0 draws solid). |
| `line_sections[].gap_length` | number (0..) | No | tma_or_airport | Gap length between dashes in world units. |
| `line_sections[].runway_configs` | list of string | No | tma_or_airport | Runway configuration preset IDs for which this polyline is visible. |
| `filled_polygons` | list of object | No | tma_or_airport | Filled overlay regions drawn on the radar MISC layer. |
| `filled_polygons[].points` | list of point | Yes | tma_or_airport | Ordered [lat, lon] vertex coordinates outlining the filled polygon. |
| `filled_polygons[].color` | string | No | tma_or_airport | Color role key or #RRGGBB(AA) hex fill color. |
| `filled_polygons[].runway_configs` | list of string | No | tma_or_airport | Runway configuration preset IDs for which this polygon is visible. |
| `labels` | list of object | No | tma_or_airport | Static text annotations drawn on the radar MISC layer. |
| `labels[].text` | string | Yes | tma_or_airport | Text string displayed at the label position. |
| `labels[].point` | point | Yes | tma_or_airport | [lat, lon] coordinate pair centering the label. |
| `labels[].color` | string | No | tma_or_airport | Color role key or #RRGGBB hex string for the label text. |
| `labels[].runway_configs` | list of string | No | tma_or_airport | Runway configuration preset IDs for which this label is visible. |
<!-- modding-schema-fields:end:misc_drawings -->

### Configuration filters

`runway_config` is a list at the top of the file and limits the whole dataset. A scalar is refused.

Add `runway_configs` to any object in `line_sections`, `filled_polygons`, or `labels`.
Omit it to show that object in every flow. A present value must be a list of
non-empty configuration-ID strings; `[]` intentionally shows the object
nowhere. Matching trims whitespace, ignores letter case, and requires the exact
active ID. In a MANUAL session, or when no configuration is active, only
objects without `runway_configs` appear.

When an object also has `runway_configs`, both the dataset's list and the
object's list must match.

> [!WARNING]
> A game build that reads the older per-object key ignores `runway_configs` and
> shows those objects in every flow. Use the filter only when that compatibility
> trade-off is acceptable.

## Common mistakes

- Writing `line_selections` instead of `line_sections`.
- Supplying one label object instead of a `labels` array.
- Referring to a runway configuration name instead of its ID.
- Writing `"runway_configs": "NORTH"` instead of `"runway_configs": ["NORTH"]`.
- Writing the dataset's `runway_config` as one string instead of a list.
- Expecting restricted objects to appear in MANUAL sessions.
- Drawing dense shapes that hide aircraft labels or procedures.

Return to [[Home]] or [[Test Locally]].
