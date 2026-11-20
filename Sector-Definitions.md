# Define sector volumes

Create `sector_definitions.json` to define each controller sector's horizontal
boundary and vertical limits. Use an authoritative AIP or sector source.

## Prerequisites

- Obtain sector polygons and vertical limits.
- Convert coordinates to decimal latitude and longitude.
- Choose stable sector IDs for configuration and influence files.

## Where the files go

Put `sector_definitions.json` in the repository **terminal folder**, beside the other two sector files.
Example: `E/EG/EGTT/LONDON_TMA/sector_definitions.json`.
Copy the bundle to `community\sector_data\<scope>\` for testing, with the global override active. See [[Test Locally#repository-layout-datasets-and-sectors]].

## Example

This is one file from the London bundle. Copy all three sibling sector files together; the examples on the three sector pages come from the same bundle.

[Source example](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/E/EG/EGTT/LONDON_TMA/sector_definitions.json)

```json
{
  "sector_definitions": [
    {
      "sector_id": "EGLLINT27",
      "lower_limit": 0,
      "higher_limit": 8500,
      "polygon": [
        [51.4775, -0.46138888888889],
        [51.726111111111, -0.54972222222222],
        [51.655833333333, -0.32583333333333],
        [51.646111111111, 0.15166666666667],
        [51.505277777778, 0.055277777777778],
        [51.472315277778, 0.051030833333333],
        [51.330875, 0.034811111111111],
        [51.305, -0.44722222222222],
        [51.4775, -0.46138888888889]
      ]
    }
  ]
}
```

## Steps

1. Add one row for each distinct three-dimensional volume.
2. Reuse `sector_id` only when the rows are parts of the same operational sector.
3. Enter lower and upper limits in feet.
4. Trace each polygon in order without crossing or revisiting a point. Split a shape that would need to.
5. Repeat the first coordinate at the end.

## Test locally

Follow [[Test Locally]] for installation and cleanup. Select a supported runway flow and sector split. Compare displayed boundaries and vertical limits with the source; check adjoining volumes and departure coverage.

## Validate

From the community clone root:

```powershell
python tools/sector_data_manifest.py --validate-only
```

- Parse the file as JSON.
- Confirm every lower limit is below its upper limit.
- Confirm every polygon closes and has at least three distinct points.
- Confirm no polygon crosses itself, touches itself or repeats a point. `python tools/validate_all.py` refuses
  any that does and names the sector and the points.
- Check coordinate order, signs, and shared boundaries.
- Load the sector in game and inspect its horizontal and vertical coverage.

A successful check reports validated content. If it fails, fix the named file/field; see [[Troubleshooting]].

## Submit

Follow [[Validate and Submit]]. Include the source evidence and what you checked in-game. Do not commit local test flags or generated manifests.

## Schema

| Key | Type | Purpose |
|---|---|---|
| `sector_definitions` | array | Sector-volume definitions |
| `sector_id` | string | ID referenced by other sector files |
| `lower_limit` | number | Lower limit in feet |
| `higher_limit` | number | Upper limit in feet |
| `polygon` | array | `[latitude, longitude]` boundary points |

A sector ID may appear in several rows when the sector has different horizontal
boundaries at different altitude bands.

Each polygon must be a simple ring. No point may appear twice, except that the last point may repeat the first,
and no two edges may cross or touch. An outline that crosses itself, or a cutout joined to the outline by a
doubled seam, is not allowed. Write it as several rows with the same `sector_id` and the same limits, each one a
plain polygon, so that together they cover the same air.

## Common mistakes

- Treating flight levels as feet without conversion.
- Swapping latitude and longitude.
- Leaving gaps or overlaps between adjacent altitude bands.
- Renaming a sector without updating configurations and influence.
- Drawing a cutout as a hole joined to the outline by a seam. Split the sector into plain polygons instead.
- Repeating a point twice in a row.

Return to [[Home]] or [[Test Locally]].
