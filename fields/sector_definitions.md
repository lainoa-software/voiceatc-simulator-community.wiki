# `sector_definitions.json` Field Reference

<!-- modding-schema-fields:start:sector_definitions -->
<!-- Generated from config/modding_schemas/sector_definitions.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema` | integer (3..3) | Yes | tma_or_fir_acc | Modding file format version (must be 3). |
| `airac_min` | integer (1..) | No | tma_or_fir_acc | Minimum AIRAC cycle (YYCC) for which this file was authored. |
| `sectors` | map of object | Yes | tma_or_fir_acc | Catalogue of sector IDs owning display name (<=5 chars), long menu title, and optional made_of union. |
| `sectors.<SECTOR_ID>.name` | string | Yes | tma_or_fir_acc | Short sector designator shown on datablocks and neighbour lists (at most 5 characters). |
| `sectors.<SECTOR_ID>.title` | string | Yes | tma_or_fir_acc | Human-readable long sector title shown in New Session menus. |
| `sectors.<SECTOR_ID>.made_of` | list of string | No | tma_or_fir_acc | Child sector IDs composed into this union sector (mutually exclusive with volume polygons tagging this ID). |
| `volumes` | list of object | Yes | tma_or_fir_acc | 3D airspace polygon volumes belonging to elemental sectors in this bundle. |
| `volumes[].sector_ids` | list of string | Yes | tma_or_fir_acc | Elemental sector IDs that share this 3D airspace volume. |
| `volumes[].lower_limit` | number (0..66000) | No | tma_or_fir_acc | Lower vertical boundary of the airspace volume in feet MSL (0 when omitted). |
| `volumes[].higher_limit` | number (0..66000) | No | tma_or_fir_acc | Upper vertical boundary of the airspace volume in feet MSL. |
| `volumes[].polygon` | list of point | Yes | tma_or_fir_acc | Closed perimeter of [lat, lon] coordinate pairs in decimal degrees. |
| `volumes[].is_delegation` | boolean | No | tma_or_fir_acc | True when this volume represents delegated airspace excluded from primary selection. |
<!-- modding-schema-fields:end:sector_definitions -->
