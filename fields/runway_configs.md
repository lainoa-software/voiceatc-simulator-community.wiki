# `runway_configs.json` Field Reference

<!-- modding-schema-fields:start:runway_configs -->
<!-- Generated from config/modding_schemas/runway_configs.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema` | integer (3..3) | No | airport | Leave it out. The game reads the file by its content and ignores this key; the community repo adds it for older builds. |
| `airport` | string | Yes | airport | ICAO code of the airport these runway configurations belong to. |
| `runway_configs` | list of object | Yes | airport | Ordered list of named arrival/departure runway combinations for this airport. |
| `runway_configs[].id` | string | Yes | airport | Short unique preset ID referenced by procedure_use, initial_climb, misc_drawings, and tma_layout. |
| `runway_configs[].name` | string | No | airport | Human-readable display name shown in the New Session runway selector. |
| `runway_configs[].arr` | string | No | airport | Active arrival runway identifiers separated by spaces or slashes; an ident the navdata lacks resolves to the one runway one number step away with the same side letter. |
| `runway_configs[].dep` | string | No | airport | Active departure runway identifiers separated by spaces or slashes; resolved against navdata the same way as arr. |
<!-- modding-schema-fields:end:runway_configs -->
