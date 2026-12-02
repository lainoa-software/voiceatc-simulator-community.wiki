# `style.json` Field Reference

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
