# Write an ACC structure file

`acc_structure.json` states the area-control (centre) units of a FIR or ARTCC. One file serves the whole FIR:
every terminal folder beneath it reads the same centre units, so a centre is filed once and never copied into
each terminal area.

Use real, public information: the FIR's published centre names and frequencies.

## Prerequisites

- Know the FIR/ARTCC folder that owns the terminal areas. See [[FIR]] and [[Content Hierarchy]].
- Know each centre unit's call sign and frequencies.

## Where it goes

Put `acc_structure.json` in the **FIR/ARTCC folder**, not in a terminal folder.
Example: `L/LE/LECB/acc_structure.json`, read by `L/LE/LECB/LECB_W/BARCELONA_TMA`.
A terminal bundle reads the file in the nearest folder above it, so one file covers a FIR that groups its sectors
in [[ACC]] folders.

## The file

<!-- modding-schema-fields:start:acc_structure -->
<!-- Generated from config/modding_schemas/acc_structure.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema` | integer (2..2) | Yes | fir_acc | ACC/FIR structure schema format version (must be 2). |
| `units` | list of object | Yes | fir_acc | En-route area control (center) units owned by this FIR/ARTCC. |
| `units[].id` | string | Yes | fir_acc | Unique FIR center unit ID (e.g. LECB_CTR). |
| `units[].call_sign` | string | Yes | fir_acc | Radio call sign for the en-route center facility (e.g. Barcelona Control). |
| `units[].services` | list of enum (`center`) | Yes | fir_acc | Must specify center service for ACC units. |
| `units[].airport` | string | No | fir_acc | Optional associated reference ICAO field checked when present. |
| `units[].frequencies` | list of string | Yes | fir_acc | VHF airband frequencies (118.000-136.990) used by this center unit. |
<!-- modding-schema-fields:end:acc_structure -->

## The fields in plain words

### `schema`

Write `2`. A file that states another version is refused whole.

### `units[]`

One row per centre. Each carries:

- `id`, such as `LECB_CTR`. Terminal letters of agreement name it as `from` or `to`, and a layout's `on_duty` row
  names it as `unit`.
- `call_sign`, the words the radio says (`Barcelona Control`).
- `services`, always `["center"]`. A centre is never filed in a terminal file.
- `frequencies`, every frequency the centre's sectors use. A hand-off to the centre gives the first one.
- `airport` (optional), a reference ICAO the checker validates when you give it. Most centre units leave it out.

The units here join the terminal bundle's own units when a session builds its radio: a position can be handed to
the centre above it, and the radio names it by this row.

## Example

Barcelona's FIR file, in full:

```json
{
  "schema": 2,
  "units": [
    {
      "id": "LECB_CTR",
      "call_sign": "Barcelona Control",
      "services": ["center"],
      "frequencies": ["132.580", "134.680", "135.355"]
    }
  ]
}
```

Madrid's `L/LE/LECM/acc_structure.json` is the same shape with `LECM_CTR` and its own frequencies.

## Test locally

Follow [[Test Locally]] for installation and cleanup. Start a session in a terminal area under the FIR and check
that a hand-off to the centre works and that the radio says the centre's call sign on its frequency.

## Validate

From the community clone root:

```powershell
python tools/validate_all.py
```

## Common mistakes

- Filing a centre in a terminal `tma_structure.json`, where `center` is refused.
- Copying the same centre into each terminal folder instead of the FIR folder.
- Adding `tower` or an approach service to a centre row.
- Using a frequency outside the VHF airband.

Return to [[Home]] or [[Test Locally]].
