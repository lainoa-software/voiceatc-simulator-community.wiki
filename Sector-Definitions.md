# Define sector volumes

Create `sector_definitions.json` to define each controller sector's display name (`sectors`) and horizontal/vertical 3D polygon volumes (`volumes`).
Use an authoritative AIP or sector source.

## Prerequisites

- Obtain sector polygons and vertical limits.
- Convert coordinates to decimal latitude and longitude.
- Choose stable sector IDs referenced by [[TMA Layout]] (`tma_layout.json`) and [[TMA Definitions]] (`tma_definitions.json`), or by [[ACC Layout]] / [[ACC Definitions]].

## Where the files go

Put `sector_definitions.json` in the repository **terminal folder** (beside `tma_definitions.json` and `tma_layout.json`) or **FIR/ARTCC folder** (beside `acc_definitions.json` and `acc_layout.json`).
Example: `E/EG/EGTT/LONDON_TMA/sector_definitions.json`.
Copy the bundle to `community\sector_data\<scope>\` for testing, with the global override active. See [[Test Locally#repository-layout-datasets-and-sectors]].

## Example

```json
{
  "sectors": {
    "RPVR_APP": {
      "name": "RPVR",
      "title": "Roxas Approach"
    }
  },
  "volumes": [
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

1. Set the optional `airac_min` if needed.
2. Add an entry under `sectors` for every sector ID: short `name` (at most 5 characters shown on datablocks), optional long `title` for New Session menus, or `made_of` to compose union sectors out of elemental child sector IDs.
3. Add one volume row under `volumes` for each distinct 3D polygon boundary (`sector_ids`, `lower_limit`, `higher_limit`, closed `polygon`). `lower_limit` and `higher_limit` are feet above sea level. A volume may also give `volumes[].lower_limit_agl` and `volumes[].higher_limit_agl`, the same limits in feet above the field; only the sector map reads them, and it prints that limit as `AGL 1000ft`. Union sectors using `made_of` must not duplicate elemental `volumes[]`.
4. Trace each polygon in order without crossing or revisiting a point, repeating the first point at the end.

## Validate

From the community clone root:

```powershell
python tools/sector_data_manifest.py --validate-only
```

- Confirm every lower limit is below its upper limit.
- Confirm every polygon closes and has no self-intersections (`python tools/validate_all.py` checks geometry).

## Schema

<!-- modding-schema-fields:start:sector_definitions -->
<!-- Generated from config/modding_schemas/sector_definitions.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema` | integer (3..3) | No | tma_or_fir_acc | Leave it out. The game reads the file by its content and ignores this key; the community repo adds it for older builds. |
| `airac_min` | integer (1..) | No | tma_or_fir_acc | Minimum AIRAC cycle (YYCC) for which this file was authored. |
| `sectors` | map of object | Yes | tma_or_fir_acc | Catalogue of sector IDs owning display name (<=5 chars), long menu title, and optional made_of union. |
| `sectors.<SECTOR_ID>.name` | string | Yes | tma_or_fir_acc | Short sector designator shown on datablocks and neighbour lists (at most 5 characters). |
| `sectors.<SECTOR_ID>.title` | string | Yes | tma_or_fir_acc | Human-readable long sector title shown in New Session menus. |
| `sectors.<SECTOR_ID>.made_of` | list of string | No | tma_or_fir_acc | Child sector IDs composed into this union sector (mutually exclusive with volume polygons tagging this ID). |
| `volumes` | list of object | Yes | tma_or_fir_acc | 3D airspace polygon volumes belonging to elemental sectors in this bundle. A flight's position-named agreement is found by the volume it is handed over in. When the centre's folder is the bundle's own folder, this one file is read once, not as both the bundle's and the centre's payload. |
| `volumes[].sector_ids` | list of string | Yes | tma_or_fir_acc | Elemental sector IDs that share this 3D airspace volume. |
| `volumes[].lower_limit` | number (0..66000) | No | tma_or_fir_acc | Lower vertical boundary of the airspace volume in feet MSL (0 when omitted). |
| `volumes[].higher_limit` | number (0..66000) | No | tma_or_fir_acc | Upper vertical boundary of the airspace volume in feet MSL. |
| `volumes[].lower_limit_agl` | number (0..66000) | No | tma_or_fir_acc | Lower boundary in feet above the field, for the sector map's label only: it prints AGL when the file states it, 0 or omitted meaning the surface. lower_limit stays the feet-MSL number flight logic reads. |
| `volumes[].higher_limit_agl` | number (0..66000) | No | tma_or_fir_acc | Upper boundary in feet above the field, for the sector map's label only: it prints AGL when the file states it, 0 or omitted meaning the surface. higher_limit stays the feet-MSL number flight logic reads. |
| `volumes[].polygon` | list of point | Yes | tma_or_fir_acc | Closed perimeter of [lat, lon] coordinate pairs in decimal degrees. |
| `volumes[].is_delegation` | boolean | No | tma_or_fir_acc | True when this volume represents delegated airspace excluded from primary selection. |
<!-- modding-schema-fields:end:sector_definitions -->

Return to [[Home]] or continue with [[TMA Definitions]].
