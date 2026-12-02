# Write an ACC definitions file

`acc_definitions.json` states the area-control (centre and sub-centre) units, their positions, and any zones owned at the FIR or ARTCC level. Terminal bundles beneath the FIR inherit these centres automatically without repeating them.

Use real, public information: published centre call signs, sub-centres, and frequencies.

## Prerequisites

- Know the FIR/ARTCC folder that owns the terminal areas. See [[FIR]] and [[Content Hierarchy]].
- Know each centre or sub-centre unit ID, parent relationship (`part_of`), call sign, and frequencies.

## Where it goes

Put `acc_definitions.json` in the **FIR/ARTCC folder**, beside `acc_layout.json` and optional `acc_coordination.json`.
Example: `L/LE/LECB/acc_definitions.json`.
For local testing, place it under `community\sector_data\<FIR_SCOPE>\acc_definitions.json` with the global override enabled; see [[Test Locally#repository-layout-datasets-and-sectors]].

## The file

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

## The fields in plain words

### `units[]`, `positions[]`, and `zones[]`

- `units[]`: declares root FIR centres (`services: ["center"]` and spoken `call_sign`) and optional sub-centres (`part_of` pointing to the parent centre ID, optional `title`, omitting `call_sign` and `services`). Any unit container folder under the FIR (such as `LECP/` or `LECL/` under `L/LE/LECB/`) must match a unit defined here.
- `positions[]`: declares every ACC seat (`call_sign`, owning `unit`, and single `frequency`). A seat may also list its jobs in an optional `roles`, and one seat can do several: `feeder` (brings arrivals into order and hands them to final), `final` (the last part of the approach down to the tower), `departure` (climbs departures on their SID and hands them to the center), `tower` (the runway) and `center` (en route). For example `["feeder", "final", "departure"]`, `["feeder"]` or `["feeder", "departure"]`. List each job once. The game's simulated controllers read it; leave it out and the game decides from the sector name.
- `unassigned_frequencies`: frequencies with no position yet (migration holding list; drains as seats are authored).
- `zones[]`: optional CTR/ATZ references if declared at FIR scope.

## Validate

From the community clone root:

```powershell
python tools/validate_all.py
```

Continue with [[ACC Layout]] or return to [[Home]].
