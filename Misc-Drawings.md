# Add radar background drawings

Create `misc_drawings.json` to reproduce useful non-interactive lines, filled areas, and labels from a controller display.

## Prerequisites

- Know the affected airport codes.
- Define any referenced [[Runway Configs]].
- Convert drawing points to decimal latitude and longitude.

## Where the files go

Put `misc_drawings.json` in the repository **terminal folder** (or an airport folder).
Example: `E/ES/ESAA/ESOS_Y/ESOS_APP/misc_drawings.json`.
For a first test, copy it to `community\misc_drawings\local\<ICAO>.json`; see [[Test Locally#airport-drop-ins]].

## Example

```json
{
  "airports": ["EFHK"],
  "drawings": [
    {
      "runway_configs": ["22 PARA", "04 PARA"],
      "line_sections": [],
      "filled_polygons": [],
      "labels": []
    }
  ]
}
```

## Schema

<!-- modding-schema-fields:start:misc_drawings -->
<!-- Generated from config/modding_schemas/misc_drawings.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema` | integer (3..3) | No | tma_or_airport | Leave it out. The game reads the file by its content and ignores this key; the community repo adds it for older builds. |
| `airports` | list of string | Yes | tma_or_airport | ICAO airport codes where these supplementary radar drawings apply. |
| `drawings` | list of object | No | tma_or_airport | Optional list of per-dataset drawing blocks when multiple datasets share one file. |
| `drawings[].runway_configs` | list of string | No | tma_or_airport | Runway configuration preset IDs that select this drawing dataset. |
| `drawings[].line_sections` | list of object | No | tma_or_airport | Polyline strokes drawn on the radar MISC layer. |
| `drawings[].line_sections[].points` | list of point | Yes | tma_or_airport | Ordered [lat, lon] coordinate pairs forming the polyline. |
| `drawings[].line_sections[].color` | string | No | tma_or_airport | Color role key or #RRGGBB hex string for this polyline. |
| `drawings[].line_sections[].dash_length` | number (0..) | No | tma_or_airport | Dash segment length in world units (0 draws solid). |
| `drawings[].line_sections[].gap_length` | number (0..) | No | tma_or_airport | Gap length between dashes in world units. |
| `drawings[].line_sections[].runway_configs` | list of string | No | tma_or_airport | Runway configuration preset IDs for which this polyline is visible. |
| `drawings[].filled_polygons` | list of object | No | tma_or_airport | Filled overlay regions drawn on the radar MISC layer. |
| `drawings[].filled_polygons[].points` | list of point | Yes | tma_or_airport | Ordered [lat, lon] vertex coordinates outlining the filled polygon. |
| `drawings[].filled_polygons[].color` | string | No | tma_or_airport | Color role key or #RRGGBB(AA) hex fill color. |
| `drawings[].filled_polygons[].runway_configs` | list of string | No | tma_or_airport | Runway configuration preset IDs for which this polygon is visible. |
| `drawings[].labels` | list of object | No | tma_or_airport | Static text annotations drawn on the radar MISC layer. |
| `drawings[].labels[].text` | string | Yes | tma_or_airport | Text string displayed at the label position. |
| `drawings[].labels[].point` | point | Yes | tma_or_airport | [lat, lon] coordinate pair centering the label. |
| `drawings[].labels[].color` | string | No | tma_or_airport | Color role key or #RRGGBB hex string for the label text. |
| `drawings[].labels[].runway_configs` | list of string | No | tma_or_airport | Runway configuration preset IDs for which this label is visible. |
| `line_sections` | list of object | No | tma_or_airport | Polyline strokes drawn on the radar MISC layer. |
| `line_sections[].points` | list of point | Yes | tma_or_airport | Ordered [lat, lon] coordinate pairs forming the polyline. |
| `line_sections[].color` | string | No | tma_or_airport | Color role key or #RRGGBB hex string for this polyline. |
| `line_sections[].dash_length` | number (0..) | No | tma_or_airport | Dash segment length in world units (0 draws solid). |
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

## Validate

From the community clone root:

```powershell
python tools/misc_drawings_manifest.py --validate-only
```

Return to [[Home]] or [[Test Locally]].
