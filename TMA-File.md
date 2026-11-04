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

## When the file has a mistake

The game refuses the whole file. New Session offers only **Default sector**, shows **TMA ERROR** and says the first
problem, for example:

```text
units[2] "GIR_TWR": has no services.
```

`units[2]` is the third unit in the file. [[Test Locally]] shows how to try the file in the game, and
[[Validate and Submit]] runs the same checks before you submit.
