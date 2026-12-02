# `tma_definitions.json` Field Reference

<!-- modding-schema-fields:start:tma_definitions -->
<!-- Generated from config/modding_schemas/tma_definitions.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema` | integer (3..3) | No | tma | Leave it out. The game reads the file by its content and ignores this key; the community repo adds it for older builds. |
| `units` | list of object | Yes | tma | ATC units (centres, sub-centres, approach facilities, or towers) defined at this level. |
| `units[].id` | string | Yes | tma | Unique unit identifier: capital letters or digits in words split by one space, hyphen or underscore (e.g. ESOS_TMA, LECM_CTR, LEMHTWR, LECPMXX). |
| `units[].call_sign` | string | No (units[].part_of is omitted (forbidden when part_of is set)) | tma | Spoken radio call sign for this unit; sub-centres inherit from their parent centre. |
| `units[].part_of` | string | No | tma | Parent centre unit ID when this unit is a sub-centre (e.g. LECM_CTR). |
| `units[].title` | string | No | tma | Optional display title for a unit or sub-centre shown in selection menus (e.g. Ruta 1). |
| `units[].services` | list of enum (`tower`, `approach_radar`, `approach_conventional`, `center`) | No (units[].part_of is omitted) | tma | ATC services provided by this facility (tower, approach_radar, approach_conventional, center). |
| `units[].airport` | string | No (units[].services includes tower) | tma | ICAO code of the airport a tower works, or of the airport whose approach air an approach unit works, which may lie outside the TMA's airports. |
| `units[].map_kind` | string (`tower`, `approach`, `center`) | No | tma | Colour the sector map paints the unit in when its services would paint another (MXX reads as a center): tower, approach or center. It changes no service and no playable seat. |
| `units[].unassigned_frequencies` | list of string | No | tma | Frequencies with no position yet (migration holding list). |
| `positions` | list of object | Yes | tma | Named controller seats staffed by the units in this file, each with its single primary VHF frequency. |
| `positions[].call_sign` | string | Yes | tma | Controller seat call sign used in layouts, hand-offs, and map_display overrides (e.g. ESOS 12679, ESOS-W, LEMD_ALN_APP or LEMDANAPP). |
| `positions[].unit` | string | Yes | tma | Parent unit ID from units[] staffing this position. |
| `positions[].frequency` | string | Yes | tma | VHF airband frequency (118.000-136.990 MHz) for this controller position. |
| `positions[].roles` | list of enum (`feeder`, `final`, `departure`, `tower`, `center`) | No | tma | The seat's jobs, which the game's simulated controllers read. A seat can do several: feeder (brings arrivals into order and hands them to final), final (works the last part of the approach down to the tower), departure (climbs departures on their SID and hands them to the center), tower (the runway) and center (en route), e.g. ["feeder", "final", "departure"], ["feeder"] or ["feeder", "departure"]. Each at most once. Omit it and the game decides from the sector name as before. |
| `positions[].map_kind` | string (`tower`, `approach`, `center`) | No | tma | Colour the sector map paints this position in when its unit's services or map_kind would paint another (e.g. LECPMXX on LEPAAPP reads as a center): tower, approach or center. Overrides its unit's map_kind; changes no service and no playable seat. |
| `zones` | list of object | No | tma | Control zones (CTR) and aerodrome traffic zones (ATZ) defined in this area. |
| `zones[].sector` | string | Yes | tma | Sector ID from sector_definitions.json giving the zone polygon. |
| `zones[].kind` | enum (`CTR`, `ATZ`) | Yes | tma | Airspace zone classification (CTR or ATZ). |
| `zones[].airport` | string | Yes | tma | ICAO code of the airport surrounded by this zone. |
<!-- modding-schema-fields:end:tma_definitions -->
