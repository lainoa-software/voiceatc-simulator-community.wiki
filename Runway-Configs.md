# Define runway configurations

Create `runway_configs.json` in an [[Airport]] folder to publish named arrival and departure runway combinations (`runway_configs[]`). Their preset IDs are referenced by [[Procedure Use]], [[Initial Climb]], [[Misc Drawings]], and [[TMA Layout]].

## Where it goes

Put `runway_configs.json` in the repository **airport folder**, after the terminal scope.
Example: `L/LE/LECB/LECP/PALMA_TMA/LEPA/runway_configs.json`. See [[Content Hierarchy]].
For local testing, place it at `community\runway_configs\local\<ICAO>.json`; see [[Test Locally]].

## The file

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

## Validate

From the community clone root:

```powershell
python tools/runway_configs_manifest.py --validate-only
```

Return to [[Home]] or [[Test Locally]].
