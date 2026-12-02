# Write a TMA layout file

`tma_layout.json` describes how each terminal unit splits or combines its sectors across configurations and defines optional TMA-wide runway combinations across multiple airports.

## Prerequisites

- Define all referenced units and positions in [[TMA Definitions]] (`tma_definitions.json`) or the parent FIR's [[ACC Definitions]] (`acc_definitions.json`).
- Define all referenced sector and zone IDs in [[Sector Definitions]] (`sector_definitions.json`).

## Where it goes

Put `tma_layout.json` in the repository **terminal folder**, beside `tma_definitions.json` and `sector_definitions.json`.
Example: `E/EG/EGTT/LONDON_TMA/tma_layout.json`. See [[Content Hierarchy]].
For local testing, copy the bundle to `community\sector_data\<scope>\` with the global override active; see [[Test Locally#repository-layout-datasets-and-sectors]].

## The file

<!-- modding-schema-fields:start:tma_layout -->
<!-- Generated from config/modding_schemas/tma_layout.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema` | integer (3..3) | No | tma | Leave it out. The game reads the file by its content and ignores this key; the community repo adds it for older builds. |
| `configurations` | map of object | Yes | tma | Per-unit configuration ladders mapping unit ID to its alternative staffing splits. |
| `configurations.<UNIT_ID>` | map of object | No | tma | Ordered configurations for one unit (first configuration listed is the unit default). |
| `configurations.<UNIT_ID>.<CONFIG_ID>` | object | No | tma | One staffing configuration entry (ID leading digit gives open position count where numbered). |
| `configurations.<UNIT_ID>.<CONFIG_ID>.positions` | map of list of string | Yes | tma | Map of open position call_sign to the list of sector/zone IDs it works in this configuration (may be {} when another configuration of the unit has seats). |
| `configurations.<UNIT_ID>.<CONFIG_ID>.airports` | list of string | No | tma | Active ICAO airports served by this configuration, main airport first. |
| `configurations.<UNIT_ID>.<CONFIG_ID>.valid_for_runways` | map of list of string | No | tma | Optional per-airport runway preset IDs for which this configuration applies. |
| `runway_combinations` | list of object | No | tma | TMA-wide combined runway presets pairing each airport with a runway_configs preset ID. |
| `runway_combinations[].id` | string | Yes | tma | Short identifier for this TMA-wide runway combination. |
| `runway_combinations[].title` | string | Yes | tma | Human-readable title shown in New Session runway selectors. |
| `runway_combinations[].airports` | map of string | Yes | tma | Map of airport ICAO code to its active runway_configs preset ID. |
<!-- modding-schema-fields:end:tma_layout -->

## The fields in plain words

### `configurations`

- `configurations.<UNIT_ID>`: maps each staffed unit ID to an ordered map of staffing splits (`<CONFIG_ID>`). The first configuration listed is that unit's default when a multi-unit session starts.
- Each configuration specifies `positions`, mapping each open `call_sign` (declared in [[TMA Definitions]]) to the list of sector or zone IDs it works.
- `airports`: optional list of ICAO airports served (primary airport first).
- `valid_for_runways`: optional per-airport filter mapping an ICAO code to matching `runway_configs.json` preset IDs.
- `preferred`: optional boolean, default `false`. From game version 0.6.4, `true` marks a configuration you recommend. New Session's CONFIGURATION question opens on a **★ PREFERRED** filter that shows only these, with a star on each card, unless the player's selected configuration is not preferred. Mark a handful in a unit with many configurations so players do not scroll through all of them. Older builds ignore the key.

```json
"configurations": {
  "LEPAAPP": {
    "4_NORTH_FLOW": {
      "positions": { "LEPA_APP_N": ["N1"], "LEPA_APP_S": ["S1"] },
      "preferred": true
    }
  }
}
```

### `runway_combinations[]`

Optional TMA-wide presets pairing each airport ICAO in `airports` with one preset ID from that airport's [[Runway Configs]] (`runway_configs.json`), plus a short `id` and player-facing `title`.

## Validate

From the community clone root:

```powershell
python tools/validate_all.py
```

Return to [[Home]] or [[Test Locally]].
