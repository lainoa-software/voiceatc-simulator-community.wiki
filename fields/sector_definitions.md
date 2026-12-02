# `sector_definitions.json` Field Reference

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
