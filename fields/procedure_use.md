# `procedure_use.json` Field Reference

<!-- modding-schema-fields:start:procedure_use -->
<!-- Generated from config/modding_schemas/procedure_use.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema` | integer (3..3) | No | airport | Leave it out. The game reads the file by its content and ignores this key; the community repo adds it for older builds. |
| `airport` | string | Yes | airport | ICAO code of the airport these procedure use rules govern. |
| `airac_min` | integer (1..) | No | airport | Minimum AIRAC cycle (YYCC) for which this file was authored. |
| `use` | list of object | Yes | airport | Ordered procedure eligibility and spawn rules resolved by most-specific-wins (named procedure > kind, configs, runways). |
| `use[].kind` | enum (`all`, `sids`, `stars`, `approaches`, `transitions`) | No | airport | Blanket procedure bucket scope when no specific procedure IDs are named (e.g. transitions default). |
| `use[].sids` | list of string | No | airport | SID idents matched by this rule. |
| `use[].stars` | list of string | No | airport | STAR idents or STAR.TRANSITION keys matched by this rule. |
| `use[].approaches` | list of string | No | airport | Instrument approach idents matched by this rule. |
| `use[].transitions` | list of string | No | airport | Approach feeder transition idents matched by this rule. |
| `use[].configs` | list of string | No | airport | Runway configuration preset IDs for which this rule applies. |
| `use[].runways` | list of string | No | airport | Runway end designators for which this rule applies. |
| `use[].spawn` | boolean | No | airport | Whether automatic traffic spawning is enabled (true) or disabled (false). |
| `use[].join_from` | list of string | No | airport | Filed entry fixes from which arrivals may join matched STARs. |
| `use[].aircraft` | object | No | airport | Aircraft type and wake-category allow/deny filters. |
| `use[].aircraft.only` | object | No | airport | Restricts matched procedures exclusively to matching types or wake categories. |
| `use[].aircraft.only.types` | list of string | No | airport | Allowed ICAO aircraft type codes. |
| `use[].aircraft.only.wake` | list of enum (`L`, `M`, `H`, `J`) | No | airport | Allowed ICAO wake turbulence categories (L, M, H, J). |
| `use[].aircraft.except` | object | No | airport | Excludes matching aircraft types or wake categories from matched procedures. |
| `use[].aircraft.except.types` | list of string | No | airport | Excluded ICAO aircraft type codes. |
| `use[].aircraft.except.wake` | list of enum (`L`, `M`, `H`, `J`) | No | airport | Excluded ICAO wake turbulence categories (L, M, H, J). |
<!-- modding-schema-fields:end:procedure_use -->
