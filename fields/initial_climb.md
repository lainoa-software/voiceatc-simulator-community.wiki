# `initial_climb.json` Field Reference

<!-- modding-schema-fields:start:initial_climb -->
<!-- Generated from config/modding_schemas/initial_climb.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema` | integer (3..3) | No | airport | Leave it out. The game reads the file by its content and ignores this key; the community repo adds it for older builds. |
| `airport` | string | Yes | airport | ICAO code of the airport these initial climb altitudes govern. |
| `airac_min` | integer (1..) | No | airport | Minimum AIRAC cycle (YYCC) for which this file was authored. |
| `initial_climb_ft` | integer (1..) | No | airport | Airport-wide default departure initial climb altitude in feet MSL. |
| `exceptions` | list of object | No | airport | Specific initial climb overrides resolved by most-specific-wins (sids, configs, runways). |
| `exceptions[].configs` | list of string | No | airport | Runway configuration preset IDs for which this exception applies. |
| `exceptions[].runways` | list of string | No | airport | Runway end designators for which this exception applies. |
| `exceptions[].sids` | list of string | No | airport | SID idents for which this exception applies. |
| `exceptions[].initial_climb_ft` | integer (1..) | Yes | airport | Cleared initial climb altitude in feet MSL for matching departures. |
<!-- modding-schema-fields:end:initial_climb -->
