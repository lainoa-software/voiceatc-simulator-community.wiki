# Customize radar colours

Create `colors.json` in a region, nationality, FIR/ARTCC, ACC, or terminal folder to customize radar palette hex colours (`RRGGBB` or `RRGGBBAA`). It is never an airport or interface-skin file, and Germany (`E/ED`), the United States (`K`) and Spain (`L/LE`) need none: those use the radar skins the game ships.

## Where it goes

Put `colors.json` at the matching operational hierarchy scope, for example `L/LO/colors.json` or `E/ES/colors.json`. A profile folder must hold `colors.json`; `style.json` is optional beside it. See [[Content Hierarchy]].
For local testing, place it in `community\color_profiles\<scope>\colors.json` alongside a `local_override.json` flag; see [[Test Locally#colours-and-styles]].

## The file

<!-- modding-schema-fields:start:colors -->
<!-- Generated from config/modding_schemas/colors.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema` | integer (3..3) | No | scope_1_to_5 | Leave it out. The game reads the file by its content and ignores this key; the community repo adds it for older builds. |
| `airspace_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'airspace_color'. |
| `airway_high_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'airway_high_color'. |
| `airway_low_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'airway_low_color'. |
| `alert_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'alert_color'. |
| `alien_cs_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'alien_cs_color'. |
| `alien_tfc_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'alien_tfc_color'. |
| `assumed_cs_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'assumed_cs_color'. |
| `assumed_tfc_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'assumed_tfc_color'. |
| `bg_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'bg_color'. |
| `caution_tfc_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'caution_tfc_color'. |
| `controlled_sector_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'controlled_sector_color'. |
| `controlled_sector_line_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'controlled_sector_line_color'. |
| `dragging_cs_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'dragging_cs_color'. |
| `dragging_tfc_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'dragging_tfc_color'. |
| `fix_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'fix_color'. |
| `fix_name_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'fix_name_color'. |
| `forecast_cs_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'forecast_cs_color'. |
| `forecast_tfc_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'forecast_tfc_color'. |
| `geo_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'geo_color'. |
| `ils_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'ils_color'. |
| `incoming_cs_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'incoming_cs_color'. |
| `incoming_tfc_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'incoming_tfc_color'. |
| `mrva_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'mrva_color'. |
| `ndb_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'ndb_color'. |
| `neighbour_line_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'neighbour_line_color'. |
| `of_interest_cs_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'of_interest_cs_color'. |
| `of_interest_tfc_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'of_interest_tfc_color'. |
| `qdm_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'qdm_color'. |
| `qdm_text_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'qdm_text_color'. |
| `released_cs_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'released_cs_color'. |
| `released_tfc_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'released_tfc_color'. |
| `route_tab_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'route_tab_color'. |
| `rwy_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'rwy_color'. |
| `selected_cs_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'selected_cs_color'. |
| `selected_tfc_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'selected_tfc_color'. |
| `sid_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'sid_color'. |
| `star_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'star_color'. |
| `tran_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'tran_color'. |
| `vor_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'vor_color'. |
| `wake_heavy_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'wake_heavy_color'. |
| `wake_light_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'wake_light_color'. |
| `wake_medium_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'wake_medium_color'. |
| `wake_super_color` | string | No | scope_1_to_5 | RRGGBB or RRGGBBAA hex color (no #) for palette role 'wake_super_color'. |
<!-- modding-schema-fields:end:colors -->

## Validate

From the community clone root:

```powershell
python tools/color_profiles_manifest.py --validate-only
```

Return to [[Home]] or [[Test Locally]].
