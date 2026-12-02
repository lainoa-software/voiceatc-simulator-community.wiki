# `acc_definitions.json` Field Reference

<!-- modding-schema-fields:start:acc_definitions -->
<!-- Generated from config/modding_schemas/acc_definitions.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema` | integer (3..3) | No | fir_acc | Leave it out. The game reads the file by its content and ignores this key; the community repo adds it for older builds. |
| `units` | list of object | Yes | fir_acc | ATC units (centres, sub-centres, approach facilities, or towers) defined at this level. |
| `units[].id` | string | Yes | fir_acc | Unique unit identifier: capital letters or digits in words split by one space, hyphen or underscore (e.g. ESOS_TMA, LECM_CTR, LECM_R1_CTR, LEMD_APP). |
| `units[].call_sign` | string | No (units[].part_of is omitted (forbidden when part_of is set)) | fir_acc | Spoken radio call sign for this unit; sub-centres inherit from their parent centre. |
| `units[].part_of` | string | No | fir_acc | Parent centre unit ID when this unit is a sub-centre (e.g. LECM_CTR). |
| `units[].title` | string | No | fir_acc | Optional display title for a unit or sub-centre shown in selection menus (e.g. Ruta 1). |
| `units[].services` | list of enum (`center`) | No (units[].part_of is omitted) | fir_acc | ATC services provided by this facility (tower, approach_radar, approach_conventional, center). |
| `units[].airport` | string | No (units[].services includes tower) | fir_acc | ICAO code of the airport controlled by a tower unit. |
| `units[].map_kind` | string (`tower`, `approach`, `center`) | No | acc | Colour the sector map paints the unit in when its services would paint another (MXX reads as a center): tower, approach or center. It changes no service and no playable seat. |
| `units[].unassigned_frequencies` | list of string | No | fir_acc | Frequencies with no position yet (migration holding list). |
| `positions` | list of object | Yes | fir_acc | Named controller seats staffed by the units in this file, each with its single primary VHF frequency. |
| `positions[].call_sign` | string | Yes | fir_acc | Controller seat call sign used in layouts, hand-offs, and map_display overrides (e.g. LEMD_ALN_APP). |
| `positions[].unit` | string | Yes | fir_acc | Parent unit ID from units[] staffing this position. |
| `positions[].frequency` | string | Yes | fir_acc | VHF airband frequency (118.000-136.990 MHz) for this controller position. |
| `positions[].roles` | list of enum (`feeder`, `final`, `departure`, `tower`, `center`) | No | fir_acc | The seat's jobs, which the game's simulated controllers read. A seat can do several: feeder (brings arrivals into order and hands them to final), final (works the last part of the approach down to the tower), departure (climbs departures on their SID and hands them to the center), tower (the runway) and center (en route), e.g. ["feeder", "final", "departure"], ["feeder"] or ["feeder", "departure"]. Each at most once. Omit it and the game decides from the sector name as before. |
| `positions[].map_kind` | string (`tower`, `approach`, `center`) | No | fir_acc | Colour the sector map paints this position in when its unit's services or map_kind would paint another (e.g. LECPMXX on LEPAAPP reads as a center): tower, approach or center. Overrides its unit's map_kind; changes no service and no playable seat. |
| `zones` | list of object | No | fir_acc | Control zones (CTR) and aerodrome traffic zones (ATZ) defined in this area. |
| `zones[].sector` | string | Yes | fir_acc | Sector ID from sector_definitions.json giving the zone polygon. |
| `zones[].kind` | enum (`CTR`, `ATZ`) | Yes | fir_acc | Airspace zone classification (CTR or ATZ). |
| `zones[].airport` | string | Yes | fir_acc | ICAO code of the airport surrounded by this zone. |
<!-- modding-schema-fields:end:acc_definitions -->
