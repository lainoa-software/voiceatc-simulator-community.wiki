# `mva.json` Field Reference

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
