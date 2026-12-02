# `tma_layout.json` Field Reference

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
