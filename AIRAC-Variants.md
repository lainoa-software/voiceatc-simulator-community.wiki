# AIRAC variants

Aviation files can carry a shared default and complete replacements for `bundled` and `latest` under `airac_overrides`. Never use numeric AIRAC cycles as override keys.

## Supported files

- `runway_configs.json`
- `procedure_use.json`
- `initial_climb.json`
- `departure_variants.json`
- `constraints.json`
- `mva.json`
- `sector_definitions.json`
- `tma_definitions.json`
- `tma_layout.json`
- `tma_coordination.json`
- `acc_definitions.json`
- `acc_layout.json`
- `acc_coordination.json`
- `misc_drawings.json`
- `map_display.json`
- `visual_approaches.json`

Routes, `colors.json`, and `style.json` do not use `airac_overrides`.

## Contract

Each override block (`bundled` or `latest`) must be a complete, independently valid document with the same identity (`airport` or scope) and no nested `airac_overrides`.

The repository holds the [file contract](https://github.com/lainoa-software/voiceatc-simulator-community/blob/main/documentation/airac-overrides.md).
