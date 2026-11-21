# Write a TMA file

Create `tma.json` to say who controls what in a terminal area. New Session lists the positions it names, with
their frequencies. A bundle without this file keeps working as before.

Use real, public information. If you do not know a unit's services, do not guess them.

## Prerequisites

- Complete [[Sector Definitions]]. Each position works one sector from that file.
- Confirm the units, their frequencies and the airports each position covers.

## Where it goes

`tma.json` sits in the terminal folder, beside `sector_definitions.json`. See [[Content Hierarchy]].

## The file

```json
{
  "schema": 1,
  "tma": {"id": "EXAMPLE_TMA", "name": "Example TMA"},
  "airports": ["XXXX", "YYYY"],
  "units": [
    {"id": "EX_APP", "call_sign": "Example Approach", "services": ["approach_radar"], "frequencies": ["120.100"]},
    {"id": "EX_TWR", "call_sign": "Example Tower", "services": ["tower"], "airport": "XXXX", "frequencies": ["118.100"]}
  ],
  "layouts": [
    {
      "id": "1",
      "positions": [
        {"sector": "EXAMPLE_ALL", "name": "ALL", "unit": "EX_APP", "frequency": "120.100", "airports": ["XXXX", "YYYY"]}
      ]
    }
  ]
}
```

- **`tma.id`** equals the folder name.
- **`units`** state each unit's `services`: `tower`, `approach_radar`, `approach_conventional` or `center`. A unit's
  letters never decide what it does. A tower also names its `airport`.
- **`layouts`** are the ways the area can be split. A layout can name the `runways` preset it goes with.
- **`positions`** each work exactly one `sector`. The `name` is capital words joined by ` + `, and the `frequency`
  is one of the unit's.
- In a layout, every airport has exactly one owner and a sector has one position.
- Only a position you can play is listed. Today that means its unit has `approach_radar`.

Real examples: `L/LE/LECB/LECB_W/BARCELONA_TMA/tma.json` and `L/LE/LECM/LECM_R2/MADRID_TMA/tma.json`.

## Agreements

`agreements` (optional) lists the levels one unit hands a flow to another at, as a real letter of agreement
states them. Each row:

| Key | Meaning |
|---|---|
| `name` | A name unique in the file, such as `EHAM_ARR_ARTIP`. A player's own file changes a row by this name. |
| `from`, `to` | The `id` of the unit handing the flow over and of the unit taking it. For a departure from your position, `to` is the unit the flight is handed to. |
| `fix` | The fix the flow is handed over at, or a list of fixes (`["XOSTA", "BAVER"]`): the row then applies over any of them. An arrival row always names one. A departure row may leave it out: its level is then for every route leaving that airport, handed over where the flow leaves the `from` unit's air. |
| `arrives`, `departs` | The airports whose arrivals or departures the row covers, such as `["EHAM"]`. Give both to cover only flights from one of the `departs` airports to one of the `arrives` airports, like the departure and arrival fields of a EuroScope COPX line. |
| `descent` or `climb` | The level, `F` or `A` and three digits: `F090` is FL090, `A060` is 6,000 ft. `climb` is the highest level the departure is cleared to: a flight cruising lower is handed over at its cruise. |
| `priority` | A whole number. Where several rows match one flight the highest wins; two rows for one flow, fix and priority are refused. |

The arrival is handed over still descending to its row's level, and its first call says its present level
and that level. A flow no row covers is handed over at an estimate, drawn dashed with "~" in New Session's
flows view; a row's level is drawn solid ("Real").

Write the level the letter gives. Where several public sources disagree, use the network (VATSIM) value.

Examples. The second row hands Ibiza departures to Valencia or Castellón over any of three fixes to Valencia Control, at most FL190 (Closed Beta 0.6.4):

```json
"agreements": [
  {"name": "EHAM_ARR_ARTIP", "from": "EHAA_CTR", "to": "AMS_APP", "fix": "ARTIP",
   "arrives": ["EHAM"], "descent": "F090", "priority": 10},
  {"name": "LEIB_DEP_VALENCIA_NORTH", "from": "LEIB_APP", "to": "LECL_CTR",
   "fix": ["XOSTA", "BAVER", "INSUB"], "departs": ["LEIB"], "arrives": ["LEVC", "LECH"],
   "climb": "F190", "priority": 0}
]
```

## When the file has a mistake

The game refuses the whole file. New Session offers only **Default sector**, shows **TMA ERROR** and says the first
problem, for example:

```text
units[2] "GIR_TWR": has no services.
```

`units[2]` is the third unit in the file. [[Test Locally]] shows how to try the file in the game, and
[[Validate and Submit]] runs the same checks before you submit.
