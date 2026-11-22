# Define sector volumes

Create `sector_definitions.json` to define each controller sector's horizontal boundary and vertical limits.
Use an authoritative AIP or sector source.

## Prerequisites

- Obtain sector polygons and vertical limits.
- Convert coordinates to decimal latitude and longitude.
- Choose stable sector IDs for the [[TMA Structure]] layouts and zones.

## Where the files go

Put `sector_definitions.json` in the repository **terminal folder**, beside `tma_structure.json`.
Example: `E/EG/EGTT/LONDON_TMA/sector_definitions.json`.
Copy the bundle to `community\sector_data\<scope>\` for testing, with the global override active. See [[Test Locally#repository-layout-datasets-and-sectors]].

A bundle with no `tma_structure.json` offers no playable position: the definitions draw the air, and the
[[TMA Structure]] says who works it.

## Example

One sector of the Kalibo bundle, which the Roxas approach works:

[Source example](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/R/RP/RPHI/KALIBO_TMA/ROXAS_APP/sector_definitions.json)

```json
{
  "sector_definitions": [
    {
      "sector_ids": ["RPVR_APP"],
      "lower_limit": 0,
      "higher_limit": 20000,
      "polygon": [
        [12.369166667, 122.409722222],
        [11.4175, 123.144444444],
        [11.162222222, 122.350833333],
        [11.816388889, 121.7],
        [12.364722222, 121.6975],
        [12.369166667, 122.409722222]
      ]
    }
  ]
}
```

## Steps

1. Add one row for each distinct three-dimensional volume.
2. List in `sector_ids` every sector id that uses that volume. It is always a list, even with one entry, and a row
   with an empty list is refused.
3. Enter lower and upper limits in feet.
4. Trace each polygon in order without crossing or revisiting a point. Split a shape that would need to.
5. Repeat the first coordinate at the end.
6. Add `airport` at the top of the file only when every row belongs to one airport, and `is_delegation` on a volume
   that is not officially part of the playable area.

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

<!-- modding-schema-fields:start:sector_definitions -->
<!-- Generated from config/modding_schemas/sector_definitions.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `airport` | string | No | tma_or_fir_acc | Optional anchor ICAO airport code when definitions belong to a single airport. |
| `sector_definitions` | list of object | Yes | tma_or_fir_acc | Airspace sector polygon blocks owned by this TMA or FIR bundle. |
| `sector_definitions[].sector_ids` | list of string | Yes | tma_or_fir_acc | Sector IDs that use this 3D airspace volume (always a list of strings). |
| `sector_definitions[].lower_limit` | number (0..66000) | No | tma_or_fir_acc | Lower vertical boundary of the airspace volume in feet MSL (0 if omitted). |
| `sector_definitions[].higher_limit` | number (0..66000) | No | tma_or_fir_acc | Upper vertical boundary of the airspace volume in feet MSL. |
| `sector_definitions[].polygon` | list of point | Yes | tma_or_fir_acc | Closed perimeter of [lat, lon] degree coordinate pairs. |
| `sector_definitions[].is_delegation` | boolean | No | tma_or_fir_acc | True when this volume represents delegated airspace excluded from primary selection. |
<!-- modding-schema-fields:end:sector_definitions -->

- `sector_ids` may repeat across rows when a sector has different horizontal boundaries at different altitude
  bands, or when a piece of one sector is drawn as several plain polygons.
- `is_delegation` marks air that is not officially in the game: the map never draws it, and the session leaves it
  out. Do not use it to hide a normal sector.
- A sector id appears in [[TMA Structure]] as a position's `sector` or `zones`, or as an `on_duty` row's `sectors`.

Each polygon must be a simple ring. No point may appear twice, except that the last point may repeat the first,
and no two edges may cross or touch. An outline that crosses itself, or a cutout joined to the outline by a
doubled seam, is not allowed. Write it as several rows with the same sector ids and the same limits, each one a
plain polygon, so that together they cover the same air.

## Common mistakes

- Treating flight levels as feet without conversion.
- Swapping latitude and longitude.
- Leaving gaps or overlaps between adjacent altitude bands.
- Writing one sector id as a string instead of a one-item list.
- Renaming a sector without updating [[TMA Structure]].
- Drawing a cutout as a hole joined to the outline by a seam. Split the sector into plain polygons instead.
- Repeating a point twice in a row.

Return to [[Home]] or [[Test Locally]].
