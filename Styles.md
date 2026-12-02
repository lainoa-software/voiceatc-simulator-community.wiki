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
| `schema` | integer (3..3) | No | scope_1_to_5 | Leave it out. The game reads the file by its content and ignores this key; the community repo adds it for older builds. |
| `forecast_symbol` | string | No | scope_1_to_5 | Symbol name drawn for forecast aircraft tracks. |
| `incoming_symbol` | string | No | scope_1_to_5 | Symbol name drawn for incoming handoff tracks. |
| `assumed_symbol` | string | No | scope_1_to_5 | Symbol name drawn for tracks currently under player control. |
| `of_interest_symbol` | string | No | scope_1_to_5 | Symbol name drawn for aircraft tracks marked of interest. |
| `alien_symbol` | string | No | scope_1_to_5 | Symbol name drawn for uncontrolled/alien radar targets. |
| `released_symbol` | string | No | scope_1_to_5 | Symbol name drawn for tracks handed off/released to another unit. |
| `traildot_symbol` | string | No | scope_1_to_5 | Symbol name drawn for radar history trail dots. |
| `symbol_size` | number | No | scope_1_to_5 | Aircraft target height as a fraction of the callsign row. Drawn on Generic, clamped to 0.15 to 1.5; zero, negative or non-numeric values are ignored. Real-system looks keep their own size. |
| `traildot_size` | number | No | scope_1_to_5 | History dot size as a legacy ratio of the callsign row, converted to whole pixels when traildot_px is absent. Drawn on Generic, clamped to 1 to 8 px; real-system looks keep their own. |
| `traildot_px` | number | No | scope_1_to_5 | History dot size in whole screen pixels. Drawn on Generic, clamped to 1 to 8; zero, negative or non-numeric values are ignored. Real-system looks keep their own. |
| `symbol_line_width` | number | No | scope_1_to_5 | Symbol outline width. Accepted so the profile installs; a community profile draws none of it. |
| `label` | object | No | scope_1_to_5 | Legacy label layout. Accepted so the profile installs; a community profile draws none of it. |
| `defined_symbols` | map of object | No | scope_1_to_5 | Custom vector target symbols keyed by symbol name. |
| `defined_symbols.<NAME>.type` | enum (`wireframe`, `filled`) | No | scope_1_to_5 | Stroke rendering mode for the symbol geometry (wireframe or filled). |
| `defined_symbols.<NAME>.draw` | string | No | scope_1_to_5 | Vector M/L command path outlining the target symbol. |
| `defined_symbols.<NAME>.connection_points` | list of point | No | scope_1_to_5 | Leader-line anchor [x, y] normalized offsets on the symbol. |
<!-- modding-schema-fields:end:style -->

## Symbol and trail dot sizes

From game version 0.6.4, `symbol_size`, `traildot_px` and `traildot_size` draw on the Generic skin. The radar skins the game ships for Germany, the United States and Spain keep their own sizes.

- `symbol_size` is the aircraft symbol's height in callsign rows. The game limits it to 0.15 to 1.5.
- `traildot_px` is the trail dot's size in screen pixels. The game limits it to 1 to 8.
- `traildot_size` is the older ratio of the callsign row, used when there is no `traildot_px`. The game converts it to whole pixels and limits it to 1 to 8, like `traildot_px`.

The game ignores a value that is zero, negative or not a number, and Generic's own size stays. The player's Symbols size setting then scales the symbol and the trail dot. Version 0.6.3 installs these fields and does not draw them.

## Fields the game accepts but does not draw

`symbol_line_width` and `label` may stay in a `style.json`. The game installs the profile and draws neither, so changing one changes nothing on screen.

## Validate

From the community clone root:

```powershell
python tools/color_profiles_manifest.py --validate-only
```

Return to [[Home]] or [[Test Locally]].
