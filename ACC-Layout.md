# Write an ACC layout file

`acc_layout.json` pairs the centre units and positions from [[ACC Definitions]] (`acc_definitions.json`) with the sectors and sub-centre splits at FIR/ACC scope.

## Prerequisites

- Define all referenced centre units and positions in [[ACC Definitions]] (`acc_definitions.json`).
- Define sector boundaries in `sector_definitions.json` ([[Sector Definitions]]).

## Where it goes

Put `acc_layout.json` in the **FIR/ARTCC folder**, beside `acc_definitions.json`.
Example: `L/LE/LECM/acc_layout.json`. See [[Content Hierarchy]].
For local testing, place it under `community\sector_data\<FIR_SCOPE>\acc_layout.json` with the global override enabled; see [[Test Locally#repository-layout-datasets-and-sectors]].

## The file

<!-- modding-schema-fields:start:acc_layout -->
<!-- Generated from config/modding_schemas/acc_layout.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema` | integer (3..3) | No | fir_acc | Leave it out. The game reads the file by its content and ignores this key; the community repo adds it for older builds. |
| `configurations` | map of object | Yes | fir_acc | Per-unit configuration ladders mapping unit ID to its alternative staffing splits. |
| `configurations.<UNIT_ID>` | map of object | No | fir_acc | Ordered configurations for one unit (first configuration listed is the unit default). |
| `configurations.<UNIT_ID>.<CONFIG_ID>` | object | No | fir_acc | One staffing configuration entry (ID leading digit gives open position count where numbered). |
| `configurations.<UNIT_ID>.<CONFIG_ID>.positions` | map of list of string | Yes | fir_acc | Map of open position call_sign to the list of sector/zone IDs it works in this configuration (may be {} when another configuration of the unit has seats). |
| `configurations.<UNIT_ID>.<CONFIG_ID>.airports` | list of string | No | fir_acc | Active ICAO airports served by this configuration, main airport first. |
| `configurations.<UNIT_ID>.<CONFIG_ID>.valid_for_runways` | map of list of string | No | fir_acc | Optional per-airport runway preset IDs for which this configuration applies. |
| `runway_combinations` | list of object | No | fir_acc | TMA-wide combined runway presets pairing each airport with a runway_configs preset ID. |
| `runway_combinations[].id` | string | Yes | fir_acc | Short identifier for this TMA-wide runway combination. |
| `runway_combinations[].title` | string | Yes | fir_acc | Human-readable title shown in New Session runway selectors. |
| `runway_combinations[].airports` | map of string | Yes | fir_acc | Map of airport ICAO code to its active runway_configs preset ID. |
<!-- modding-schema-fields:end:acc_layout -->

## The fields in plain words

- `configurations.<UNIT_ID>.<CONFIG_ID>`: lists each centre or sub-centre staffing configuration, mapping each open `positions[].call_sign` from `acc_definitions.json` to the list of sector IDs it staffs.
- Optional `airports` and `valid_for_runways` restrict when a configuration is offered, and optional `runway_combinations` coordinate multi-airport runway presets.

## Validate

From the community clone root:

```powershell
python tools/validate_all.py
```

Return to [[Home]] or [[Test Locally]].
