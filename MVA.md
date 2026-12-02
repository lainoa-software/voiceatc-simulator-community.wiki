# Define minimum vectoring altitudes

Create `mva.json` in a terminal (or airport) folder to publish minimum radar vectoring altitude (MRVA) sectors and radar altitude labels.

## Where it goes

Put `mva.json` in the repository **terminal folder** (listing every covered ICAO in `airports`).
Example: `E/ED/EDGG/FRANKFURT_MAIN_TMA/mva.json`. See [[Content Hierarchy]].
For local testing, place a copy at `community\mva\local\<ICAO>.json`; see [[Test Locally]].

## The file

<!-- modding-schema-fields:start:mva -->
<!-- Generated from config/modding_schemas/mva.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema` | integer (3..3) | No | tma_or_airport | Leave it out. The game reads the file by its content and ignores this key; the community repo adds it for older builds. |
| `airports` | list of string | Yes | tma_or_airport | ICAO airport codes that share this MVA chart. |
| `mva_areas` | list of object | Yes | tma_or_airport | Minimum vectoring altitude sectors displayed on the MRVA layer. |
| `mva_areas[].area_id` | string | Yes | tma_or_airport | Unique identifier for the MVA polygon region. |
| `mva_areas[].minimum_altitude_ft` | integer (1..) | Yes | tma_or_airport | Minimum radar vectoring altitude in feet MSL inside this polygon. |
| `mva_areas[].polygon` | list of point | Yes | tma_or_airport | Ordered [lat, lon] coordinate pairs outlining the MVA sector. |
| `mva_areas[].labels` | list of object | No | tma_or_airport | Altitude text labels drawn inside this MVA area. |
| `mva_areas[].labels[].text` | string | Yes | tma_or_airport | Label text shown on the radar scope. |
| `mva_areas[].labels[].position` | point | Yes | tma_or_airport | [lat, lon] coordinate where the MVA label is centered. |
<!-- modding-schema-fields:end:mva -->

## Validate

From the community clone root:

```powershell
python tools/mva_manifest.py --validate-only
```

Return to [[Home]] or [[Test Locally]].
