# Set SID initial climb altitudes

Create `initial_climb.json` in an [[Airport]] folder to set the default cold-start cleared altitude for departing aircraft, plus optional per-configuration, per-runway, or per-SID exceptions.

For procedure spawn enablement and aircraft filters, see [[Procedure Use]] (`procedure_use.json`).

## Where it goes

Put `initial_climb.json` in the repository **airport folder**, beside `procedure_use.json`.
Example: `V/VA/VABF/MUMBAI_TMA/VABB/initial_climb.json`. See [[Content Hierarchy]].
For local hierarchy testing, place it in `community\procedure_options\<scope>\<ICAO>\initial_climb.json`; see [[Test Locally]].

## The file

<!-- modding-schema-fields:start:initial_climb -->
<!-- Generated from config/modding_schemas/initial_climb.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema` | integer (3..3) | No | airport | Leave it out. The game reads the file by its content and ignores this key; the community repo adds it for older builds. |
| `airport` | string | Yes | airport | ICAO code of the airport these initial climb altitudes govern. |
| `airac_min` | integer (1..) | No | airport | Minimum AIRAC cycle (YYCC) for which this file was authored. |
| `initial_climb_ft` | integer (1..) | No | airport | Airport-wide default departure initial climb altitude in feet MSL. |
| `exceptions` | list of object | No | airport | Specific initial climb overrides resolved by most-specific-wins (sids, configs, runways). |
| `exceptions[].configs` | list of string | No | airport | Runway configuration preset IDs for which this exception applies. |
| `exceptions[].runways` | list of string | No | airport | Runway end designators for which this exception applies. |
| `exceptions[].sids` | list of string | No | airport | SID idents for which this exception applies. |
| `exceptions[].initial_climb_ft` | integer (1..) | Yes | airport | Cleared initial climb altitude in feet MSL for matching departures. |
<!-- modding-schema-fields:end:initial_climb -->

## Example

```json
{
  "airport": "VABB",
  "airac_min": 2609,
  "initial_climb_ft": 9000
}
```

When `exceptions[]` rows are present, rules naming `sids` plus `configs` win over `sids` plus `runways`, which win over blanket `configs` / `runways` exceptions, which win over `initial_climb_ft`.

## Validate

From the community clone root:

```powershell
python tools/procedure_options_manifest.py --validate-only
```

Return to [[Home]] or [[Test Locally]].
