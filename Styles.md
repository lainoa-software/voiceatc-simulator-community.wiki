# Customize radar target symbols

Create `style.json` beside `colors.json` in a region, nationality, FIR/ARTCC, ACC, or terminal scope to define vector radar target symbols (`defined_symbols`) and assign them to track states. It is never an airport or interface-skin file, and Germany (`E/ED`), the United States (`K`) and Spain (`L/LE`) need none: those use the radar skins the game ships.

## Where it goes

Put `style.json` next to `colors.json` at the same operational hierarchy scope, for example `L/LO/style.json` or `E/ES/style.json`. The folder must also hold a `colors.json`; a style-only profile is refused. See [[Content Hierarchy]].
For local testing, place it in `community\color_profiles\<scope>\style.json` alongside `colors.json` and `local_override.json`; see [[Test Locally#colours-and-styles]].

## The file

<!-- modding-schema-fields:start:style -->
<!-- Generated from config/modding_schemas/style.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema` | integer (3..3) | Yes | scope_1_to_5 | Modding file format version (must be 3). |
| `forecast_symbol` | string | No | scope_1_to_5 | Symbol name drawn for forecast aircraft tracks. |
| `incoming_symbol` | string | No | scope_1_to_5 | Symbol name drawn for incoming handoff tracks. |
| `assumed_symbol` | string | No | scope_1_to_5 | Symbol name drawn for tracks currently under player control. |
| `of_interest_symbol` | string | No | scope_1_to_5 | Symbol name drawn for aircraft tracks marked of interest. |
| `alien_symbol` | string | No | scope_1_to_5 | Symbol name drawn for uncontrolled/alien radar targets. |
| `released_symbol` | string | No | scope_1_to_5 | Symbol name drawn for tracks handed off/released to another unit. |
| `traildot_symbol` | string | No | scope_1_to_5 | Symbol name drawn for radar history trail dots. |
| `defined_symbols` | map of object | No | scope_1_to_5 | Custom vector target symbols keyed by symbol name. |
| `defined_symbols.<NAME>.type` | enum (`wireframe`, `filled`) | No | scope_1_to_5 | Stroke rendering mode for the symbol geometry (wireframe or filled). |
| `defined_symbols.<NAME>.draw` | string | No | scope_1_to_5 | Vector M/L command path outlining the target symbol. |
| `defined_symbols.<NAME>.connection_points` | list of point | No | scope_1_to_5 | Leader-line anchor [x, y] normalized offsets on the symbol. |
<!-- modding-schema-fields:end:style -->

## Validate

From the community clone root:

```powershell
python tools/color_profiles_manifest.py --validate-only
```

Return to [[Home]] or [[Test Locally]].
