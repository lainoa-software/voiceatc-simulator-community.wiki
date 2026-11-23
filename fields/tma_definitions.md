# `tma_definitions.json` Field Reference

<!-- modding-schema-fields:start:tma_definitions -->
<!-- Generated from config/modding_schemas/tma_definitions.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema` | integer (3..3) | Yes | tma | Modding file format version (must be 3). |
| `units` | list of object | Yes | tma | ATC units (centres, sub-centres, approach facilities, or towers) defined at this level. |
| `units[].id` | string | Yes | tma | Unique unit identifier in ICAO_PART_TYPE format (e.g. LECM_CTR, LECM_R1_CTR, LEMD_APP). |
| `units[].call_sign` | string | No (units[].part_of is omitted (forbidden when part_of is set)) | tma | Spoken radio call sign for this unit; sub-centres inherit from their parent centre. |
| `units[].part_of` | string | No | tma | Parent centre unit ID when this unit is a sub-centre (e.g. LECM_CTR). |
| `units[].title` | string | No | tma | Optional display title for a unit or sub-centre shown in selection menus (e.g. Ruta 1). |
| `units[].services` | list of enum (`tower`, `approach_radar`, `approach_conventional`, `center`) | No (units[].part_of is omitted) | tma | ATC services provided by this facility (tower, approach_radar, approach_conventional, center). |
| `units[].airport` | string | No (units[].services includes tower) | tma | ICAO code of the airport controlled by a tower unit. |
| `units[].unassigned_frequencies` | list of string | No | tma | Frequencies with no position yet (migration holding list). |
| `positions` | list of object | Yes | tma | Named controller seats staffed by the units in this file, each with its single primary VHF frequency. |
| `positions[].call_sign` | string | Yes | tma | Controller seat call sign used in layouts, hand-offs, and map_display overrides (e.g. LEMD_ALN_APP). |
| `positions[].unit` | string | Yes | tma | Parent unit ID from units[] staffing this position. |
| `positions[].frequency` | string | Yes | tma | VHF airband frequency (118.000-136.990 MHz) for this controller position. |
| `zones` | list of object | No | tma | Control zones (CTR) and aerodrome traffic zones (ATZ) defined in this area. |
| `zones[].sector` | string | Yes | tma | Sector ID from sector_definitions.json giving the zone polygon. |
| `zones[].kind` | enum (`CTR`, `ATZ`) | Yes | tma | Airspace zone classification (CTR or ATZ). |
| `zones[].airport` | string | Yes | tma | ICAO code of the airport surrounded by this zone. |
<!-- modding-schema-fields:end:tma_definitions -->
