# Write a TMA structure file

`tma_structure.json` says who controls what in a terminal area: its units, its control zones, and the layouts a
player can pick in New Session. New Session lists the positions it names, with their frequencies, and the game uses
them to know which unit a flight is talking to.

Use real, public information. If you do not know a unit's services, do not guess them.

## Prerequisites

- Complete [[Sector Definitions]]. Every position works one sector from that file, and every zone names one.
- Know the units, their frequencies, the airports each layout activates, and which airports the area serves.

## Where it goes

Put `tma_structure.json` in the repository **terminal folder**, beside `sector_definitions.json`.
Example: `E/EG/EGTT/LONDON_TMA/tma_structure.json`. See [[Content Hierarchy]].
For a first test, copy it to `community\sector_data\<scope>\` with the global override active; see
[[Test Locally#repository-layout-datasets-and-sectors]].

## The file

<!-- modding-schema-fields:start:tma_structure -->
<!-- Generated from config/modding_schemas/tma_structure.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema` | integer (2..2) | Yes | tma | TMA bundle schema format version (must be 2). |
| `units` | list of object | Yes | tma | Tower and approach ATC facilities serving this terminal area. |
| `units[].id` | string | Yes | tma | Unique unit identifier in ICAO_PART_TYPE format (e.g. LEBL_CORE_APP). |
| `units[].call_sign` | string | Yes | tma | Radio call sign spoken by pilots and controllers (e.g. Barcelona Approach). |
| `units[].services` | list of enum (`tower`, `approach_radar`, `approach_conventional`) | Yes | tma | ATC services provided by this facility (tower, approach_radar, approach_conventional). |
| `units[].airport` | string | No (units[].services includes tower) | tma | ICAO code of the airport a tower unit controls. |
| `units[].frequencies` | list of string | Yes | tma | VHF airband frequencies (118.000-136.990) usable by positions of this unit. |
| `zones` | list of object | No | tma | Control zones (CTR) and aerodrome traffic zones (ATZ) delegated to sectors. |
| `zones[].sector` | string | Yes | tma | Sector ID from sector_definitions.json giving the zone polygon. |
| `zones[].kind` | enum (`CTR`, `ATZ`) | Yes | tma | Airspace zone classification (CTR or ATZ). |
| `zones[].airport` | string | Yes | tma | ICAO code of the airport the zone surrounds. |
| `layouts` | list of object | Yes | tma | Staffing split configurations available for this terminal area. |
| `layouts[].id` | string | Yes | tma | Short layout identifier shown in the session setup menu (e.g. ALL, 2CO). |
| `layouts[].airports` | list of string | Yes | tma | Active ICAO airports served by this layout, main airport first. |
| `layouts[].runways` | map of list of string | No | tma | Optional per-airport runway configuration IDs where this layout applies. |
| `layouts[].positions` | list of object | Yes | tma | Playable radar/control positions in this layout. |
| `layouts[].positions[].sector` | string | Yes | tma | Primary sector ID owned by this position from sector_definitions.json. |
| `layouts[].positions[].name` | string | Yes | tma | Display title of the position shown in menus and radio lists. |
| `layouts[].positions[].code` | string | Yes | tma | Controller code used in session UI and agreements (e.g. LEBL_CORE_APP). |
| `layouts[].positions[].unit` | string | Yes | tma | Parent unit ID from units[] staffing this position. |
| `layouts[].positions[].frequency` | string | Yes | tma | Primary radio frequency tuned for this position. |
| `layouts[].positions[].zones` | list of string | No | tma | CTR/ATZ zone sector IDs worked together with this position. |
| `layouts[].on_duty` | list of object | No | tma | AI neighbour sectors/units staffed alongside the playable position in this layout. |
| `layouts[].on_duty[].unit` | string | Yes | tma | Unit ID (local or ACC/FIR) operating this neighbour position. |
| `layouts[].on_duty[].name` | string | Yes | tma | Display label for the neighbouring controller station. |
| `layouts[].on_duty[].code` | string | Yes | tma | Neighbour controller station code. |
| `layouts[].on_duty[].frequency` | string | Yes | tma | Frequency transferred to when handing off to this neighbouring station. |
| `layouts[].on_duty[].sectors` | list of string | Yes | tma | Sector IDs covered by this neighbouring controller station. |
| `configurations` | list of object | No | tma | TMA-wide combined runway presets pairing each airport with a runway_configs preset ID. |
| `configurations[].id` | string | Yes | tma | Short identifier for this TMA-wide runway configuration. |
| `configurations[].name` | string | Yes | tma | Player-facing label for this TMA-wide runway configuration. |
| `configurations[].airports` | map of string | Yes | tma | Map of airport ICAO code to its active runway_configs preset ID. |
<!-- modding-schema-fields:end:tma_structure -->

## The fields in plain words

### `schema`

Write `2`. A file that states another version is refused whole, so New Session offers only the Default ring.

### `units`

One row for every tower and approach facility whose positions appear in `layouts`. Each carries:

- `id`, which every position and layout row refers to (`LEBL_APP`).
- `call_sign`, the words the radio says (`Barcelona Approach`).
- `services`, the one place a unit's work is stated: `tower`, `approach_radar` or `approach_conventional`. A unit's
  letters never decide what it does. `center` is not allowed here; centre units belong in the FIR's
  [[ACC Structure]] file.
