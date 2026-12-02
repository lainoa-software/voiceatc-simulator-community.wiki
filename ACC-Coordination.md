# Write an ACC coordination file

`acc_coordination.json` holds a FIR's area-control letters of agreement between centre units or positions.

The file is optional.

## Prerequisites

- Complete [[ACC Definitions]] (`acc_definitions.json`): every `from` and `to` names a declared centre unit ID or position call sign.

## Where it goes

Put `acc_coordination.json` in the **FIR/ARTCC folder**, beside `acc_definitions.json`.
Example: `L/LE/LECB/acc_coordination.json`. See [[Content Hierarchy]].

## The file

# `acc_coordination.json` Field Reference

<!-- modding-schema-fields:start:acc_coordination -->
<!-- Generated from config/modding_schemas/acc_coordination.json. Do not hand-edit inside markers. -->

| Field | Type | Required | Level | Meaning |
|---|---|---|---|---|
| `schema` | integer (3..3) | No | fir_acc | Leave it out. The game reads the file by its content and ignores this key; the community repo adds it for older builds. |
| `agreements` | list of object | Yes | fir_acc | Letters of agreement and position hand-off rules sorted by derived specificity (exact unit ends > position ends > runways > fix > traffic). |
| `agreements[].name` | string | Yes | fir_acc | Unique agreement identifier within the file. |
| `agreements[].from` | string | Yes | fir_acc | Transferring centre ID, unit ID, or position call sign. A position call sign matches the flights that position works in the active configuration. |
| `agreements[].to` | string | Yes | fir_acc | Receiving centre ID, unit ID, or position call sign. A position call sign matches the flights that position works in the active configuration. |
| `agreements[].arrives` | list of string | No | fir_acc | Arrival airport ICAO codes matched by this agreement. |
| `agreements[].departs` | list of string | No | fir_acc | Departure airport ICAO codes matched by this agreement. |
| `agreements[].fix` | list of string | No | fir_acc | Boundary fix names along the route where the agreed level applies. |
| `agreements[].level` | string | Yes | fir_acc | Agreed transfer level: flight level (F###), altitude (A###), or parity (EVEN / ODD). |
| `agreements[].runways` | list of string | No | fir_acc | Active runway ends (or presets) restricting when this row applies. |
<!-- modding-schema-fields:end:acc_coordination -->

## The fields in plain words

- `agreements[]`: follows the same rule shape as [[TMA Coordination]]: unique `name`, `from`, `to`, optional `arrives`/`departs`/`fix`/`runways`, and `level` (`F###`, `A###`, `EVEN`, or `ODD`).

## Validate

From the community clone root:

```powershell
python tools/validate_all.py
```

Return to [[Home]] or [[Test Locally]].