- `airport`, for a tower: the ICAO it controls.
- `frequencies`, every frequency its positions may use.

### `zones[]`: the CTR and ATZ zones

A zone is a control zone (`CTR`) or an aerodrome traffic zone (`ATZ`) that your [[Sector Definitions]] already draw
as a polygon. List it once in `zones`, so a layout can say who works it:

```json
"zones": [
  {"sector": "LEBLCTR", "kind": "CTR", "airport": "LEBL"},
  {"sector": "LEBLATZ", "kind": "ATZ", "airport": "LEBL"}
]
```

- `sector` is the sector id a `sector_definitions.json` row already defines. A zone with an id the definitions do
  not draw is refused.
- `kind` is `CTR` or `ATZ`.
- `airport` is the airport the zone surrounds. It must be one the file serves, which means it appears in a
  layout's `airports`.

A zone is not a playable position and it is never listed in New Session. It is air you add to a seat, below.

### `layouts[]`: one way to split the area

A layout is one staffing split, such as one seat for everything (`ALL`) or two seats (`2CO`). Each layout carries:

- `id`, the short name New Session shows and a saved session stores.
- `airports`, a non-empty list of unique four-character ICAO codes active in this layout, with the main airport first.
- `runways` (optional), a map of airport ICAO to runway-preset ids (every key must be in this layout's `airports`).
  The layout is offered only under those presets; leave it out, or leave an airport out of it, and the layout applies
  everywhere.
- `positions`, the playable seats.
- `on_duty` (optional), the other units working the area while you work a position.

A position works exactly one sector, its `sector`, and carries `name`, `code`, `unit`, `frequency` (one of the
unit's) and optional `zones`. Seats work airspace only and never list airports; traffic routes by geometry and
letters of agreement.

### `layouts[].positions[].zones[]`: the zones one seat also works

`zones` on a position lists zone sector ids from `zones[]` that this seat works in addition to its own sector:

```json
{
  "sector": "LEBLCORE",
  "name": "FINAL + T1 + T2 + T3 + T4",
  "code": "LEBL_CORE_APP",
  "unit": "LEBL_APP",
  "frequency": "131.125",
  "zones": ["LEBLCTR"]
}
```

Barcelona's approach seat works the approach sector `LEBLCORE` and also the CTR `LEBLCTR`; the tower works the ATZ
in its `on_duty` row. A position with no `zones` works its own sector only. In one layout each zone is worked by at
most one seat, positions and `on_duty` rows counted together.

### `on_duty[]`

The units the Sim works but New Session never offers: neighbouring towers, approaches and centres. Each row is
`{unit, name, code, frequency, sectors}`, with `sectors` naming the sector ids and zone ids it works. In a layout
where the flight leaves your air, these are the units it can be handed to.

### `codes`

Every position and every `on_duty` row carries `code`, written `ICAO_part_TYPE`: the airport ICAO, at most one part
in capital letters or numbers, then `TWR`, `APP` or `CTR`. A unit that works the whole airport has no part
(`LEMD_TWR`); a part names the piece (`LEMD_ALN_APP`, `LECB_DDX_CTR`).

### `configurations[]` (optional)

TMA-wide runway presets that pair every served airport: `[{id, name, airports: {ICAO: preset_id}}]`. Each id is a
preset the airport's [[Runway Configs]] file publishes. One click in a session applies the configuration to every
airport the player has not set by hand. Barcelona's are `WEST`, `EAST`, `NIGHT` and `NIGHT WEST`.

## Example

LaGuardia's file, in full: one unit, one layout and one position, and no zones.

[Source example](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/K/KZNY/LAGUARDIA_TMA/tma_structure.json)

```json
{
  "schema": 2,
  "units": [
    {"id": "KLGA_APP", "call_sign": "New York approach", "services": ["approach_radar"],
     "frequencies": ["120.800"]}
  ],
  "layouts": [
    {
      "id": "1",
      "airports": ["KLGA"],
      "positions": [
        {"sector": "KLGAAPP", "name": "ALL", "code": "KLGA_APP", "unit": "KLGA_APP",
         "frequency": "120.800"}
      ]
    }
  ]
}
```

`L/LE/LECB/LECB_W/BARCELONA_TMA/tma_structure.json` is the same shape with three units, two zones, a
`LEBL_CORE_APP` position that also works `LEBLCTR`, seven `on_duty` rows and four configurations.
`L/LE/LECM/LECM_R2/MADRID_TMA/tma_structure.json` is the six-airport case.

## Test locally

Follow [[Test Locally]] for installation and cleanup. Open New Session and check every position, its frequency and
the airports it covers. Play each layout and confirm the radio names the units you filed.

## Validate

From the community clone root:

```powershell
python tools/validate_all.py
```

It runs the same checker the game runs. A problem refuses the whole file and New Session shows the first one, for
example `units[2] "GIR_TWR": has no services.`

## Common mistakes

- Listing a zone whose sector your [[Sector Definitions]] do not draw.
- Putting `center` in a terminal unit instead of the FIR's [[ACC Structure]].
- Leaving `airports` off a layout, putting `airports` on a position, naming a `runways` key outside that layout's `airports`, or giving one zone to two seats.
- Writing `name` in lower case words instead of capital words joined by ` + `.
- Naming a runway preset a [[Runway Configs]] file does not publish, or leaving an airport out of a configuration.

Return to [[Home]] or [[Test Locally]].
